# Как писать шаблоны?

 - [Введение](#%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5)
 - [Синтаксис шаблонов](#%D0%A1%D0%B8%D0%BD%D1%82%D0%B0%D0%BA%D1%81%D0%B8%D1%81-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BE%D0%B2)
   - [Предикат шаблона](#%D0%9F%D1%80%D0%B5%D0%B4%D0%B8%D0%BA%D0%B0%D1%82%D1%8B-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0)
   - [Тело шаблона](#%D0%A2%D0%B5%D0%BB%D0%BE-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0)
      - [Описание стандартных мод](#%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%81%D1%82%D0%B0%D0%BD%D0%B4%D0%B0%D1%80%D1%82%D0%BD%D1%8B%D1%85-%D0%BC%D0%BE%D0%B4)
      - [Пользовательские моды](#%D0%9F%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D1%81%D0%BA%D0%B8%D0%B5-%D0%BC%D0%BE%D0%B4%D1%8B)
 - [Что доступно в теле шаблона?](#%D0%A7%D1%82%D0%BE-%D0%B4%D0%BE%D1%81%D1%82%D1%83%D0%BF%D0%BD%D0%BE-%D0%B2-%D1%82%D0%B5%D0%BB%D0%B5-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0)
   - [Нормализованные сведения о текущей БЭМ-сущности](#%D0%9D%D0%BE%D1%80%D0%BC%D0%B0%D0%BB%D0%B8%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-%D1%81%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BE-%D1%82%D0%B5%D0%BA%D1%83%D1%89%D0%B5%D0%B9-%D0%91%D0%AD%D0%9C-%D1%81%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D0%B8)
   - [Текущий узел BEMJSON c потомками](#%D0%A2%D0%B5%D0%BA%D1%83%D1%89%D0%B8%D0%B9-%D1%83%D0%B7%D0%B5%D0%BB-bemjson)
   - [Хелперы](#%D0%A5%D0%B5%D0%BB%D0%BF%D0%B5%D1%80%D1%8B)
   - [Кастомные пользовательские поля](#%D0%9A%D0%B0%D1%81%D1%82%D0%BE%D0%BC%D0%BD%D1%8B%D0%B5-%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D1%81%D0%BA%D0%B8%D0%B5-%D0%BF%D0%BE%D0%BB%D1%8F)
   - [Методы для управления шаблонизацией](#%D0%9C%D0%B5%D1%82%D0%BE%D0%B4%D1%8B-%D0%B4%D0%BB%D1%8F-%D1%83%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B5%D0%B9)


## Введение

Пользовательские шаблоны — основная часть программы на bem-xjst. О порядке выбора и применения шаблонов смотрите секцию [runtime](https://github.com/bem/bem-xjst/wiki/runtime).


## Синтаксис шаблонов
Шаблон состоит из предиката и тела.

### Предикат шаблона

Для каждого узла входного дерева, шаблонизатор проверяет условия, указанные в шаблонах. Эти условия называются подпредикатами и составляют предикат шаблона. Условия могут быть простыми — проверка имени блока/элемента или более сложными и составными — проверка значений произвольных полей в текущем узле BEMJSON.

#### block
```js
/**
 * @param {String} name имя блока
 */
block(name)
```
В качестве blockName можно использовать [`'*'`](https://github.com/bem/bem-xjst/wiki/runtime#wildcard-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D1%8B).

Каждый шаблон должен содержать подпредикат имени блока иначе шаблонизатор бросит ошибку: `BEMHTML error: block('…') not found in one of the templates`.

#### elem
```js
/**
 * @param {String} name имя элемента
 */
elem(name)
```
Проверка элемента В качестве elemName можно использовать [`'*'`](https://github.com/bem/bem-xjst/wiki/runtime#wildcard-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D1%8B).


#### mod
```js
/**
 * @param {String} modName имя модификатора блока
 * @param {String|Boolean} modVal значение модификатора блока
 */
mod(modName, modVal)
```
Проверка значения модификатора блока.

#### elemMod
```js
/**
 * @param {String} elemModName имя модификатора элемента
 * @param {String|Boolean} elemModVal значение модификатора элемента
 */
elemMod(elemModName, elemModVal)
```
Ппроверка значения модификатора элемента.


#### match
```js
/**
 * @param {Function} функция возвращающая Boolean 
 */
match(function() { return … })
```
Проверка произвольного условия. В контексте функции будут доступны все поля доступные в теле шаблона. Функция должна возвращать `Boolean`, любой другой тип будет приведен к `Boolean`.

#### Цепочки

Подпредикаты можно выстраивать в цепочки:
```js
block('page')
    .mod('theme', 'white')
    .elem('content')
    .match(function() {
        return this.ctx.weather === 'hot';
    })(тело_шаблона_1);
```

Следующие два шаблона эквивалентны с точки зрения bem-xjst:
```js
block('link').elem('icon')(тело_шаблона);
elem('icon').block('link')(тело_шаблона);
```

#### Вложенные подпредикаты
Чтобы не повторять одинаковые подпредикаты, например, для блока `link`:

```js
block('link').elem('icon')(тело_шаблона_1);
block('link').elem('text')(тело_шаблона_2);
```

…можно использовать вложенную структуру: подпредикаты помещаются в тело общего подпредиката и отделяются друг от друга запятыми.
```js
block('link')(
    elem('icon')(тело_шаблона_1),
    elem('text')(тело_шаблона_2)
);
```
Уровень вложенности подпредикатов не ограничен.

Порядок проверки цепочки подпредикатов не гарантируется. Порядок проверки вложенных структур подпредикатов гарантируется.
```js
block('*').match(function() { return false; })(
    // Тело этого шаблона не будет вызвано, потому что условие возвратило `false`
    ...
);
```


### Тело шаблона
Тело шаблона — инструкции по генерации результата работы шаблонизатора над текущим узлом BEMJSON-а.

Шаблонизация каждого узла входных данных состоит из фаз, называемых модами. Каждая мода отвечает за генерацию отдельного фрагмента результата. Например, для BEMHTML это может быть HTML-тег, HTML-класс, HTML-атрибуты, содержание тега и т.д.

```html
<!-- мода def() -->
<div <!-- открывающий и закрывающий элемент HTML-тега зависит от моды tag() -->
    class="
        link   <!-- имя БЭМ-cущности строится из полей block/mods/elem/elemMods -->
        mixed  <!-- мода mix() -->
        cls    <!-- мода cls() -->
        i-bem  <!-- мода bem() -->
    "

    <!-- мода bem() -->
    data-bem='
        {"link":{}}
    '

    <!-- мода attr() -->
    id="my-dom-node"
>
    Содержимое тега <!-- мода content() -->
</div> <!-- закрывающий элемент тега тоже зависит от моды tag() -->
```

Подробное описание каждой моды мы рассмотрим ниже. А пока, уделим внимание их синтаксису.


```js
// BEMJSON: { block: 'yalink', href: 'https://yandex.ru' }
// Шаблон:
block('yalink')(
    tag()('a'),
    attrs()(function() {
        return { href: this.ctx.href };
    }),
    content()('Яндекс')
);
// Результат шаблонизации: '<a href="https://yandex.ru">Яндекс</a>'
```

Обратите внимание, что `tag()`, `attrs()` и все другие моды возвращают функцию, в которую нужно передать анонимную-функцию генератор или литерал. Нельзя передавать аргументы в саму функцию моды.

```js
// Неправильно:
block('b').content('test'); 
// Будет брошена ошибка BEMHTML error: Predicate should not have arguments

// Правильно:
block('b').content()('test');
```

#### Описание стандартных мод

##### `def`

Особый статус имеет мода `def` (сокращение от default), которая отвечает за генерацию результата в целом. В рамках этой моды задан набор и порядок прохождения остальных мод, а также определена процедура сборки финального представления HTML-элемента или BEMJSON из фрагментов, сгенерированных в остальных модах. Написание шаблона, который переопределяет поведение в данной моде, позволяет полностью контролировать генерацию элемента непосредственно из шаблона, не пользуясь стандартными модами, позволяющими генерировать выходной элемент по частям.


#### Моды, используемые для генерации HTML

##### `attrs` 
{Function|Object} возвращает хеш с HTML-атрибутами. Значения атрибутов экранируются.

##### `bem`
{Function|Boolean} нужно ли включать в HTML-класс имена классов, описывающие данную БЭМ-сущность. По умолчанию `true`.

##### `cls`
{Function|String} добавить произвольный HTML-класс не относящийся к БЭМ предметной области.

##### `content`
{*} Содержимое узла на выходе. По умолчанию будет взято из поля content текущего узла BEMJSON. 

##### `js`
{Function|Boolean|Object} Либо флаг, указывающий, имеет ли данный блок клиентский JavaScript. Либо хэш, содержащий параметры JavaScript (подразумевается, что данный блок имеет клиентский JavaScript).

##### `mix`
{Function|Array|Object} Список БЭМ-сущностей, которые необходимо примешать к данному узлу.

##### `tag`
{Function|String} имя тега. По умолчанию `div`. Если передать пустую строку, то для данного узла будет пропущена генерация выходного тега и всех HTML-атрибутов.

#### Моды-хелперы

##### `once`
Для одноразового применения шаблонов. Если шаблон выполнился один раз, то он больше не будет вызван в рамках одного вызова apply(). Пример:

```js
// BEMJSON
[ { block: 'b' }, { block: 'b' }, { block: 'b' } ]
```
Шаблоны:
```js
block('a').once().def()('a');
block('b').replace()(function(){
    return { block: 'a' };
});
```

Результат шаблонизации BEMHTML:
```html
a
<div class="a"></div>
<div class="a"></div>
```

`this.reapply(BEMJSON)` сбрасывает поведение `once`. Пример:

```js
// BEMJSON
[ { block: 'b' }, { block: 'b' }, { block: 'b' } ]
```
Шаблоны:
```js
block('a').once().def()('a');
block('b').replace()(function(){
    return this.reapply({ block: 'a' });
});
```

Результат шаблонизации BEMHTML:
```html
aaa
```

##### `replace`
Для подмены текущего узла (сматчились на узел, а рендерим произвольную сущность). Пример:
```js
// BEMJSON
{ block: 'b1' }
```
Шаблоны:
```js
block('b2').content()('replaced');
block('b1').replace()({ block: 'b2' });
```
Результат шаблонизации BEMHTML:
```html
<div class="b2">replaced</div>
```

##### `wrap`
Обернуть текущий узел в экстра разметку в целях HTML-верстки.

Пример:
```js
// BEMJSON
{
    block: 'quote',
    tag: 'q',
    content: {
        block: 'quote',
        tag: 'q',
        content: 'Docendo discimus'
    }
}
```
Шаблон:
```js
block('quote').wrap()(function() {
    return {
        block: 'quote-wrap',
        content: this.ctx
    };
});
```
Результат шаблонизации BEMHTML:
```
<div class="quote-wrap">
    <q class="quote">
        <div class="quote-wrap">
            <q class="quote">Docendo discimus</q>
        </div>
    </q>
</div>
```

### Пользовательские моды
Вы можете определить свою моду и использовать её в теле шаблона. Пример:
```js
// BEMJSON
{ block: 'control', name: 'username', value: 'miripiruni' }
```
Шаблон:
```js
block('control')(
    mode('id')('username-control'), // Кастомная мода с именем id
    content()(function() {
        return [
            {
                elem: 'label',
                attrs: { for: apply('id') } // Вызов кастомной моды
            },
            {
                elem: 'input',
                attrs: {
                    name: this.ctx.name,
                    value: this.ctx.value,
                    id: apply('id'),  // Вызов кастомной моды
                }
            }
        ];
    }),
    elem('input').tag()('input'),
    elem('label').tag()('label')
);
```

Результат шаблонизации BEMHTML:
```html
<div class="control">
    <label class="control__label" for="username-control"></label>
    <input class="control__input" name="username" value="miripiruni" id="username-control" />
</div>
```
## Что доступно в теле шаблона?

В процессе обхода входных данных bem-xjst строит контекст, который содержать:
* нормализованные сведения о текущей БЭМ-сущности
* текущий узел BEMJSON c потомками
* хелперы
* кастомные пользовательские поля
* методы для управления шаблонизацией

### Нормализованные сведения о текущей БЭМ-сущности

Шаблонизатор нормализует сведения о текущей БЭМ-сущности. В текущем BEMJSON-узле могут быть неполные сведения о БЭМ-сущности. Например:

```js
{
    block: 'page',
    content: {
        elem: 'content' 
        // У узла нет поля block. 
        // Но шаблонизатор поймет, в контексте какого блока находится текущий узел
    }
}
```

Поля с нормализованными данными:
* `this.block` {String} блок явно указанный в текущем узле, либо блок БЭМ-сущности в контексте которой находится текущий узел.
* `this.elem` {String} элемент явно указанный в текущем узле
* `this.mods` {Object} модификаторы блока явно указанные в текущем узле
*`this.elemMods` {Object} модификаторы элемента явно указанные в текущем узле

Обратите внимание, что объекты this.mods и this.elemMods всегда присутствуют, поэтому проверки на их наличие в теле шаблона лишние:
```js
block('page').match(function() {
    // Неправильно:
    return this.mods && this.mods.type === 'index' && this.ctx.weather;
    // Правильно:
    return this.mods.type === 'index' && this.ctx.weather;
}).def()(function() { return … });
```


### Текущий узел BEMJSON 
В поле thix.ctx доступен текущий узел BEMJSON и его потомки без модификаций.

```js
block('b').content()(function() {
    var ctx = this.ctx;
    return [
        ctx.specialField,
        ctx.content[0].block,
        ctx.content[1],
    ].join(', ');
});

// Применение шаблонов
console.log(templates.apply({
    block: 'b1',
    specialField: 'test',
    content: [ {block: 'b2'}, 'the end' ]
}));
```
Результат шаблонизации BEMHTML:
```html
test, b2, the end
```


### Хелперы
#### Методы для экранирования
* `this.xmlEscape(str)` Возвращает переданную строку с заэкранированными символами XML: `&`, `<`, `>`.
* `this.attrEscape(str)` Возвращает переданную строку с заэкранированными символами XML- и HTML-атрибутов: `"` и `&`.
* `this.jsAttrEscape(str)` Возвращает переданную строку с заэкранированными символами: `'` и `&`.

#### Хелперы определения позиции
* `this.isFirst()` Проверяет, является узел первым среди своих соседей во входном дереве.
* `this.isLast()` Проверяет, является узел первым среди своих соседей во входном дереве.

##### `this.position`

Позиция в БЭМ-дереве (поле контекста this.position) представляет собой натуральное число, соответствующее порядковому номеру текущей (контекстной) БЭМ-сущности среди её соседей в дереве (одноранговых сущностей).

При вычислении позиции:
* Нумеруются только те узлы обрабатываемого BEMJSON, которые соответствуют БЭМ-сущностям, прочим узлам не соответствует никакой номер позиции.
* Позиции нумеруются начиная с 1.
* Нумерация производится в порядке обхода дерева (уплощенный список иерархического представления BEMJSON).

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

БЭМ-дерево может быть достроено в процессе выполнения шаблонов с помощью шаблонов по моде def или content. Такое динамическое изменение БЭМ-дерева учитывается при вычислении позиции.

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



#### Генератор уникальных идентификаторов
##### `this.generateId()`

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

#### `this.extend()`

#### Другие хелперы
* `this.isArray({*} arg)` Проверяет, является ли `arg` массивом.
* `this.isSimple({*} arg)` Проверяет, является ли `arg` примитивным JavaScript-типом.
* `this.isShortTag({String} tagName)` Проверяет, является ли `tagName` тегом не требующим закрывающего элемента.

#### `this.reapply()`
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


### Кастомные пользовательские поля

Контекст доступный в теле шаблона может быть расширен пользователем.

1. Либо функцией oninit, там же, где вы пишете шаблоны:
```js
var bemxjst = require('bem-xjst');

var templates = bemxjst.bemhtml.compile(function() {
    // Внимание: oninit сработает только при первой компиляции шаблонов.
    oninit(function(exports, shared) {
        shared.BEMContext.prototype.hi = function(name) { return 'Hello, ' + username };
    });

    block('b').content()(function() {
        return this.hi('username');
    });
});

var bemjson = { block: 'b' };

// Применение шаблонов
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
// Расширение прототипа контекста пользовательским полем.
templates.BEMContext.prototype.hi = function(name) { return 'Hello, ' + username };
// Добавление шаблонов
templates.compile(function() {
    block('b').content()(function() {
        return this.hi('templates');
    });
});
var bemjson = { block: 'b' };
// Применение шаблонов
var html = templates.apply(bemjson));
```
`html` будет содержать строку:
```html
<div class="b">Hello, templates</div>
```

### Методы для управления шаблонизацией

В теле шаблонов доступны методы local(), apply(), applyNext() и applyCtx(). Подробнее о них читайте в следующей секции про runtime.
***


Читать далее: [runtime](https://github.com/bem/bem-xjst/wiki/runtime)