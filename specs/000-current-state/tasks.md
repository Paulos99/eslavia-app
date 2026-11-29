# Открытые задачи и долги

Снято с кода 2026-11-29, HEAD `c96bf32` («Админка: модель Х-300К изменена»). Это список расхождений, не план работ и не разрешение их делать. Новая правка поведения идёт через `/speckit-specify`.

## Числа в документах и в каталоге

- [ ] README пишет «98 models». В `data/catalog.json` 104 позиции и `count` равен 104.
- [ ] `scripts/build_data.py` держит `EXPECTED = 98` и читает `/workspace/eslavia-site` и `/workspace/eslavia-tg/state.json`. Этих путей в git нет.

## Две копии мини-приложения

- [ ] `index.html` (`b5139113`), `styles.css` (`a649d513`) и `app.js` (`fbc78935`) совпадают с `public/app` сайта. `data/catalog.json` нет: blob приложения `a02c57ac`, blob сайта `35aea049`. У `h-300k` здесь `post` равен `https://t.me/eslavia_opt` без номера сообщения. На сайте тот же id указывает на `https://t.me/eslavia_opt/344`. В `data/tg-posts.json` сайта сообщения 344, 345 и 346. Поле `order` отличается только встроенным URL поста. Остальные 103 id совпали.
- [ ] Pipeline сайта всегда пишет `public/app` в репозитории сайта и коммитит этот репозиторий только при непустом `APP_REPO`. В `tools/admin-api/index.py` значение по умолчанию пустое. `.github/workflows/tg-queue.yml` задаёт `APP_REPO: ""` и перекрывает запасное `Paulos99/eslavia-app` в `flush_tg_queue.py`. Коммиты в стиле админки в истории есть (HEAD `c96bf32`), номер сообщения `h-300k` сюда не попал.
- [ ] `scripts/sync_to_site.sh` по умолчанию копирует в `/workspace/eslavia-site/public/app`. Репозиторий сайта называется `Paulos99/eslavia`, не `eslavia-site`.
- [ ] `scripts/build_data.py` сайта делает другую работу: нормализует краул в JSON, WebP и PDF. Одно имя у двух разных скриптов.

## Каталог

- [ ] В `data/products.json` сайта 107 товаров. Три модели без фото сюда не входят, потому что сборщики требуют 3 фото: `mt-103-st`, `mt-103-kt`, `mt-103-bt` (Толстовки). В категориях этого каталога «Толстовок» нет. Категории здесь: Платья 46, Сарафаны 9, Пижамы 28, Сорочки 7, Халаты 10, Туники 4.

## Скрипты, которые не являются страницей

- [ ] `scripts/shots.py` и `tools/cover.py` вызывают локальный Chrome `/usr/bin/google-chrome` и пути `/workspace`. Страница их не запускает. В `img/` 416 файлов.

## Проверки и выкладка

- [ ] Тестов в репозитории нет. Workflow CI нет. `.gitignore` игнорирует только `__pycache__`, `*.pyc` и `.DS_Store`.
- [ ] GitHub Pages этого репозитория отдаёт весь `main` с корня (`https://paulos99.github.io/eslavia-app/`, режим legacy, `.nojekyll` уже есть). Новые папки становятся отдельными URL. Они не должны подменять `index.html`, `app.js`, `styles.css`, `data/` и `img/`. Pages сайта публикует только артефакт `dist`. Секреты в этот репозиторий не кладём.
