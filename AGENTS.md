# Эславия, мини-приложение

Этот репозиторий: статический каталог для Telegram и для `https://paulos99.github.io/eslavia-app/`. Товары и копия на eslavia.ru/app/ живут вместе с сайтом `Paulos99/eslavia`. Связь описана в `specs/000-current-state/spec.md`. Логику приложения без отдельной спеки не меняем.

## Перед задачей

1. Прочитай `graphify-out/GRAPH_REPORT.md`.
2. Прочитай `specs/000-current-state/`: `spec.md`, `plan.md`, `tasks.md`.
3. Принципы: `.specify/memory/constitution.md`.
4. Узкий вопрос по коду задавай графу, как в `.cursor/rules/graphify.mdc`: `graphify query`, `graphify path`, `graphify explain`.

## Новая работа

`/speckit-specify` → `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`

Пока нет спеки, плана и задач, `app.js`, каталог и вёрстку не меняем.

## После крупных правок кода

```bash
graphify update .
```

Полный проход только по коду:

```bash
graphify extract . --code-only
```

Картинки исключает `.graphifyignore`.

## Pages

GitHub Pages отдаёт весь `main`. Папки `.specify/`, `specs/`, `graphify-out/` и `.cursor/` станут отдельными URL. Они не должны заменять `index.html`, `app.js`, `styles.css`, `data/` и `img/`. Секреты в репозиторий не кладём.
