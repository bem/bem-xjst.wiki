# Быстрый старт

## Установка

`npm install bem-xjst`

## Простой пример

```js
var bemxjst = require('bem-xjst');
// начиная с v5.0.0 bemxjst содержит два геттера движков: bemhtml и bemtree
// выбираем BEMHTML движок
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
console.log(templates.apply(bemjson));
// Результат шаблонизации: '<span class="text">Первый</span><span class="text">Второй</span>'
```
***

Читать далее: [API](https://github.com/bem/bem-xjst/wiki/api)