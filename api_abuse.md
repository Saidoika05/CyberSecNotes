# Nuxt (_nuxt) — охота на API-ручки

> Гайд только по Nuxt (Vue SSR). Всё остальное (`_next`, SvelteKit, Angular и т.д.) — отдельная история, здесь не рассматривается.

---

## Теоретическая справка

Nuxt 3 собирает клиентский код сборщиком **Vite** в минифицированные чанки с хэш-именами вида `_nuxt/AbCd1234.js`. Минификатор (esbuild/terser) делает две вещи, которые и создают всю проблему при разборе:

1. **Сокращает имена** — `const apiBase = "/api/v1"` превращается в `var e="/api/v1"`, а объект `{ authCheckUser: "auth/check-user" }` в `{authCheckUser:\`auth/check-user\`}`. Семантика теряется, остаются голые значения.
2. **Рвёт строки на части** — длинные URL собираются из `template literals` (бэктики `` `...` ``) и конкатенаций вида `` `${this.baseURL}${this.addressURL}` ``. Поэтому **готовой строки полного URL в бандле физически нет** — есть база и подпуть, разнесённые по разным файлам или даже разным чанкам.

Отсюда вывод, который обосновывает всё дальнейшее: **искать полный эндпоинт одним grep-ом бессмысленно**. Эндпоинт — это связка трёх вещей, которые надо добыть по отдельности и склеить:

```
ручка = base (где хостится API)
      + path (подпуть из константы-мапы или инлайн-вызова)
      + method (getList→GET, createItem→POST, updateItem→PUT, deleteItem→DELETE, uploadImage→POST)
```

Ключевые зацепки, которые Nuxt оставляет исследователю:
- `runtimeConfig.public.*` сериализуется в HTML и `_payload.json` — там лежит **рантайм-конфиг** (реальные baseURL, токены, флаги среды).
- Vite/Nuxt часто оставляет **sourcemaps** (`//# sourceMappingURL=*.js.map`), а в них — оригинальный читаемый код (`sourcesContent`).
- Эндпоинты в клиентском коде собраны в **константы-мапы** вида `c={ key:\`path\` }` — это готовый каталог API.

### Два разных «добровольно открытых» источника — не путать

На первом же шаге разведки легко смешать две сущности, которые внешне похожи («файл, который сайт сам отдаёт»), но решают противоположные задачи:

| | OpenAPI/Swagger | sitemap |
|---|---|---|
| Что это | документация API | карта URL для поисковиков (SEO) |
| Кто раздаёт | API-бэкенд (Express, NestJS…) | веб-сервер / фреймворк фронта |
| Что даёт | ручки + методы + авторизация | публичные URL/слаги |
| Формат | JSON/YAML | XML |
| Где искать | на **хосте API** (`api.target.ru`) | на **основном сайте** (`target.ru`) |

Запомни правило хостинга: **спецификация живёт на том же хосте, что и сам API** (это его «зеркало»), а **sitemap — на хосте фронта** (это его «витрина» для краулеров). `api.target.ru/docs` — документация; `target.ru/surveys-sitemap.xml` — SEO-карта. Разные хосты, разные сущности. Не ищи `docs` на основном домене — фронт (Nuxt) спецификацию не раздаёт.

### Sitemap как особенность фреймворка

Sitemap — не «секрет» и не «баг», а штатная SEO-фича. Nuxt делает её модулем `@nuxtjs/sitemap` (у Next — `next-sitemap`, у остальных аналогично). Модуль генерирует XML-карту всех роутов приложения, чтобы поисковики их проиндексировали.

Главная для нас особенность: модуль умеет **дробить карту на сегменты** — по одному файлу на тип контента (`/surveys-sitemap.xml`, `/news-sitemap.xml`, `/articles-sitemap.xml`…). То есть это готовый, добровольно отданный **перечень всех сущностей (слагов) каждого раздела**. Для исследователя два применения:

1. **Инвентаризация поверхности** — какие вообще разделы/сущности есть на сайте.
2. **Источник валидных идентификаторов** для IDOR / missing-auth: если ручка принимает `slug`, sitemap уже содержит легитимные значения — перебор не нужен.

---

## Где в Nuxt живёт base URL

По убыванию надёжности:

### 1. `runtimeConfig.public` → `window.__NUXT__` в HTML
Nuxt сериализует публичный рантайм-конфиг прямо в `<head>` главной страницы. Это **рантайм-значение**, а не выведенная константа — ему доверяем в первую очередь.

```bash
curl -s https://target.ru/ | grep -o 'window.__NUXT__=.*' | head -c 2000
```

Ищи поля вида `baseUrl`, `apiBase`, `dadataBaseUrl`, `environmentStand`, `useLocalDb`.

### 2. `_payload.json` (SSR-пейлоад)
Тот же конфиг, отдаётся отдельным файлом:

```bash
curl -s https://target.ru/_payload.json | jq .
```

### 3. Чанк-константа (самый частый случай в `_nuxt`)
База часто объявлена отдельной переменной в маленьком файле-константе:

```bash
grep -raoE '`/api/v[0-9]+/[a-zA-Z0-9/_-]+`' _nuxt/*.js | sort -u
# пример: var e=`/api/v1/vsesvoe`
```

### 4. http-сервис (`baseURL:` в axios/кастомном клиенте)
```bash
grep -raoE 'baseURL[=:]?[^,;]{0,60}' _nuxt/*.js | sort -u
```

### 5. Абсолютные URL и стенды
```bash
grep -raoE 'https?://[a-zA-Z0-9.-]+' _nuxt/*.js | sort -u
```
Обращать внимание на `dev`/`test`/`preprod`-хосты и конкатенации `` `https://${env}.${suffix}` `` — суффикс домена лежит рядом отдельной переменной.

---

## Что такое mapping и `.map`-файлы

**Source Map** — это файл, который связывает минифицированный код с оригинальным исходником. Он содержит поле `sourcesContent`, где лежит **читаемый оригинальный код** (до минификации): нормальные имена переменных, читаемые строки, структура.

Признак того, что мапа есть — последняя строка чанка:

```js
//# sourceMappingURL=DPN6irAx.js.map
```

Если мапа не выключена на проде (а у Nuxt/Vite она часто остаётся) — это **главный рычаг**: вместо регексов по мусору читаешь оригинальный код.

```bash
# выкачать мапу
curl -s https://target.ru/_nuxt/DPN6irAx.js.map -o DPN6irAx.js.map

# вытащить оригинальный исходник
jq -r '.sourcesContent[]' DPN6irAx.js.map
```

Что это даёт: `var e=\`/api/v1/vsesvoe\`` в мапе будет `const API_BASE = "/api/v1/vsesvoe"`, а объект констант — с читаемыми ключами. Минификация перестаёт быть проблемой.

> Если мапа не отдаётся (404/403) — fallback на греп-паттерны ниже, но это уже «грязный» путь.

---

## Как охотиться на API-ручки и доставать их

### Шаг 0 — OpenAPI/Swagger спецификация (перекрывает всё остальное)

Прежде чем грепать бандлы — проверь, не отдаёт ли API сам свою спецификацию. Это «самодокументируемый» каталог: все ручки, методы, параметры и — главное — где объявлена авторизация (`security`, `securityToken`). Спецификацию раздаёт сам фреймворк своей мидлварью документации на фиксированном роуте, поэтому пути предсказуемы (логика та же, что у `robots.txt`).

> **Где искать:** все пути ниже проверяются на **хосте API** (тот, что в `apiHostExternal`/`baseURL`, например `api.target.ru`), а НЕ на основном домене фронта. На `target.ru/docs` будет 404 — фронт спецификацию не раздаёт.

```bash
# Express / swagger-ui-express / swagger-jsdoc (типичный Node API)
/swagger.json /swagger.yaml /swagger /swagger/ /swagger-ui/ /swagger-ui/index.html
/api-docs /api-docs.json /api-docs/swagger.json
/openapi.json /openapi.yaml /openapi.yml /docs /docs/
/v1/swagger.json /api/swagger.json /api/openapi.json

# NestJS (@nestjs/swagger — тоже Express)
/api-json /api/docs /api/docs-json /api

# другие стеки (если цель не Node)
/v3/api-docs /v2/api-docs /swagger-ui.html (Spring)   /docs /redoc /openapi.json (FastAPI)
```

Быстрая проверка всех кандидатов разом:
```bash
for p in swagger.json openapi.json api-docs swagger api-json docs; do
  code=$(curl -s -o /dev/null -w '%{http_code}' "https://api.target.ru/$p")
  echo "$code  /$p"
done
```

### Где лежит сама спецификация (3 варианта хранения)

Swagger-страница (`/docs`) — это **HTML-обёртка** (визуальный рендерер), в ней ручек нет. Сама спецификация (секция `paths`) хранится в одном из трёх мест:

1. **Вшита в `swagger-ui-init.js`** (поле `swaggerDoc`) — самый частый случай у `swagger-ui-express`:
   ```bash
   curl -sk https://api.target.ru/docs/swagger-ui-init.js | grep -o 'swaggerDoc'
   # если слово нашлось — спецификация вшита прямо в этот файл
   ```
2. **Отдельным файлом** — тогда в `swagger-ui-init.js` стоит указатель `url: "/swagger.json"` или `swaggerUrl`. Качаешь файл по этому пути.
3. **Без UI вообще** — голый JSON по путям из списка выше (`/swagger.json`, `/openapi.json`).

Вытащить вшитую спек в читаемый вид (Python):
```python
import json
raw = open('swagger-ui-init.js').read()
start = raw.index('"swaggerDoc":') + len('"swaggerDoc":')
depth = 0
for i in range(start, len(raw)):
    if raw[i] == '{': depth += 1
    elif raw[i] == '}':
        depth -= 1
        if depth == 0: break
spec = json.loads(raw[start:i+1])
for p, methods in spec['paths'].items():
    for m, op in methods.items():
        print(m.upper().ljust(6), p, '| security:', op.get('security'))
```

Правило: если открылась swagger-страница — всегда смотри `swagger-ui-init.js` и проверяй, что там: `swaggerDoc` (вшито) или `url`/`swaggerUrl` (отдельно).

Что даёт спецификация:
1. Полный список эндпоинтов + методы + параметры — без разбора минифицированного кода.
2. Поля `security`/`securityToken` помечают, какие ручки «должны» требовать авторизацию. **Сверка задекларированного с фактическим = класс багов broken access control / missing authorization** (ручка в спеке с токеном, в проде отдаёт без).

Связка с бандлом: URL спеки часто упоминается прямо в `_nuxt/*.js` (ссылка на swagger-ui или путь к `.json`):
```bash
grep -raoE '(swagger|openapi|api-docs)[^"'\'' ]*' _nuxt/*.js | sort -u
```

### Шаг 0.5 — sitemap / robots (источник слагов и идентификаторов)

Параллельно со спекой проверь SEO-карты фронта. Это список публичных URL/слагов, который часто становится источником валидных значений для параметров ручек (IDOR / missing-auth). Ищутся на **основном сайте** (`target.ru`), а не на API.

```bash
# дефолтные пути sitemap (основной домен)
/sitemap.xml
/sitemap_index.xml
/sitemap-index.xml
/robots.txt              ← сам указывает путь к sitemap (строка Sitemap:)
/news-sitemap.xml        ← сегментированные карты по типу контента
/surveys-sitemap.xml
/articles-sitemap.xml
/sitemap/news.xml
```

Быстрая проверка:
```bash
curl -s https://target.ru/robots.txt      # смотри строку Sitemap:
for s in sitemap.xml sitemap_index.xml surveys-sitemap.xml news-sitemap.xml; do
  code=$(curl -s -o /dev/null -w '%{http_code}' "https://target.ru/$s")
  echo "$code  /$s"
done
```

Что даёт sitemap:
1. Инвентаризация разделов/сущностей сайта.
2. Валидные `slug`/id для ручек вида `/reports/surveys/{slug}` — перебор не нужен.

### Шаг 0.6 — аудит «задекларировано vs enforced» (missing authorization)

Спецификация даёт не только ручки, но и пометку, где **должна** быть авторизация (`security`, `securityToken`, `bearer`). Это готовый чек-лист для класса багов **broken access control / missing authorization**:

1. Вытащи из спеки все ручки, у которых в `security` что-то объявлено (см. Python-сниппет выше).
2. Отправь на каждую **GET без токена** (или с заведомо мусорным токеном).
3. Сравни ожидание и факт: спек говорит «нужен `securityToken`», а прод отдаёт `200` с данными — это находка.

Именно так ловится паттерн ручки с `{slug}`: идентификаторы **не перебираются** — они берутся из sitemap (Шаг 0.5), потому что это публично отданные значения. Спека дала «куда обращаться», sitemap — «с каким значением».

| Проверка | Ожидание (по спеке) | Факт | Вывод |
|---|---|---|---|
| `GET /v1/reports/surveys/{slug}` | `401/403` без токена | `200` + данные | missing authorization ✅ |

### Шаг 1 — собрать полный список чанков
Не полагайся на то, что найдено в HTML: ленивые чанки грузятся по мере навигации. Догоняем краулером:

```bash
katana -u https://target.ru \
  -jc -jc \
  -d 5 \
  -kf all \
  -ef css,svg,png,jpg,woff2,ico \
  -o katana_urls.txt

grep -oE '/_nuxt/[A-Za-z0-9_-]+\.js' katana_urls.txt | sort -u > js_files.txt
```

### Шаг 2 — поднять базу (см. раздел выше)
Приоритет: `window.__NUXT__` → `_payload.json` → чанк-константа → `baseURL:` в сервисе.

### Шаг 3 — достать подпути и методы
Три способа, по убыванию качества:

**3a. Sourcemaps (лучший).** Для каждого чанка из `js_files.txt` выкачать `.map` и прочитать `sourcesContent` — там константа-мапа и сервисные вызовы в читаемом виде.

**3b. AST-парсер (jsluice).** Понимает template-литералы и конкатенации, которые grep видит как мусор:
```bash
jsluice urls _nuxt/*.js
jsluice secrets _nuxt/*.js
```

**3c. Греп-паттерны (fallback, шумно).**
```bash
# константа-мапа: key:`path`
grep -raoE '[a-zA-Z0-9]+:`[a-z0-9/_-]+`' _nuxt/*.js | sed -E 's/^[^:]+:`//; s/`$//' | sort -u

# инлайн-вызовы сервиса: getList/createItem/uploadImage(`path`)
grep -raoE '(getList|createItem|getItem|updateItem|deleteItem|uploadImage)\(`[a-z0-9/_-]+`' _nuxt/*.js | sort -u
```

Метод ручки выводится из имени сервисного вызова:

| сервисный вызов | HTTP-метод |
|---|---|
| `getList` / `getItem` | GET |
| `createItem` | POST |
| `updateItem` | PUT / PATCH |
| `deleteItem` | DELETE |
| `uploadImage` | POST (multipart) |

### Шаг 4 — склеить связку `{base, path, method}`
```bash
BASE="https://target.ru/api/v1/vsesvoe"
while read -r p; do echo "$BASE/$p"; done < subpaths.txt | sort -u > final_endpoints.txt
```

### Шаг 5 — верификация (отделить живые ручки от мусора)
GET без токена — самый безопасный способ понять, существует ли ручка и насколько защищена:

| Ответ | Вывод |
|---|---|
| `200` | открыта без авторизации → **копать** |
| `401` / `403` | жива и защищена → тест с учёткой/токеном |
| `404` / `405` | не существует или не тот метод |
| `400` / `422` на POST | валидация сработала → копать тело (mass assignment, инъекции) |

### Фингерпринт бэкенда по телу ошибки

Стек часто читается не по заголовкам, а по формату 404. Полезно, чтобы понять, **кто** ответил (фронт или API) и что это за фреймворк:

| Тело 404 | Кто это |
|---|---|
| `Cannot GET /path` | Express |
| `{"errorData":[...],"status":404,"timestamp":...}` | Express + кастомный error-middleware |
| `{"statusCode":404,"message":"Cannot GET /","error":"Not Found"}` | NestJS |
| `{"error":true,"url":"...","statusCode":404,"statusMessage":"Page not found","message":"...","data":{...}}` | **Nitro** (серверная часть Nuxt) |

Запомни связку из реального кейса: `target.ru` (фронт) отвечает форматом Nitro, а `api.target.ru` (API) — форматом Express. По формату ошибки мгновенно видно, на каком слое ты находишься.

---

## Итоговая схема

Два входа, по убыванию выхлопа:

```
┌─ ПУТЬ А (быстрый, даёт максимум) ───────────────────────────┐
│ api.target.ru/docs → swagger-ui-init.js → swaggerDoc/paths  │
│   → список ручек + security (кто «должен» быть защищён)     │
│ target.ru/sitemap*.xml → валидные slug/id                   │
│   → аудит: GET без токена на «защищённые» ручки             │
│   → 200 = missing authorization ✅                          │
└─────────────────────────────────────────────────────────────┘

┌─ ПУТЬ Б (если спеки нет) ───────────────────────────────────┐
│ HTML/payload ──► base (runtimeConfig)                       │
│ crawler ───────► полный список _nuxt/*.js                   │
│ .js.map ───────► оригинальный читаемый код                  │
│ jsluice/grep ──► path + method                              │
│ склейка ───────► {base, path, method}                       │
│ GET-верификация► 200/401/403/404/405                        │
└─────────────────────────────────────────────────────────────┘
```
