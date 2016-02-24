# API

* [Выбор движка, компиляция и применение шаблонов](#%D0%92%D1%8B%D0%B1%D0%BE%D1%80-%D0%B4%D0%B2%D0%B8%D0%B6%D0%BA%D0%B0-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D1%8F-%D0%B8-%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BE%D0%B2)
* [Добавление шаблонов](#%D0%94%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BE%D0%B2)
* [Настройки](#%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8)
  - [Pазделители в именовании БЭМ-сущностей ](#p%D0%B0%D0%B7%D0%B4%D0%B5%D0%BB%D0%B8%D1%82%D0%B5%D0%BB%D0%B8-%D0%B2-%D0%B8%D0%BC%D0%B5%D0%BD%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B8-%D0%91%D0%AD%D0%9C-%D1%81%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D0%B5%D0%B9)
  - [Расширение BEMContext](#%D0%A0%D0%B0%D1%81%D1%88%D0%B8%D1%80%D0%B5%D0%BD%D0%B8%D0%B5-bemcontext)
* [Создание бандла](#%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B1%D0%B0%D0%BD%D0%B4%D0%BB%D0%B0)



## Выбор движка, компиляция и применение шаблонов

### Движок BEMHTML
```js
var bemxjst = require('bem-xjst');
var bemhtml = bemxjst.bemhtml;

// Добавляем шаблон
var templates = bemhtml.compile(function() {
    block('quote').tag()('q');
});

// Добавляем данные
var bemjson = { block: 'quote', content: 'Пришел, увидел, отшаблонизировал.' };

// Применяем шаблоны
var html = templates.apply(bemjson);
```

В результате `html` будет содержать строку:
```html
<q class="quote">Пришел, увидел, отшаблонизировал.</q>
```

### Движок BEMTREE
```js
var bemxjst = require('bem-xjst');
var bemtree = bemxjst.bemtree;

// Добавляем шаблон
var templates = bemtree.compile(function() {
    block('phone').content()({ mask: '8-800-×××-××-××', mandatory: true });
});

// Добавляем данные
var bemjson = { block: 'phone' };

// Применяем шаблоны
var result = templates.apply(bemjson);
// result будет содержать объект:
{
    block: 'phone',
    content: {
        mask: '8-800-×××-××-××',
        mandatory: true
    }
}
```


## Добавление шаблонов

Чтобы добавить шаблоны к экземпляру `templates` воспользуйтесь методом .compile().
```js
var bemxjst = require('bem-xjst');

// Создаём экземпляр класса templates
var templates = bemxjst.bemhtml.compile(function() {
    block('header').tag()('h1');
});

// Добавляем данные
var bemjson = { block: 'header', content: 'Документация' };

var html = templates.apply(bemjson); 
// html: '<h1 class="header">Документация</h1>'

// Добавляем шаблоны к уже созданному экземпляру класса templates
templates.compile(function() {
    block('header').tag()('h2');
});

html = templates.apply(bemjson); 
// Теперь HTML-тег стал h2 вместо h1:
// html: '<h2 class="header">Документация</h2>'
```

Если вам нужно собрать все шаблоны в бандл, то эффективнее использовать метод [generate](#%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B1%D0%B0%D0%BD%D0%B4%D0%BB%D0%B0).

## Настройки

### Pазделители в именовании БЭМ-сущностей 

```js
var bemxjst = require('bem-xjst');
var templates = bemxjst.bemhtml.compile(function() {
    // В этом примере мы не определяем пользовательских шаблонов.
    // Для рендеринга HTML будет использовано поведение шаблонизатора по умолчанию.
    }, {
        // Настройка БЭМ-нейминга
        naming: {
            elem: '__',
            mod: '_'
        }
    });

var bemjson = {
    block: 'page',
    mods: { theme: 'gray' },
    content: {
        elem: 'head',
        elemMods: { type: 'short' }
    }
};

var html = templates.apply(bemjson);
```
В результате `html` будет содержать строку:
```html
<div class="page page_theme_gray">
    <div class="page__head page__head_type_short"></div>
</div>
```
Подробнее про [cоглашение по именованию](https://ru.bem.info/method/naming-convention/) на bem.info.

### Расширение `BEMContext`

```js
var bemxjst = require('bem-xjst');
var templates = bemxjst.bemhtml.compile('');
// Расширение прототипа контекста пользовательским полем
templates.BEMContext.prototype.hi = function(name) { return 'Hello, ' + username };
// Добавление шаблонов
templates.compile(function() {
    block('b').content()(function() {
        return this.hi('templates');
    });
});

// Входные данные
var bemjson = { block: 'b' };

// Применение шаблонов
var html = templates.apply(bemjson);
```

В результате `html` будет содержать строку:
```html
<div class="b">Hello, templates</div>
```


## Создание бандла

 Метод `.generate()` генерирует JS-код, который может быть передан и выполнен в браузере для получения объекта `templates`. Пример:
```js
var bemxjst = require('bem-xjst');
var bundle = bemxjst.bemhtml.generate(function() {
    // пользовательские шаблоны
    // ...
});
```
В `bundle` будет строка, содержащая JS-код ядра BEMHTML и пользовательских шаблонов.

***

Читать далее: [входные данные](https://github.com/bem/bem-xjst/wiki/data)