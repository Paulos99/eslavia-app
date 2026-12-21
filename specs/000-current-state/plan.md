# Implementation Plan: Текущее состояние мини-приложения Эславия

**Branch**: `cursor/speckit-graphify-724f` | **Date**: 2026-11-29 | **Spec**: [spec.md](./spec.md)

**Input**: `specs/000-current-state/spec.md`

Этот план фиксирует, как репозиторий устроен сейчас. Он не предлагает переписать приложение. Открытые расхождения вынесены в [tasks.md](./tasks.md) и не являются разрешением их чинить.

## Summary

`Paulos99/eslavia-app` это статический каталог: `index.html`, `styles.css`, `app.js`. Сборки и `package.json` нет. Страница читает `data/catalog.json` (104 позиции) и показывает оптовую цену из поля `price`. GitHub Pages (legacy) отдаёт ветку `main` с корня: `https://paulos99.github.io/eslavia-app/`. В корне есть `.nojekyll`.

Товары и копия на сайте живут в `Paulos99/eslavia`. Pipeline сайта всегда обновляет `public/app` там. Этот репозиторий он коммитит только при непустом `APP_REPO`. В значениях по умолчанию и в workflow очереди Telegram это поле пустое. HEAD `c96bf32` («Админка: модель Х-300К изменена») показывает, что часть таких сохранений сюда всё же попадала. Номер сообщения у `h-300k` сюда не попал.

## Technical Context

**Language/Version**: HTML, CSS и обычный JavaScript без сборки. Скрипты рядом: Python (`scripts/build_data.py`, `scripts/shots.py`, `tools/cover.py`) и shell (`scripts/sync_to_site.sh`). `package.json` нет.

**Primary Dependencies**: У страницы внешних пакетов нет. Она рассчитывает на `Telegram.WebApp`, когда открыта внутри Telegram. `scripts/shots.py` и `tools/cover.py` вызывают локальный Chrome `/usr/bin/google-chrome`. К рантайму страницы они не относятся.

**Storage**: `data/catalog.json` в git. Картинки в `img/`: 416 файлов. Отдельной базы нет.

**Testing**: Тестов нет. Workflow CI нет.

**Target Platform**: GitHub Pages legacy, ветка `main`, каталог `/`. Адрес `https://paulos99.github.io/eslavia-app/`. Та же статика рассчитана на открытие как `/app/` вместе с сайтом. Файл `.nojekyll` уже есть.

**Project Type**: Статическая страница каталога. Сборка каталога и синхронизация с сайтом лежат в `scripts/` и не входят в то, что выполняет браузер.

**Performance Goals**: В коде числовых целей нет.

**Constraints**: Pages публикует весь `main`, поэтому новые папки становятся отдельными URL и не должны подменять `index.html`, `app.js`, `styles.css`, `data/` и `img/`. Секреты в репозиторий не кладём. В каталог попадают только модели с тремя фото. Новые модели в `catalog.json` вручную не выдумываем.

**Scale/Scope**: 104 позиции, `count` 104. Шесть категорий: Платья 46, Сарафаны 9, Пижамы 28, Сорочки 7, Халаты 10, Туники 4. Размеры чётные с 42 по 72. Бренд «ЭСЛАВИЯ», канал `https://t.me/eslavia_opt`, минимальный заказ «от 5 000 ₽».

## Constitution Check

*GATE: для этой ретроспеки ворота описывают текущее соответствие, не работу, которую надо сделать.*

- Приложение остаётся тремя файлами без сборки: да.
- Каталог страницы это `data/catalog.json`, не выдуманный список: да, 104 позиции.
- Секреты не добавляются: граф и спека описывают код. Токенов в новых файлах нет.
- Pages не подменяет `index.html` служебными папками: `.nojekyll` уже в корне, служебные каталоги лежат рядом, не вместо `index.html`.
- Связь с `Paulos99/eslavia` выписана в `spec.md`. Код не утверждает, что каждое сохранение кабинета коммитит этот репозиторий.
- Общие одиннадцать пунктов конституции перенесены из `grokbot-handover` без местных добавлений.

## Project Structure

### Documentation (this feature)

```text
specs/000-current-state/
├── spec.md
├── plan.md
└── tasks.md
```

Отдельных `research.md`, `data-model.md` и `contracts/` нет: эта папка описывает уже написанный код, а не новую фичу.

### Source Code (repository root)

```text
index.html           страница
styles.css           стили
app.js               каталог, фильтры, Telegram и ссылки
data/catalog.json    104 позиции, файл, который читает страница
img/                 416 файлов картинок
scripts/build_data.py    сборка catalog.json, EXPECTED = 98, локальные пути
scripts/sync_to_site.sh  копия в /workspace/eslavia-site/public/app
scripts/shots.py     локальный Chrome, не рантайм
tools/cover.py       локальный Chrome, не рантайм
.nojekyll            уже есть, Pages без Jekyll
.gitignore           только __pycache__, *.pyc, .DS_Store
```

## Как устроена страница

`app.js` загружает `./data/catalog.json`.

Фильтр сужает список по категории, размеру и строке поиска. Латинские буквы-двойники в поиске сопоставляются с кириллицей.

Стартовый параметр: `Telegram.WebApp.initDataUnsafe.start_param`, иначе query `tgWebAppStartParam`. Id открывает `#id`. `cat-<index>` выбирает категорию.

Цена на карточке это оптовое поле `price`. Подвал ссылается на `https://t.me/eslavia_opt`. Формы заказа и оплаты нет.

Вне Telegram `initData` пустой: класса `in-tg` нет, тема светлая, ссылки идут через `window.open`. Внутри Telegram: `ready`, `expand`, цвета темы, haptic, `openTelegramLink`.

## Как каталог попадает в два репозитория

1. `scripts/build_data.py` в этом репозитории читает `/workspace/eslavia-site` и `/workspace/eslavia-tg/state.json` и ждёт `EXPECTED = 98`. Этих каталогов в git нет. README при этом пишет «98 models», а в файле уже 104 позиции.
2. `scripts/sync_to_site.sh` по умолчанию копирует файлы в `/workspace/eslavia-site/public/app`. Репозиторий сайта называется `eslavia`.
3. У сайта другой `scripts/build_data.py`: он нормализует краул в JSON, WebP и PDF.
4. Pipeline сайта всегда пишет `public/app` в репозитории сайта. Сборщики не кладут в каталог мини-приложения модель без трёх фото. Поэтому здесь нет `mt-103-st`, `mt-103-kt` и `mt-103-bt`, и нет категории «Толстовки». В `products.json` сайта 107 товаров.
5. Второй коммит, уже в этот репозиторий, Pipeline делает только при непустом `APP_REPO`. В `tools/admin-api/index.py` сайта значение по умолчанию пустое. `.github/workflows/tg-queue.yml` задаёт `APP_REPO: ""` и перекрывает запасное `Paulos99/eslavia-app` в `flush_tg_queue.py`.
6. История этого репозитория содержит коммиты в стиле админки. HEAD `c96bf32` один из них. Ссылка `h-300k` здесь по-прежнему `https://t.me/eslavia_opt` без номера. На сайте тот же id указывает на `https://t.me/eslavia_opt/344`, а `data/tg-posts.json` перечисляет сообщения 344, 345 и 346. Поле `order` расходится только из-за встроенного URL поста. Другие 103 id совпали.

Совпадение трёх файлов страницы: `index.html` `b5139113`, `styles.css` `a649d513`, `app.js` `fbc78935`. Каталоги: приложение `a02c57ac`, сайт `35aea049`.

## Деплой

GitHub Pages этого репозитория отдаёт весь `main` с корня. Workflow, который собирал бы артефакт, нет.

Pages сайта публикует только `dist`. Копия `public/app` попадает на сайт вместе со сборкой сайта, а не потому что Pages этого репозитория что-то туда копирует.

Новые служебные папки (`.specify/`, `specs/`, `graphify-out/`, `.cursor/`) на `https://paulos99.github.io/eslavia-app/` станут отдельными URL. Они не заменяют `index.html`.

## Constitution Check (после описания)

Новых библиотек, сборки и нового способа выкладки этот план не добавляет. Файлы страницы, каталог, картинки и скрипты эта папка не меняет.
