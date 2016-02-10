# Быстрый старт

## Установка

`npm install bem-xjst`

## Простой пример

```js
// начиная с v5.0.0 bemxjst содержит два геттера для движков: bemhtml и bemtree
var bemxjst = require('bem-xjst');
// выбираем BEMHTML движок
var bemhtml = bemxjst.bemhtml;

// Добавляем шаблоны. В результате в templates у нас будет объект с методами:
// compile() — добавить еще шаблонов 
// apply() — шаблонизация входных данных
var templates = bemhtml.compile(function() {
    block('text')(
        tag()('span'),
        content()(function() {
            return this.ctx.content + '-pa!';
        })
    );
});

// Применяем шаблоны
console.log(templates.apply({
    block: 'text',
    content: 'op'
}));
// Result: <span class="text">op-pa!</span>
```

## Настройка шаблонизации

```js
var bemxjst = require('bem-xjst');
var templates = bemxjst.bemhtml.compile(function() {
      // Добавление в контекст шаблонов пользовательских полей.
      // Внимание: этот oninit сработает только при первом compile.
      oninit(function(exports, shared) {
          shared.BEMContext.prototype.hi = 'Hello';
      });
}, {
    // Настройка БЭМ-нейминга
    naming: {
        elem: '__',
        mod: '_'
    }
});

// Расширение прототипа контекста пользовательским полем.
templates.BEMContext.prototype.myField = 'BEMHTML';

// Добавление шаблонов
templates.compile(function() {
  block('b').elem('e').elemMod('m', 'v').content()(function() {
    return this.hi + ', ' + this.myField + '! ^__^';
  });
});

// Применение шаблонов
console.log(templates.apply({ block: 'b', elem: 'e', elemMods: { m: 'v' } }));
// Result: <div class="b__e_m_v">Hello, bemhtml! ^__^</div>
```

***

Читать далее: [API](https://github.com/bem/bem-xjst/wiki/api)