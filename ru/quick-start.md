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
// compile(templates) — добавить еще шаблонов 
// apply(BEMJSON) — шаблонизация входных данных

// Применяем шаблоны
console.log(templates.apply({
    block: 'text',
    content: 'op'
}));
// Result: <span class="text">op-pa!</span>
```

## Настройки 

БЭМ-нейминг:
```js
var bemxjst = require('bem-xjst');
var templates = bemxjst.bemhtml.compile(function() {
  block('b').elem('e').elemMod('m', 'v').content()(function() {
    return 'Hello, templates! :-)';
  });
}, {
    // Настройка БЭМ-нейминга
    naming: {
        elem: '__',
        mod: '_'
    }
});

console.log(templates.apply({ block: 'b', elem: 'e', elemMods: { m: 'v' } }));
// Result: <div class="b__e_m_v">Hello, templates! :-)</div>
```

Добавление пользовательских функций через расширение прототипа BEMContext
```js
var bemxjst = require('bem-xjst');
var templates = bemxjst.bemhtml.compile('');
// Расширение прототипа контекста пользовательским полем.
templates.BEMContext.prototype.hi = function(name) { return 'Hello, ' + username };
// Добавление шаблонов
templates.compile(function() {
  block('b').content()(function() {
    return this.hi('templates');
  });
});
// Применение шаблонов
console.log(templates.apply({ block: 'b' }));
// Result: <div class="b">Hello, templates</div>
```

***

Читать далее: [API](https://github.com/bem/bem-xjst/wiki/api)