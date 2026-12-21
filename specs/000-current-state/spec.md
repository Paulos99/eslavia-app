# Feature Specification: Текущее состояние мини-приложения Эславия

**Feature Branch**: `cursor/speckit-graphify-724f`

**Created**: 2026-11-29

**Status**: Baseline. Это описание того, что уже есть в коде на дату выше. Это не задание на разработку и не обещание новых функций.

**Input**: Ретроспека репозитория `Paulos99/eslavia-app`. Сверен `main` на коммите `c96bf32` («Админка: модель Х-300К изменена»). Соседний репозиторий `https://github.com/Paulos99/eslavia` сверен по тем же файлам.

## User Scenarios & Testing

### User Story 1 - Каталог на странице (Priority: P1)

Приложение статическое: `index.html`, `styles.css`, `app.js`. Сборки, `package.json` и workflow CI нет. `app.js` загружает `./data/catalog.json` и фильтрует список по категории, размеру и строке поиска. В поиске латинские буквы, похожие на кириллические, сопоставляются с кириллицей. На карточке показана оптовая цена из поля `price`. В подвале ссылка на `https://t.me/eslavia_opt`. Формы заказа и оплаты в этом репозитории нет.

**Why this priority**: Другого экрана у приложения нет. Страница и есть каталог.

**Independent Test**: открыть корень репозитория и `https://paulos99.github.io/eslavia-app/`. В `data/catalog.json` 104 позиции, поле `count` равно 104.

**Acceptance Scenarios**:

1. **Given** открыта страница, **When** `app.js` прочитал `./data/catalog.json`, **Then** список фильтруется по категории, размеру и строке поиска.
2. **Given** в строке поиска латинская буква-двойник, **When** строка сравнивается с каталогом, **Then** она сопоставлена с кириллицей.
3. **Given** карточка модели, **When** показана цена, **Then** это оптовое поле `price`.
4. **Given** подвал страницы, **Then** ссылка ведёт на `https://t.me/eslavia_opt`. Формы заказа и оплаты нет.

---

### User Story 2 - Telegram и обычный браузер (Priority: P1)

Стартовый параметр берётся из `Telegram.WebApp.initDataUnsafe.start_param` или из query `tgWebAppStartParam`. Значение `startapp` с id модели открывает `#id`. Значение `cat-<index>` выбирает категорию.

**Why this priority**: Каталог открывают и из Telegram, и как обычную страницу.

**Independent Test**: пустой `initData` против запуска внутри Telegram.

**Acceptance Scenarios**:

1. **Given** `initData` пустой (страница вне Telegram), **Then** класса `in-tg` нет, тема светлая, ссылки открываются через `window.open`.
2. **Given** страница внутри Telegram, **Then** вызываются `ready` и `expand`, подхватываются цвета темы, есть haptic, ссылки идут через `openTelegramLink`.
3. **Given** стартовый параметр равен id модели, **Then** открывается `#id`.
4. **Given** стартовый параметр `cat-<index>`, **Then** выбрана категория с этим индексом.

---

### User Story 3 - Состав каталога (Priority: P1)

`data/catalog.json`: бренд «ЭСЛАВИЯ», канал `https://t.me/eslavia_opt`, минимальный заказ «от 5 000 ₽», размеры чётные с 42 по 72. Категории: Платья 46, Сарафаны 9, Пижамы 28, Сорочки 7, Халаты 10, Туники 4. Категории «Толстовки» нет. Позиций 104, поле `count` равно 104.

**Why this priority**: Эти цифры и есть содержимое витрины.

**Independent Test**: прочитать `data/catalog.json`.

**Acceptance Scenarios**:

1. **Given** текущий файл, **Then** в `items` 104 позиции и `count` равен 104.
2. **Given** те же данные, **Then** категорий шесть и «Толстовок» среди них нет.
3. **Given** поле `sizes`, **Then** это чётные числа от 42 до 72.

---

### Edge Cases

- HEAD `main` на момент сверки: `c96bf32`, сообщение «Админка: модель Х-300К изменена». Такой текст пишет Pipeline репозитория сайта, когда `APP_REPO` задан.
- У модели `h-300k` поле `post` в этом репозитории равно `https://t.me/eslavia_opt`, без номера сообщения. В `Paulos99/eslavia`, файл `public/app/data/catalog.json`, тот же id указывает на `https://t.me/eslavia_opt/344`. В `data/tg-posts.json` сайта у этой модели сообщения 344, 345 и 346. Остальные 103 id совпали. Поле `order` отличается только потому, что в него встроен URL поста.
- Git blob совпадают с копией `public/app` сайта: `index.html` `b5139113`, `styles.css` `a649d513`, `app.js` `fbc78935`. Blob каталога разные: приложение `a02c57ac`, сайт `35aea049`.
- В `data/products.json` сайта 107 товаров. Три модели без фото сюда не попадают, потому что сборщики требуют 3 фото: `mt-103-st`, `mt-103-kt`, `mt-103-bt` (категория «Толстовки»).
- README пишет «98 models». В `scripts/build_data.py` константа `EXPECTED = 98`. Скрипт читает `/workspace/eslavia-site` и `/workspace/eslavia-tg/state.json`. Этих путей в git нет.
- `scripts/sync_to_site.sh` по умолчанию кладёт копию в `/workspace/eslavia-site/public/app`. Репозиторий сайта называется `Paulos99/eslavia`, не `eslavia-site`. У сайта свой `scripts/build_data.py`: он нормализует краул в JSON, WebP и PDF. Это другой файл.
- Pipeline сайта всегда пишет `public/app` в репозитории сайта. Этот репозиторий он коммитит только если `APP_REPO` не пустой. В `tools/admin-api/index.py` сайта `APP_REPO` по умолчанию пустой. Workflow `.github/workflows/tg-queue.yml` задаёт `APP_REPO` пустой строкой и этим перекрывает запасное значение `Paulos99/eslavia-app` в `flush_tg_queue.py`. Коммиты в стиле админки в истории этого репозитория есть, значит часть сохранений сюда доходила. Номер сообщения у `h-300k` сюда не попал.
- `scripts/shots.py` и `tools/cover.py` используют локальный Chrome `/usr/bin/google-chrome` и пути `/workspace`. К рантайму страницы они не относятся. В `img/` 416 файлов.
- `.gitignore` игнорирует только `__pycache__`, `*.pyc` и `.DS_Store`. Тестов нет.
- Pages сайта публикует только артефакт `dist` через workflow. Этот репозиторий публикует всю ветку `main` с корня (GitHub Pages legacy). Новые папки становятся отдельными URL и не должны подменять `index.html`. Файл `.nojekyll` уже лежит в корне.

## Requirements

### Functional Requirements

- **FR-001**: Приложение состоит из `index.html`, `styles.css` и `app.js`. Сборки, `package.json` и workflow CI нет.
- **FR-002**: Страница читает `./data/catalog.json`. Сейчас 104 позиции, `count` 104, бренд «ЭСЛАВИЯ», канал `https://t.me/eslavia_opt`, минимальный заказ «от 5 000 ₽», размеры чётные с 42 по 72. Категории: Платья 46, Сарафаны 9, Пижамы 28, Сорочки 7, Халаты 10, Туники 4. «Толстовок» нет.
- **FR-003**: Цена на карточке берётся из оптового поля `price`.
- **FR-004**: Фильтры страницы: категория, размер, строка поиска. Поиск сопоставляет латинские буквы-двойники с кириллицей.
- **FR-005**: Стартовый параметр читается из `Telegram.WebApp.initDataUnsafe.start_param` или из query `tgWebAppStartParam`. Id открывает `#id`. `cat-<index>` выбирает категорию.
- **FR-006**: Вне Telegram, при пустом `initData`, класса `in-tg` нет, тема светлая, ссылки открывает `window.open`. Внутри Telegram страница вызывает `ready` и `expand`, берёт цвета темы, использует haptic и `openTelegramLink`.
- **FR-007**: В подвале ссылка на `https://t.me/eslavia_opt`. Формы заказа и оплаты в репозитории нет.
- **FR-008**: GitHub Pages (legacy) отдаёт ветку `main` с корня. Адрес: `https://paulos99.github.io/eslavia-app/`. В корне есть `.nojekyll`.
- **FR-009**: В каталог мини-приложения не входят модели без трёх фото. Сейчас это `mt-103-st`, `mt-103-kt` и `mt-103-bt`. В категориях этого файла «Толстовок» нет. В `data/products.json` сайта этих три модели есть, всего там 107 товаров.
- **FR-010**: `scripts/build_data.py` собирает каталог из локальных путей, которых в git нет, и сверяет число с `EXPECTED = 98`. `scripts/sync_to_site.sh` копирует файлы в локальный каталог `/workspace/eslavia-site/public/app`. Отдельный коммит в этот репозиторий делает Pipeline сайта и только при непустом `APP_REPO`.

### Key Entities

- **Catalog**: файл `data/catalog.json`. Поля верхнего уровня, которые читает эта спека: `brand`, `channel`, `minOrder`, `count`, `categories`, `sizes`, `items`.
- **Item**: позиция каталога. Для сверки с сайтом важны `id`, оптовое поле `price`, поле `post` и поле `order`. У `h-300k` `post` без номера сообщения, а `order` отличается от копии сайта только встроенным URL поста.
- **Category**: имя и `count`. Шесть категорий, перечисленных в FR-002.

## Связь двух репозиториев

| | `Paulos99/eslavia-app` (этот) | `Paulos99/eslavia` |
|---|---|---|
| Что это | Статический каталог без сборки. Pages legacy: ветка `main` с корня, `https://paulos99.github.io/eslavia-app/` | Сайт. Копия мини-приложения лежит в `public/app/`. Pages сайта публикует только артефакт `dist` через workflow |
| Откуда товары | `data/catalog.json`, 104 позиции. `scripts/build_data.py` читает `/workspace/eslavia-site` и `/workspace/eslavia-tg/state.json`. Этих путей в git нет | `data/products.json`, 107 товаров. Свой `scripts/build_data.py` нормализует краул в JSON, WebP и PDF. Это другой скрипт |
| Как обновляется эта копия | Коммит в этот репозиторий Pipeline делает только при непустом `APP_REPO`. В `tools/admin-api/index.py` значение по умолчанию пустое. `tg-queue.yml` ставит `APP_REPO: ""` и перекрывает запасное `Paulos99/eslavia-app` в `flush_tg_queue.py` | Pipeline всегда пишет `public/app` в репозитории сайта |
| Совпадение файлов | `index.html` `b5139113`, `styles.css` `a649d513`, `app.js` `fbc78935`. Каталог `a02c57ac` | Те же три blob у `public/app`. Каталог `35aea049`: у `h-300k` пост `https://t.me/eslavia_opt/344`, в `data/tg-posts.json` сообщения 344, 345, 346 |
| Локальная копия обратно на сайт | `scripts/sync_to_site.sh`, путь по умолчанию `/workspace/eslavia-site/public/app` | Репозиторий называется `eslavia`, не `eslavia-site` |
| HEAD этого репозитория | `c96bf32`, «Админка: модель Х-300К изменена». Такой текст бывает, когда `APP_REPO` задан. Номер сообщения `h-300k` в этот коммит не попал | |

Имени `eslavia-site` на GitHub у проекта нет. Так называются локальные пути в скриптах этого репозитория.

Pages этого репозитория отдаёт весь `main`. Папки `.specify/`, `specs/`, `graphify-out/` и `.cursor/` станут отдельными URL. Они не заменяют `index.html`: файл `.nojekyll` уже есть, служебные папки не должны подменять `index.html`, `app.js`, `styles.css`, `data/` и `img/`. Секреты в репозиторий не кладём: ветка публичная целиком.

## Success Criteria

- **SC-001**: В `data/catalog.json` 104 позиции и `count` равен 104. Разница с 107 товарами сайта равна трём моделям без трёх фото: `mt-103-st`, `mt-103-kt`, `mt-103-bt`.
- **SC-002**: Blob `index.html`, `styles.css` и `app.js` совпадают с `public/app` сайта (`b5139113`, `a649d513`, `fbc78935`).
- **SC-003**: Каталоги различаются моделью `h-300k`: здесь `post` равен `https://t.me/eslavia_opt`, на сайте `https://t.me/eslavia_opt/344`. Blob каталога: `a02c57ac` и `35aea049`.
- **SC-004**: В репозитории нет workflow CI и нет тестов. `.gitignore` по-прежнему перечисляет только `__pycache__`, `*.pyc` и `.DS_Store`.

## Assumptions

- README («98 models») и `EXPECTED = 98` описывают ожидание скрипта сборки, не текущие 104 позиции `catalog.json`.
- Боевое значение `APP_REPO` в окружении, которого нет в git, эта спека не утверждает. В закоммиченном коде сайта поле по умолчанию пустое, workflow очереди задаёт пустую строку, а в истории этого репозитория коммиты админки всё же есть.
- `scripts/shots.py` и `tools/cover.py` остаются локальными утилитами с Chrome и путями `/workspace`. Страница их не запускает.
