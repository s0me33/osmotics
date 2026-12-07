# Osmotics website — GitHub Pages

## Публикация
1. Распакуйте ZIP.
2. Загрузите **содержимое архива** в корень репозитория GitHub. `index.html` должен оказаться в корне.
3. GitHub → Settings → Pages → Build and deployment → Deploy from a branch.
4. Branch: `main`, Folder: `/ (root)`.
5. Save.

Все внутренние ссылки относительные, поэтому комплект подходит для project site вида `username.github.io/repository/`. Файл `.nojekyll` включён.

## Аналитика
`assets/js/site.js` формирует события `industry_filter` и `page_view_context` в `window.dataLayer`; их можно подключить к GTM/GA4/Яндекс Метрике.

## Контент
Фотографии, которые однозначно сопоставлены объектам в корпоративной презентации, размещены на соответствующих страницах. Векторные изображения оборудования являются схематичными и не фиксируют проектную конфигурацию.
