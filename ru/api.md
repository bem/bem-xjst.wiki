# API

* [Выбор движка, компиляция и применение шаблонов](#%D0%92%D1%8B%D0%B1%D0%BE%D1%80-%D0%B4%D0%B2%D0%B8%D0%B6%D0%BA%D0%B0-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D1%8F-%D0%B8-%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BE%D0%B2)
* [Добавление шаблонов](#%D0%94%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BE%D0%B2)
* [Настройка разделителей БЭМ-сущностей](#%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D1%80%D0%B0%D0%B7%D0%B4%D0%B5%D0%BB%D0%B8%D1%82%D0%B5%D0%BB%D0%B5%D0%B9-%D0%91%D0%AD%D0%9C-%D1%81%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D0%B5%D0%B9)
* [Настройка имени класса для js данных](#%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%B8%D0%BC%D0%B5%D0%BD%D0%B8-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%B0-%D0%B4%D0%BB%D1%8F-js-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85)
* [Создание бандла для интерпретации шаблонов](#%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B1%D0%B0%D0%BD%D0%B4%D0%BB%D0%B0-%D0%B4%D0%BB%D1%8F-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D0%BF%D1%80%D0%B5%D1%82%D0%B0%D1%86%D0%B8%D0%B8-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BE%D0%B2)



## Выбор движка, компиляция и применение шаблонов

Движок рендеринга BEMHTML:
```js
var bemxjst = require('bem-xjst');
var bemhtml = bemxjst.bemhtml;

// Добавляем шаблон
var templates = bemhtml.compile(function() {
  block('b').content()('yay');
});

// Применяем шаблоны к BEMJSON-у
templates.apply({ block: 'b' });
// Получаем результат в виде строки: '<div class="b">yay</div>'
```

Движок рендеринга BEMTREE:
```js
var bemxjst = require('bem-xjst');
var bemtree = bemxjst.bemtree;

// Добавляем шаблон
var templates = bemtree.compile(function() {
  block('b').content()('yay');
});

// Применяем шаблон к BEMJSON-у
templates.apply({ block: 'b' });
// Получаем результат в виде BEMTREE-объекта: { block: 'b1', content: 'yay' }
```


## Добавление шаблонов

Чтобы добавить шаблоны к экземпляру `templates` воспользуйтесь методом .compile().
```js
var bemxjst = require('bem-xjst');
var templates = bemxjst.bemhtml.compile(function() {
    block('b').tag()('a');
  });

templates.apply({ block: 'b' }); 
// Результат: '<a class="b"></a>'

templates.compile(function() {
  block('b').content()('Hi, folks!');
});

templates.apply({ block: 'b' }); 
// Результат: '<a class="b">Hi, folks!</a>'
```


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
// Результат: '<div class="b__e_m_v">Hello, templates! :-)</div>'
```

## Настройка имени класса для js данных

```js
var bemxjst = require('bem-xjst');
var templates = bemxjst.bemhtml.compile(function() {}, {
    naming: {
        jsAttr: 'onclick'
    }
});

console.log(templates.apply({ block: 'b', js: true }));
// Результат: '<div class="b i-bem" onclick='{"b":{}}'></div>'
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
// Результат: '<div class="b">Hello, templates</div>'
```


## Создание бандла для интерпретации шаблонов

 Метод `.generate()` генерирует JS-код, который может быть передан и выполнен в браузере для получения объекта `templates`. Пример:
```js
var bemxjst = require('bem-xjst');
var bundle = bemxjst.bemhtml.generate(function() {
    // пользовательские шаблоны
    // ...
  });

// В bundle будет строка, содержащяя JS-код ядра BEMHTML и пользовательских шаблонов.
```

***

Читать далее: [входные данные](https://github.com/bem/bem-xjst/wiki/data)