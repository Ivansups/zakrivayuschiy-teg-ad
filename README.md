# Закрывающий тег

Проектная работа курса «Вёрстка. Декорирование, подходы и инструменты» (Яндекс Практикум).

Страница-галерея карточек с лайками: анимированное SVG-сердце, фильтры на изображениях,
вариативный шрифт Inter, модальное окно «Сохранить на память».

## Стек

- HTML5, CSS3 (переменные, `@supports`, `font-variation-settings`, `:has`, фильтры)
- JavaScript — переключение лайка (`scripts/like.js`)
- Шрифты: Inter (variable), PressStart2P

## Запуск

Открыть `index.html` в браузере или поднять статический сервер:

```bash
python3 -m http.server 8000
```

## Структура

```
index.html
styles/ (variables, globals, style, animations)
fonts/  (fonts.css, woff2/woff)
images/ svg/ scripts/
```
