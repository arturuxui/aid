# Маппинг стилей Copy_New-Driver-DEV → Driver

- **Статус:** черновик, 2026-12-21. В Figma по нему ничего не менялось.
- **Макеты:** [Copy_New-Driver-DEV](https://www.figma.com/design/XddnBR2XdC4l5HX7pPzTxF/), ключ файла `XddnBR2XdC4l5HX7pPzTxF`. Если появится файл с таким же именем, сверять по ключу.
- **Библиотека-цель:** «🚕 AID Driver Tokens & Styles», `ouP1hUC4YjVRpfgdvzy3FA`.
- **Страницы:** Order `6173:15163`, Order History `6781:35511`, Registration / Part 1 `6947:74297`, Registration / Part 2 `8895:92229`.

## Как читать

| Метка | Что значит |
|---|---|
| ✅ | Дневное значение совпадает с токеном Driver, назначение то же |
| 🟡 | Токен предложен, но значение или роль немного отличается. Нужно подтверждение |
| ❓ | Точной замены нет, решает arturuxui (§7) |
| ⛔ | Не трогаем: иллюстрации, логотипы, чужой интерфейс |

- `[…]` – стиль, `{…}` – переменная, `#hex/NN` – цвет и непрозрачность в процентах.
- Колонки **O / H / R1 / R2** – число мест на страницах Order, Order History, Registration Part 1 и Part 2.
- «Фрейм» – FRAME, COMPONENT, INSTANCE. «Фигура» – вектор, прямоугольник, эллипс, линия.
- Узел – один пример. Id вложенного слоя укорочен до последней части, прямой ссылкой он может не открыться.

## 0. Правила замены

1. **Смотреть на значение, а не только на имя.** Старые `Bodies / Body 2` и `Subtitles/Subtitle 2` называются как стили Driver, но это другие стили (§2).
2. **Тип слоя решает выбор токена.** Текст – `Texts/*`, иконка – только `Icons/*`, обводка – `Strokes/*`, фон фрейма – `Bg/*` или `Buttons/*`.
3. **Учитывать область токена в Figma.** `Bg/Primary`, `Bg/Actions` и `Buttons/Floating` предназначены только для фреймов, `Fields/*` – не для обводок.
4. **Проверять ночь.** Сверены только дневные значения. Токены `… Inverted` ночью меняются, `… Light Ind` и `… Dark Ind` – нет.
5. **Компоненты из библиотек править в самих компонентах.** Внутри них около 60 % старых стилей в Registration Part 1 и около половины в Order History.

## 1. Цвета: старые стили

### 1.1. Текст

| Было | Значение | Стало | | O | H | R1 | R2 | Узел |
|---|---|---|---|---|---|---|---|---|
| [Texts day/primary 1] | #000000/87 | Texts/Primary | ✅ | 6 | 138 | 888 | 181 | `8248:113512` |
| [Texts day/primary 2] | #ffffff | Texts/Primary Inverted | 🟡 | – | 10 | 85 | 52 | `935:1288` |
| [Texts day/primary light ind.] | #ffffff | Texts/Primary Light Ind | ✅ | 5 | 20 | 59 | 13 | `7581:65803` |
| [Texts day/primary ind. night] | #ffffff | Texts/Primary Light Ind | ✅ | – | 9 | – | – | `6916:45923` |
| [Texts ind./primary night] | #ffffff | Texts/Primary Light Ind | ✅ | – | – | 1 | 46 | `8895:92415` |
| [Texts day/secondary 1] | #000000/54 | Texts/Secondary | ✅ | – | 105 | 42 | 7 | `8248:113610` |
| [Texts day/secondary ind. day] | #000000/54 | Texts/Secondary Dark Ind | ✅ | – | 15 | – | – | `4143:13` |
| [Texts day/tertiary] | #000000/38 | Texts/Tertiary | ✅ | – | 35 | – | – | `6916:45957` |
| [Texts day/disabled] | #000000/26 | Texts/Disabled | ✅ | – | 15 | 4 | 3 | `6916:45943` |
| [Texts day/warning] | #d62347 | Texts/Warning | ✅ | – | – | 2 | 1 | `10011:94422` |
| Стиль не найден | #ffffff/70 | Texts/Secondary Light Ind | 🟡 | 2 | – | 1 | 1 | `9645:6180` |

`primary 2` стоит на тёмных кнопках. `Buttons/Primary` ночью светлеет, поэтому и текст должен меняться: `Primary Inverted`. Если фон ночью остаётся тёмным, нужен `Primary Light Ind`.

### 1.2. Иконки

| Было | Значение | Стало | | O | H | R1 | R2 | Узел |
|---|---|---|---|---|---|---|---|---|
| [Icons day/primary 1] | #2d2c2e | Icons/Primary | ✅ | 9 | 45 | 13 | 21 | `1364:29` |
| [Icons day/primary 2] | #ffffff | Icons/Primary Inverted; на стрелке водителя ⛔ (§6) | 🟡 | 20 | 10 | 1 | 3 | `10285:22` |
| [Icons day/primary light ind.] | #ffffff | Icons/Primary Light Ind | ✅ | 7 | 25 | 21 | 101 | `1436:44` |
| [Icons day/primary ind. night] | #ffffff | Icons/Primary Light Ind | ✅ | – | 10 | – | – | `1364:46` |
| [Icons day/primary dark ind.] | #2d2c2e | Icons/Primary Dark Ind | ✅ | 2 | – | – | – | `12081:7595` |
| [Icons day/secondary 1] | #000000/54 | Icons/Secondary | ✅ | – | 5 | – | – | `1436:35` |
| [Icons day/secondary 2] | #ffffff | Icons/Secondary Inverted | ✅ | – | 32 | – | – | `1364:54` |
| [Icons day/secondary ind. day] | #000000/54 | Icons/Secondary Dark Ind | ✅ | – | 15 | – | – | `1436:44` |
| [Icons day/secondary light ind.] | #ffffff/50 | Icons/Secondary Light Ind | ✅ | 2 | – | 1 | 1 | `2018:4` |
| [Icons day/informative] | #000000/38 | Icons/Informative | ✅ | – | 35 | 6 | 7 | `732:930` |
| [Icons day/inactive] | #000000/26 | Icons/Inactive | ✅ | – | – | 4 | – | `1364:36` |
| [Icons day/accent] | #8526ff | Icons/Accent | ✅ | – | 28 | – | – | `6916:45922` |
| [Icons day/positive] | #23ad58 | Icons/Positive | ✅ | 2 | 15 | – | 6 | `1398:1392` |
| [Icons day/warning] | #d62347 | Icons/Warning | ✅ | 1 | – | 2 | 3 | `1398:1392` |
| [Icons day/special] | #005aff | Icons/Special | ✅ | 1 | – | – | – | `1398:1392` |
| [Texts day/primary 1] на фигуре | #000000/87 | Icons/Primary (#2d2c2e) | 🟡 | – | – | 6 | – | `19315:2727` |
| [Strokes day/informative light ind.] как заливка | #ffffff/16 | Icons/Inactive Light Ind | 🟡 | 1 | – | – | – | `0:651` |

### 1.3. Фоны и кнопки

| Было | Значение | Стало | | O | H | R1 | R2 | Узел |
|---|---|---|---|---|---|---|---|---|
| [Bg day/primary] – фрейм | #ffffff | Bg/Primary | ✅ | – | 43 | 53 | 66 | `8248:113604` |
| [Bg day/primary] – фигура | #ffffff | Фон строки, область токена – только фрейм | ❓ 1 | 6 | – | 26 | – | `8248:113609` |
| [White / 900] – фрейм | #ffffff | Bg/Primary | ✅ | – | 5 | – | – | `6916:45891` |
| [Bg day/secondary] | #f5f5f5 | Bg/Secondary | ✅ | – | 13 | – | – | `6916:45918` |
| [Bg day/actions] | #2d2c2e | Bg/Actions | ✅ | 1 | 10 | 5 | – | `6916:45889` |
| [Buttons day/primary] | #2d2c2e | Buttons/Primary | ✅ | – | 20 | 88 | 53 | `8248:113519` |
| [Buttons day/secondary] | #ebedf0 | Buttons/Secondary | ✅ | – | – | 42 | 15 | `8248:113520` |
| [Buttons day/disabled] | #f5f5f5 | Buttons/Disabled | ✅ | – | – | 4 | 3 | `8248:113605` |
| [Buttons day/fab] – фрейм | #ffffff | Buttons/Floating | ✅ | 3 | 20 | 10 | 14 | `11031:652` |
| [Buttons day/fab] – фигура | #ffffff | Buttons/Floating, область токена – только фрейм | ❓ 1 | 7 | 35 | 7 | 27 | `11036:35` |

### 1.4. Обводки

| Было | Значение | Стало | | O | H | R1 | R2 | Узел |
|---|---|---|---|---|---|---|---|---|
| [Strokes day/informative] | #ebedf0 | Strokes/Informative | ✅ | – | 55 | 2 | – | `6916:45951` |
| [Buttons day/positive] | #23ad58 | Strokes/Positive | ✅ | – | 15 | – | – | `6916:46006` |
| [Fields day/primary 1] | #2d2c2e | Strokes/Primary | ✅ | – | – | 12 | 6 | `7628:32325` |
| [Fields day/secondary 1] | #000000/38 | Strokes/Secondary | ✅ | – | – | 3 | 7 | `8895:95824` |
| [Fields day/warning] | #d62347 | Strokes/Warning | ✅ | 3 | – | 1 | 1 | `10011:94418` |

У `Strokes/Primary`, `Secondary` и `Warning` те же дневные и ночные значения, что у одноимённых `Fields/*`, но они предназначены для обводок.

### 1.5. Пастельные цвета и градиент

Все на Order History, по 5 мест. Три имени в Driver другие, сопоставлены по значению.

| Было | Значение | Стало | | Слой |
|---|---|---|---|---|
| [Pastels day/Plum] | #e1d5f0 | Pastels/Plum | ✅ | фрейм |
| [Pastels day/Skin] | #f0d4c5 | Pastels/**Sand** | ✅ | фрейм |
| [Pastel/Nebula] | #cde6da | Pastels/Nebula | ✅ | фрейм |
| [Pastels day/Sign] | #6997cc | Pastels/**Cobalt** | ❓ 2 | фигура в иконке |
| [Pastels day/Ghost] | #c3d9eb | Pastels/**Mist** | ❓ 2 | фигура в иконке |
| [Pastels day/Corn] | #e8bb53 | Pastels/Corn | ❓ 2 | фигура в иконке |
| [Pastels day/Peach] | #f0a869 | Pastels/Peach | ❓ 2 | фигура в иконке |
| [Pastels day/Turquoise] | #659ba8 | Pastels/Turquoise | ❓ 2 | фигура в иконке |
| [Pastels day/Nebula] | #cde6da | Pastels/Nebula | ❓ 2 | фигура в иконке |
| Стиль не найден | #7000ff → #63ded7 | Gradients/Motivation | ✅ | фигура |

### 1.6. Локальные и чужие переменные

| Было | Значение | Стало | | O | H | R1 | R2 | Узел |
|---|---|---|---|---|---|---|---|---|
| {Color: Buttons/secondary} – заливка | #ebedf0 | Buttons/Secondary | ✅ | 12 | 40 | – | – | `6173:16970` |
| {Color: Buttons/secondary} – обводка | #ebedf0 | Buttons/Secondary | ✅ | – | 40 | – | – | `6916:45907` |
| {Color: Buttons/disabled} | #f5f5f5 | Buttons/Disabled | ✅ | – | – | 13 | – | `7706:40793` |
| {Color: Bg/primary} | #ffffff | Bg/Primary | ✅ | – | – | 2 | – | `7875:79762` |
| {Color: Bg/secondary} | #f5f5f5 | Bg/Secondary | ✅ | 1 | – | 2 | – | `7961:58884` |
| {Color: Texts/secondary} | #000000/54 | Texts/Secondary | ✅ | – | – | 1 | 2 | `8895:93120` |
| {Color: Icons/warning} | #d62347 | Icons/Warning | ✅ | – | – | 1 | – | `1436:44` |
| {Color: Strokes/secondary} | #000000/38 | Strokes/Secondary | ✅ | – | – | – | 2 | `8895:93119` |
| {Color: tx-accent/purple/alt} – текст | #9022e5 | Texts/Accent (#8526ff) | 🟡 | 4 | – | – | – | `7475:32670` |
| {Color: tx-accent/purple/alt} – иконка | #9022e5 | Icons/Accent (#8526ff) | 🟡 | 4 | – | – | – | `1436:34` |
| {Theme: …} – экран входа WB ID | разные | Не менять | ⛔ | – | – | 53 | – | `7072:39600` |

## 2. Шрифты

### 2.1. Старые стили

| Было | Значение | Стало | | O | H | R1 | R2 | Узел |
|---|---|---|---|---|---|---|---|---|
| **[Bodies / Body 2]** | Regular 14/16 | **Bodies/Body 3** | ✅ | – | 107 | 14 | 14 | `6112:22` |
| [Bodies / Body 1] | Regular 18/24 | Bodies/Body 1 | ✅ | 11 | 37 | 533 | 84 | `1465:358` |
| [Bodies / Body 1], вручную Bold | Bold 18/24 | Subtitles/Subtitle 1 Bold | ✅ | – | – | 1 | – | `1465:358` |
| [Subtitles / Subtitle 1] | Medium 18/24 | Subtitles/Subtitle 1 | ✅ | – | 70 | 18 | 98 | `6916:45900` |
| [Subtitles/Subtitle 2], чужой, ключ `aaa1fc48…` | 14/16 | Subtitles/Subtitle 2 | 🟡 | – | 102 | 3 | – | `199:410` |
| [Headlines / Headline 1] | Medium 44/56 | Headlines/Headline 1 | ✅ | – | 5 | – | – | `6916:45966` |
| [Headlines / Headline 4] | Medium 30/36 | Headlines/Headline 4 | ✅ | 4 | 5 | – | – | `6916:45968` |
| [Headlines / Headline 6] | Medium 22/28 | Headlines/Headline 6 | ✅ | 14 | 45 | 1 | 3 | `9645:4924` |

- **`Bodies / Body 2` нельзя менять по имени:** `Bodies/Body 2` в Driver – 16/20, текст станет крупнее.
- **`Subtitle 2`:** имя совпадает со стилем Driver, искать нужно по ключу. Начертание из чужого стиля прочитать не удалось.

### 2.2. Без стиля (Roboto)

| Было | Стало | | O | H | R1 | R2 | Узел |
|---|---|---|---|---|---|---|---|
| Medium 18/24 | Subtitles/Subtitle 1 | ✅ | 8 | – | 270 | 43 | `1465:358` |
| Regular 14/16 | Bodies/Body 3 | ✅ | – | – | 86 | 6 | `8248:113610` |
| Regular 18/24 | Bodies/Body 1 | ✅ | – | – | 45 | 11 | `0:740` |
| Medium 16/20 | Bodies/Body 2 Medium | ✅ | 66 | – | – | – | `6173:16581` |
| Medium 22/28 | Headlines/Headline 6 | ✅ | – | 5 | 29 | – | `1144:115` |
| Medium 16/24 | Bodies/Body 2 Tall | ✅ | – | – | – | 26 | `935:1279` |
| Medium 14/16 | Subtitles/Subtitle 2 | ✅ | – | – | 19 | – | `7273:2508` |
| Bold 18/24 | Subtitles/Subtitle 1 Bold | ✅ | – | – | – | 4 | `1169:1` |
| Regular 16/20, межбуквенный 0 | Bodies/Body 2 (0,15) | 🟡 | 21 | – | 2 | – | `6173:17315` |
| Medium 20/24 | Titles/Title 1 Tall (Bold) или Title 1 (SemiBold 20/22) | ❓ 3 | – | – | 4 | 34 | `8895:92456` |
| Bold 16/20 | Bodies/Body 2 Medium | ❓ 3 | 21 | – | – | – | `6173:17315` |
| Italic 16/20 и 16/18 | Курсива в Driver нет | ❓ 3 | 22 | – | – | – | `6512:18885` |
| SemiBold 56/56 | Нет; ближе Titles/Title Price, Medium 62/60 | ❓ 3 | 13 | 2 | – | – | `6900:42052` |
| SemiBold 22/28 | Headlines/Headline 6 (Medium) | ❓ 3 | 9 | 4 | – | – | `6916:46083` |
| Medium 44/48 | Headlines/Headline 1 (44/56) | ❓ 3 | – | 4 | – | – | `6916:46081` |
| Bold 24/24 | Titles/Title Large (Medium) | ❓ 3 | – | 4 | – | – | `6918:55147` |
| Bold 26/30 | Нет | ❓ 3 | 8 | – | – | – | `6250:19999` |
| ExtraBold 18/24 | Subtitles/Subtitle 1 Bold | ❓ 3 | 4 | – | – | – | `7800:49296` |
| Medium 45/60 («АБ») | Не разобрано | ❓ 3 | 12 | – | – | – | `1143:1652` |

## 3. Цвета без токена

| Было | Где | Стало | | O | H | R1 | R2 | Узел |
|---|---|---|---|---|---|---|---|---|
| #ffffff – фрейм | В основном фон экрана | Bg/Primary | ✅ | – | 5 | 5 | 51 | `8895:92418` |
| #f2e9ff – фрейм | Ответ пользователя в чате | Bg/Accent Secondary (#8526ff/10) | 🟡 | – | – | 19 | – | `8248:113505` |
| #8526ff – фигура | Иконка | Icons/Accent | ✅ | 9 | – | – | – | `12081:7596` |
| #000000 – линия | Курсор или черта в поле ввода | Strokes/Primary (#2d2c2e) | 🟡 | – | – | 12 | 10 | `7628:31916` |
| #000000 – текст | Описание сервиса | Texts/Primary (/87) | 🟡 | – | – | 11 | – | `7380:34392` |
| #ffffff → #ffffff/0 | Затухание у «раскрыть» | Gradients/Bottom, проверить направление | 🟡 | – | – | 2 | – | `8443:107270` |
| #000000 – фрейм | Экран съёмки и просмотра фото | Чёрного фона в Driver нет | ❓ 4 | – | – | 24 | 9 | `8979:16983` |
| #a12222 – фрейм | Фон экрана селфи | Нет | ❓ 4 | – | – | 10 | 2 | `8979:17016` |
| #ffffff/80 – фрейм | Кнопка «Переснять» 32×32 | Нет | ❓ 4 | – | – | 10 | – | `7704:40399` |
| #e1d5f0/50 – фрейм | Бейдж в Balance | Pastels/Plum, непрозрачность 50 % | ❓ 4 | 5 | – | – | – | `7475:33970` |
| #c4a7ff → #ffffff – фрейм | Экран Welcome / Benefits | Нет | ❓ 4 | – | – | 2 | – | `7875:79590` |

## 4. Тени и эффекты

| Было | Значение | Стало | | O | H | R1 | R2 | Узел |
|---|---|---|---|---|---|---|---|---|
| [Shadow 1] | совпадает | Shadows/Shadow 1 | ✅ | 9 | – | – | – | `7800:48260` |
| [Shadow 2] | совпадает | Shadows/Shadow 2 | ✅ | 3 | 5 | – | 2 | `5814:2587` |
| [Shadow 3] | совпадает | Shadows/Shadow 3 | ✅ | 6 | 25 | 5 | 24 | `6916:45884` |
| [Shadow 4] | совпадает | Shadows/Shadow 4 | ✅ | – | 10 | – | – | `6916:46050` |
| [Shadow 6] | совпадает | Shadows/Shadow 6 | ✅ | 2 | 20 | – | 2 | `6916:45890` |
| Стиль не найден | = Shadow 7 | Shadows/Shadow 7 | ✅ | – | 5 | 1 | – | `6916:45889` |
| [Up / 1] | 0,0 r12 /12 | Shadows/Shadow 2 (0,2 r12 /12) | ❓ 5 | 203 | 2 | – | – | `7793:29942` |
| [Elevation 12] | 0,7 r8 + 0,5 r22 + 0,12 r17 | Shadows/Shadow 7 или Shadow 6 | ❓ 5 | 49 | – | – | – | `6173:17680` |
| Без стиля | 2,2 r4 /20 | Нет | ❓ 5 | – | – | 19 | 5 | `7113:47317` |
| Без стиля | 2,2 r8 /32 | Нет | ❓ 5 | 12 | – | – | – | `7740:48407` |
| Без стиля | 0,1 r20 /12 + 0,0 r10 /15 | Нет | ❓ 5 | 4 | – | – | – | `6181:31659` |
| Без стиля | 0,-5 r12 /12 | Нет | ❓ 5 | – | – | – | 3 | `8895:92418` |
| Без стиля | Размытие фона r8 и r20 | Стилей размытия в Driver нет | ❓ 5 | 24 | – | 15 | 3 | `7800:48258` |

## 5. Радиусы и отступы

Привязка меняет только источник значения, если число есть в шкале.

| Что | Есть в Driver |
|---|---|
| Радиусы | `radius-flat` (0), `radius-` 2, 4, 6, 8, 10, 12, 16, 20, 24, 28, 32, `radius-pill` |
| Отступы | `space-` 0, 2, 4, 6, 8, 10, 12, 16, 20, 24, 28, 32, 36, 40, 48, 52, 64, 80 |

**Без привязки сейчас:**

| | O | H | R1 | R2 |
|---|---|---|---|---|
| Радиусы | 2 592 | 462 | 1 925 | 872 |
| Отступы | 2 086 | 1 244 | 4 862 | 1 952 |

**Чужие переменные, Registration Part 1.** Все ✅.

| Было | Стало |
|---|---|
| {Spacing: SPx0 / SPx1 / SPx1,5 / SPx2 / SPx3 / SPx4} | `space-0` / `space-4` / `space-6` / `space-8` / `space-12` / `space-16` |
| {Отступы: SPx2 / SPx4} | `space-8` / `space-16` |
| {Corner Radius: CRx3 / CRx4 / CRx5} | `radius-12` / `radius-16` / `radius-20` |
| {Скругления: BRx5} | `radius-20` |

**Радиусы не из шкалы**

| Значение | Предложение | | O | H | R1 | R2 |
|---|---|---|---|---|---|---|
| 60 | `radius-pill`, если форма круглая | ❓ 6 | 200 | 22 | – | – |
| 40 | `radius-pill`, если форма круглая | ❓ 6 | 7 | – | 56 | 247 |
| 26 | `radius-pill`, если форма круглая | ❓ 6 | 131 | 14 | – | – |
| 13 | `radius-12` или `radius-pill` | ❓ 6 | 589 | 43 | 3 | 12 |
| 11 | `radius-10` или `radius-12` | ❓ 6 | 83 | 2 | 1 | 3 |
| 9 | `radius-8` или `radius-10` | ❓ 6 | – | – | 11 | – |
| 1 | Нет | ❓ 6 | 51 | – | – | – |

**Отступы не из шкалы**

| Значение | Предложение | | O | H | R1 | R2 |
|---|---|---|---|---|---|---|
| 1 | Нет; почти всё – слой `Content` в компоненте | ❓ 6 | 1 206 | 101 | 42 | 24 |
| 7 | `space-6` или `space-8` | ❓ 6 | 169 | 4 | – | 6 |
| 3 | `space-2` или `space-4` | ❓ 6 | 166 | 9 | 3 | 6 |
| 14 | `space-12` или `space-16` | ❓ 6 | 60 | 25 | 103 | 66 |
| 43 | Нет; слой `Motivation` | ❓ 6 | 90 | – | – | – |
| 18 | `space-16` или `space-20` | ❓ 6 | 3 | 1 | 9 | 46 |
| 9 | `space-8` или `space-10` | ❓ 6 | 8 | – | 30 | 14 |
| Отрицательные: −4, −16, −26 | Наложение слоёв, не привязывать | ⛔ | 35 | – | 10 | 46 |

Более редкие значения в таблицы не вошли.

## 6. Не трогаем

- **Стрелка водителя:** градиенты `#0bb04d…`, `#13814e…`, `#016844…`, красные и фиолетовые варианты, белая обводка. Их заменит компонент Driver Arrow.
- **Маршрут на карте:** градиент пробок `#23ad58 → #ffd25e → #ee4869`, серая линия `#838383`.
- **Иллюстрации:** звезда `#f2ab14`, `#ffd34e`; рамки камеры `#d8d9dd/40`; флаги языков; заглушка «Временная Заглушка».
- **Логотипы:** ФНС, Такси, Google.
- **Чужой интерфейс:** вход WB ID (`{Theme: …}`, Google Sans, ALS Hauss), системные окна Android (`[android-text-styles/…]`, `#1b1c17`, `#575757`).
- **Служебное:** статус-бары, клавиатуры, карта, стрелки и подписи между экранами.

## 7. Нужно решить

| № | Вопрос | Предложение | Решение |
|---|---|---|---|
| 1 | Фон лежит на фигуре, а `Bg/Primary` и `Buttons/Floating` – только для фреймов. Что делать? | Перенести фон на родительский фрейм; в библиотечных компонентах – в самом компоненте | |
| 2 | Пастельные цвета внутри иконок: оставить `Pastels/*` или искать пару в `Icons/*`? | `Pastels/Cobalt` → `Icons/Option Special`, значения те же. Для остальных пары нет, оставить до решения | |
| 3 | Шрифты без точной пары (§2.2): взять ближайший стиль или завести новый? | Ближайший там, где он указан; 56/56, 26/30 и курсив – к дизайнеру | |
| 4 | Фоны без токена (§3): камера, селфи, «Переснять», бейдж, Welcome | Оставить как есть до решения по токенам | |
| 5 | Тени без точной пары (§4). Главное – `Up / 1`, 205 мест | `Up / 1` → `Shadow 2`: тень сместится на 2 px вниз | |
| 6 | Радиусы и отступы не из шкалы (§5) | Круглое → `radius-pill`; остальное решать по компонентам, не общим правилом | |

## 8. Чего здесь нет

- Ночные значения старых стилей не проверялись.
- Из какой библиотеки старые стили, не установлено.
- Редкие значения без стиля не перечислены: меньше 4 мест на Order, одиночные на Registration.
- Цифры включают копии компонентов: одно место в компоненте может дать десятки мест на экранах.
- Остальные страницы файла не проверялись.

## История

- 2026-12-21 – первая версия: четыре страницы, решений по §7 нет.
