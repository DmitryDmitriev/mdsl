# Snackbar — спецификация компонента

Молекула для коротких системных сообщений: «Сохранено», «Связь восстановлена», «Ошибка сети». Появляется временно поверх UI, может содержать кнопку действия и/или иконку закрытия.

**Figma:** страница **🟢 Snackbar**, COMPONENT_SET `Snackbar` (`4326:440`), 6 вариантов.

**Категория:** Molecule.

---

## 1. Обзор

Snackbar — temporary surface для feedback'а пользователю после действия (Save / Undo / Network error / Connection restored). Появляется снизу экрана с анимацией slide-up + fade-in, висит несколько секунд и уходит автоматически (или после нажатия action / close).

Семантически — **floating element**: плавает над контентом с отступами от краёв экрана, не примагничен к нижнему краю и не блокирует UI (можно тапать сквозь область вокруг плашки).

---

## 2. Варианты (variants)

| Свойство | Значения | Описание |
|---|---|---|
| **Configuration** | `Text only` / `Text & action` / `Text & longer action` | Состав плашки |
| **Show close affordance** | `False` / `True` | Иконка-крестик справа |

Итого **6 вариантов** (3 Configuration × 2 close).

> **Оси «# of lines» больше нет (решение 2026-12-06).** Одна vs две строки — это не вариант, а **длина текста**: плашка хагает контент (`min-height 48`, растёт при переносе). Раньше ось `One line / Two lines` существовала только чтобы выбрать фикс-высоту 48 vs 68 — при хаге она избыточна (single-line и two-line одного Configuration — один вариант с разным текстом). Было 10 вариантов → стало 6. Это соответствует Material 3 (там нет отдельного two-line варианта — высота считается по контенту).

### Configuration — раскладка

| Configuration | Layout | Структура | Когда |
|---|---|---|---|
| **Text only** | HORIZONTAL | Supporting text + опц. Close | Простой feedback без действия: «Сохранено», «Связь восстановлена» |
| **Text & action** | HORIZONTAL | Supporting text + Action button + опц. Close | Стандартный кейс с возможностью Undo / Retry / Open |
| **Text & longer action** | VERTICAL stack | Supporting text сверху; Action button + опц. Close affordance снизу (close — справа от action button) | Длинный текст не помещается рядом с action на одной строке → action переносится на отдельную строку под текстом |

---

## 3. Структура слоёв

```
Snackbar (COMPONENT) — pill-плашка, fixed width 344, min-height 48, высота хагает контент
├── Supporting text (TEXT) — Base/Body 2 (14/20), textAutoResize=HEIGHT (растёт при переносе)
├── Action button (INSTANCE: Button sm Ghost Inverted) — опц., 4-line иконка/текст
└── Close affordance (INSTANCE: ButtonIcon Ghost Inverted, container 48×48, icon 24×24) — опц., при Show close affordance=True;
    в «Text & longer action» — в нижней action-строке справа от action button
```

- **Container width:** 344 px (FIXED, демонстрационное). В продакшене — `min(screen-width − 32, 344)` с горизонтальными отступами 16 px от краёв.
- **Background:** `Background/Inverted Primary` (Zinc/900 Light, Zinc/50 Dark) — инвертированная поверхность.
- **Text / Icon:** `Text&Icon/Inverted W-B` (#FFFFFF Light, #09090B Dark).
- **Shadow:** `Elevation/Floating` (см. §6 «Elevation»).
- **Radius:** `radius/1` (4 px) — flat плашка, не скруглённая capsule.

### Action button

Внутри snackbar — inline-control с собственными paddings. Технически это инстанс **Button sm Ghost Inverted** (40 px), что даёт touch-zone в пределах snackbar-высоты для Configuration=`Text & action / Text & longer action`. Цвет лейбла наследуется от `Button/*` токенов (после Inverted-override — `Text&Icon/Inverted W-B`).

---

## 4. Таблица токенов

### Размеры и отступы

| Параметр | Значение | Токен |
|---|---|---|
| Container width | 344 px | hardcoded (демонстрационное) |
| Container **min-height** (все варианты) | 48 | `control-height/md` |
| Padding vertical — `Text only` / `Text & action` | 4 | `spacing/1` |
| Padding vertical — `Text & longer action` (сверху/снизу) | 12 | `spacing/3` |

> **Высота = хаг под контент + единый min-height 48 (канон, выверено в Figma 2026-12-06).** Высота **считается по контенту**, а не задаётся фиксом:
> - `min-height = 48` (= `control-height/md`, тап-таргет) на всех вариантах — это нижний предел;
> - supporting-text `textAutoResize = HEIGHT`, ширина `FILL` → при переносе на 2+ строки плашка **растёт**;
> - **контролы не раздувают высоту:** Action button и Close affordance — `layoutSizingVertical = FILL` (в `Text only` / `Text & action`), поэтому single-line с кнопкой/крестиком — ровно **48**, а не 48 + высота контрола. Контрол центрируется по вертикали.
>
> Итог: single-line (Text only / Text & action, с action/close или без) = **48**; при длинном тексте плашка тянется вниз. `Text & longer action` — вертикальный стек (текст сверху, action-строка снизу-справа), высота = текст + gap 12 + action-строка + 12 снизу.
>
> ⚠️ Ранее компонент был собран с **жёсткой** высотой (`sizing = FIXED`, text `autoResize = NONE`, фикс 48/68/112) — бокс не рос под контент, а короткий текст в «two-line» варианте давал пустоты. Исправлено, ось `# of lines` убрана. См. §История.
| Padding left | 16 | `spacing/4` |
| Padding right | 16 (text-only без action/close); 0 при наличии action button или close affordance — trailing-компонент сам задаёт правый край | `spacing/4` / — |
| Gap text↔action (horizontal, Text & action) | 4 | `spacing/1` |
| Gap content-row↔action-row (vertical, Text & longer action) | 12 | `spacing/3` |
| Action button — визуал | sm (40 px); в `Text only` / `Text & action` центрируется в 48-плашке (`FILL`) | `control-height/sm` (через инстанс) |
| Action button — **touch target** | **48** по высоте (добирает 4px padding сверху/снизу; плашка остаётся 48) | `control-height/md` |
| Close container — визуальный state-layer | **48×40** в `Text only` / `Text & action` (`FILL` + padding 4, центр); **48×48** в `Text & longer action` | — |
| Close — **touch target** | **48×48** всегда: в single-line зона добирает высоту за счёт 4px padding, плашка остаётся 48 | `size/xl` |
| Close icon (внутри) | 24 × 24 | `size/sm` (через ButtonIcon-инстанс) |
| Close state-layer padding | 8 | `spacing/2` |
| Radius плашки | 4 | `radius/1` |

### Цвета

| Элемент | Токен | Light | Dark |
|---|---|---|---|
| Background плашки | `Background/Inverted Primary` | Zinc/900 | Zinc/50 |
| Supporting text | `Text&Icon/Inverted W-B` | #FFFFFF | #09090B |
| Action label | `Text&Icon/Inverted W-B` (через Button Inverted) | #FFFFFF | #09090B |
| Close icon | `Text&Icon/Inverted W-B` | #FFFFFF | #09090B |

### Типографика

| Элемент | Стиль | Размер |
|---|---|---|
| Supporting text (все конфигурации) | `Base/Body 2` | Inter 14/20 Regular |
| Action label | `Base/Body 2 Medium` | Inter 14/20 Medium |

> **Supporting text — единый стиль `Base/Body 2` (14/20) для всех конфигураций (правило с 2026-12-06).** Тип текста НЕ меняется по числу строк — одна строка, две строки, longer action используют один `Base/Body 2`. Меняется только высота контейнера (хаг по контенту: single-line 48, две строки растут по тексту, longer action 100/104). Это соответствует **Material 3** (у снекбара M3 текст = Body Medium 14/20 для любого числа строк; адаптивного переключения типа по строкам у M3 нет).
>
> **Число строк — не параметр и не вариант (решение 2026-12-06).** Оси `# of lines` в компоненте больше нет. Высота считается по контенту (хаг + min-height 48), число строк — следствие длины текста и ширины экрана. Вызывающая сторона задаёт только `Configuration` (Text only / Text & action / Text & longer action) и `Show close affordance`. В Code Connect маппить `Configuration` + `Show close`.
>
> ⚠️ **Прежний адаптив (one-line `Base/Body 1` 16/24 → two-line `Base/Body 2`) отменён** — он давал скачок высоты при рантайм-пересчёте строк и пустоты от разницы высот шрифтов, а также был отступлением от M3 (см. §История, сверка с разработкой 2026-12-06).

---

## 5. State (default / pressed / hover)

**State-axis в variant-матрицу не добавляется.** Snackbar — temporary surface, pressed/hover у самой плашки нет (плашка не интерактивна — клики проходят сквозь).

Pressed/hover есть только у вложенных **Action button** и **Close icon** — оба инстансы Button-системы (Ghost Inverted), pressed обрабатывается на платформе:
- **iOS** — opacity 0.6 на нажатии (system).
- **Android** — Material ripple на нажатии (system, цвет `White Alpha/16`).
- **Web** — `:hover` + `:active` overlay через `Background/Inverted Hover/Pressed` (если будем поднимать в DS).

В Figma явный visual state не нужен — каждый Button-инстанс показывает свой Default-вид.

---

## 6. Elevation

Snackbar использует **`Elevation/Floating`** — единый shadow-стиль для floating elements (drop-shadow вокруг всего элемента, не направленный вверх/вниз).

В Dark theme `Elevation/Floating` рендерится без тени (тени на тёмном фоне нечитаемы) — отделение от фона достигается через `Background/Inverted Primary` ≠ `Background/Primary` (инвертированная поверхность сама создаёт контраст).

---

## 7. Анимация и время показа

Параметры **не зашиты в Figma** — это runtime-фича, фиксируется на стороне платформы:

| Параметр | Рекомендация |
|---|---|
| Slide-up duration | 250 мс ease-out |
| Auto-dismiss (без action) | 4 с |
| Auto-dismiss (с action) | 6 с (даём время дотянуться) |
| Pause при наведении / VoiceOver | да |
| Слов больше N → action только Close | не делаем — длинные сообщения = `Text & longer action` Configuration |

---

## 8. A11y

- **Роль:** `role="status"` для информационных снэков, `role="alert"` — для ошибок (читается сразу VoiceOver / TalkBack).
- **aria-live:** `polite` (status) / `assertive` (alert).
- **Auto-dismiss:** при `prefers-reduced-motion: reduce` — anim упрощается до fade; auto-dismiss таймер удлиняется в 1.5×.
- **Action label:** имя действия описывает результат, не процесс: «Отменить», «Открыть», не «Нажмите чтобы отменить».
- **Close icon / Action button:** `aria-label="Закрыть"` для крестика. **touch target 48×48 — это тап-зона, не визуальный бокс.** В `Text only` / `Text & action` визуальный state-layer контрола = 48×40 (padding 4 + `FILL`), но тап-зона добирает до 48×48 за счёт 4px padding сверху/снизу (hit-slop внутри плашки; плашка остаётся 48). В `Text & longer action` визуал уже 48×48. Иконка 24×24 + state-layer padding 8dp. Соответствует Material touch target.
- **Контраст:** `Text&Icon/Inverted W-B` (#FFFFFF) на `Background/Inverted Primary` (Zinc/900) = ≥ 17:1 (Light), WCAG AAA.

---

## 9. Использование

| Кейс | Применять |
|---|---|
| Подтверждение действия («Сохранено», «Скопировано») | **Snackbar Text only** |
| Подтверждение с возможностью undo | **Snackbar Text & action**, action = «Отменить» |
| Ошибка с retry | **Snackbar Text & action**, action = «Повторить» |
| Длинное системное сообщение | **Snackbar Text & longer action** |
| Критичная блокирующая ошибка | **Dialog** или **Alert**, не Snackbar |
| Persistent уведомление | **Alert** (inline-блок в потоке), не Snackbar |

**Snackbar не использовать** для:
- Запроса подтверждения (Confirm / Discard) — это Dialog.
- Длительных индикаторов прогресса — это Toast/Progress.
- Промо / маркетинговых сообщений — отдельный Banner-паттерн.

---

## 10. Аудит покрытия токенами

| Категория | Покрытие |
|---|---|
| 🎨 Color (fills) | **100%** |
| 🔤 Typography | **100%** (`Base/Body 2` supporting-text — все конфигурации; `Base/Body 2 Medium` action) |
| 🌑 Elevation | **100%** (`Elevation/Floating`) |
| 🔲 Spacing / Radius | **100%** (`spacing/*`, `radius/1`, `control-height/*`, `size/sm`, `size/xl`) |
| **Overall** | **100%** |

---

## 11. Связанные документы

- [button-spec.md](./button-spec.md) — Button sm Ghost Inverted (Action button внутри)
- [elevation-spec.md](./elevation-spec.md) — `Elevation/Floating`
- [COLOR-PALETTE.md](./COLOR-PALETTE.md) — `Background/Inverted Primary`, `Text&Icon/Inverted W-B`
- [TYPOGRAPHY.md](./TYPOGRAPHY.md) — `Base/Body 2`, `Base/Body 2 Medium`
- [alert-spec.md](./alert-spec.md) — соседний паттерн для inline-сообщений (persistent)
- [dialog-spec.md](./dialog-spec.md) — блокирующие сообщения с подтверждением

---

## 12. История миграций

**2026-12-08 — вопросы разработки LAA-4767 (высоты + тап-зоны), спека уточнена.** (1) Устаревшая строка в §Типографика «one line 48 / two lines 68 / longer action 112» заменена на модель после схлопывания оси: single-line 48, две строки растут по контенту, longer action 100/104 (разработка верно заметила, что 68/112 — легаси до 10→6). (2) Разведены **визуальный бокс vs touch target** крестика и action-кнопки: после перехода контролов на `FILL` + padding 4 визуальный state-layer в `Text only`/`Text & action` = 48×40, а **тап-зона = 48×48** (добирает 4px padding сверху/снизу, плашка остаётся 48); в `Text & longer action` визуал уже 48×48. То же для Action button sm. §Размеры / §Доступность. Код/Figma не меняются — hit-slop реализуется на платформе; Figma-визуал 40 корректен.

**2026-12-06 — убрана ось `# of lines`, модель приведена к Material 3 (10 → 6 вариантов).** После включения хага выяснилось, что `One line` / `Two lines` — не варианты, а длина текста (бокс растёт сам). Ось избыточна. Удалены 4 one-line варианта (дубли two-line под хагом), 6 оставшихся переименованы (оси `Configuration` × `Show close affordance`). Единый `min-height = 48` на всех. Чтобы single-line с action/close был ровно 48 (как в M3-референсе), а не 48 + высота контрола: vertical padding `Text only`/`Text & action` снижен 12→**4** (`spacing/1`), Action button и Close affordance → `layoutSizingVertical = FILL` (центрируются, не раздувают высоту). `Text & longer action` — вертикальный стек, текст сверху (pT 12), action-строка снизу-справа (pB 12), gap 12. Выверено: single-line = 48; длинный текст растит плашку (48→148 с action), минимумы держатся. Соответствует присланному M3-референсу (single-line 48 ±action; longer-action выше). Требует ручного re-publish UI-Kit + Android/iOS: `# of lines` из API/Code Connect убрать, высоту считать по контенту.

**2026-12-06 — высота: хаг под контент + min-height вместо жёсткой фикс-высоты (вопрос разработки).** Разработка: «бокс не делается больше под контент». Инспекция Figma-мастера `Snackbar` `4326:440`: все 10 вариантов собраны с жёсткой высотой (корень `primary/counterAxisSizingMode = FIXED`, supporting-text `textAutoResize = NONE`, высота прибита к 48/68/112) — бокс не рос при длинном тексте, контент обрезался. Это дрейф от спеки (спека всегда говорила `min-h` = **минимальная**). Фикс по всем 10 вариантам: supporting-text `textAutoResize = HEIGHT` (ширина `FILL`); контейнеры хагают высоту (VERTICAL-корни `primaryAxisSizingMode = AUTO`; HORIZONTAL-корни `counterAxisSizingMode = AUTO`; content-фреймы longer-action хагают); на корни выставлен `minHeight` = 48 / 68 / 112 по варианту. Проверено ростом: длинный текст даёт 48→104 / 68→160 / 112→152, минимумы держатся. Типографика не затрагивалась. Требует ручного re-publish UI-Kit + Android/iOS: высоты трактовать как min-height, высоту контейнера считать по контенту.

**2026-12-06 — supporting-text: отменён адаптив по строкам, единый `Base/Body 2` (вопрос разработки + сверка с M3).** Разработка указала на проблемы адаптива (one-line `Base/Body 1` 16/24 → two-line `Base/Body 2` 14/20): скачок высоты снекбара при рантайм-пересчёте числа строк и пустоты от разницы высот шрифтов. Сверка с **Material 3**: у M3-снекбара текст = **Body Medium 14/20 для любого числа строк**, адаптивного переключения типа нет — то есть наш one-line `Base/Body 1` (16/24) был **отступлением от M3**, закодированным на аудите 2026-05-12 («Figma верна») без сверки с первоисточником. **Новый канон: supporting-text = `Base/Body 2` (14/20) для всех конфигураций** (one line / two lines / longer action); `# of lines` влияет только на высоту контейнера. Это возврат к M3. §3 / §Типографика / §L98. Требует: правка Figma-мастера (`Snackbar` `4326:440`, one-line варианты: supporting-text `Base/Body 1` → `Base/Body 2`) + ручной re-publish UI-Kit + Android/iOS убирают авто-переключение.

**2026-06-14 — QA-reconciliation: 5 drift-вопросов Android (LAA-3773), снято по Figma-инспекции.**

Спека дополнена по результатам инспекции нод `4326:441`, `4326:465`, `4326:476`:

1. **Типографика supporting-text — адаптивная.** One-line = `Base/Body 1` (16/24); Two-line / longer action = `Base/Body 2` (14/20). Drift произошёл после аудита 2026-05-12 без обновления changelog'а. Figma верна, спека исправлена.
2. **Close container = 48×48** (`size/xl`), icon 24×24 внутри, state-layer padding `spacing/2` (8). В спеке было только `24×24` про иконку.
3. **TextLongerAction: close affordance живёт в нижней action-строке** справа от action button, а не рядом с текстом. Добавлено в §2 и §3.
4. **TextLongerAction: вертикальный gap content-row↔action-row = 12dp** (`spacing/3`). Добавлено в §4.
5. **Padding right = 0 при наличии action/close**; 16 только для text-only. Trailing-компонент сам задаёт правый край.

**2026-05-12 — аудит готовности (component-spec-check), 20 правок в Figma + новая спека.**

### Figma (20 правок)

- **2 text styles** на нодах `Supporting text`: `M3/body/medium` (Roboto 14/20 Regular) → **`Base/Body 2`** (Inter 14/20 Regular). Остальные 8 вариантов уже были на canonical (видимо, ранее частично мигрированы — массовая зачистка завершила).
- **2 fills** на нодах `Supporting text`: `Schemes/Inverse On Surface` → **`Text&Icon/Inverted W-B`**. Остальные 8 — уже canonical.
- **6 fills** на `Vector` нодах внутри Action button: **`Brand Color/Bazaraki` → `Text&Icon/Inverted W-B`**. Это была случайная брендовая привязка в action-кнопке (icon-tint), которая в любой brand-сборке кроме Bazaraki давала бы неверный цвет.
- **10 effect styles** на root-вариантах: `M3/Elevation Light/3` → **`Elevation/Floating`** (canonical). Floating выбран потому, что snackbar плавает над контентом с отступами от краёв, а не примагничен к viewport-edge.

### Decisions, зафиксированные в спеке

- **State axis (default / pressed) — не вводим.** Плашка snackbar не интерактивна, pressed есть только у внутренних Button / Close, обрабатывается на платформе (iOS opacity / Android ripple).
- **Sticky vs Floating** → **Floating**. Snackbar плавает с margin от краёв, не uphardcode к bottom-edge.
- **«Text & longer action»** — отдельный Configuration с вертикальным layout'ом (action на новой строке), не просто wrap длинного текста.
- **Анимация / время показа** — runtime-параметры, не зашиты в Figma. Рекомендации (4 с / 6 с с action, slide-up 250 мс) зафиксированы в §7.
- **Radius `radius/1` (4) на плашке + `radius/control/control-lg` (12) на Button внутри** — это разные элементы, не миксинг. Плашка остаётся на `radius/1` (Material-style flat snackbar).

Snackbar → ✅ готов к разработке.
