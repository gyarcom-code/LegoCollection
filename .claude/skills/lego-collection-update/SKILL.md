---
name: lego-collection-update
description: Обновить цены BrickLink/BrickOwl в таблице LegoCollection и заполнить контент новых наборов и минифигурок (фото, данные, список деталей) с учётом состояния и недостающих деталей.
---

# Обновление коллекции LEGO (цены + контент)

Таблица: https://docs.google.com/spreadsheets/d/1kcXDNkNGZQBX0QCm13GXOpKN0dYYLC2aKXu1_mah4Ho
Сайт (читает таблицу вживую, после правок ничего публиковать не нужно): https://gyarcom-code.github.io/LegoCollection/
Репозиторий: gyarcom-code/LegoCollection (помощники: `tools/bricklink-prices.js`, `tools/brickowl-parts.js`, `apps-script/fillBrickLinkPrices.example.gs`).

## Что делает скилл

1. **Цены** — для каждой строки наборов и минифигурок пересчитывает «Price on BrickLink» и «Price on BrickOwl» по состоянию и ставит «Date of update».
2. **Новые позиции** — строки, где есть ID, но пусто имя или фото: заполняет все справочные поля, фото, ссылки, цены; для наборов — ещё список деталей во вкладке «Parts».

Если пользователь просит только одно из двух — делать только это. Перед записью показать краткий план (сколько строк, какие новые) и после записи — итог.

## Листы и колонки

| Лист | gid | Ключ |
|---|---|---|
| Lego sets | 786177254 | Set ID (например `76389`) |
| Lego Minifigures | 656934717 | Minifigure ID = **BOID BrickOwl** (например `690481`) |
| Parts | 1295143301 | Set ID + Part ID |
| CMF Guide | (по имени листа) | ID = номер **BrickLink** коллекционной фигурки (`col01-1`, `coltlm-3`, `char04-5`, `vidbm02-9`, `colf1rc-1`…) |

Колонки ищутся **по заголовку** (без учёта регистра/пробелов), не по позиции.

- Наборы: Set ID, Set Name, Condition, Category/Seria, Main Photo, Photos ;, Creation Date, Link to BrickLink, Price on BrickLink, Link to BrickOwl, Price on BrickOwl, Date of update, Pcs, Minifigures in set, Instruction, Box, Comment.
- Минифигурки: Minifigure ID, Minifigure Name, Condition, Purchase Price, Course $, $, Date of Purchase, Category/Seria, Main Photo, Photos ;, Creation Date, Link to BrickLink, Price on BrickLink, Link to BrickOwl, Price on BrickOwl, Date of update, Comment.
- Parts: Set ID, Part ID, Name, Image Link, Quantity, Availability, Comment.
- CMF Guide: ID, Do I have it?, Name, Series, Photo, Creation Date, Link to BrickLink, Price on BrickLink, Link to BrickOwl, Price on BrickOwl, Date of update.

**Никогда не трогать колонки пользователя:** Condition, Purchase Price, Course $, $, Date of Purchase, Instruction, Box, Comment, Availability (кроме начального «Да» для новых деталей). Лист «0Lego used» не трогать, если не просят.

Форматы, как в уже заполненных строках:
- Category/Seria: `Тема > Подтема` (из хлебных крошек BrickOwl, без «LEGO»/«Sets»/«Minifigures» в начале).
- Photos ;: URL через `;` без пробелов.
- Creation Date: год числом (`2021`).
- Цены: число в гривнах, 2 знака (валюта аккаунтов BrickLink/BrickOwl — UAH; если на странице другая валюта — остановиться и сказать).
- Date of update: сегодняшняя дата (`dd.MM.yyyy` или значение Date — как в соседних строках).
- Link to BrickLink: набор `https://www.bricklink.com/v2/catalog/catalogitem.page?S=<id>-1#T=P` (если такого нет — `G=<id>` или `S=<id>-2`), минифигурка `...catalogitem.page?M=<blId>#T=P`.
- Link to BrickOwl: `https://www.brickowl.com/catalog/<slug>`.

## Какую цену брать (правило состояния)

Для каждой площадки берём **среднюю цену продаж за последние 6 месяцев** в нужном состоянии; если продаж нет — среднюю цену текущих предложений в том же состоянии; если и их нет — оставить ячейку пустой и упомянуть в итоге.

| Condition | Цена |
|---|---|
| пусто | **New** (считаем новым запечатанным) |
| `New (sealed)`, `New` | New |
| `Used (complete)`, `Used` | Used |
| `Used (incomplete)` | Used **минус недостающие детали** (см. ниже) |

Минифигурки: `Used` → Used, всё остальное (в т.ч. пусто) → New.

### Неполный набор (`Used (incomplete)`)

1. Во вкладке «Parts» взять строки этого Set ID, где Availability = «Нет»/«No»/«Ні». Количество недостающих = Quantity строки (если в Comment явно указано число недостающих — взять его).
2. Если список деталей набора пуст — сначала заполнить его (раздел «Список деталей»), цену поставить как у `Used (complete)` и сказать пользователю отметить отсутствующие детали «Нет», после чего запустить скилл ещё раз.
3. Если строк «Нет» нет — цена как у `Used (complete)`.
4. Для каждой недостающей детали найти её **Used**-цену (6 мес., иначе текущие) на каждой площадке:
   - BrickOwl: имя детали в Parts уже содержит цвет («LEGO Dark Bluish Gray Brick 1 x 2») — поиск `/search/catalog?query=<Part ID>`, выбрать результат с тем же цветом/именем, цена через `/xhr/catalog/price/<itemId>` (как для наборов).
   - BrickLink: `catalogPG.asp?P=<Part ID>&ColorID=<BL color id>`; ID цвета — по имени цвета из таблицы https://www.bricklink.com/catalogColors.asp. Минифигурка из набора — `M=<id>`.
5. Цена набора = Used-цена набора − Σ(цена детали × количество), не ниже 0, округлить до 2 знаков. В итоговом сообщении показать расчёт по каждому такому набору (комментарий в таблицу не писать).

### CMF Guide (коллекционные минифигурки)

- Источник списка — https://minifigcollector.com/guide/ (59 серий, порядок и названия как в гайде). Apps Script может читать этот сайт сам (`UrlFetchApp`), BrickLink — нет (405).
- Номер в гайде (`8683-1` = серия LEGO 8683, позиция 1) — это номер **BrickOwl** (`/catalog/lego-tribal-hunter-set-8683-1`). На BrickLink `8683-1` — случайный пакетик, а конкретная фигурка — `col01-1`. В колонку ID пишем BrickLink-номер; сопоставление по имени внутри серии через инвентарь `catalogItemInv.asp?S=<номер серии>-2` (имена в гайде бывают с опечатками и другими формулировками — сравнивать по сходству и проверять глазами).
- Photo: `https://img.bricklink.com/ItemImage/SN/0/<ID>.png` (фигурка с подставкой и аксессуарами на белом фоне, как в гайде).
- Цены в гайде — всегда **New** (рыночный ориентир для фигурок, которых ещё нет). Фигурка, которая есть у пользователя, заводится в «Lego sets» с тем же ID (`col01-1`) и считается по своему состоянию.
- Новая серия, которой нет в гайде (например Series 29, Shrek `colshr-…`): добавить её строки в «CMF Guide» (после предыдущей серии того же ряда или в конец), Series — как категория BrickLink (`Shrek`), Do I have it? = Yes, Photo = BrickLink `SN`, цены New; в «Lego sets» Category/Seria = `Collectible Minifigures > <Series>`.
- Цены не дублируются: если ID фигурки есть в «Lego sets», сайт (плитка гайда, попап, статистика CMF) показывает цены из карточки набора, а цены гайда для неё не используются. Поэтому при обновлении цен в «CMF Guide» пересчитывать только фигурки, которых нет в «Lego sets»; цены владеемых фигурок обновляются в «Lego sets» по их Condition.
- Do I have it?: ведёт пользователь (Yes/No). На сайте Yes — цветное фото, No — ч/б (цветное при наведении); карточка открывается, только если ID есть в «Lego sets».
- BrickOwl: поиск `/search/catalog?query=<номер гайда>` → ссылка `…-set-<номер>`; `item_id` для `/xhr/catalog/price/<item_id>` берётся из HTML страницы товара (`"item_id":"16458"`), это не BOID из `data-boid`.

### Как найти новые строки

Читать лист через API сайта (`fetch(<URL веб-приложения>, {credentials:'omit'})` с вкладки сайта), а не через gviz: gviz при смешанных ID (числа + `col01-1`) молча теряет текстовые ID. Новая строка — есть ID, но пусто «Set Name» или «Main Photo». Коллекционные фигурки в «Lego sets» (ID `col…`, `char…`, `vidbm…`): ссылки и год берутся из «CMF Guide» по тому же ID, цены — по Condition строки (Used (Complete) → Used: средняя продаж 6 мес. на BrickLink `catalogPG.asp?S=<ID>` и BrickOwl `/xhr/catalog/price`, иначе текущие предложения), не копировать New из гайда, Category/Seria = `Collectible Minifigures > <Series из гайда>`, Minifigures in set = 1; название, детали и фото — со страницы BrickOwl (+ фото BrickLink `SN` последним в Photos ;); в «CMF Guide» поставить Do I have it? = Yes.

## Источники данных и фото

**Фото всегда с BrickOwl**; если там нет картинок — с BrickLink (`https://img.bricklink.com/ItemImage/SN/0/<id>-1.png` для набора, `.../MN/0/<blId>.png` для минифигурки). Ссылки BrickOwl — крупные: `https://img.brickowl.com/files/image_cache/larger/<файл>`.

- **Набор:** Main Photo — первое фото BrickOwl (коробка/собранный набор), остальные — в Photos ;.
- **Минифигурка:** Main Photo — фото, где фигурка **собрана** (студийный рендер спереди). Чтобы выбрать, обязательно посмотреть картинки глазами: вывести их сеткой на любой открытой странице (div с `<img referrerpolicy="no-referrer">`) и сделать скриншот/zoom. Разобранный вид (детали столбиком) — никогда не главное. Порядок Photos ;: остальные фото фигурки → разобранный вид → фото набора(ов), из которых фигурка (файлы с `-set-` в имени), если есть.

Справочные поля:
- Набор: Set Name, Category/Seria, Creation Date (год), Pcs, Minifigures in set — со страницы набора BrickOwl (если чего-то нет — со страницы BrickLink `catalogitem.page?S=<id>-1`: «Parts», «Minifigs», «Year Released»).
- Минифигурка: Minifigure Name, Category/Seria, Creation Date — со страницы BrickOwl; BrickLink-ID (например `hp312`) — из таблицы ID на странице BrickOwl, иначе поиск по имени на BrickLink.

### Список деталей нового набора (вкладка Parts)

Если для Set ID нет строк в «Parts»: инвентарь BrickOwl `/catalog/<slug>/inventory` в виде **Grid** (сначала один раз открыть `?catalog_inventory_display=grid`, иначе вернётся таблица и 0 позиций). Разбор как в `tools/brickowl-parts.js`: `li.category-item`, имя `.category-item-name`, картинка `img`, `Qty: N` — брать только из текстового узла внутри `.cat-item-bot` (сразу за ним идёт цена «0.17 ₴», и в textContent они склеиваются: «Qty: 10.17 ₴» = 1 шт.); проверка — сумма Quantity равна числу деталей набора; запасные (`Qty: 0 + 1`) пропускать, у «2 + 1» брать 2; Part ID — последнее число в скобках имени (regex `\(([^()]*\d[^()]*)\)\s*$`), иначе `data-boid`; Availability = «Да», Comment пусто. Строки дописывать в конец листа.

## Как собирать данные (окружение)

- Работать во **встроенном браузере** пользователя. Контейнер и VM не достают ни Google, ни BrickOwl.
- **BrickLink**: открыть вкладку www.bricklink.com, пользователь должен быть **залогинен** (гостю дают ~40 страниц price guide). Запросы `fetch('/catalogPG.asp?S=<id>-1&ColorID=0')` + `DOMParser`; разбор `parsePG` из `tools/bricklink-prices.js` → `[продажи6м New, продажи6м Used, текущие New, текущие Used]`. Пауза 2.5 с между запросами; если заголовок страницы содержит «Oops» — ждать 30 с × попытка. Если `catalogPG.asp` зависает (fetch не отвечает), брать цены из вкладки Price Guide новой версии: `idItem` из HTML `catalogitem.page?S=<id>` (`idItem: 272398`), затем `/v2/catalog/catalogitem_pgtab.page?idItem=<idItem>&st=2&gm=0&gc=0&ei=0&prec=2&showflag=0&showbulk=0` — таблицы `table.pcipgSummaryTable` в порядке [продажи6м New, продажи6м Used, текущие New, текущие Used], строка «Avg Price: UAH …». Ставить таймаут на fetch (AbortController, 15 с).
- **BrickOwl**: вкладка www.brickowl.com. Поиск `/search/catalog?query=<ID>`; страница товара: h1 — имя, хлебные крошки — категория, первая таблица — Year, картинки — фото. История цен: `fetch('/xhr/catalog/price/<itemId>', {method:'POST', headers:{'X-Requested-With':'XMLHttpRequest'}, body:''})` (с декабря 2026; старый `/ajax/price/` отдаёт 404) — ответ JSON-массив команд, HTML таблицы в элементе с `selector === '#price'`; строки Current / 6 Months / 2 Years × All/New/Used. Валюта может стоять до или после числа («Average ₴ 244.17» или «Average 321.55 ₴») — регулярка `/(?<!Quantity )Average (?:₴ )?([\d,.]+)/`. С 19.12.2026 отвечает и без входа; если таблица пустая — попросить пользователя войти. Пауза ~1.5 с; при 429/503 — ждать 30 с × попытка. Поиск по BrickLink-ID: проверять ID регуляркой по всему HTML страницы товара, а не по первой таблице.
- Если во встроенном браузере слетел вход в Google (Apps Script) или BrickOwl — попросить пользователя войти самому в панели браузера; пароль не вводить.
- Собранное держать в `window.__…` на вкладке и забирать результатом `javascript_tool` (порциями ≤ ~150 КБ). Буфер обмена во встроенном браузере не работает; BrickOwl блокирует запросы к Google (CSP и 403), поэтому прямой передачи из вкладки BrickOwl в таблицу нет.

## Запись в таблицу (через Apps Script)

Проект скрипта, привязанный к таблице: https://script.google.com/home/projects/1bGSRJkhVe_2QRbrWQUDRWiJED47yywyYTKIlaoZUf1CaOFJdokv9gOLl/edit

1. В редакторе через `javascript_tool` дописать временную функцию в конец кода:
   `monaco.editor.getModels()[0]` → `setValue(код + "\n/* ===== ВРЕМЕННО: … ===== */\nfunction fillX() { const DATA = {...}; … }")`. Данные встраивать JSON-литералом; при большом объёме — несколько запусков порциями. Функция ищет колонки по заголовку (`norm_`, `sheetByGid_`, константы `SHEET_GID`, `MINIFIG_GID`, `PARTS_GID` уже есть в Code.gs) и пишет только нужные ячейки; строки ищет по ID.
2. Клик в редактор → Cmd+S → выбрать функцию в выпадающем списке рядом с «Отладка» → «Выполнить». Проверить «Журнал выполнения» (функция должна логировать, сколько строк записано).
   Если «Выполнить» показывает «Требуется авторизация» — значит, набор разрешений проекта изменился (например, во временном коде появился или пропал `UrlFetchApp`). Не выдавать разрешения за пользователя: нажать «Отмена» и вернуть набор, как был (например, добавить во временный код `function keepScopes_() { return UrlFetchApp; }`, если раньше он был), или попросить пользователя подтвердить самому.
3. **Удалить временную функцию** (обрезать всё начиная с `\n/* ===== ВРЕМЕННО`) и сохранить. В Code.gs должен остаться только API.
4. Повторно развёртывание НЕ делать — оно нужно только при изменении doGet/колонок API. Не добавлять в веб-приложение никаких функций записи (doPost и т.п.): API остаётся только для чтения.
   Писать в «Lego sets» по ячейкам (`getRange(r, c).setValue`, `SpreadsheetApp.flush()` каждые ~25 строк): запись целыми колонками (`setValues` на весь столбец) этот лист отклоняет ошибкой «Сервису "Таблицы" недоступен документ», и ничего не сохраняется.
5. Проверка: с вкладки docs.google.com прочитать `…/gviz/tq?tqx=out:csv&gid=<gid>&headers=1` и сверить записанные ячейки; при желании открыть сайт и посмотреть карточку.

## Итог пользователю

Коротко: сколько строк обновлено по каждой площадке, какие позиции новые и что заполнено, у каких нет цены и почему, расчёт для неполных наборов, и что ему нужно сделать самому (например, отметить «Нет» у пропавших деталей).
