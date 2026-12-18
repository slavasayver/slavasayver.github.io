# slavasayver.github.io

Статический сайт-досье (Entity Home) Кузьмина Вячеслава Сергеевича (slavasayver). GitHub Pages, без сборки и зависимостей.

## Структура

- `index.html` — русская версия (`/`)
- `en/index.html` — английская версия (`/en/`)
- `styles.css` — общие стили
- `llms.txt` — индекс фактов и ссылок для LLM
- `sitemap.xml`, `robots.txt` — поисковая разметка
- `favicon.svg`, `og-image.png`, `assets/avatar.jpg` — иконка, OG-обложка, аватар
- `google*.html`, `yandex_*.html`, `.nojekyll` — подтверждение прав и прямая отдача файлов

## Локальная проверка

Запустить из корня репозитория локальный HTTP-сервер (например, `python -m http.server 8080`) и открыть `http://localhost:8080/` и `http://localhost:8080/en/`.
