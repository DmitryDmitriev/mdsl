# Alert — спецификация

Alert — типизированное inline-сообщение с tinted фоном. Три композиционных стиля под разные сценарии: от компактной информационной полоски до карточки с действием.

Figma: страница **Alert**, набор **Alert** (`6947:14128`). 15 вариантов = 5 типов × 3 стиля.

---

## 1. Принципы

- **Композиция = роль.** Стиль определяет вес и контекст использования (Compact / Standard / Card).
- **Тип = семантика.** Каждый тип имеет свой `Background/Tinted/*` фон + соответствующую иконку.
- **Mobile-native pattern.** Tinted bg, без бордеров. На белом экране в продукте все 5 типов читаются.
- **Width 328.** Все 3 стиля одной ширины (как Dialog), для встройки в стандартный mobile column.

---

## 2. Стили (axis Style)

| Style | Композиция | Иконка | Когда использовать |
|---|---|---|---|
| **Compact** | HORIZONTAL: icon + body | 16×16 | Inline-инфо в потоке формы / списка / страницы. Без действия. |
| **Standard** | VERTICAL: icon+title (header) + description | 24×24 | Заметное сообщение с заголовком и контекстом. Description — boolean. |
| **Card** | VERTICAL: icon+title + description + (?supporting) + action button | 32×32 outline | Эмфатическое сообщение: confirm, error с CTA. Action — boolean. |

---

## 3. Типы (axis Type)

| Type | Background | Title color | Description color | Supporting color | Icon (16 / 24 / 32) |
|---|---|---|---|---|---|
| **Info** | `Background/Tinted/Info` | `Text&Icon/Primary` | `Text&Icon/Primary` | `Text&Icon/Primary` | `ic_info` / `ic_info` / `ic_Info` |
| **Warning** | `Background/Tinted/Warning` | `Text&Icon/Primary` | `Text&Icon/Primary` | `Text&Icon/Primary` | `ic_warning_amber` / `ic_warning` / `ic_WarningCircle` |
| **Good** | `Background/Tinted/Good` | `Text&Icon/Primary` | `Text&Icon/Primary` | `Text&Icon/Primary` | `ic_check_circle` / `ic_check_circle` / `ic_CheckCircle` |
| **Tech** | `Background/Tinted/Neutral` | `Text&Icon/Primary` | `Text&Icon/Primary` | `Text&Icon/Primary` | `ic_info` / `ic_info` / `ic_Info` |
| **Negative** | `Background/Tinted/Negative` | `Text&Icon/Primary` | `Text&Icon/Primary` | `Text&Icon/Primary` | `ic_declined` / `ic_declined` / `ic_MinusCircle` |

**Принцип цвета текста:**
- Alert — **структурный** компонент (см. `COLOR-PALETTE.md` §3.3). Фон `Background/Tinted/*`, текст — обычные `Text&Icon/Primary`, **независимо от темы**. В Light: Zinc/950 на пастельном tinted; в Dark: Zinc/50 на тёмном tinted (Green/900 / Blue/900 / Amber/900 и т.д.). Иерархия title vs description задаётся **типографикой** (Medium/Bold vs Regular), не цветом.
- Парный набор `Text&Icon/on Tinted/*` (theme-invariant чёрный) — **не** для структурных компонентов. Он применяется только в атомарных color-coded элементах (chat bubble, badge, chip, soft-кнопка), где плашка остаётся пастельной и в Dark.
- **Negative — как все остальные типы** (с 2026-12-01): текст **и иконка** = `Text&Icon/Primary`, семантику несёт **только красный фон** `Background/Tinted/Negative`. Прежний красный текст/иконка (`Text&Icon/Negative`) отменён: в тёмной теме Red/400 на Red/800 давал ~2.9:1 — мимо WCAG AA (4.5 для мелкого текста), а цветной текст на tinted-фоне и так «лишний шум» (ровно та логика, что уже действует для 4 остальных типов). Теперь Negative — не спецслучай.

**Note:** Все иконки следуют конвенции `ic_*` префикса и **outline-стиля** во всех размерах (16 / 24 / 32). Для Compact используется 16-вариант, для Standard — 24, для Card — 32.

> **`ic_declined` 16 (Compact Negative):** контурная версия **есть в Assets** — `16 / ic_declined` (`2339:481`, «−» в кружке, outline). Её и использовать. Залитая `16 / ic_declined_fill` (`2339:504`) — это `_fill`-вариант, не для Compact. *(Проверено 2026-11-26, сверка iOS LIOS-2588 — прежняя пометка «контурной 16 нет» устарела.)*

---

## 4. Структура

### Compact

```
Alert (HORIZONTAL, FIXED 328, padding=spacing/3 (12), gap=spacing/2 (8), radius=12, align MIN top)
├── icon-wrap (HUG, paddingTop=1 — оптическая компенсация иконки, design constant)
│   └── icon (16×16, ic_*)
└── body (TEXT, FILL, Base/Body 2 14/20)
```

### Standard

```
Alert (HORIZONTAL, FIXED 328, padding=spacing/3 (12), gap=spacing/2 (8), radius=12, align MIN top)
├── icon (24×24, ic_*)
└── inner (VERTICAL, FILL, gap=spacing/1 (4), paddingTop=1 — оптическая компенсация text-блока)
    ├── title (TEXT, FILL, Base/Body 1 Medium 16/24)
    └── description (TEXT, FILL, Base/Body 2) [boolean Description, default true]
```

### Card

```
Alert (VERTICAL, FIXED 328, padding=spacing/3 (12), gap=spacing/4 (16), radius=16, fill = tinted)
├── content-row (HORIZONTAL, FILL/HUG, gap=spacing/3 (12), align MIN top)
│   ├── icon (32×32, ic_*)
│   └── inner (VERTICAL, FILL, gap=spacing/2 (8), paddingTop=spacing/1 (4) — оптическая компенсация text-блока)
│       ├── title (TEXT, FILL, Heading/H4 Bold)
│       ├── description (TEXT, FILL, Base/Body 2) [boolean Description, default true]
│       └── supporting (TEXT, FILL, Caption/caption-md) [boolean Supporting, default false]
└── Action (Button Size=40, Type=Outline, FILL width) [boolean Action, default true]
```

**Оптическая компенсация — где задаётся:**
- **Compact** (мелкая иконка) — компенсация на иконке: `icon-wrap.paddingTop=1`. Иконка 16 чуть «приподнята» относительно текста, сдвигаем её вниз.
- **Standard / Card** (иконка ≥ текст) — компенсация на тексте: `inner.paddingTop=1` (Standard) / `paddingTop=4` (Card). Иконка остаётся в естественной позиции, опускается текст.

Это конвенция для проекта: компенсацию задавать **на меньшем элементе** относительно большего соседа.

**Структурное правило:** во всех 3 стилях иконка стоит **слева**, текстовый блок — справа в FILL-колонке. Description и Supporting выровнены по title (по началу текста, не по иконке). Это даёт чистый ритм слева→направо, легко читается на мобиле.

---

## 5. Свойства

| Property | Type | Values | Default | Доступно в стилях |
|---|---|---|---|---|
| **Style** | variant | `Compact / Standard / Card` | — | все |
| **Type** | variant | `Info / Warning / Good / Tech / Negative` | `Info` | все |
| **Description** | boolean | — | `true` | Standard, Card |
| **Supporting** | boolean | — | `false` | Card |
| **Action** | boolean | — | `true` | Card |
| **Close** | boolean | — | `false` | все |

---

## 5a. Close (dismissable) — опциональный крестик

`Close` (boolean, default `false`) показывает trailing-крестик в правом-верхнем углу. Доступен во всех стилях и типах.

- **Аффорданс:** `ButtonIcon` Type=Ghost / Size=**40** / Form=Square, глиф `24 / ic_close` (центрированный — обычная кнопка, не «кривой» сдвинутый глиф). Прозрачный фон, 40 = честный тап-таргет (как у Action-кнопки Card). Цвет глифа — `Text&Icon` (тема-зависимый биндинг; в Dark светлеет).
- **Позиционирование — абсолютное, прижат в правый-верхний угол: сверху 2, справа 2** (`layoutPositioning=ABSOLUTE`, constraints `MAX`/`MIN`, `x = width−42`, `y = 2`). Абсолют нужен, чтобы 40-кнопка **не раздувала высоту** 1-строчной подсказки (остаётся 44, а не 64). Глиф центрирован в боксе → на 1 строке попадает на строку, на многострочных — у верхнего края (corner-close).
- **Резерв места:** невидимый спейсер `close-reserve` (40 px, bound к `Close`) в text-ряду (Compact/Standard — корень, Card — `content-row`). Он держит ширину, чтобы текст **не наезжал** на крестик при длинной первой строке; высота спейсера 2 px → высоту не инфлейтит. Абсолютный крестик сам места в потоке не занимает — потому и нужен спейсер.
- **Поведение:** и крестик, и спейсер скрыты по умолчанию (`Close=false`) — существующие алерты не меняются. При `Close=true` оба появляются: текст (`body` / `inner`, FILL) поджимается под зарезервированные 40, крестик рисуется в углу.
- **Почему так, а не проще:** голый глиф без бокса (промежуточный заход) не давал тап-таргета и смотрелся мелко; 40-кнопка «в потоке» раздувала 1 строку до 64 и требовала сдвигать глиф к верху (кнопка становилась «кривой»). Absolute-кнопка + спейсер — единственная связка, что даёт одновременно: честные 40, 1-строку 44, выравнивание по строке и отсутствие наезда.

**Когда включать `Close`:** только для **некритичных «прочитал — убрал» подсказок** (tip, необязательный анонс). **Не включать** на алертах, объясняющих состояние (валидация, статус модерации, ошибка с действием) — закрытие спрячет нужную инфу, которую юзер потом не восстановит. Для transient-сообщений «показали и само ушло» — `Snackbar`, не dismissable Alert. Persist dismiss-состояния (чтобы подсказка не всплывала повторно после закрытия) — на стороне продукта/рантайма, в компоненте только слот.

---

## 6. Размеры и токены

| Параметр | Compact | Standard | Card |
|---|---|---|---|
| Width | 328 | 328 | 328 |
| Padding | `spacing/3` (12) | `spacing/3` (12) | `spacing/3` (12) |
| Gap (root) | `spacing/2` (8) — icon↔text | `spacing/2` (8) — icon↔text | `spacing/4` (16) — content-row↔action |
| Gap (content-row) | — | — | `spacing/3` (12) — icon↔inner |
| Gap (inner) | — | `spacing/1` (4) — title↔desc | `spacing/2` (8) — title↔desc↔supp |
| Optical paddingTop | `1` (icon-wrap, design constant) | `1` (inner, design constant) | `spacing/1` (4) (inner) |
| Radius | `radius/3` (12) | `radius/3` (12) | `radius/4` (16) |
| Icon size | 16 × 16 | 24 × 24 | 32 × 32 |
| Border | нет (без обводки во всех 3 стилях) | нет | нет |
| Action button | — | — | Size=40, Outline, FILL |

---

## 7. Типографика

| Слой | Стиль | Цвет |
|---|---|---|
| Compact body | `Base/Body 2` (14/20) | `Text&Icon/Primary` |
| Standard title | `Base/Body 1 Medium` (16/24) — был Body 2 Medium, поднят чтобы балансировать с 24-иконкой | `Text&Icon/Primary` |
| Standard description | `Base/Body 2` (14/20) | `Text&Icon/Primary` |
| Card title | `Heading/H4 Bold` — был Body 1 Medium, поднят до H4 Bold чтобы балансировать с 32-иконкой (outline) | `Text&Icon/Primary` |
| Card description | `Base/Body 2` (14/20) | `Text&Icon/Primary` |
| Card supporting | `Caption/caption-md` (12/16) | `Text&Icon/Primary` |

**Принцип:** иерархия задаётся **типографикой** (Bold 16 → Regular 14 → Regular 12), не цветом. `Text&Icon/Tertiary` не применяется — на тёмных tinted-фонах (Dark theme, Green/900, Blue/900…) даёт слабый контраст.

---

## 8. API (рекомендуемое)

```ts
interface AlertProps {
  type?: "info" | "warning" | "good" | "tech" | "negative";  // default "info"
  style?: "compact" | "standard" | "card";                   // default "compact"
  title?: string;                                             // ignored in compact
  body: string;                                               // compact: required body / standard,card: description
  supporting?: string;                                        // card only
  action?: { label: string; onClick: () => void };           // card only
  dismissible?: boolean;                                      // trailing close (×); default false
  onClose?: () => void;                                       // called when close tapped
  icon?: ReactNode;                                           // override default
}
```

```tsx
<Alert style="compact" type="info" body="Right now, you can only leave reviews for specific subcategories." />
<Alert style="standard" type="warning" title="Heads up!" body="Please complete your profile." />
<Alert style="card" type="good" title="Profile verified" body="Your changes are saved." action={{ label: "Open settings", onClick }} />
```

---

## 9. Когда какой стиль

| Use case | Style |
|---|---|
| Inline-подсказка под полем формы | **Compact** |
| Инфо-баннер в начале списка | **Compact** |
| Ошибка валидации формы (с заголовком) | **Standard** |
| Системное уведомление (без CTA) | **Standard** |
| Confirmation после действия | **Card** |
| Permission prompt с кнопкой | **Card** |
| Error с retry-действием | **Card** |

**Не использовать** для:
- Глобальных toast-уведомлений → `Snackbar`
- Модальных подтверждений → `Dialog`
- Полноэкранных пустых состояний → `EmptyState`

---

## 10. Аудит покрытия токенами

| Категория | Покрытие |
|---|---|
| Color | **100%** |
| Token | **93%** |
| Type | **100%** |
| **Overall** | **95%** |

15 вариантов (5 type × 3 style). Design-constants оптической компенсации (намеренные design-decisions, не баг):
- **Compact:** `icon-wrap.paddingTop = 1` — иконка 16 сдвинута вниз на 1 px для оптического выравнивания с первой строкой Body 2 (lineHeight=20).
- **Standard:** `inner.paddingTop = 1` — текстовый блок сдвинут вниз на 1 px для выравнивания с иконкой 24.
- **Card:** `inner.paddingTop = 4` (= `spacing/1`) — привязано к токену; текстовый блок сдвинут вниз для выравнивания с иконкой 32 (outline).

---

## 11. История решений

**2026-12-01 — Negative: текст и иконка → `Text&Icon/Primary` (сверка Android LAA-4409, контраст Supporting в Dark).**
- **Что изменилось:** Negative перестал быть спецслучаем. Title / Description / Supporting **и иконка** переведены с `Text&Icon/Negative` на **`Text&Icon/Primary`** во всех 3 стилях (Compact / Standard / Card). Семантику Negative несёт **только** красный фон `Background/Tinted/Negative`. §3 таблица + принцип, §7 таблица.
- **Почему:** в Dark `Text&Icon/Negative` = Red/400 на фоне Red/900 (`#7F1D1D`) давал подписи Supporting (12sp) ~**3.6:1** — мимо WCAG AA (4.5). Прежний Tertiary был ещё хуже (1.7:1). Primary в Dark = Zinc/50 → ~8.9:1 ✓, в Light = Zinc/950 на Red/50 ✓. Цветной текст на tinted-фоне и так избыточен (та же логика, что для Info/Warning/Good/Tech). Отменяет решение «Negative — красный текст ради urgency» (2026-04-30 / §История).
- **Иконка тоже Primary** (решение Дмитрия 2026-12-01): минус-кружок нейтральный, тревогу держит красный фон. Иконка Negative в Dark была Red/400 на Red/900 ≈ 3.6:1 (мимо даже 3:1 для не-текста с запасом на мелком глифе).
- **Токен фона — проверен, дрейфа нет:** `Background/Tinted/Negative` в Dark корректно алиасится на **Red/900** (`#7F1D1D`), канон §2.2 соблюдён. Замер Android-разработки «#991B1B / Red800» — ошибка нейминга (#991B1B = Tailwind-red-800, но наш Red/900 = #7F1D1D). Цифры контраста выше — по фактическому #7F1D1D.
- **Figma — сделано:** rebind выполнен (11 нод: title/description/supporting + Standard Union fill + Card/Compact icon strokes, все 3 стиля Negative) с `Text&Icon/Negative`/`Accent/Negative` → `Text&Icon/Primary`. Проверено скриншотами Light+Dark. **Публикация UI-Kit — вручную.** iOS/Android: Negative text/icon → `Token.Color.TextIcon.primary`.

**2026-11-17 — сверка со спринтом Android 26.13 (уточнения прозы, канон не менялся).**
- **Tinted в Dark = 900-shade** (не 800). Нормативная проза §3/§6/§7 приведена к канону `COLOR-PALETTE.md` §2.2: Green/900, Blue/900, Warning = **Amber/900** (переход 800→900 зафиксирован в палитре 2026-05-07). Датированные записи до 2026-05-07 оставлены как есть (тогда Dark был 800).
- **Иконка Card = outline** (не fill). Таблица §2 «32×32 fill» → «outline»; рационал §4/§7 очищен от «fill-иконка». Канон outline зафиксирован ещё 2026-04-30 — таблица несла устаревший хвост.
- **`ic_declined` 16 — контурная** (канон Compact = outline). Залитая 16 в библиотеке — плейсхолдер; контурную дорисовать (иконочный трек). См. §3 Note.

**2026-11-04 — добавлен опциональный `Close` (dismissable alert).**

Реализован roadmap-пункт из захода 2026-04-29 («если потребуется — добавить вариант с trailing close (×) для dismissable alerts»). Триггер — реальный кейс: закрываемая подсказка в Seller Cabinet (`Alert` instance `13243:59150`, Sellers-Cabinets).

- Заведён boolean-проп **`Close`** (`Close#12191:0`, default `false`) на сете `6947:14128`, применён ко всем 15 вариантам. Variant-count не изменился (boolean, не ось).
- **Финальный аффорданс — `ButtonIcon` Ghost / Size=40 / Square, глиф `24 / ic_close` (центрированный)**, абсолютно спозиционирован в правый-верхний угол (сверху 2, справа 2; `x=width−42`, `y=2`, constraints `MAX`/`MIN`) + невидимый спейсер `close-reserve` (40 px, bound к `Close`) в text-ряду для резерва места. Детали — §5a.
- **Три захода за день (ревью Дмитрия):**
  1. `ButtonIcon` Ghost/**32** + swap глифа → откат: 32-бокс раздувал Compact (44→56), 8px паддинг отодвигал крестик ~20px от края, глиф проваливался к центру — «висел ни туда ни сюда».
  2. **Голый глиф** `ic_close` (16/24) прижатый к краю → откат: нет честного тап-таргета, мелко; а чтобы дать 40-таргет «в потоке», глиф пришлось сдвигать к верху кнопки → кнопка «кривая» (глиф не по центру, так не соберут); плюс 40-в-потоке раздувал 1 строку до 64.
  3. **Absolute Ghost/40 + спейсер** (принято). Единственная связка, дающая сразу: честный тап-таргет 40, центрированный глиф (нормальная кнопка), 1-строку 44 (абсолют не инфлейтит высоту), выравнивание крестика по строке и отсутствие наезда текста (спейсер резервирует ширину). Угол 2/2 по правке Дмитрия (было 4 справа).
- Правило применения — §5a: только некритичные «прочитал-убрал» подсказки; не для статус/валидация/error-with-action алертов (там close прячет нужную инфо). Transient → Snackbar. Persist dismiss — рантайм.
- Jira: CD-6396 «Mobile DS» (Design Task, CD-7142). Публикация UI Kit Mobile — вручную (Дмитрий); до публикации проп не доедет до продуктовых инстансов.

**2026-06-05 (вечер) — supporting text color зафиксирован как `Text&Icon/Primary`.**

Пробел в спеке: §3 и §7 не указывали цвет для Supporting слоя Alert Card. iOS-код использовал `Text&Icon/Tertiary` как дефолт. Определён канон — **`Text&Icon/Primary`** (Negative: `Text&Icon/Negative`), по той же логике, что Title и Description:

- Иерархия в Alert — через типографику (Bold 16 → Regular 14 → Regular 12), не цвет.
- `Text&Icon/Tertiary` (Zinc/300 Light, Zinc/600 Dark) даёт слабый контраст на тёмных tinted-фонах Dark mode (Green/900, Blue/900, Amber/900…) — ровно та проблема, из-за которой 2026-05-04 текст в Alert ушёл от серых к Primary.
- `Text&Icon/Secondary` — промежуточный вариант, избыточен: иерархия уже задана размером 12.

Figma master исправлен: 5 нод `supporting` (6947:14065/14080/14093/14108 → `Text&Icon/Primary`; 6947:14122 Negative → `Text&Icon/Negative`). iOS-fix: `Token.Color.TextIcon.tertiary → Token.Color.TextIcon.primary` (`.negative` для Type=Negative). §3 расширен столбцом Supporting color, §7 дополнен колонкой Цвет + примечание про принцип.

**2026-06-05 — два фикса по iOS DS-check (LIOS-2520).**

1. **Action button border (Card) — stale pre-migration instance.** После миграции Button 2026-05-11 (`Accent/Primary → Border/Default`) Alert master не был пересобран. 5 Action-нод Card-вариантов (`6947:14066/14081/14094/14109/14123`) имели старый binding `Accent/Primary` на обводке. Исправлено: stroke variable → **`Border/Default`**. iOS-код (`MDSLButtonView` → `Border.default`) был уже корректен.

2. **§10 paddingTop — реликт до правок 2026-04-30 / 2026-05-11.** §10 содержал устаревшие значения: Compact=2, Standard=0, Card=3. Приведено к каноническим: Compact `icon-wrap.paddingTop=1`, Standard `inner.paddingTop=1`, Card `inner.paddingTop=4`. Источники правды (§4, §6, §11) были верны — §10 был единственным источником ошибки. iOS-fix: `iconTopInset = 2 → 1` (Compact).

**2026-05-11 — финальная чистка токенов и off-scale значений.**

- **`itemSpacing = 10`** (off-scale, наследие M3) на root-уровне Compact и Standard вариантов → заменён на **`spacing/2` (8)**. Закрыта последняя off-scale дыра в компоненте.
- **`strokeWeight = 1`** на 35 фреймах (root, content-row, inner и др.) — был hardcoded без видимого бордера. Alert **не имеет обводки** в любом стиле → strokeWeight убран (0).
- **`Style=Compact, Type=Negative` icon Vector** имел hardcoded `#000000` → привязан к `Text&Icon/Negative`.
- **`paddingTop = 4`** на `inner` фреймах Card-вариантов → привязано к `spacing/1`.
- **Восстановлены биндинги** boolean пропов `Description` и `Supporting` на text-нодах (раньше 0 биндингов — пропы существовали впустую). Теперь 10 + 5 = 15 биндингов соответствуют 5 Card + 5 Standard variants.
- **`paddingTop = 1`** на icon-wrap (Compact) и inner (Standard) — оставлены как design constant (оптическая компенсация по §11.1 DESIGN-TOKENS).

Финальный аудит: 100% видимых цветов и numeric props на токенах, кроме разрешённой оптической компенсации (9× paddingTop=1).

---

**2026-04-29 — два захода.**

**Заход 1 (утро):** импорт shadcn Alert (white bg, 16 icon side, side button) → tokenized. По осмотру: desktop-pattern, не работает в mobile.

**Заход 2 (день):** переосмыслили — взяли стиль Notification (tinted bg, 32 fill icon, full-width button), назвали `Alert`. Получилось 5 type variants × 3 booleans (Action/Description/Supporting). Старый shadcn Alert и старый Notification — deprecated.

**Заход 3 (день, после ревью):** дизайнер показал реальное использование на скриншоте — компактный inline-alert (16 outline icon, body only, no button). Один стиль не покрывает весь спектр use case'ов. Добавили **Style axis** (`Compact / Standard / Card`) — 15 вариантов = 5 type × 3 style.

Решения:
- **Style axis** — три композиционных стиля под разные сценарии (см. §2).
- **Type axis** — 5 семантических типов (Info / Warning / Good / Tech / Negative).
- **Booleans Description / Supporting / Action** — applicable только в стилях где соответствующие узлы существуют (Description в Standard/Card, Supporting и Action только в Card).
- **Иконки** — плейсхолдеры из имеющейся библиотеки (16/24 outline для Compact/Standard, 32 fill для Card). Дизайнер дорисует недостающие info/warning/alert outlines, swap'ает через Instance Swap.
- **Padding/radius/gap** — `spacing/3 (12)` ритм; radius `radius/3 (12)` для Compact/Standard, `radius/4 (16)` для Card (визуально подчёркивает «карточный» вес).
- **Action button** — `Size=40` (выше WCAG 44pt близко, рядом с 32-иконкой смотрится сбалансированно).

**Roadmap:**
- 16/24 outline icons: `info`, `warning`, `alert_circle`, `cog/settings` для семантически точных Compact/Standard вариантов
- Возможно `Type=Tech` переименовать в `System` или `Update` (более семантично)
- Если потребуется — добавить вариант с trailing close (×) для dismissable alerts

**2026-04-29 (вечер) — финал-ревизия после показа в продукте.**

Дизайнер показал реальное использование Compact (light blue inline-banner). Дополнительно сделали:
1. Все иконки заменены на `ic_*` варианты (новая конвенция в библиотеке). **Convention:** для всех новых компонентов использовать только иконки с `ic_` префиксом.
2. **Compact** — иконка завёрнута в `icon-wrap` с `paddingTop=2` для оптического выравнивания с первой строкой Body 2.
3. **Standard / Card** — restructure: root теперь HORIZONTAL `icon | inner(title + description ...)`. Description и Supporting выровнены по title (start-aligned), а не по всей ширине root. Это даёт правильную колоночную типографику.
4. **Title weights:** Standard поднят с Body 2 Medium → Body 1 Medium (16/24); Card поднят с Body 1 Medium → Heading/H4 Bold. Заголовки теперь визуально балансируют с тяжестью иконок (24, 32 fill).

**2026-04-30 — финальная цветовая ревизия.**

Дизайнер скорректировал backgrounds (Good→`Decor/Bubble/Admin`, Tech→`Decor/Bubble/Question` для лучшего контраста; семантика будет уточнена позже) и заменил fill-иконки 32 на outline-стиль. После осмотра:
1. **Description цвет** изменён с `Text/Secondary` (серый, низкий контраст на пастельном bg) на **`Text/Black applied`** для всех типов кроме Negative. Иерархия теперь даётся весом шрифта (Medium/Bold/Regular), а не цветом.
2. **Negative — особый случай**: красный текст (Text/Negative) и для title и для description. В других типах цветной текст не применять (избыточно с tinted bg + иконкой). Решение зафиксировано: только Negative подчёркивает urgency через цвет.

**2026-05-04 — корректировка под Dark theme (после вопроса разработки).**

`Text/Black applied` (theme-invariant чёрный) на Dark-tinted фонах (Green/800, Blue/800, Orange/800) даёт плохую читаемость. Источник правды — `COLOR-PALETTE.md` §3.3: **структурные компоненты используют `Text&Icon/Primary`** (Zinc/950 в Light, Zinc/50 в Dark) независимо от темы. Парный `on Tinted/*` остаётся только для атомарных color-coded элементов (badge, chip, chat bubble, soft-кнопка).

Изменения:
1. Title/Description во всех типах кроме Negative: `Text/Black applied` → **`Text&Icon/Primary`**.
2. Negative: `Text/Negative` → **`Text&Icon/Negative`** (то же самое в новой нотации).
3. Backgrounds: `Decor/Bubble/*` → **`Background/Tinted/*`** (новое имя, см. план миграции в `COLOR-PALETTE.md`).
4. Иерархия по-прежнему через типографику (Medium/Bold vs Regular), не через цвет.

**2026-05-05 — финал по Type=Good (после вопроса разработки по Badge).**

Исторически Type=Good был привязан к `Decor/Bubble/Admin` (Green/100, более насыщенный) — design-decision времён первой ревизии цвета («Green/50 показался слишком бледным»). Это создавало семантический конфликт: Type=Good и Type=Admin (в Badge) одновременно претендовали на одну shade-роль.

Возвращаем семантику: Type=Good → **`Background/Tinted/Good`** (Green/50, `#f0fdf4` Light / `#166534` Dark). Принимаем чуть более бледную плашку как корректный канон — текст `Text&Icon/Primary` контрастен и на Green/50. (Old shade `Background/Tinted/Admin` (Green/100) позже удалён из канона 2026-05-07; admin-зелёный остался только в легаси-группе `Decor/Bubble Old/Admin` за чат-баблами.)

**2026-04-30 (вечер) — точная микро-настройка визуального ритма.**

После пиксельного ревью в продукте:
1. **Compact:** `icon-wrap.paddingTop` 2→**1** (точнее), gap root 12→**10**.
2. **Standard:** компенсация перенесена с иконки на текст-блок (`inner.paddingTop=1`). Icon-wrap убран. Gap 12→**10**.
3. **Card:** компенсация перенесена с иконки на текст-блок (`inner.paddingTop=4`). Icon-wrap убран.

**Конвенция:** компенсацию задаём на меньшем элементе относительно большего соседа. В Compact иконка (16) меньше текста (Body 2 lineH 20) — двигаем иконку. В Standard/Card иконка (24/32) больше или равна тексту — двигаем текст-блок.

Gap=10 — hardcoded, не на нашей шкале (4/8/12). Зафиксирован как design-decision (визуальный ритм после пиксельного ревью). Если в DS появится `spacing/2.5` — привяжем.

> ⚠️ **Обновлено 2026-05-11:** значение `10` устарело — приведено к `spacing/2` (**8 px**) в рамках финальной чистки off-scale значений. Текущий канон в Figma master и в таблицах §4/§6 — **8 px** для Compact и Standard root. См. запись «2026-05-11 — финальная чистка токенов и off-scale значений» выше.

**2026-04-30 (поздно вечер) — Card content↔action gap.**

После ревью Card-варианта: description визуально тяготел к Action-кнопке, а не к title. Причина: line-height H4 Bold даёт «амортизацию» сверху title, а низ description идёт почти впритык к кнопке. Увеличил `Card.root.itemSpacing` с `spacing/3` (12) на **`spacing/4` (16)** — теперь контент (icon+title+desc) визуально един, кнопка отделена воздухом.
