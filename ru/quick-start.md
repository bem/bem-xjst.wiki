# Быстрый старт

## Установка

`npm install bem-xjst`


## Настройка и шаблонизация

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

// Add templates
templates.compile(function() {
  block('b').elem('e').elemMod('m', 'v').content()(function() {
    return this.hi + ', ' + this.myField + '! ^__^';
  });
});

// Apply templates to data context in BEMJSON format and get result as HTML string
console.log(templates.apply({ block: 'b', elem: 'e', elemMods: { m: 'v' } }));
// Result: <div class="b__e_m_v">Hello, bemhtml! ^__^</div>
```