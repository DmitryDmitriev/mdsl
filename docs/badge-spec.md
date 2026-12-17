# Спецификация компонента Badge

Бейдж — компактный индикатор статуса или категории. Использует только семантические токены дизайн-системы.

Размеры **2xs / xs / sm / md / lg / xl**, формы **Pill / Rounded**, заливка **Filled / Outline / Contrast**. Семантика вариантов: **good**, **info**, **warning**, **negative**, **neutral** (см. §1), плюс **raspberry** и **steel** (только Contrast, social-proof, §7.2) и **on Photo** (поверх медиа, §7.1). Типографика: **2xs / xs** — caption-sm (10/12); **sm / md** — caption-md (12/16); **lg / xl** — Body 2 Medium (14/20). Иконки: **2xs / xs** — 12 px; **sm / md** — 16 px; **lg / xl** — 24 px.

Контент: **[Icon?] [Text] [Counter?]** — иконка слева, опциональный каунтер справа.

---

## 1. Семантика (варианты)

Цвета бейджа — атомарного color-coded элемента — задаются парным набором `Background/Tinted/*` (фон) + `Text&Icon/on Tinted/*` (текст и иконка), согласно `COLOR-PALETTE.md` §3.3.

| Вариант   | Фон                          | Текст / иконка                  | Использование             |
|-----------|------------------------------|----------------------------------|----------------------------|
| good      | `Background/Tinted/Good`     | `Text&Icon/on Tinted/Good`      | Успех, подтверждение       |
| info      | `Background/Tinted/Info`     | `Text&Icon/on Tinted/Info`      | Информация, подсказка      |
| warning   | `Background/Tinted/Warning`  | `Text&Icon/on Tinted/Warning`   | Внимание, предупреждение   |
| negative  | `Background/Tinted/Negative` | `Text&Icon/on Tinted/Negative`  | Ошибка, отклонено          |
| **neutral** | `Background/Tinted/Neutral` | `Text&Icon/on Tinted/Neutral`   | **Технические бейджи (Low reliability, Beta, New, Draft; New здесь — новая функция, «Новое» на объявлении — `Steel`, §7.2) — нейтральная плашка без семантической окраски** |

**Удалённые варианты:** `question`, `answer`, `admin` исключены из Badge (2026-05-06). Канонические токены `Background/Tinted/Question` и `/Admin` также удалены из палитры (2026-05-07) — нейтральная роль закрыта токеном `Background/Tinted/Neutral`. Чат-баблы используют отдельную легаси-группу `Decor/Bubble Old/*` (Question/Admin/Other) — см. `chat-bubble-spec.md`.

---

## 2. Токены

### Цвет

Зависит от `Fill`:

| Layer | `Fill=Filled` | `Fill=Outline` |
|---|---|---|
| Background | `Background/Tinted/{variant}` | прозрачный (`fills = []`) |
| Border | **нет** (`strokes = []`) | 1px solid **`Outline/{variant}`**, stroke align **INSIDE** |
| Text | `Text&Icon/on Tinted/{variant}` | **`Outline/{variant}`** |
| Icon (Union fill) | `Text&Icon/on Tinted/{variant}` | **`Outline/{variant}`** |
| Icon (container) | — | прозрачный (`fills = []`) |

**Outline pattern — monochromatic (от 2026-05-26):** border, text, icon — **одним токеном** `Outline/{variant}` (см. COLOR-PALETTE.md §2.11). Это даёт согласованный «monoцветный» outline-look, как в Adobe Spectrum / Carbon / Tailwind UI.

**Token `Outline/{variant}` значения:**

| Variant | Light (Color/700) | Dark (Color/400) |
|---|---|---|
| `good` | Green/700 | Green/400 |
| `info` | Blue/700 | Blue/400 |
| `warning` | **Amber**/700 | **Amber**/400 |
| `negative` | Red/700 | Red/400 |
| `neutral` | Zinc/700 | Zinc/400 |

> ⚠️ **Warning живёт на двух hue — historical drift, не дизайн-замысел.** Filled-Warning сидит на Orange (Orange/50–900 фон + Orange/800–50 текст), Outline-Warning и Accent-Warning — на Amber (Amber/700/400). Получилось при введении `Outline/*` token (2026-05-26, commit `249a0ef`) — взяли Amber/700 как Tailwind-default, не сверившись с tinted-палитрой. План гармонизации к Amber-шкале (Orange освобождается под Decor) — в COLOR-PALETTE.md §2.11. До тикета на гармонизацию обе hue валидны. Зафиксировано 2026-05-29.

**Почему отдельный `Outline/*` токен, а не переиспользование существующих:**
- В Light нужен Color/700 для контраста текста ≥4.5:1 (WCAG AA). Существующий `Text&Icon/on Tinted/*` даёт Color/700 — подошёл бы.
- В Dark нужен Color/400 для visible distinction между типами (Color/50 от `Text&Icon/on Tinted/*` в dark делал бы все outline-бейджи почти-белыми, нет различимости).
- Ни один existing token не покрывает обе моды одновременно (Color/700 light + Color/400 dark) — поэтому введён новый `Outline/*` (см. COLOR-PALETTE.md §2.11).

**Иконка — особенность binding'а:** цвет глифа несёт **inner Union** (BOOLEAN_OPERATION) внутри инстанса иконки (`16 / ic_check`, `24 / ic_*`) — её `fills` привязаны к `Outline/{variant}` (Outline) / `Text&Icon/on Tinted/{variant}` (Filled). **Fill самого инстанса иконки глиф НЕ красит** (заливает лишь bounding box — при `visible:true` весь 16×16/24×24 квадрат = баг «квадрат вместо галочки»). Биндить только Union. ⚠️ **Reachability-готча:** `icon.children` инстанса бывает лениво пуст — Union недоступен на traversal. Надёжный путь: создать свежий инстанс main-компонента иконки (`mc.createInstance()` — у него `children` доступны), перекрасить его Union, заменить им иконку в варианте и восстановить `componentPropertyReferences` (Icon-toggle).

**Stroke align INSIDE** — визуальные границы Outline-бейджа не растут на 2px относительно Filled. Размеры (§3) идентичны.

- **Не использовать** `Accent/{variant}` (Green/600 и т.п.) для текста на tinted-фоне — контраст на грани WCAG AA, а семантика `Accent/*` принадлежит активным интерактивным элементам, не статичным бейджам.

### Fill=Contrast — контрастная форма (ратифицировано 2026-08-31)

Третья заливка (в дополнение к Filled/Outline): **сплошной сильный фон + held on-color текст**. Для акцентных/emphasis-лейблов («High reliability», премиум-метки), где tinted-пастель недостаточно заметна. Геометрия (размеры/радиусы/паддинги) — идентична Filled.

**Ключевой принцип — held.** Белый/чёрный текст на цвете держит контраст в обеих темах **только на held-фоне** (theme-invariant). Адаптивный `Accent/*` в Dark светлеет и ломает пару (белый на Blue/400 = 2.5:1). Поэтому хроматические фоны Contrast — новые held-токены `Background/{hue} applied` (см. [COLOR-PALETTE §2.12](./COLOR-PALETTE.md)); у Raspberry и Steel — `Decor/Raspberry` и `Decor/Steel`, тоже held, но без суффикса `applied`. Шейды подобраны под WCAG AA (white-контраст ≥4.5, кроме Warning — см. ниже).

| Variant | Background (held) | Значение | Text / Icon | Контраст текста |
|---|---|---|---|---|
| **info** | `Background/Blue applied` | Blue/600 `#2563EB` | `Text&Icon/White applied` | 5.17 ✓ AA |
| **good** | `Background/Green applied` | Green/700 `#15803D` | `Text&Icon/White applied` | 5.02 ✓ AA |
| **negative** | `Background/Red applied` | Red/600 `#DC2626` | `Text&Icon/White applied` | 4.83 ✓ AA |
| **warning** | `Background/Amber applied` | Amber/400 `#FBBF24` | **`Text&Icon/Black applied`** | 12.6 ✓ AAA (чёрный) |
| **raspberry** | `Decor/Raspberry` | Raspberry/600 `#C51345` | `Text&Icon/White applied` | 5.9 ✓ AA |
| **steel** | `Decor/Steel` | Steel/600 `#5E7798` | `Text&Icon/White applied` | 4.6 ✓ AA |
| **neutral** | `Accent/Primary` *(adaptive)* | Zinc/900 L ↔ Zinc/200 D | `Text&Icon/Inverted W-B` *(adaptive)* | ≥17 ✓ AAA |

**Два намеренных исключения:**
- **Warning — светлый янтарь `Amber/400` + ЧЁРНЫЙ текст**, не тёмный янтарь + белый. Белый на янтаре не достигает AA ни на одном шейде без ухода в коричневый (Amber/700+), где теряется «warning»-идентичность. Жёлтый+чёрный — каноничный высококонтрастный warning.
- **Neutral — единственный adaptive** (не held): held-тёмный (Zinc/800) в Dark не отделяется от тёмного фона `Background/Primary` (Zinc/950). `Accent/Primary` даёт тёмный чип в Light / светлый в Dark — отделяется в обеих темах; пара с `Text&Icon/Inverted W-B` (матч, как у Checkbox-галки). Held-нейтрала не заводим.

> **Сплошной акцентный бейдж (эмфаза) = именно `Fill=Contrast`, не ручной `Accent/Link`.** Кейс «сплошная синяя пилюля + белый текст» (напр. метка «Новое» о функции в промо-макетах; «Новое» на объявлении — `Steel · Contrast`, §7.2) исторически собирался руками: заливка `Accent/Link` + текст `Text&Icon/Inverted W-B`. Это **анти-паттерн** — оба токена **adaptive**: в Dark `Accent/Link` светлеет до `#60A5FA` (белый на нём = 2.5:1, провал AA), а `Inverted W-B` вообще флипает в чёрный. `Contrast=info` даёт тот же вид через **held** `Background/Blue applied` (`#2563EB`) + held `White applied` — контраст держится в обеих темах (5.17 AA). Ручные `Accent/*`-заливки в бейджах переводить на `Fill=Contrast`.

**Иконка** — цвет привязан к тому же on-color токену, что и текст (White applied / Black applied / Inverted W-B), так что глиф и подпись **всегда одного цвета**. Технически красится **inner Union** иконки (как в Filled/Outline, §2 выше) — fill инстанса глиф не рисует. Проверено попиксельно на всех 5 типах (2026-08-31). Border у Contrast — нет.

> **Публикация — закрыто (2026-08-31):** три held-токена (`Background/Green/Red/Amber applied`, `2367:10/11/12`) опубликованы в `App Color Palette`, импортированы в UI-Kit и **привязаны ко всем 60 фонам Contrast** (Info→`Blue applied`, Good→`Green applied`, Negative→`Red applied`, Warning→`Amber applied`, Neutral→`Accent/Primary`). Held-литералов не осталось. Пере-публикация UI-Kit-Mobile — вручную.

### Отступы (spacing)
- **2xs**: padding `spacing/1` (4 px) по всем сторонам.
- **xs**: padding `spacing/1` (4 px) по всем сторонам.
- **sm**: padding `spacing/1` (4 px) по всем сторонам.
- **md**: padding `spacing/2` (8 px) по всем сторонам.
- **lg**: padding vertical `spacing/3` (12 px), horizontal `spacing/2` (8 px).
- **xl**: padding vertical `spacing/4` (16 px), horizontal `spacing/3` (12 px).

> Все отступы привязаны к токенам `spacing/*` в Figma.

### Радиус (radius)
- **pill**: `radius/pill/pill` (капсула) — по умолчанию.
- **rounded**: размер-зависимый:
  - **2xs / xs**: `radius/1` (4 px) — на низких бейджах 8 px смотрится почти как Pill, теряется визуальное различие.
  - **sm / md / lg / xl**: `radius/2` (8 px).

### Типографика
- **2xs**: typography/caption-sm — 10 px / 12 px, weight 500.
- **xs**: typography/caption-sm — 10 px / 12 px, weight 500.
- **sm**: typography/caption-md — 12 px / 16 px, weight 500.
- **md**: typography/caption-md — 12 px / 16 px, weight 500.
- **lg**: Body 2 Medium — 14 px / 20 px, weight 500.
- **xl**: Body 2 Medium — 14 px / 20 px, weight 500.
- Font-weight: 500.

---

## 3. Размеры

### Почему `size/*`, а не `control-height/*`

В дизайн-системе есть две шкалы для высот:

| Шкала | Назначение | Минимум | Примеры |
|-------|------------|---------|---------|
| `control-height/*` | Интерактивные контролы | 32 px | Кнопки, инпуты, селекты |
| `size/*` | Информационные элементы | 16 px | Бейджи, аватары, иконки |

**Бейдж — не контрол, а информационный индикатор.** Пользователь не нажимает на сам бейдж, поэтому touch target (≥32 px) не требуется. Это позволяет делать компактные бейджи 16–24 px для плотных интерфейсов.

Если бейдж должен быть интерактивным, оберните его в `<button>` или `<a>` с `control-height/*` — но сам бейдж внутри остаётся на `size/*`.

### Таблица размеров

Высота бейджа **фиксирована**. Прогрессия 2xs < xs < sm < md < lg < xl.

| Размер | Высота | Padding X | Padding Y | Font  | Иконка | Область применения |
|--------|--------|-----------|-----------|-------|--------|---------------------|
| 2xs    | 16 px | spacing/1 (4) | spacing/1 (4) | caption-sm (10/12) | 12×12 px | Микро-индикаторы, dot-каунтеры. |
| xs     | 20 px | spacing/1 (4) | spacing/1 (4) | caption-sm (10/12) | 12×12 px | Каунтеры в trailing list items. |
| **sm** | **24 px** | **spacing/1 (4)** | **spacing/1 (4)** | **caption-md (12/16)** | **16×16 px** | **Компактный бейдж среднего размера, для inline-плашек в плотных строках.** |
| md     | 32 px | spacing/2 (8) | spacing/2 (8) | caption-md (12/16) | 16×16 px | Компактный бейдж. |
| lg     | 40 px | spacing/2 (8) | spacing/3 (12) | Body 2 Medium (14/20) | 24×24 px | Стандартный бейдж. |
| xl     | 48 px | spacing/3 (12) | spacing/4 (16) | Body 2 Medium (14/20) | 24×24 px | Крупный бейдж. |

> **Padding X — это паддинг бокса бейджа, а не «край → текст».** Значения в таблице (`4/4/4/8/8/12`) — отступ корневого фрейма. Зазоры между `icon ↔ text ↔ counter` — отдельно, `spacing/1` (4 px, §5). Итоговый `AppBadge` = **эти табличные значения** (код 4/8/12 — верен).
>
> **Механизм зазоров (нормализовано 2026-08-31):** зазоры `icon ↔ text ↔ counter` = `itemSpacing = spacing/1` (4 px) на корневом фрейме бейджа. Внутренние обёртки `text` / `counter` сохранены (под truncation/центровку каунтера), но их горизонтальный padding = `spacing/0` (0). Отрисованный `край → глиф` = box-паддинг §3 (4/8/12), без «утечки».
>
> *(До 2026-08-31: `itemSpacing=0`, а зазор давал константный `padding:4` обёрток — из-за чего 4 px «тёк» на внешние края и `край→текст` = box+4 (xs 8, md 12). Замечено dev-замером; исправлено нормализацией на всех 183 вариантах, код `AppBadge` не менялся.)*

### Круг для одиночной цифры (`minWidth = высоте`)

У каждого варианта **`minWidth = высоте`** размера. Следствие:
- **1 знак** (счётчик `8`, dot-каунтер) → ширина дотягивается до высоты → **круг** (при `Shape=Pill`).
- **2+ знака** → бейдж растёт в **пилюлю/капсулу** по контенту, не обрезаясь.

`minWidth` по размерам: `2xs 16 · xs 20 · sm 24 · md 32 · lg 40 · xl 48` (= высоте).

Правило действует для **любой формы**. При `Shape=Rounded` одиночный знак даёт **квадрат со скруглением** (`radius/1`–`radius/2`, 4–8 px), а не круг — и это ожидаемо: `minWidth` отвечает за равносторонность (1:1), `Shape` — за радиус. Круг получается только на `Shape=Pill`.

Запечено во все варианты (Figma, 2026-10-25; новые 25 — 2026-12-16). Dev: для counter-бейджа задавать `min-width = height`, радиус остаётся по `Shape`.

**История.** До 2026-05-11 шкала была 2xs / xs / sm / md / lg (5 размеров) с шагом xs→sm = 20→32 (+12). Это создавало пустоту между «мини» (≤20) и «среднеформатными» (32+) бейджами. Введён новый **sm = 24 px** — закрывает пробел. Старые `sm/md/lg` повышены до `md/lg/xl`. Структурно: иконка и текст совпадают с теперешним md (16×16 + 12/16 caption-md), отличие только в padding (4 вместо 8) и итоговой высоте.

---

## 4. Состояния

- **Default** — обычное отображение.
- Бейдж не интерактивен по умолчанию; при необходимости интерактивность задаётся обёрткой (кнопка/ссылка).

---

## 5. Контент и варианты отображения

Структура бейджа: **[Icon?] [Text] [Counter?]**

### 5.1 Только текст
Бейдж с одной текстовой подписью. Padding и типографика по размеру (см. п. 3).

### 5.2 Текст + иконка
- **Расположение**: иконка слева от текста.
- **Зазор**: между иконкой и текстом — `spacing/1` (4 px).
- **Размеры иконки** по размеру бейджа:
  - **2xs / xs**: 12×12 px
  - **sm / md**: 16×16 px
  - **lg / xl**: 24×24 px
- **Цвет иконки**: наследует цвет текста бейджа (`Text&Icon/on Tinted/{variant}`).
- **Порядок в разметке**: [иконка] → [gap] → [текст].

### 5.3 Текст + каунтер
- **Расположение**: каунтер справа от текста.
- **Зазор**: `spacing/1` (4 px).
- **Типографика каунтера** (исключение на микро-размерах):
  - **2xs / xs:** `caption-md` (12/16) — **на ступень крупнее**, чем label (`caption-sm` 10/12). На 16-/20-px бейдже число при 10pt теряет читаемость; при 12pt разборчиво.
  - **sm / md / lg / xl:** совпадает с типографикой текста бейджа.
- **Цвет каунтера**: наследует цвет текста бейджа.
- **Пример**: «High reliability **25**» — где 25 — каунтер.

> Исключение по 2xs/xs зафиксировано после reconciliation 2026-05-29 (Figma + iOS-реализация уже делали так; спека приведена к ним). Решение принято ради читаемости числа в микро-бейджах.

### 5.4 Иконка + текст + каунтер
Полная структура: [Icon] → [gap] → [Text] → [gap] → [Counter]. Все зазоры — `spacing/1` (4 px).

---

## 6. Использование маленьких размеров

### 6.1 Каунтеры в trailing list items
Для отображения количества в trailing-слоте списков используйте размер **xs** (20 px), **sm** (24 px) или **md** (32 px):
- Только число: `<Badge size="xs" variant="neutral">12</Badge>`
- С текстом, компактно: `<Badge size="sm" variant="info">New 5</Badge>`
- С текстом, средне: `<Badge size="md" variant="info">New 5</Badge>`

### 6.2 Микро-индикаторы
Для notification dots и мини-каунтеров используйте размер **2xs** (16 px):
- Точка: пустой бейдж с минимальной шириной
- Число: `<Badge size="2xs" variant="negative">3</Badge>`

---

## 7. Figma

Компонент в Figma: [Badge](https://www.figma.com/design/PI2N65xbeJPTc5oWhOP7Bl/UI-Kit-Mobile?node-id=4523-14)

### Варианты (208 шт.)
- **Type**: Good, Info, Warning, Negative, Neutral, **Raspberry**, **Steel** (оба — social-proof, см. §7.2), **on Photo** (для лейблов поверх медиа, см. §7.1)
- **Size**: 2xs, xs, sm, md, lg, xl (on Photo — только 2xs / xs / sm / md)
- **Shape**: Pill, Rounded (on Photo — только Pill)
- **Fill**: Filled, Outline, **Contrast** (on Photo — только Filled-эквивалент; Contrast — 7 type × 6 size × 2 shape = 84 варианта, см. §2 «Fill=Contrast»; Raspberry и Steel — только Contrast)

Раскладка: Filled 64 (вкл. on Photo ×4) + Outline 60 + Contrast 84 = **208**.

Bindings: см. §2 «Цвет» — Filled на `Background/Tinted/*`, Outline через stroke на `Outline/*` без заливки, Contrast на held `Background/{hue} applied` (Raspberry / Steel — `Decor/Raspberry` / `Decor/Steel`) + on-color (White/Black applied, Neutral — Accent/Primary + Inverted W-B). Текст и иконка Filled — всегда `Text&Icon/on Tinted/{Type}` (кроме on Photo — `Text&Icon/White applied`). Покрытие токенами 100% (color/text/spacing/radius/border).

### 7.1. Type=on Photo — лейблы поверх медиа (4 варианта)

> До 2026-12-16 вариант назывался `Type=Overlay`. Компонент тот же, изменились имя и цвет фона.

Бейдж, размещаемый **поверх произвольного фото/видео** — информационный лейбл, для которого статусные цвета неуместны, а контраст не гарантирован: «Main photo» / «Главное фото», теги «VIDEO» / «360°», длительность видео. Счётчик кадров «1 · 8» — это `Page Indicator / Numeric`.

| Свойство | Значение |
|---|---|
| Fill (root) | `Background/on Photo applied` (alpha Black/40, 60 % чёрного в обеих темах) |
| Текст / иконка | `Text&Icon/White applied` (White/Main в обеих темах, theme-invariant) |
| Border | нет (бортик Filled-бейджа снят — фон самодостаточен) |
| Shape | Pill (капсула) |
| Size | 2xs (16) / xs (20) / sm (24) / md (32) |
| Icon / Label / Counter | те же boolean (§7), что у остальных Type |

- **Почему это Badge, а не новый «Tag»:** лейбл на фото — информационный индикатор (как `Neutral`: Beta / New / Draft), не категоризация и не интерактив. Отдельный Tag дублировал бы Badge и Chips.
- **Почему отдельный Type, а не override на Neutral:** связка «фон, не зависящий от темы, + белый» зашита в вариант, чтобы продукт не собирал её вручную (иначе — silent неправильный fill; DS-gap PB-1581).
- **Заменяет прежний совет «на картинке → Outline»** (см. §«Когда Filled/Outline»): Outline (цветная обводка + цветной текст) над непредсказуемым фото контраст тоже не гарантирует.
- Связка тождественна `ButtonIcon Type=on Photo` (контролы поверх медиа). См. composition-rules §11.

### 7.2. Бейдж на тёмной held-поверхности (`Surface=On dark`)

**Это правило выбора, а не свойство.** Свойства `Surface` у библиотечного Badge нет: по поверхности выбираем Type и Fill из таблицы ниже. У «Популярное» и «Новое» вариант один и тот же на любой поверхности.

**Где:** нижний инфо-блок XL-карточки (поверх фото со скримом), VIP+ Info panel и любая поверхность `Surface/Black applied`. Эти поверхности тёмные **в обеих темах** (held).

**Проблема.** Обычный бейдж собран на adaptive-парах: светлая подложка `Background/Tinted/*` и тёмный текст. В Light на тёмной поверхности он выглядит как вырезанная белая «дырка». В Dark адаптивная пара меняется, но фото и скрим под ней не меняются, поэтому контраст не гарантирован. Ручные перекраски (прозрачный фон + `Zinc/100`, светлая заливка + `Cyan/400`) расходятся от карточки к карточке.

**Правило.** На held-тёмной поверхности бейдж тоже held: сплошная held-заливка и `Text&Icon/White applied`. Обводки нет, заливка сама отделяет бейдж от фона. Это та же пара, что у `Fill=Contrast` и `Type=on Photo`.

| Тип бейджа | Default (светлая поверхность) | On dark (held) | Контраст текста |
|---|---|---|---|
| Популярное (Most viewed) | Badge `Raspberry · Contrast` | Badge `Raspberry · Contrast`: `Decor/Raspberry` (#C51345) + `White applied` | 5.9:1 |
| Новое (New ads) | Badge `Steel · Contrast` | Badge `Steel · Contrast`: `Decor/Steel` (#5E7798) + `White applied` | 4.6:1 |
| Нейтральный (N views / просмотры) | Badge `Neutral · Filled` | Badge `on Photo`: `Background/on Photo applied` (60 % чёрного) + `White applied` (текст и иконка ic_eye) | ≥ 5.2:1 даже на белом фото |
| Семантические DS Badge (good / info / negative / warning) | `Fill=Filled` | `Fill=Contrast` (held `Background/{hue} applied`) | см. §2 Contrast |

- **Полоса «просмотры» на XL-листинге** (`vas_status Type=Middle` под фото, на тёмной карточке) — заливка `Decor/Zinc` (Zinc/700, `#3F3F46`, в обеих темах) + `Text&Icon/White applied` (текст и иконка-глаз), контраст 10.4:1. Светлая прод-полоса `Background/Tinted/Neutral` на тёмной карточке выглядит «дырой» — решение дизайна 2026-10-20.
- **Иконки.** На полосе `vas_status` иконка есть у всех: `ic_cards_star` («Популярное»), `ic_star` («Новое»), `ic_eye` («Просмотры»). В пилюле 2xs иконка только у «Просмотров» (`ic_eye`), и в XL-плитке, и в обычной сетке. У «Популярное» и «Новое» свойство Icon выключаем.
- **Один hue на тип бейджа — на всех поверхностях.** Цвета взяты из прода (полоса `vas_status` на XL-листинге, Android v3.8): популярное — красный, новое — сине-серый. Полоса на большой карточке, пилюля в гриде и `On dark` используют один и тот же hue. Красный — `Decor/Raspberry` (Raspberry/600 вместо прод-#E10C41: ближайший шаг шкалы, на котором белый текст проходит AA), сине-серый — `Decor/Steel` (Steel/600). Текст и иконка — `White applied`, не `Inverted W-B`: тот в Dark чернеет. Контурных пилюль со светлой подложкой у social-proof нет (2026-12-10).
- **Почему не Outline.** Цветная обводка и цветной текст тонкие. Над фото со скримом, который у верхнего края инфо-блока ещё полупрозрачен, контраст не гарантирован (см. §7.1).
- **Почему не форс Dark-mode на слое.** Это анти-паттерн (COLOR-PALETTE §3.9): held-поверхность решается held-токенами, а не переключением режима.
- **Размер, форма, шрифт** такие же, как у Default. Меняется только цвет. Ограничение: у `on Photo` есть только Pill и размеры 2xs–md.
- **В коде:** вариант определяется **поверхностью**, а не темой: столбец On dark для XL / VIP+, Default для остальных. Тема на него не влияет.

**Figma.** Отдельного компонента social-proof нет: используется библиотечный Badge, на XL-карточке — 2xs Pill. Старый `Social proof Badge` (Sellers-Cabinets, `11774:9520`) помечен Deprecated 2026-12-10.

### Когда Filled, когда Outline (guidance для дизайнеров)

| Сценарий | Filled | Outline |
|---|---|---|
| Бейдж на нейтральной поверхности (Card, List) | ✅ | OK |
| Бейдж на цветной картинке / image-фоне (ad card) | используй **`Type=on Photo`** (§7.1) или цветной `Fill=Contrast`, кроме Neutral (§7.2) | Outline тоже не гарантирует контраст |
| Бейдж на held-тёмной поверхности (XL-инфо, VIP+) | **`Surface=On dark`** / `Fill=Contrast` (§7.2) | ❌ |
| Несколько бейджей в ряд (visual rhythm) | primary | secondary |
| Counter / notification dot | ✅ | ⚠️ слабее заметен |
| Dark mode на ярком фоне | ⚠️ | ✅ |

**Решающее правило:** если непонятно — выбрать `Filled` (исторический дефолт).

### Boolean properties
- **Icon** (default `true`) — показать левую иконку
- **Label** (default `true`) — показать текстовый лейбл («Low reliability» в дефолте, заменяется через override)
- **Counter** (default `false`) — показать правый счётчик-число

**Текстовое свойство счётчика.** Само число задаётся component property **«Counter value»** (TEXT, добавлено 2026-10-25) — привязано к `characters` counter-слоя во всех вариантах. Задавать число **свойством** (property reference из строки списка / данных), а не override'ом текста. Одиночная цифра рисуется кругом — см. §3 «Круг для одиночной цифры».

Комбинации задают разные кейсы:

| Конфиг | Icon | Label | Counter | Результат |
|---|---|---|---|---|
| **Status** (default) | ✓ | ✓ | — | `✓ Low reliability` |
| **Status + count** | ✓ | ✓ | ✓ | `✓ 3 unread items` |
| **Counter only** | — | — | ✓ | `8` (компактный счётчик, для Tabs / Notifications) |
| **Label only** | — | ✓ | — | `Beta` (текстовый ярлык) |
| **Icon only** | ✓ | — | — | только иконка-ярлык (statusbar-стиль) |

### Привязка токенов
| Property | Токен |
|----------|-------|
| height | `size/2xs`, `size/xs`, `size/sm`, `size/md`, `size/lg`, `size/xl` |
| paddingLeft/Right | `spacing/1`, `spacing/2`, `spacing/3` |
| paddingTop/Bottom | `spacing/1`, `spacing/2`, `spacing/3`, `spacing/4` |

---

## 8. Ссылки

- Цвета: **docs/COLOR-PALETTE.md**
- Токены: **docs/DESIGN-TOKENS.md**
- Типографика: **docs/TYPOGRAPHY.md**
- Шкала size: **src/tokens/spacing.ts** → `size`

---

## Аудит покрытия токенами

| Категория | Покрытие |
|---|---|
| Color | **100%** (на canonical-токенах после миграции 2026-05-05) |
| Token | **100%** (после фиксов 2026-05-11: Rounded sm/md/lg/xl → `radius/2`, Size=sm height → `size/sm`) |
| Type | **100%** |
| **Overall** | **100%** |

---

## История миграций

**2026-12-17 — полоса «Просмотры» и иконки (§7.2).** Полоса переведена с примитива `Zinc/700` на токен `Decor/Zinc`, значение то же. Записано, где у social-proof есть иконка. Компонент Badge не менялся.

**2026-12-16 — `Type=Overlay` → `Type=on Photo`.** Фон переведён с `Background/Overlay` на новый held-токен `Background/on Photo applied` (60 % чёрного в обеих темах; раньше в Dark было 70 %). Причина: оверлей — это затемнение под модальным окном, а не цвет бейджа. Число вариантов прежнее, 208. Записи ниже используют старое имя.

**2026-12-16 — social-proof на библиотечном Badge (LIOS-3176).** Добавлены типы `Raspberry` и `Steel` (Fill=Contrast, 24 варианта) и `Overlay` 2xs. Матрица 183 → **208**. Контурные пилюли social-proof и raw hex `#EEF1F6` / `#5E7798` сняты, локальный `Social proof Badge` устарел. Палитра: шкалы Raspberry и Steel, `Decor/Raspberry`, `Decor/Steel` (COLOR-PALETTE §1.6, §2.10).

**2026-10-20 — §7.2 бейдж на тёмной held-поверхности (CD-6398).** Правило `Surface=On dark`: сплошная held-заливка (`Raspberry 600` / `#5E7798` / `Overlay`) + `White applied`, без обводки. Цвета social-proof согласованы с продом: один hue на тип на всех поверхностях. Закрывает ручные перекраски бейджей в XL-карточке. Матрица DS Badge не менялась: для семантических бейджей это `Fill=Contrast`.

**2026-08-31 — `Fill=Contrast` — третья заливка (+60 вариантов). Матрица 123 → 183.**

- Запрос: нужна контрастная форма бейджа — сплошной сильный фон + held on-color текст (референс — акцентная метка «High reliability»), где tinted-пастель Filled недостаточно заметна.
- **Решение по объёму:** полный семантический набор — все 5 type (info/good/warning/negative/neutral) × 6 size × 2 shape = **60 вариантов**. Геометрия идентична Filled.
- **held, не adaptive** (сознательный выбор): белый/чёрный текст на цвете держит контраст в обеих темах только на theme-invariant фоне. Заведены 3 новых held-токена `Background/Green/Red/Amber applied` + переиспользован `Background/Blue applied`; on-color — `Text&Icon/White applied` (info/good/negative), `Black applied` (warning) — см. §2 «Fill=Contrast».
- **2 намеренных исключения:** warning = светлый `Amber/400` + **чёрный** текст (белый на янтаре не берёт AA); neutral = единственный **adaptive** (`Accent/Primary` + `Text&Icon/Inverted W-B`) — held-тёмный в Dark не отделялся бы от фона.
- **Сборка:** клон 60 Filled-вариантов → перепривязка фона (held), текста и **иконки**. Иконка: цвет несёт inner Union; из-за ленивой недоступности Union в клоне глиф докрашивали заменой на свежий инстанс `ic_check` с перекрашенным Union (см. §2 reachability-готча). Первый заход (fill инстанса `visible:false`) глиф не красил — иконки оставались on-Tinted; исправлено 2026-08-31, попиксельно проверено. `componentPropertyReferences` (Icon/Label/Counter) восстановлены.
- **Публикация:** 3 held-фон-токена (`2367:10/11/12`) опубликованы в `App Color Palette`, импортированы и привязаны ко всем 60 фонам Contrast (held-литералов не осталось). Пере-публикация UI-Kit-Mobile — вручную.
- WCAG: white-контраст ≥4.5 на info/good/negative; warning черный 12.6 AAA; neutral ≥17 AAA. Покрытие токенами 100%.

**2026-08-31 — сверка Android-разработки (3 расхождения спека↔Figma↔код). Ответ dev — на Desktop.**

- **Q1 Горизонтальный паддинг (Figma-дрейф, код верен) — НОРМАЛИЗОВАНО.** Внутренние фреймы `text`/`counter` несли константный `padding:4` (механизм зазора при `itemSpacing=0`), из-за чего 4 px «тёк» на внешние края: `край→текст` = box+4 (xs 8, md 12). Канон — табличные §3 (4/8/12). **Исправлено в Figma на всех 183 вариантах:** зазоры перенесены на `itemSpacing = spacing/1`, боковой padding обёрток снят (`spacing/0`) → отрисованный край→глиф = box-паддинг §3. **Код `AppBadge` не менялся** (4/8/12 верны). §3 дополнена нотой.
- **Q2 Бортик Filled — убран (откат записи 2026-06-09).** Сверка: все 60 Filled (+Overlay) в Figma **без единого stroke**. Канон возвращён к **Filled без бортика** (чистая заливка) — так Filled/Outline чётко различаются, и совпадает с живым компонентом. §2-таблица: Border у Filled = «нет». **Dev снимает бортик в коде.**
- **Q3 «Сплошной синий бейдж» из макета = `Fill=Contrast`.** Ручная перекраска инстанса (`Accent/Link` заливка + `Inverted W-B` текст, оба adaptive → провал в Dark) — анти-паттерн. Закрыт новой формой `Contrast=info` (held Blue/600 + White applied). Правок в коде не требует; макет перевести на `Badge(Type=Info, Fill=Contrast)`. §2 Contrast дополнена явным правилом.

**2026-06-29 — `Type=Overlay` (лейблы поверх медиа, +3 варианта). DS-gap из PB-1581.**

- Контекст: фото-ячейка постинга («Main photo» + edit/close поверх фото). Контролы закрыты `ButtonIcon Type=Overlay`; для текст-лейбла «Main photo» / счётчика / тегов нужен бейдж с контраст-гарантией над произвольным фото.
- **Premise-check:** рассматривали отдельный компонент «Tag» — отвергнут (overlay-лейбл = информационный бейдж как Neutral; Tag дублировал бы Badge+Chips). Прежний совет «на картинке → Outline» тоже не гарантирует контраст.
- **+3 варианта** (`4523:14`): `Type=Overlay` × Size xs/sm/md × Shape=Pill × Fill=Filled. Матрица 120 → **123**. Fill `Background/Overlay`, текст/иконка `Text&Icon/White applied`, бортик снят. Собраны клоном `Type=Neutral` + перепривязка.
- Осознанные омиссии: Overlay только Pill + только Filled-эквивалент + xs/sm/md (как Ghost Negative — Square-only).
- §7.1 добавлена; §«Когда Filled/Outline» обновлена. composition-rules §11 + скилл `ds-build` (Regression #7) синхронизированы. Тождественно `ButtonIcon Type=Overlay`.

**2026-06-09 — Filled-бейджи получают бортик Outline/{variant} (QA-reconciliation LIOS-2510). ⛔ ОТКАТАНО 2026-08-31 (см. ниже).**

- §2 «Цвет»: Border у `Fill=Filled` исправлен с «— (нет)» на `1px solid Outline/{variant}`. Figma-инстанс на тот момент содержал цветной бортик у всех Filled-вариантов; канон расходился.
- Код уже приведён (ветка `feature/LAA-3524-design-system`, коммит `e5c30e50d`).
- **Отменено:** бортик Filled к 2026-08-31 в Figma отсутствует у всех 60 Filled (сверка dev). Канон возвращён к **Filled без бортика** — см. запись 2026-08-31 ниже.

**2026-05-25 — добавлен `Fill` axis (Filled / Outline).**

- Добавлен новый variant axis `Fill` с двумя значениями. Матрица: 5 × 6 × 2 × 2 = **120 вариантов** (было 60).
- Outline собран как `fills = []` + 1px stroke (align INSIDE).
- **Итерация 1** (откатана в тот же день): border привязан к `Text&Icon/on Tinted/{Type}` — visual-coherent, но в Dark mode все outline-бейджи сливались в почти-белые контуры (tinted-text shade в Dark = Color/50), а в Light border равнялся тексту — слишком сильно.
- **Итерация 2** (откатана 2026-05-26): border переведён на `Border/*` токены — фикс по dark-mode и Light. Text и Icon оставались на `Text&Icon/on Tinted/*`.
- **Итерация 3** (откатана 2026-05-26): text переведён на `Text&Icon/Primary`, icon остался цветным. Гибрид border+icon=semantic / text=neutral. Архитектурно чисто, но визуально дизайнер ожидал monochromatic, как в Adobe Spectrum / Carbon / Tailwind UI (text=border=icon одного цвета).
- **Итерация 4 (текущая, 2026-05-26):** введён новый token `Outline/{variant}` в палитре (см. COLOR-PALETTE.md §2.11) = Color/700 light + Color/400 dark. Border + text + icon (через inner Union) — все привязаны к этому одному токену. Monochromatic outline-look. WCAG AA в light (Color/700 ≥4.5:1), visible distinction в dark (Color/400 mid-tone). Открыт gotcha: иконку нужно биндить через inner Union, не через container — иначе solid square вместо checkmark.
- Use case: бейджи поверх цветных изображений (карточки объявлений), визуальная иерархия «primary + secondary метки», dark mode на ярких фонах. См. §7 «Когда Filled, когда Outline».
- Покрытие токенами: **100%**.
- Proposal: [proposals/badge-outline-variant.md](./proposals/badge-outline-variant.md) (RATIFIED).

---



**2026-05-05 — миграция Old → New (после апрува палитры разработкой).**

- Все 40 вариантов переведены с `Decor/Bubble/*` + `Accent/*` + `Text/*` на `Background/Tinted/*` + `Text&Icon/on Tinted/*`.
- **Type=Good** перепривязан с `Background/Tinted/Admin` (Green/100) на `Background/Tinted/Good` (Green/50) — восстановлена семантика.
- **Type=Default** удалён (10 вариантов). Нейтральный/default бейдж — open.
- **Type=Info** добавлен (10 новых вариантов, склонированы из Good с привязкой на Info-shade).
- **Type=Error → Negative** (рефактор имени для согласованности со спекой и палитрой).
- Финальная матрица: 4 type × 5 size × 2 shape = 40.

**2026-05-06 — добавлен Type=Neutral (технические бейджи).**

Появился use-case «Low reliability» — технические бейджи, нейтральная плашка без semantic-окраски (Good/Info/Warning/Negative не подходят).

- В палитре заведены 2 новых токена: `Background/Tinted/Neutral` (alias на Zinc/100 Light, Zinc/800 Dark) и `Text&Icon/on Tinted/Neutral` (alias на Zinc/800 Light, Zinc/50 Dark).
- В Badge добавлены 10 вариантов `Type=Neutral` (5 size × 2 shape), склонированы из Good с привязкой на новые токены.
- **Border/Neutral и Accent/Neutral не вводились** — нет реальных кейсов: Badge без бордеров, `Accent/Primary` (Zinc/950) уже играет роль нейтрального акцента в outline-кнопках/ссылках.
- Изначально Neutral дублировал значениями старый `Question` (Zinc/100 / Zinc/800). После 2026-05-07 канонический Question удалён из палитры — Neutral остался единственной нейтральной ролью для color-coded элементов, чат-баблы перешли на легаси `Decor/Bubble Old/*`.

Финальная матрица: 5 type × 5 size × 2 shape = **50 вариантов**.

---

**2026-05-11 — добавлен Size=xl + чистка radius / height bindings.**

- Введён новый размер **xl = 48 px** (cascade rename: старые `sm/md/lg` → `md/lg/xl`, новый `sm = 24 px` закрывает разрыв 20 → 32). 10 новых вариантов (5 type × 2 shape), финальная матрица: **5 × 6 × 2 = 60**.
- **Radius для Shape=Rounded** (sm/md/lg/xl, 20 вариантов) перепривязан с `radius/control/control-md` (8 px, control-токен) на **`radius/2`** (8 px, статичная шкала). Значение то же, но Badge — не интерактив (§3), control-токен здесь неуместен.
- **Height для Size=sm** (10 вариантов, оба shape) — раньше HUG content, теперь явный binding на `size/sm` (24 px). Фиксированная высота требуется §3 спеки.
- Покрытие токенами: 73% → **100%**.
