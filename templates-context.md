# Что доступно в теле шаблона?

В процессе обхода входных данных bem-xjst строит контекст, который будет содержать:

* [нормализованные сведения о текущей БЭМ-сущности](#%D0%9D%D0%BE%D1%80%D0%BC%D0%B0%D0%BB%D0%B8%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-%D1%81%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BE-%D1%82%D0%B5%D0%BA%D1%83%D1%89%D0%B5%D0%B9-%D0%91%D0%AD%D0%9C-%D1%81%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D0%B8)
* [текущий узел BEMJSON](#%D0%A2%D0%B5%D0%BA%D1%83%D1%89%D0%B8%D0%B9-%D1%83%D0%B7%D0%B5%D0%BB-bemjson)
* [хелперы](#%D0%A5%D0%B5%D0%BB%D0%BF%D0%B5%D1%80%D1%8B)
* [кастомные пользовательские поля](#%D0%9A%D0%B0%D1%81%D1%82%D0%BE%D0%BC%D0%BD%D1%8B%D0%B5-%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D1%81%D0%BA%D0%B8%D0%B5-%D0%BF%D0%BE%D0%BB%D1%8F)
* [методы для управления шаблонизацией](#%D0%9C%D0%B5%D1%82%D0%BE%D0%B4%D1%8B-%D0%B4%D0%BB%D1%8F-%D1%83%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B5%D0%B9)

## Нормализованные сведения о текущей БЭМ-сущности

Шаблонизатор нормализует сведения о текущей БЭМ-сущности. В текущем BEMJSON-узле могут быть неполные сведения о БЭМ-сущности. Например:

```js
{
    block: 'page',
    content: {
        elem: 'top' 
        // У узла нет поля block. 
        // Но шаблонизатор поймет, в контексте 
        // какого блока находится элемент top.
    }
}
```

Поля с нормализованными данными:
* `this.block` {String} блок в текущем узле, либо блок БЭМ-сущности в контексте которой находится текущий узел.
* `this.elem` {String} элемент в текущем узле
* `this.mods` {Object} модификаторы блока явно указанные в текущем узле
* `this.elemMods` {Object} модификаторы элемента явно указанные в текущем узле

Обратите внимание, что объекты `this.mods` и `this.elemMods` всегда присутствуют, поэтому проверки на их наличие в теле шаблона избыточные:
```js
block('page').match(function() {
    // Избыточно:
    return this.mods && this.mods.type === 'index' && this.ctx.weather;
    // Достаточно:
    return this.mods.type === 'index' && this.ctx.weather;
}).def()(function() { return … });
```


## Текущий узел BEMJSON 
В поле `this.ctx` доступен текущий узел BEMJSON.

Пример:
```js
{
    block: 'company',
    name: 'yandex'
}
```

```js
block('link').attr()(function() {
    return {
        id: this.ctx.url,
        name: this.ctx.url 
    }
});
```
Результат шаблонизации BEMHTML:
```html
<div class="company" id="yandex" name="yandex"></div>
```


## Хелперы
### Методы для экранирования

#### xmlEscape
```js
/**
 * @param {String} str
 * @returns {String}
 */
this.xmlEscape(str)
```
Возвращает переданную строку `str` с заэкранированными символами XML: `&`, `<`, `>`. 

#### attrEscape
```js
/**
 * @param {String} str
 * @returns {String}
 */
this.attrEscape(str)
```
Возвращает переданную строку `str` с заэкранированными символами XML- и HTML-атрибутов: `"` и `&`.

#### jsAttrEscape
```js
/**
 * @param {String} str
 * @returns {String}
 */
this.jsAttrEscape(str)
```
Возвращает переданную строку `str` с заэкранированными символами: `'` и `&`. По умолчанию входные данные из поля [`js`](https://github.com/bem/bem-xjst/wiki/data#js) и данные из режима [`js`](https://github.com/bem/bem-xjst/wiki/templates-syntax#js) экранируются этой функцией.


### Хелперы определения позиции

#### `this.position`

Позиция в БЭМ-дереве (поле контекста this.position) представляет собой натуральное число, соответствующее порядковому номеру текущей (контекстной) БЭМ-сущности среди её соседей в дереве (одноранговых сущностей).

При вычислении позиции:
* Нумеруются только те узлы обрабатываемого BEMJSON, которые соответствуют БЭМ-сущностям
* Прочим узлам не соответствует никакой номер позиции.
* Позиции нумеруются начиная с 1.

Пример нумерации позиций во входном БЭМ-дереве:
```js
{
    block: 'page',          // this.position === 1
    content: [
        { block: 'head' },    // this.position === 1
        'text',               // this.position === undefined
        {
            block: 'menu',      // this.position === 2
            content: [
                { elem: 'item' }, // this.position === 1
                'text',           // this.position === undefined
                { elem: 'item' }, // this.position === 2
                { elem: 'item' }  // this.position === 3
            ]
        }
    ]
}
```

БЭМ-дерево может быть достроено в процессе выполнения шаблонов с помощью шаблонов в режиме `[def](https://github.com/bem/bem-xjst/wiki/templates-syntax#def)` или `[content](https://github.com/bem/bem-xjst/wiki/templates-syntax#content)`. Такое динамическое изменение БЭМ-дерева учитывается при вычислении позиции.

Функция определения последней БЭМ-сущности среди соседей `isLast` возвратит `false` если в массиве, содержащем узлы, последний элемент не является БЭМ-сущностью. Например:
```js
block('b1')(
    content()([
        { block: 'b2' },
        { block: 'b3' }, // this.isLast() === false
        'text'
    ])
);
```

Такое поведение объясняется тем, что в целях оптимизации BEMHTML не выполняет предварительного обхода БЭМ-дерева. Поэтому в момент обработки блока `b3` уже известна длина массива (`b3` не является последним элементом), но еще неизвестно, что последний элемент не является БЭМ-сущностью и не получит номера позиции.

На практике описанный случай не должен порождать ошибок, так как проверка на первую/последнюю БЭМ-сущность обычно применяется к автоматически сгенерированным спискам сущностей, в которые не имеет смысла включать данные других типов.

#### isFirst
```js
/**
 * @returns {Boolean}
 */
this.isFirst()
```
Проверяет, является узел первым среди своих соседей во входном дереве.

#### isLast
```js
/**
 * @returns {Boolean}
 */
this.isLast()
```
Проверяет, является узел последним среди своих соседей во входном дереве.


### Генератор уникальных идентификаторов
#### `this.generateId()`

Пример использования:
```js
// BEMJSON
{ block: 'input', label: 'Имя', value: 'Иван' }
```
Шаблон
```js
block('input')(
    tag()(''),
    content()(function() {
        return [
            {
                tag: 'label',
                attrs: { for: this.generateId() },
                content: this.ctx.label
            },
            {
                tag: 'input',
                attrs: {
                    id: this.generateId(), 
                    value: this.ctx.value
                }
            }
        ];
    })
);
```
Результат шаблонизации BEMHTML:
```html
<label for="uniq14554008891071">Имя</label>
<input id="uniq14554008891071" value="Иван" />
```

### Другие хелперы
* `this.isArray({*} arg)` Проверяет, является ли `arg` массивом.
* `this.isSimple({*} arg)` Проверяет, является ли `arg` примитивным JavaScript-типом.
* `this.isShortTag({String} tagName)` Проверяет, является ли `tagName` тегом не требующим закрывающего элемента.

### `this.reapply()`
Это возможность отшаблонизировать произвольные BEMJSON-данные находясь в теле шаблона и получить в результате строку. 

BEMJSON:
```js
{ block: 'a' }
```
Шаблон:
```js
block('a').content()(function() {
    var res = this.reapply({block: 'b', mods: { m: 'v' } });
    return [
        typeof res,
        res
    ];
});
```
Результат шаблонизации BEMHTML:
```html
<div class="a">
    string
    <div class="b b_m_v"></div>
</div>
```


## Кастомные пользовательские поля

Контекст доступный в теле шаблона может быть расширен пользователем.

1. Либо функцией `oninit`, там же, где вы пишете шаблоны:
```js
var bemxjst = require('bem-xjst');

var templates = bemxjst.bemhtml.compile(function() {
    // Внимание: oninit сработает только при первой компиляции шаблонов.
    oninit(function(exports, shared) {
        shared.BEMContext.prototype.hi = function(name) {
            return 'Hello, ' + username;
        };
    });

    block('b').content()(function() {
        return this.hi('username');
    });
});

var bemjson = { block: 'b' };

// Применяем шаблоны
var html = templates.apply(bemjson);
```
html будет содержать строку:
```html
<div class="b">Hello, username</div>
```

2. Либо расширением прототипа BEMContext
```js
var bemxjst = require('bem-xjst');
var templates = bemxjst.bemhtml.compile('');
// Расширяем прототип контекста
templates.BEMContext.prototype.hi = function(name) {
    return 'Hello, ' + username;
};
// Добавляем шаблоны
templates.compile(function() {
    block('b').content()(function() {
        return this.hi('templates');
    });
});
var bemjson = { block: 'b' };
// Применяем шаблоны
var html = templates.apply(bemjson));
```
В результате `html` будет содержать строку:
```html
<div class="b">Hello, templates</div>
```

## Методы для управления шаблонизацией

В теле шаблонов доступны методы `local`, `apply`, `applyNext` и `applyCtx`. Подробнее о них читайте в следующей секции про runtime.
***

Читать далее: [runtime](https://github.com/bem/bem-xjst/wiki/runtime)