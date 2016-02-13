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
    block('text')(
        tag()('span'),
        content()(function() {
            return this.ctx.content + '-pa!';
        })
    );
});

// В результате в templates будет объект с методами:
// compile() — добавить еще шаблонов 
// apply() — шаблонизация входных данных

// Применяем шаблоны
console.log(templates.apply({
    block: 'text',
    content: 'op'
}));
// Result: <span class="text">op-pa!</span>
```
***

Читать далее: [API](https://github.com/bem/bem-xjst/wiki/api)