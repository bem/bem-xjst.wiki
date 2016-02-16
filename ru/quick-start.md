# Быстрый старт

## Установка

`npm install bem-xjst`

## Простой пример

```js
var bemxjst = require('bem-xjst');
// Начиная с v5.0.0 BEM-XJST содержит движка два BEMHTML и BEMTREE.
// Выбираем движок BEMHTML:
var bemhtml = bemxjst.bemhtml;

// Добавляем шаблоны с помощью метода compile
var templates = bemhtml.compile(function() {
    block('text').tag()('span');
});

var bemjson = [
    { block: 'text', content: 'Первый' },
    { block: 'text', content: 'Второй' }
];

// В результате в templates будет объект с методами:
// compile() — добавить еще шаблонов 
// apply() — шаблонизация входных данных

// Применяем шаблоны
var html = templates.apply(bemjson);
// html будет содержать строку: '<span class="text">Первый</span><span class="text">Второй</span>'
```
***

Читать далее: [API](https://github.com/bem/bem-xjst/wiki/api)