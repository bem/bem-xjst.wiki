# API

TBD 

Фактически всё хорошо написано в README.md.

## Выбор движка
## Компиляция и применение шаблонов
## Настройка разделителей БЭМ-сущностей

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


## Создание бандла для интерпретации шаблонов
## Дозагрузка шаблонов


***

Читать далее: [входные данные](https://github.com/bem/bem-xjst/wiki/data)