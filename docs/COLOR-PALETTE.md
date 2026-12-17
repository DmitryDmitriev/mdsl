# Цветовая палитра — спецификация и правила использования

При работе с цветами в UI (код, превью, дизайн) используйте только семантические токены из этой спецификации. Семантические привязки фиксируются здесь и не меняются без обсуждения с командой.

> **Текущий статус палитры (с 2026-05-05):** идёт миграция компонентов на новую структуру. В файле палитры Figma две параллельные группы:
> - **Канонические имена без суффикса** (`Background/Primary`, `Text&Icon/Primary`, `Decor/Bubble Old/...`-нет) — это **новые** токены из этой спецификации. Используем их во всех новых и мигрируемых компонентах.
> - **С суффиксом `Old`** (`Background Old/Primary`, `Text Old/Primary`, `Decor/Bubble Old/Info`...) — устаревшие токены, остаются ради совместимости с немигрированными компонентами. Будут удалены после завершения Round 6 миграции (см. §4).
>
> Если в Figma виден токен с `Old` — компонент ещё не мигрирован. Если без префикса — уже на канонической палитре.

---

## 1. Базовые палитры (примитивные токены)

### 1.1 Alpha Black
Основа: `#0A0A0A`. Шкала по светлоте: имя 5–90, проценты 95% (самый тёмный) — 10% (самый светлый).

Шаги: `5, 10, 20, 30, 40, 50, 60, 80, 90`.

**Формула:** `opacity(%) = 100 − N`. То есть `alpha Black/5` = 95% (самый плотный), `alpha Black/90` = 10% (самый прозрачный).

### 1.2 Alpha White
Основа: `#FFFFFF`. Шкала по светлоте: имя 5–90, проценты 95% (самый светлый) — 10% (самый тёмный).

Шаги: `5, 10, 20, 30, 40, 50, 60, 70, 80, 90, 92`.

**Формула:** `opacity(%) = 100 − N`. То есть `alpha White/5` = 95% (самый плотный белый), `alpha White/90` = 10% (самый прозрачный).

### 1.3 White
| Токен    | Hex     | Примечание   |
|----------|---------|--------------|
| Main     | #FFFFFF | непрозрачный |
| White 80 | #FFFFFF | 80% opacity  |
| White 60 | #FFFFFF | 60% opacity  |
| White 40 | #FFFFFF | 40% opacity  |

### 1.4 Zinc (50–950)
50 `#FAFAFA` → 100 `#F4F4F5` → 200 `#E4E4E7` → 300 `#D4D4D8` → 400 `#A1A1AA` → 500 `#71717A` → 600 `#52525B` → 700 `#3F3F46` → 800 `#27272A` → 900 `#18181B` → 950 `#09090B`.

### 1.5 Neutral (50–950) — reserved
Серый градиент: 50 `#FAFAFA` → 100 `#F5F5F5` → 200 `#E5E5E5` → 300 `#D4D4D4` → 400 `#A3A3A3` → 500 `#737373` → 600 `#525252` → 700 `#404040` → 800 `#262626` → 900 `#171717` → 950 `#0A0A0A`.

**Статус:** палитра зарезервирована, в семантике не используется. Все нейтральные роли — на Zinc (§1.4). В реализацию (Figma library) не добавлять.

### 1.6 Цветные шкалы (50–950)

**Semantic primitives** (используются в `good/info/warning/negative` ролях):

- **Red:** 50 `#FEF2F2` → 400 `#F87171` → 500 `#EF4444` → 600 `#DC2626` → 800 `#991B1B`
- **Blue:** 50 `#EFF6FF` → 100 `#DBEAFE` → 400 `#60A5FA` → 500 `#3B82F6` → 800 `#1E40AF`
- **Green:** 50 `#F0FDF4` → 100 `#DCFCE7` → 400 `#4ADE80` → 500 `#22C55E` → 600 `#16A34A` → 800 `#166534`
- **Amber:** 400 `#FBBF24` → 500 `#F59E0B` → **700 `#B45309`** (используется в `Outline/Warning` light — см. §2.11)
- **Orange:** 50 `#FFF7ED` → 500 `#F97316` → 800 `#9A3412`

**Decor primitives** (используются в `Decor/*` ролях — см. §2.10):

| Color | 50 | 100 | 400 | 500 | 700 | 800 | 900 |
|---|---|---|---|---|---|---|---|
| **Purple** | `#FAF5FF` | `#F3E8FF` | `#C084FC` | `#A855F7` | `#7E22CE` | `#6B21A8` | `#581C87` |
| **Pink**   | `#FDF2F8` | `#FCE7F3` | `#F472B6` | `#EC4899` | `#BE185D` | `#9D174D` | `#831843` |
| **Cyan**   | `#ECFEFF` | `#CFFAFE` | `#22D3EE` | `#06B6D4` | `#0E7490` | `#155E75` | `#164E63` |
| **Teal**   | `#F0FDFA` | `#CCFBF1` | `#2DD4BF` | `#14B8A6` | `#0F766E` | `#115E59` | `#134E4A` |
| **Indigo** | `#EEF2FF` | `#E0E7FF` | `#818CF8` | `#6366F1` | `#4F46E5` | `#3730A3` | `#312E81` |

**Продуктовые decor-шкалы** (social-proof, не Tailwind; введены 2026-12-10):

| Шаг | Raspberry | Steel |
|---|---|---|
| 50 | `#FFFAFB` | `#F8FAFD` |
| 100 | `#FFF5F7` | `#F0F5FB` |
| 200 | `#FFE0E7` | `#E0E8F4` |
| 300 | `#FFC4D0` | `#C4D1E2` |
| 400 | `#F55F7E` | `#A2BBDD` |
| 500 | `#EA1F49` | `#7C98BC` |
| **600** | **`#C51345`** | **`#5E7798`** |
| 700 | `#8E003F` | `#496282` |
| 800 | `#730035` | `#324865` |
| 900 | `#5C002C` | `#1F3551` |
| 950 | `#3D001D` | `#0C213B` |

Старый путь `More Color/Raspberry/*` в Figma — легаси, в новых узлах использовать `Raspberry/*`.

Источник остальных decor-шкал: Tailwind CSS v3 palette (de-facto industry baseline). При появлении brand-aesthetic требований — пересматриваем точечно.

Полные шкалы (`50/100/200/300/400/500/600/700/800/900/950`) заведены в Figma `App Color Palette` (collection «Base Color», single Light mode) — 2026-05-25.

Orange уже имеет полную шкалу в палитре (введён до 2026-05-25) — добавлений не требовалось.

### 1.7 Brand
| Бренд    | Light    | Dark      |
|----------|----------|-----------|
| Bazaraki | #136938  | #77C98D   |
| Somon    | #0093D3  | #8BCEFF   |
| PinTT    | #990099  | #FFAAF3   |
| Unegui   | #E60803  | #F22418   |
| JaCars   | #009549  | #4FD08B   |

**JaCars** (добавлен и ратифицирован 2026-11-17): Light `#009549` — бренд-зелёный из логотипа JaCars (ямайская айдентика), донесён из веба. Dark `#4FD08B` — осветлённый тинт для тёмной темы. **Не путать с Bazaraki `#136938`** — на сайте jacars.net хром переиспользует общий классифайд-зелёный Bazaraki, но бренд-идентичность JaCars = отдельный зелёный логотипа. Переменные в `App Color Palette` (`Brand Color/JaCars` + `/JaCars Inverted` + `Brand/JaCars`), публикация Kit — вручную.

**Inverted-пары:** для каждого бренда дополнительная пара, где Primary и Secondary меняются местами.

**Использование:** Brand-цвета **не применяются в системе кнопок и акцентов**. Используются только для брендовых элементов (логотипы, специальные брендовые баннеры, illustrations).

---

## 2. Семантические привязки

### 2.1 Background
Базовые поверхности: фоны экранов и контейнеров.

| Роль             | Light          | Dark           |
|------------------|----------------|----------------|
| Primary          | White/Main     | Zinc/950       |
| Secondary        | Zinc/100       | Zinc/900       |
| Tertiary         | Zinc/200       | Zinc/600       |
| Inverted Primary | Zinc/900       | Zinc/50        |
| Overlay          | alpha Black/40 | alpha Black/30 |
| on Photo         | alpha Black/40 | alpha White/50 |
| on Photo applied | alpha Black/40 | alpha Black/40 |
| **Disabled**     | **Zinc/150**   | **Zinc/850**   |

**Disabled** — **единственный фон для ВСЕХ залитых disabled-controls** (кнопки, ButtonIcon, поля, Select, checkbox, Switch, Slider, Radio, send-кнопка композера и т.п.). После консолидации 2026-10-11 все эти компоненты биндят **только** `Background/Disabled` — раньше заливка была размазана по `Background/Tertiary` (поля/checkbox) и `Background/Secondary` (Switch/Slider). См. §3.4.

> **Disabled = выделенная ступень в зазоре между поверхностями — 2026-10-11 (консолидация).** `Background/Disabled` переведён на **новые base-ступени `Zinc/150` (#ECECEE, light) и `Zinc/850` (#202023, dark)**, которых не занимает ни одна поверхность: Zinc/150 лежит между `Background/Secondary` (Zinc/100) и `Background/Tertiary` (Zinc/200), Zinc/850 — между `Background/Secondary` (Zinc/900) и `Surface/Primary` (Zinc/800). Так disabled отличается от любой нейтральной поверхности в обеих темах и остаётся «тихим» (лёгкий шаг, не тяжёлый). Это снимает коллизию, когда disabled-control сливался с `Background/Secondary` того же тона (главный кейс — кнопка/ButtonIcon/Switch/Slider на вторичной поверхности).
>
> **Отменяет прежний фикс LIOS-2864 (2026-09-04):** раньше Disabled Dark держали на Zinc/900 (= `Background/Secondary`), полагаясь на то, что состояние-контрола и фон-область пространственно не пересекаются — но свод Disabled × Surfaces показал, что пересекаются (sticky action-bar на Secondary). Теперь зазор-ступень решает это тоном. Глиф/текст disabled — по-прежнему `Text&Icon/Disabled` / `Text&Icon/Tertiary`.

**Оверлей, скрим и цвет на фото: три разные вещи (2026-12-16).**
- **Оверлей**: затемнение экрана под модальным окном (Dialog, Sheet). Токен `Background/Overlay` (alpha Black/40 Light / Black/30 Dark). Для новых элементов на фото его не используем.
- **Скрим**: градиент на самом фото, чтобы читались данные поверх него (цена, заголовок, имя продавца). Два paint-стиля: `Background/Gradient/Scrim top applied` и `Background/Gradient/Scrim bottom applied`, правило высоты в §2.12 «Скрим на фото».
- **Цвет на фото**: фон самой сущности, бейджа или кнопки, которая лежит на фото. Токен `Background/on Photo applied` (alpha Black/40, 60 % чёрного, **одинаково в обеих темах**) в паре с `Text&Icon/White applied`. Белый на нём даёт не меньше 5.2:1 даже на белом фото. Компоненты: `Badge Type=on Photo`, `ButtonIcon Type=on Photo`. См. composition-rules.md §11.
- **`on Photo` без `applied`** адаптивный: в Dark это белый 50 %, белая иконка и белый текст на нём пропадают. Под белый контент берём только `on Photo applied`.
- **Ещё на `Background/Overlay`, перевод отдельной задачей:** `Page Indicator / Numeric`, круг действия в Image Card, play-кнопка в List Item Video, верхний и нижний градиенты Stories.

### 2.2 Background / Tinted
Цветные подложки для атомарных color-coded элементов: chat bubble, badge, chip с tinted-фоном, soft-кнопки.

| Роль     | Light     | Dark       | Где используется |
|----------|-----------|------------|---|
| Good     | Green/50  | Green/900  | Badge, soft-кнопки, информационные плашки в карточках |
| Info     | Blue/50   | Blue/900   | Badge, soft-кнопки, информационные плашки в карточках |
| Warning  | Amber/50 | Amber/900 | Badge, soft-кнопки, информационные плашки в карточках |
| Negative | Red/50    | Red/900    | Badge, Soft Negative кнопки, информационные плашки в карточках |
| Neutral  | Zinc/100  | Zinc/800   | Badge (технические бейджи: Low reliability, Beta, New, Draft), Alert Type=Tech |

Канонические Tinted ограничены пятёркой `Good / Info / Warning / Negative / Neutral`. Чат-баблы используют отдельную легаси-группу `Decor/Bubble Old/Question` (Zinc/100 / Zinc/800) и `/Admin` (Green/100 / Green/700) — см. `chat-bubble-spec.md`. Это сделано намеренно: чат — единственная зона, где нужен дополнительный нейтральный shade и слегка «admin-зелёный», отличный от Good. В системных компонентах (Alert, Badge, Chip) — только пять канонических Tinted.

**Принцип симметрии Light ↔ Dark.** В Light плашка — пастельный 50-shade («edge of white с намёком оттенка»). В Dark — глубокий 900-shade («edge of black с намёком оттенка»). Это даёт сопоставимую визуальную массу: в обеих темах плашка читается как мягкий информационный фон, а не как «alert/warning». Раньше Dark был привязан к 800-shade — плашки выглядели слишком насыщенно (см. историю 2026-05-07). Контраст текста `Text&Icon/on Tinted/*` (Color/50) на 900-shade плашке — 8.7–9.5:1 (WCAG AA с большим запасом). Для Neutral оставлено Zinc/800 — это нейтральная роль без хроматической нагрузки, она совпадает с `Background/Tertiary` намеренно.

**Не применять** в структурных компонентах (Alert, Notification, Card, Dialog) для текста — там фон может быть tinted, но текст всегда `Text&Icon/Primary`/`Secondary`. См. §3.3.

**Neutral / Disabled / Secondary** — после консолидации 2026-10-11 `Background/Disabled` **разведён тоном** и больше не делит ступень ни с `Background/Secondary`, ни с `Background/Tinted/Neutral`:

| Роль | Light | Dark | Логика |
|---|---|---|---|
| `Background/Tinted/Neutral` | Zinc/100 | **Zinc/800** | нейтральный тинт бейджа = уровню `Surface/Primary` (хроматической нагрузки нет) |
| `Background/Disabled` | **Zinc/150** | **Zinc/850** | **зарезервированная зазор-ступень** — отличается от всех нейтральных поверхностей в обеих темах |
| `Background/Secondary` | Zinc/100 | **Zinc/900** | базовый фон-область |

**`Zinc/150` и `Zinc/850` — служебные base-ступени, заведены специально под disabled** (и только под него). Поверхности их не занимают: это и есть «зазор», гарантирующий контраст выключенного контрола на любой нейтральной подложке. Не использовать `Zinc/150`/`Zinc/850` как фон-поверхность — иначе зазор схлопнется и коллизия вернётся.

История: до 2026-09-04 все нейтральные роли ошибочно числились Zinc/800 в Dark; LIOS-2864 (2026-09-04) развёл их по элевации, но Disabled оставили на Zinc/900 (= Secondary) — свод Disabled × Surfaces (2026-10) показал реальные пересечения, поэтому 2026-10-11 Disabled вынесен на собственную зазор-ступень.

### 2.3 Surface
Поверхности **над базовым уровнем**: модалки, шторки, выезжающие панели.

| Роль              | Light                | Dark                  |
|-------------------|----------------------|-----------------------|
| Surface Primary   | Background Primary   | **Zinc/800** (#27272A) |
| Surface Secondary | Background Primary   | Background Tertiary   |
| **Black applied** (held) | Zinc/800 (#27272A) | Zinc/800 (#27272A) |

**Surface/Black applied** — held (theme-invariant) тёмная поверхность-«остров»: дублирует Dark-значение `Surface/Primary` (Zinc/800) в **обе** темы, чтобы премиум-карточка (напр. XL-карточка, CD-6393) оставалась тёмной и в светлой теме, не переворачиваясь в белый. Заменяет анти-паттерн «форс Dark mode на слое». Пара `Surface/White applied` — по надобности (пока use case нет). Введён 2026-10-14 (variable + одноимённый paint-стиль, bound к variable). `Border/Subtle` — так же: variable + paint-стиль, bound к адаптивной variable (резолвится по режиму).

В Light обе base-роли = Background Primary: разделение от фона делается через border (или shadow в редких случаях).

В Dark разделение делается через **осветление поверхности** относительно фона — **тени в Dark не видны и не используются**. `Surface Primary` Dark = Zinc/800 (#27272A) — на одну ступень светлее `Background/Primary` (Zinc/950, #09090B) и `Background/Secondary` (Zinc/900, #18181B). Это даёт визуальный elevation cue без тени. Привязка идёт напрямую на raw Zinc/800, не через Background/* — иначе поверхность сольётся с фоном (см. историю 2026-05-11).

### 2.4 Border
| Роль         | Light          | Dark        |
|--------------|----------------|-------------|
| Default      | Zinc/200       | Zinc/500    |
| Disabled     | Zinc/100       | Zinc/700    |
| Active       | Accent/Primary | Zinc/200    |
| **Negative** | Accent/Negative| Red/400     |
| **Positive** | Accent/Positive| Green/400   |
| **Warning**  | Accent/Warning | Amber/400   |
| **Focus**    | Accent/Link    | Blue/400    |
| **Subtle**   | alpha Black/95 (чёрный 5%) | alpha White/92 (белый 8%) |
| **Subtle applied** | alpha White/70 (белый 30%) | alpha White/70 (белый 30%) |

**Active** — для статичных выделенных контейнеров (выбранная карточка/таб).
**Focus** — отдельная роль для accessibility focus-ring; контрастный синий не сливается с Active.
**Negative/Positive/Warning** — для инпутов и других компонентов в соответствующих состояниях.
**Subtle** — еле заметный хайрлайн-контур карточек/контейнеров, чтобы светлые фото/поверхности не сливались с фоном экрана. Адаптивный (в light — чёрная альфа, в dark — белая), на зазор-примитивах `alpha Black/95` / `alpha White/92`. Не для input-состояний (там `Default`/`Active`/`Focus`). Введён 2026-10-14 под XL-карточку (CD-6393).
**Subtle applied** (`Border/Subtle applied`, 2026-12-17) — та же роль, тонкий контур, но на фото и на всегда тёмной поверхности: alpha White/70 (белый 30 %) в обеих темах. Выбираем по тому, что лежит **под** элементом, а не по цвету самого элемента: экран, который меняется с темой → `Subtle`, фото или `Surface/Black applied` → `Subtle applied`. Контур самой карточки или фото на экране остаётся `Subtle`. Рисуем внутрь (INSIDE): контур ложится на цвет элемента: на красном и синем заметен слабо, на белом не виден, а чёрному возвращает форму.

### 2.5 Accent
Используется в кнопках, ссылках, активных и выделенных состояниях, а также как источник цвета для семантических ролей в Border, Text&Icon.

| Роль      | Light     | Dark       |
|-----------|-----------|------------|
| Primary   | Zinc/900  | Zinc/200   |
| Secondary | Zinc/200  | **Zinc/700** |
| Link      | Blue/500  | Blue/400   |
| Negative  | Red/600   | Red/400    |
| Positive  | Green/600 | Green/400  |
| Warning   | Amber/400 | Amber/400  |

> **Secondary Dark = Zinc/700 (не Zinc/800) — фикс коллизии, 2026-09-04, LIOS-2864.** Это фон вторичной кнопки (`Button/Secondary` — алиас на `Accent/Secondary`). Раньше Dark = Zinc/800 совпадал с `Surface/Primary` (шторки/диалоги) и `Background/Disabled` → вторичная кнопка была невидима на панели и неотличима от выключенной. Сдвиг на `Zinc/700` (на ступень **светлее** Surface/Primary) даёт «raised interactive» — кнопка отделяется и от панели, и от disabled. Складывается когерентная тройка в Dark: **recessed `Background/Disabled` Zinc/900 < surface `Surface/Primary` Zinc/800 < raised `Accent/Secondary` Zinc/700**. `Zinc/700` в Dark совпадает только с `Border/Disabled` (роль-бордер vs заливка — пространственно не пересекаются). **Light не меняется** (Zinc/200 на белом сюрфейсе — как было; переменная mode-раздельная, правился только Dark-алиас).

**Primary не брендовый.** В системе намеренно используется нейтральный Zinc/900 (почти-чёрный) вместо брендового цвета — для упрощения поддержки и кросс-бренд переиспользования.

### 2.6 Button
Группа фоновых цветов для filled/tinted-кнопок. Текст и бордер кнопок берутся из `Text&Icon` и `Border` напрямую.

| Тип кнопки      | Background                 | Text/Icon                       |
|-----------------|----------------------------|---------------------------------|
| Primary         | Accent/Primary             | Text&Icon/Inverted W-B          |
| Secondary       | Accent/Secondary           | Text&Icon/Primary               |
| Negative        | Accent/Negative            | Text&Icon/Inverted W-B          |
| Soft Negative   | Background/Tinted/Negative | `Text&Icon/on Tinted/Negative`  |

**Outline и Ghost** не имеют собственных Background-токенов — фон прозрачный:

| Тип кнопки      | Background  | Border         | Text/Icon         |
|-----------------|-------------|----------------|-------------------|
| Outline         | прозрачный  | Border/Default | Text&Icon/Primary |
| Ghost           | прозрачный  | —              | Text&Icon/Primary |
| Ghost Negative  | прозрачный  | —              | Accent/Negative   |

**Disabled state — два разных правила в зависимости от типа кнопки:**

**Filled-кнопки (Primary, Secondary, Negative, Soft Negative):**
- BG → `Background/Disabled`
- Text/Icon → `Text&Icon/Disabled`

**Outline в Disabled:**
- BG **остаётся прозрачным** (не заливать `Background/Disabled` — это ломает семантику Outline'а)
- Border → `Border/Disabled`
- Text/Icon → `Text&Icon/Disabled`

**Ghost / Ghost Negative в Disabled:**
- BG **остаётся прозрачным**
- Text/Icon → `Text&Icon/Disabled`

### 2.7 Text & Icon
Объединённая группа для цветов текста и иконок. Семантически в подавляющем большинстве случаев иконки и текст в одной роли используют одинаковый цвет — поэтому одна группа.

| Роль          | Light            | Dark            |
|---------------|------------------|-----------------|
| Primary       | Zinc/950         | Zinc/50         |
| Secondary     | Zinc/500         | Zinc/400        |
| Tertiary      | Zinc/300         | Zinc/500        |
| **Disabled**  | Zinc/300         | Zinc/600        |
| Inverted W-B  | White/Main       | Zinc/950        |
| Inverted B-W  | Zinc/950         | White/Main      |
| White applied | White/Main       | White/Main      |
| Black applied | Zinc/950         | Zinc/950        |
| Primary applied | Zinc/50        | Zinc/50         |
| Secondary applied | Zinc/400     | Zinc/400        |
| Tertiary applied | Zinc/300      | Zinc/300        |
| Positive      | Accent/Positive  | Green/400       |
| Negative      | Accent/Negative  | Red/400         |
| Warning       | Accent/Warning   | Amber/400       |
| Link          | Accent/Link      | Blue/400        |

**White / Black / Primary / Secondary / Tertiary applied** — held (theme-invariant, значение одинаково в Light/Dark). Полный applied-слой (+ `Blue applied`) и правило применения — в §2.12 / §3.9.

**Tertiary vs Disabled:**
- **Tertiary** — *вспомогательный текст 3-го уровня* (placeholders, captions с минимальным весом). Активный, читаемый.
- **Disabled** — *выключенный control*. Применяется на disabled-кнопках, инпутах, чипах вместе с `Background/Disabled`.

Численно совпадают в Light (Zinc/300), но семантически — разные роли. В Dark разные значения (Zinc/500 vs Zinc/600).

### 2.8 Text & Icon / on Tinted
Парные цвета текста и иконок **только** для размещения на `Background/Tinted/*` поверхностях.

| Роль     | Light       | Dark         |
|----------|-------------|--------------|
| Good     | Green/800   | Green/50     |
| Info     | Blue/800    | Blue/50      |
| Warning  | Amber/800  | Amber/50    |
| Negative | Red/800     | Red/50       |
| Neutral  | Zinc/800    | Zinc/50      |

**Применение:** только в **атомарных color-coded элементах** — Chat Bubble, Badge, Chip с tinted-фоном, Soft-кнопки. Текст в той же цветовой семье усиливает идентичность элемента.

**НЕ применять** в структурных компонентах (Alert, Notification, Snackbar, Card, Dialog) — там фон может быть tinted, но текст всегда `Text&Icon/Primary` / `Secondary`. Иерархия задаётся весом и размером, не цветом текста.

### 2.11 Outline

Monochromatic-токен для outline-вариантов компонентов (Badge Outline, в будущем Chips Outline и т.п.). Используется одновременно для **border + text + icon** одного элемента — даёт единый visual-тон.

| Роль | Light | Dark |
|------|-------|------|
| `Outline/Good`     | Green/700 | Green/400 |
| `Outline/Info`     | Blue/700  | Blue/400  |
| `Outline/Warning`  | Amber/700 | Amber/400 |
| `Outline/Negative` | Red/700   | Red/400   |
| `Outline/Neutral`  | Zinc/700  | Zinc/400  |

**Зачем отдельный token, не переиспользование existing:**

| Token | Light | Dark | Подходит для outline? |
|---|---|---|---|
| `Text&Icon/on Tinted/*` | Color/700 ✓ | Color/50 ❌ | В Dark всё «почти-белое», теряется различимость типов |
| `Border/{semantic}` | Color/600 ⚠️ | Color/400 ✓ | В Light текст FAILS WCAG AA (3.5:1 < 4.5:1) для good/info/warning/neutral |
| **`Outline/*` (новый)** | Color/700 ✓ | Color/400 ✓ | Light passes AA, Dark visibly distinct |

**Контраст в Light** (Color/700 на Surface/Primary white):
- Good (Green/700 #15803D) → 5.1:1 ✓ AA
- Info (Blue/700 #1D4ED8) → 7.8:1 ✓ AAA
- Warning (Amber/700 #B45309) → 4.6:1 ✓ AA
- Negative (Red/700 #B91C1C) → 6.2:1 ✓ AAA
- Neutral (Zinc/700 #3F3F46) → 10.4:1 ✓ AAA

**Применение:** на сегодня — Badge с `Fill=Outline` (см. badge-spec.md §2). По мере добавления outline-вариантов в другие компоненты (Chips, Tag и т.п.) — переиспользуют тот же token.

> ✅ **Warning унифицирован на Amber (гармонизация PB-1583, Figma — 2026-07-03).**
>
> Все роли Warning теперь на **Amber**-шкале: Filled (`Background/Tinted/Warning` = Amber/50 Light / Amber/900 Dark; `Text&Icon/on Tinted/Warning` = Amber/800 Light / Amber/50 Dark), Outline (`Outline/Warning` = Amber/700/400), Accent (`Accent/Warning` = Amber/400), Border (`Border/Warning` = Amber/400). Amber-шкала в палитре полная (50…950), новые shade'ы не потребовались.
>
> **История drift'а:** Filled Warning исторически сидел на **Orange** (Orange/50/800/900), а Outline/Accent — на Amber (при вводе `Outline/*` 2026-05-26, commit `249a0ef`, взяли Amber/700 как Tailwind-default, без сверки с Filled). WCAG проходило, поэтому несоответствие заметили только на dev-reconciliation 2026-05-29. Зафиксировано как historical drift, отмашка на гармонизацию дана 2026-07-01, выполнено в Figma 2026-07-03 (ре-алиас двух семантических токенов Orange→Amber в `App Color Palette`).
>
> **Orange** освобождён — используется только в `Decor/Orange` (§1.6) для marketing-меток; смешения semantic и decor больше нет.
>
> **Остаётся (dev-side, PB-1583):** переиздать библиотеку `App Color Palette` → обновить UI-Kit; синк значений на iOS / Android. Компоненты (Badge Filled-Warning, Alert, Snackbar) наследуют семантические токены — правок в мастерах не требуется, но после публикации свериться визуально.

**Не путать с `Border/*`** (§2.4): `Border/*` — для input states (active, error, focus). `Outline/*` — для monochromatic outline-элементов, где одним цветом красится и border, и текст, и иконка.

### 2.10 Decor — статус «в тестах»

Decor-примитивы (Purple/Pink/Cyan/Teal/Indigo + дополнения Orange — см. §1.6) введены, но **семантическая обвязка ещё не зафиксирована**. Исключение — три токена social-proof: `Decor/Raspberry` = Raspberry/600 (`#C51345`, «Популярное»), `Decor/Steel` = Steel/600 (`#5E7798`, «Новое») и `Decor/Zinc` = Zinc/700 (`#3F3F46`, полоса «Просмотры» на тёмной XL-карточке, 2026-12-17). Все одинаковы в Light и Dark, текст и иконка на них — `Text&Icon/White applied` (см. `badge-spec.md` §7.2). В остальном нет канонических токенов уровня `Background/Decor/*` / `Text&Icon/on Decor/*` и нет жёсткого правила «когда decor, когда semantic».

**Причина:** ситуативные кейсы (VIP, Hot, Sale и т.п.) сейчас в фазе экспериментов в продуктовых задачах. До того как mapping `decor color ↔ semantic role` устаканится в реальных паттернах, преждевременно кодифицировать его в spec'е — иначе получим жёсткую привязку, которую потом тяжело отвязать.

**Как пользоваться сейчас** (кроме `Decor/Raspberry`, `Decor/Steel` и `Decor/Zinc` — их брать токеном):
- В Figma — через primitives (`Purple/700`, `Cyan/50` и т.п.) напрямую.
- В коде — ссылаться на хексы или primitives без semantic-роли.
- Контраст текста на плашке проверять руками (типичная пара — `*/50` фон + `*/700` текст в Light; `*/900` фон + `*/50` текст в Dark — даёт 6:1+).

**Что будет потом:** когда применение decor стабилизируется (одни и те же цвета используются для одних и тех же ролей в нескольких независимых задачах) — заведём semantic Decor tokens отдельным апдейтом палитры.

> **Held-механизм для expressive (ратифицировано 2026-08-05).** Theme-invariant поведение цвета кодифицировано отдельно от decor-hue mapping — слой `* applied` (§2.12) + правило adaptive vs held (§3.9). Оси ортогональны: applied отвечает «как цвет ведёт себя по теме», decor — «какой hue под категорию».

### 2.9 Brand Color
Семантика бренда: обычная и Inverted (см. §1.7). В UI использовать семантические имена `Brand/Somon`, `Brand/PinTT`, `Brand/Unegui`, `Brand/Bazaraki`, `Brand/JaCars`.

**Структура каждой brand-роли:**
- `Brand/<name>` — основной brand-цвет, Light/Dark значения по таблице §1.7.
- `Brand/<name> Inverted` — пара со swap'нутыми Light↔Dark значениями. Использовать когда нужен контрастный brand-цвет на цветной плашке (например, лого на брендовом фоне).

**Где допустимы brand-цвета:**
- ✅ Логотипы, splash-экраны, фирменные баннеры, иллюстрации.
- ✅ Брендированные элементы конкретного флейвора (например, `Brand/Bazaraki` в bz-сборке для splash и логотипа).
- ❌ В системных компонентах (кнопки, ссылки, accent-семантика). Для positive-фидбека — `Accent/Positive` (Green/600), не брендовый зелёный.

### 2.12 Applied — held / theme-invariant цвета

Отдельный слой цвета, значение которого **не меняется между Light и Dark** (held). Живёт **внутри существующих ролей** через суффикс **`applied`** — отдельной группы `Applied/*` намеренно нет: префикс роли (`Background` / `Text&Icon`) продолжает нести «поверхность vs контент», а плоский `Applied/Blue` эту информацию потерял бы.

| Токен | Light | Dark | Назначение |
|---|---|---|---|
| `Text&Icon/White applied` | White/Main | White/Main | held-белый: on-color текст/иконка поверх произвольного медиа и цветных held-поверхностей |
| `Text&Icon/Black applied` | Zinc/950 | Zinc/950 | held-почти-чёрный (симметрично White applied). Он же основа градиентов-затемнений на фото XL-карточки (см. ниже) |
| `Text&Icon/Primary applied` | Zinc/50 (`#FAFAFA`) | Zinc/50 | основной текст и иконки на `Surface/Black applied` (XL, VIP+). 14.3:1 на Zinc/800 |
| `Text&Icon/Secondary applied` | Zinc/400 (`#A1A1AA`) | Zinc/400 | вторичный текст и иконки на `Surface/Black applied`. 5.8:1 на Zinc/800 |
| `Text&Icon/Tertiary applied` | Zinc/300 (`#D4D4D8`) | Zinc/300 | вторичный текст **поверх фото с затемнением** (дата, место, продавец на XL-плитке). Светлее `Secondary applied`, потому что фон под ним — фото, а не ровная поверхность |
| `Background/on Photo applied` | alpha Black/40 (60 %) | alpha Black/40 (60 %) | фон бейджа или кнопки **на фото**, пара с `Text&Icon/White applied` (§2.1). Есть и paint-стиль |
| `Background/Blue applied` | Blue/600 (`#2563EB`) | Blue/600 | held-синяя **поверхность** (coach mark, expressive-плитка, tier-бейдж, Badge Contrast=info) |
| `Text&Icon/Blue applied` ⏳ | Blue/700 (`#1D4ED8`) | Blue/700 | held-синий **текст/иконка на белом** (глубже 600 ради контраста). ⏳ *как переменная пока не заведён — нет живого потребителя (см. §-Publish ниже)* |
| `Background/Green applied` | Green/700 (`#15803D`) | Green/700 | held-зелёная **поверхность** под on-color-белый (Badge Contrast=good). Шейд 700 — white ≥AA (5.0) |
| `Background/Red applied` | Red/600 (`#DC2626`) | Red/600 | held-красная **поверхность** под on-color-белый (Badge Contrast=negative). white 4.8 ≥AA |
| `Background/Amber applied` | Amber/400 (`#FBBF24`) | Amber/400 | held-янтарная **поверхность** под on-color-**чёрный** (Badge Contrast=warning). Белый на янтаре не даёт AA → пара с `Black applied` (12.6) |

**Зачем held, а не адаптивный `Accent/*`.** Функциональный акцент светлеет в dark (`Accent/Link` `#3B82F6` → `#60A5FA`) — это правильно для читаемости UI-акцента. Но для **декоративной поверхности, на которой сидит on-color-текст**, осветление ломает фикс-пару: белый на `#60A5FA` = 2.5:1 (провал AA). Held-цвет держит контраст в обеих темах: белый на `Background/Blue applied` (`#2563EB`) ≈ 4.6:1 (AA); `Text&Icon/Blue applied` (`#1D4ED8`) на белом = 7.8:1 (AAA). Адаптируется не декор, а **среда** — нейтральная поверхность вокруг (приём Spotify / Apple, см. `proposals/expressive-palette-discovery.md` §4/§9).

**Поверхность (600) и текст-на-белом (700) — намеренно разные shade'ы**: поверхностный тон на ступень светлее, текстовый глубже ради контраста на белом. Scopes токенов это фиксируют (`FRAME_FILL`/`SHAPE_FILL` у поверхности, `TEXT_FILL`/`SHAPE_FILL` у текста).

**Скрим на фото (LIOS-3176, 2026-12-17).** Градиент под текстом, который лежит прямо на фото. В Figma это два paint-стиля (переменная градиент не хранит). Основа — Zinc/950 (`#09090B`, то же значение, что `Text&Icon/Black applied`), одинаково в обеих темах. Чистый `#000000` не используем.

| Стиль | Где | Непрозрачность сверху вниз |
|---|---|---|
| `Background/Gradient/Scrim top applied` | под шапкой продавца, прижат к верху фото | 0 % — 0.72, 30 % — 0.72, 40 % — 0.68, 50 % — 0.58, 60 % — 0.44, 70 % — 0.28, 80 % — 0.14, 90 % — 0.04, 100 % — 0 |
| `Background/Gradient/Scrim bottom applied` | под текстом плитки, прижат к низу фото | 0 % — 0, 10 % — 0.05, 20 % — 0.17, 35 % — 0.42, 50 % — 0.68, 60 % — 0.80, 70 % — 0.85, 100 % — 0.85 |

В таблице положение точки (доля высоты слоя) и её непрозрачность. Кривая плавная (smoothstep): прямой спад с изломом даёт на фото видимую границу, поэтому точки не выбрасываем и не сводим к трём.

**Высота слоя считается от блока с текстом: верхний скрим — высота шапки × 2, нижний — высота блока × 1.75.** Округляем вверх до чётного. Меньше множитель не берём: белый текст у края блока уходит ниже AA. Блок считаем от края фото до дальнего края текста вместе с отступом. От высоты фото скрим не зависит: точки градиента заданы в процентах слоя, и при расчёте от фото на низком фото текст выпадает из плотной части, а на высоком затемняется лишнее.
- Блок вырос (ещё строка заголовка, крупный системный шрифт) — скрим растёт вместе с ним.
- Фото ниже, чем нужно скриму, — слой обрезается по краю фото, градиент не сжимаем.
- **Непрозрачность (alpha):** 0 — затемнения нет, 1 — сплошной цвет.
- **Под шапкой продавца (List):** 64 × 2 = 128. Если шапка другой высоты, пересчитываем. Имя и рейтинг — `Text&Icon/White applied`, `Tertiary applied` здесь не используем: у нижнего края шапки он даёт 3.3:1. Контраст белого на белом фото: имя (центр строки на 23 px от верха) 8.3:1, рейтинг (43 px) 7.9:1, нижний край шапки (64 px) 4.9:1. Тень у текста не нужна.
- **Под текстом плитки (Grid):** текст от цены до низа фото 114, слой 114 × 1.75 ≈ 200. Если блок выше или ниже, пересчитываем. На верхней границе блока белый даёт 4.5:1 на белом фото. Цена, заголовок и рейтинг — `Text&Icon/White applied`. Дата, место и имя продавца — `Text&Icon/Tertiary applied`, они должны стоять в нижних 45 % слоя (6.1:1 на белом фото). Порог AA проходит чуть выше, на 51 %, остальное — запас.

**Расширение — только от контекста, не спекулятивно.** Значения — алиасы на примитивы (не raw hex). Текущий состав: Primary / Secondary / Tertiary (текст, 2026-12) / White / Black / Blue / **Green / Red / Amber** (последние три — 2026-08-31, под Badge `Fill=Contrast`, семантические held-поверхности под on-color текст) / **on Photo** (фон бейджа и кнопки на фото, 2026-12-16) / **Border Subtle** (тонкий контур на фото и тёмном, 2026-12-17). Шейды подобраны под WCAG-цель on-color-текста (surface white ≥4.5, кроме Amber → пара с `Black applied`). **Known next-candidate — golden** (VIP/TOP tier: сейчас анти-паттерн `warning #FBBF24` или хардкод; заявка из Avatar/промо-плана LAA-4215); заводится на первой конкретной tier-задаче с реальной контраст-целью, тогда же подбирается shade.

> **Neutral held для фона бейджа намеренно НЕ заводим.** Для нейтральной contrast-поверхности held не работает: тёмный held-Zinc в Dark не отделяется от `Background/Primary` (Zinc/950). Нейтральный emphasis решается адаптивной парой `Accent/Primary` + `Text&Icon/Inverted W-B` (тёмный чип в Light / светлый в Dark, отделяется в обеих темах). См. `badge-spec.md §2 Fill=Contrast`. `Decor/Zinc` этому не противоречит: он для полосы на всегда тёмной карточке, а не для фона бейджа на поверхности экрана.

**Applied живёт и переменными, и paint-стилями.** Часть DS-компонентов потребляет цвет через paint-стили, а не variables — поэтому applied-токены **зеркалятся paint-стилями, привязанными к variable** (не raw hex). Applied — единственный слой, где стили faithful: paint-стиль не поддерживает режимы Light/Dark, а held-цвет одинаков в обеих темах (adaptive-цвет стилем не выразить корректно).

**Исключение — градиенты.** Переменная в Figma градиент не хранит, поэтому `Background/Gradient/*`, включая оба `Scrim … applied`, живут только стилем. У скримов цвет точек задан значением `#09090B` с непрозрачностью, к переменной не привязан: привязка сбрасывает непрозрачность точки.

**Зеркалятся стилями только held-поверхности** (градиенты — см. исключение выше). Style-слой файла `App Color Palette` исторический (раздельные группы `Text/*`, `Icon/*`, `Background/*`). Paint-стилями продублированы **только held-фоны** `Background/{hue} applied` и `Background/on Photo applied` (их потребляют компоненты, читающие цвет через paint-стиль, а не variable). On-color-**содержимое** (`Text&Icon/White applied`, `Text&Icon/Black applied`) живёт **только переменной** — текущие потребители (Badge Contrast, on Photo) биндят его напрямую как variable, отдельные `Text/… applied` / `Icon/… applied` стили не заводились. Если появится style-потребитель on-color-контента — стиль(и) заводятся тогда, по легаси-конвенции (`Text/*` + `Icon/*`, bound к canonical-var).

**Фактическое состояние (сверка 2026-08-31; `Primary / Secondary / Tertiary applied` добавлены и опубликованы к 2026-12-16, `on Photo applied` — 2026-12-16, `Border/Subtle applied` — 2026-12-17):**

| Variable (canonical) | Paint-стиль |
|---|---|
| `Background/Blue applied` (`2336:12`) | `Background/Blue applied` (bound) |
| `Background/Green applied` (`2367:10`) | `Background/Green applied` (bound) |
| `Background/Red applied` (`2367:11`) | `Background/Red applied` (bound) |
| `Background/Amber applied` (`2367:12`) | `Background/Amber applied` (bound) |
| `Background/on Photo applied` (`2466:10`) | `Background/on Photo applied` (bound) |
| — (переменной нет) | `Background/Gradient/Scrim top applied` (только стиль, 2026-12-17) |
| — (переменной нет) | `Background/Gradient/Scrim bottom applied` (только стиль, 2026-12-17) |
| `Text&Icon/White applied` (`1026:7566`) | — (variable-only) |
| `Text&Icon/Black applied` (`1026:7567`) | — (variable-only) |
| `Border/White applied` (`2357:10`) | — (variable-only) |
| `Border/Subtle applied` (`2476:10`) | — (variable-only) |
| `Text&Icon/Primary applied` (`2454:10`) | — (variable-only) |
| `Text&Icon/Secondary applied` (`2454:11`) | — (variable-only) |
| `Text&Icon/Tertiary applied` (`2462:10`) | — (variable-only) |

> `Text&Icon/Blue applied` (held-синий текст на белом, §2.12-таблица) как переменная **пока не заведён** — нет живого потребителя; заводится на первой задаче, где held-синий текст сядет на светлый фон. Значение held, кроме градиентов, всегда живёт в variable; стиль — тонкая обёртка для style-потребителей.

**Дискрипшн-конвеншн:** на каждом applied var и style — описание `Held — не меняется по теме` (сигнал held продублирован к суффиксу `applied`, чтобы не путать похожие свотчи в пикере).

> **Publish (состояние на 2026-08-31, сверено с файлом):** applied-слой в `App Color Palette` — canonical-variables: `Text&Icon/White applied`, `Text&Icon/Black applied`, `Border/White applied`, `Background/Blue applied`, **`Background/Green applied`**, **`Background/Red applied`**, **`Background/Amber applied`** (три последних — 2026-08-31, под Badge `Fill=Contrast`; все held, scopes проставлены) + **4 paint-стиля** `Background/{Blue,Green,Red,Amber} applied`, каждый bound к своей variable (не raw hex). On-color-содержимое (`White/Black applied`) — variable-only. Владелец файла — цветовой трек. Библиотека **опубликована** (2026-08-31); held-фоны Green/Red/Amber импортированы в UI-Kit и привязаны ко всем 60 фонам Badge `Fill=Contrast` (held-литералов не осталось).
>
> *NB: весь остальной style-слой файла (~190 стилей `Text/*`, `Icon/*`, `Bubble/*`, `Decor/*`, `Accent/*` …) — легаси raw hex по старой палитре, не bound к vars. Applied-стили — первые variable-bound. Миграция/чистка легаси-стилей — отдельный трек, вне applied-задачи.*

---

## 3. Правила применения

### 3.1 Источники правды
В макетах и коде используйте **только семантические роли** (Background, Surface, Border, Accent, Button, Text&Icon, Brand). Прямые ссылки на базовые палитры (Zinc/500, Red/400 и т.д.) — только при определении семантики, не в экранах/компонентах.

### 3.2 Surface
Только для элементов **выше базового уровня**: модалки, шторки, оверлеи, всплывающие панели. На основных экранах используется Background, не Surface.

**Background vs Surface — sticky-контейнеры (Segment Control, Top App Bar, FAB Bar, Snackbar, Tab Bar).**

В Light оба токена = `#ffffff` — визуально неотличимы, но в Dark разница критична:

| Токен | Light | Dark | Когда применять |
|---|---|---|---|
| `Background/Primary` | #ffffff | Zinc/950 | **Inline** — бар в обычном потоке, контент не скроллится под ним |
| `Surface/Surface Primary` | #ffffff | Zinc/800 | **Sticky / Floating** — контент скроллится под баром (sticky-header, sticky-bottom-tab, floating snackbar) |

**Правило по умолчанию:** все sticky-классы компонентов (Segment Control, Top App Bar, FAB Bar, Snackbar, Tab Bar) в библиотеке Figma собраны на **`Background/Primary`** — это inline-кейс, наиболее частый. Variant axis `Elevation` **не вводим** — это переусложнение ради редкого случая.

**Когда используется sticky-сценарий** (контент скроллится под баром) — дизайнер на инстансе вручную делает override fill на `Surface/Surface Primary` через панель Inspect. Это даёт 2 шага elevation в Dark (Zinc/800 над Zinc/950) и визуально отделяет бар от скроллящегося контента.

Альтернатива override-у на каждом инстансе — обернуть продуктовый sticky-узел в общий «Surface Container» wrapper (паттерн на стороне продуктовых файлов), который задаёт Surface для всех вложенных детей.

### 3.3 Tinted-поверхности
`Background/Tinted/*` + `Text&Icon/on Tinted/*` — это **парный набор** для атомарных color-coded элементов:
- ✅ Chat Bubble, Badge, Chip с tinted-фоном
- ✅ Soft-кнопки (Soft Negative)

В **структурных компонентах** (Alert, Notification, Card, Dialog) фон может быть `Background/Tinted/*`, но текст и заголовок — обычные `Text&Icon/Primary` / `Secondary`. Иерархия задаётся типографикой (вес, размер), не цветом.

### 3.4 Disabled vs Tertiary
- **Disabled** — для **выключенных** controls. Background = `Background/Disabled`, Text = `Text&Icon/Disabled`, Border = `Border/Disabled`. Все три применяются вместе.
- **Tertiary** — для **вспомогательного текста** (placeholders, минорные подписи). Не использовать как замену Disabled.

### 3.5 Брендовые цвета
- В **системных** компонентах (кнопки, ссылки, accent-семантика) брендовые цвета **не используются** — для positive/negative/warning и accent'ов берутся `Accent/*`.
- Бренд-цвета **легитимны** в брендовых элементах: логотипы, splash-экраны, фирменные баннеры, иллюстрации, лендинги. Для конкретного флейвора (bz/somon/pinTT/unegui) — соответствующий `Brand/*` остаётся доступным, ничем не «закрыт».
- Если возникает потребность в брендовом фоне у конкретной кнопки (например, WhatsApp-зелёный) — это локальный override через Swap Instance, не системный паттерн.

### 3.6 Тёмная тема
- Основной фон — `Background/Primary` (Zinc/950, почти-OLED).
- Карточки и поверхности **выше базового уровня** разделяются за счёт **осветления** (Surface светлее Background), не теней.
- Контраст и читаемость для каждой пары bg/text должны проверяться отдельно при появлении новых компонентов.

### 3.7 Семантика, не визуал
Имена ролей описывают **смысл**, не цвет:
- `Accent/Primary` ≠ «чёрный». Это «основной CTA-цвет», который сейчас Zinc/900.
- `Background/Tinted/Good` ≠ «зелёный». Это «положительная подложка».

При смене реализации (например, ввод тёмного бренда) семантика остаётся, меняются только базовые значения.

### 3.8 Decor vs Semantic — обсуждается

Decor-примитивы введены, но правило «когда decor, когда semantic» **ещё не зафиксировано** — см. §2.10. Сейчас в фазе тестов. Исключение — social-proof на объявлениях: «Популярное» = `Decor/Raspberry`, «Новое» = `Decor/Steel`, полоса «Просмотры» на тёмной XL-карточке = `Decor/Zinc`.

Текущая мысль (которая может ещё меняться):
- **Semantic** — функциональный смысл (состояние системы).
- **Decor** — категоризация/маркетинг (VIP, Hot, New и т.п.).
- **Brand** — отдельный слой, не смешивается с Decor.

Конкретные mapping'и («VIP = Decor/Purple» и т.п.) — пока эмпирически в продуктовых задачах. Когда устаканится — закрепим в §3.

### 3.9 Adaptive vs Applied (held)

Две роли цвета, которые нужно разводить осознанно:

| Роль | Токены | Поведение | Когда |
|---|---|---|---|
| **Adaptive** (функциональная) | `Accent/*`, семантические `Text&Icon/*`, `Border/*` | цвет светлеет в dark ради читаемости акцента | функциональный сигнал состояния: ссылки, кнопки, active / error / focus, статусные иконки |
| **Applied / held** (декор-идентичность) | `* applied` (§2.12) | цвет **константа по теме**, адаптируется среда | декоративная / expressive-поверхность, несущая on-color-текст: coach mark, tier-бейджи, expressive-плитки |

**Тест выбора:** если на цвете сидит white/black-текст и пара обязана держать контраст в обеих темах — берём **held** (`* applied`). Адаптивный акцент меняет значение между темами и ломает фикс-пару on-color. Типичная ошибка — взять `Accent/Link` для held-поверхности: в dark он `#60A5FA`, белый текст на нём 2.5:1.

**Не путать с Decor (§2.10 / §3.8).** Это ортогональные оси: decor отвечает «*какой hue* под категорию/маркетинг», applied — «*как цвет ведёт себя по теме* (held vs adaptive)». Decor-hue может быть applied (golden tier — held), semantic-hue тоже (blue coach mark — held).

---

## 4. Миграция (текущий этап)

В файле Figma `App Color Palette` параллельно существуют два набора:

- **Канонические токены без суффикса** — `Background/*`, `Text&Icon/*`, `Border/*`, `Accent/*`, `Button/*`, `Surface/*` — со значениями из этой спецификации. Используем во всех новых и мигрируемых компонентах.
- **`Old`-токены** — `Background Old/*`, `Text Old/*`, `Icon Old/*`, `Border Old/*`, `Accent Old/*`, `Surface Old/*`, `Decor/Bubble Old/*` — устаревшие. Привязаны к немигрированным компонентам, удалятся после завершения Round 6.

**2026-05-05** — выполнен rename в палитре: `* New/*` → `*/*` (canonical), старые группы получили суффикс `Old`. IDs переменных не менялись, биндинги в компонентах живы.

### Карта миграции (для рефакторинга компонентов)

| Old | Canonical |
|---|---|
| `Background Old/Primary`/`/Secondary`/`/Tertiary`/`/Inverted Primary`/`/Overlay`/`/on Photo` | `Background/*` (то же) |
| (нет) | `Background/Disabled` |
| `Decor/Bubble Old/Good`/`/Info`/`/Warning`/`/Negative` | `Background/Tinted/*` (соответственно) |
| `Decor/Bubble Old/Question`/`/Admin` | **остаются** в палитре — единственное легаси-наследство, изолированное за чат-сценарием (см. `chat-bubble-spec.md`) |
| `Decor/Bubble Old/Tech` | удалён |
| `Decor/Bubble Old/Answer` | удалён |
| `Surface Old/*` | `Surface/*` |
| `Border Old/Default`/`/Disabled`/`/Active` | `Border/*` (то же) |
| (нет) | `Border/Negative`/`/Positive`/`/Warning`/`/Focus` |
| `Accent Old/Active` (=Brand/Bazaraki) | удалить, заменять на `Accent/Positive` (= Green/600) |
| `Accent Old/Graphite` | `Accent/Primary` |
| `Accent Old/Secondary Btn` | `Accent/Secondary` |
| `Accent Old/Link`/`/Negative`/`/Positive`/`/Warning` | `Accent/*` (то же) |
| `Text Old/*` (вся группа) | `Text&Icon/*` |
| `Icon Old/*` (вся группа) | объединено в `Text&Icon/*` |
| `Decor/Bubble Old/Text/*` | `Text&Icon/on Tinted/*` |
| (нет) | `Text&Icon/Disabled` |
| (нет) | `Button/Primary`/`/Secondary`/`/Negative`/`/Soft Negative` |

### Что осталось до завершения миграции

1. ✅ Опечатка `Tertiery` → `Tertiary` исправлена 2026-05-06 (`Text&Icon/Tertiary`, `Text Old/Tertiary`).
2. ✅ **2026-05-11 — внутренние aliases палитры через `Old` ликвидированы.** Round 6 чистил bindings компонентов; внутри палитры canonical-токены продолжали указывать на canonical через цепочку `Old`. Перепривязаны напрямую:
   - `Surface/Surface Primary` Dark → `Zinc/800` (раньше через `Background Old/Secondary` → Greyscale/Gray 100 = #2C3135 legacy).
   - `Border/Active` Light → `Accent/Primary` (раньше через `Accent Old/Graphite`).
   - `Text&Icon/Positive` Light → `Accent/Positive` (раньше через `Accent Old/Positive`).
   - `Text&Icon/Negative` Light → `Accent/Negative` (раньше через `Accent Old/Negative`).
   - `Text&Icon/Warning` Light → `Accent/Warning` (раньше через `Accent Old/Warning`).
   - `Text&Icon/Link` Light → `Accent/Link` (раньше через `Accent Old/Link`).
3. ✅ **2026-05-11 — Home Indicator (62:15579) поймали при аудите** — был пропущен в Round 6, остался на `Icon Old/Primary` (#1d2023 legacy). Перепривязан на `Text&Icon/Primary`. См. `docs/home-indicator-spec.md` §7.
4. ✅ **2026-05-11 — Disabled-токены подключены к компонентам**. Button (60 var.) и ButtonIcon (64 var.) переведены: `Background/Secondary` → `Background/Disabled`, `Text&Icon/Tertiary` → `Text&Icon/Disabled` для State=Disabled. См. `docs/button-spec.md` §«История миграций».
5. ✅ **2026-05-11 — Outline border синхронизирован**. В Button + ButtonIcon Outline+Default переведены с `Accent/Primary` на canonical `Border/Default` (по спеке §2.4 / §2.6).
6. ⏳ После валидации продукта на canonical-палитре — удалить группы `* Old/*` из палитры.

**Состояние семейств токенов (на 2026-05-11):**
- `Background/Disabled`, `Text&Icon/Disabled` — в палитре, подключены к Button + ButtonIcon Disabled.
- `Border/Negative`, `/Positive`, `/Warning`, `/Focus` — в палитре, используются на инпутах в Error / Focus state (см. `input-v2-spec.md`).
- `Button/Primary`, `/Secondary`, `/Negative`, `/Soft Negative` — alias-токены в палитре. Компоненты Button подключены напрямую к `Accent/*` и `Background/Tinted/*` (то же значение через alias). При желании можно перепривязать на Button/* для семантической ясности — на визуал не влияет.

**Deprecated компоненты** (`⚠️ DEPRECATED / Text Field`, `Search`, `Top app bar`, `[deprecated] Notification`, `[deprecated] Basic dialog`, `.=List item_OLD`, `.=Txt Field`, `.=Left Icon Input`, `[deprecated] img_container`) — **остаются** в файле UI-Kit-Mobile. Удаление сломает существующие продуктовые файлы, где они используются как инстансы. Они помечены явно (⚠️ префикс / [deprecated] / суффикс _OLD), новые задачи их не используют. Со временем продуктовые файлы будут чиститься естественно.

### Что мигрировано (Round 6, 2026-05-06 → 2026-05-11)

Все 26+ компонентов файла UI-Kit-Mobile переведены на canonical-палитру. Детали и burn-down — в `migration-baseline.md`.

**2026-05-11 — Home Indicator пойман и мигрирован** в рамках аудита component-spec-check. Был единственным компонентом, пропущенным в Round 6 (использовал `Icon Old/Primary` #1d2023). Перепривязан на `Text&Icon/Primary`. Этим Round 6 закрыт окончательно.

---

## 5. Ссылки

- Отступы, радиусы, высоты: **docs/DESIGN-TOKENS.md**
- Типографика: **docs/TYPOGRAPHY.md**
