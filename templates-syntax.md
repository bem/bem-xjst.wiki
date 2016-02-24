# Синтаксис шаблонов
Пользовательские шаблоны — основная часть программы на bem-xjst. Шаблон состоит из [предиката](#%D0%9F%D1%80%D0%B5%D0%B4%D0%B8%D0%BA%D0%B0%D1%82-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0) и [тела](#%D0%A2%D0%B5%D0%BB%D0%BE-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0).


## Предикат шаблона

Для каждого узла входного дерева, шаблонизатор проверяет условия, указанные в шаблонах. Эти условия называются подпредикатами и составляют предикат шаблона. Условия могут быть простыми — проверка имени блока/элемента или более сложными и составными — проверка значений произвольных полей в текущем узле BEMJSON.

## Список подпредикатов
* [block](#block)
* [elem](#elem)
* [mod](#mod)
* [elemMod](#elemmod)
* [match](#match)

### block
```js
/**
 * @param {String} name имя блока
 */
block(name)
```
В качестве blockName можно использовать [`'*'`](https://github.com/bem/bem-xjst/wiki/runtime#wildcard-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D1%8B).

Каждый шаблон должен содержать подпредикат имени блока, иначе шаблонизатор бросит ошибку: `BEMHTML error: block('…') not found in one of the templates`.

Пример. Подпредикат блока `link`:
```js
block('link')
```
Входные данные:
```js
[
    // на этот блок предикат вернет `true` и шаблон будет применен
    { block: 'link' },

    // на все следующие сущности предикат вернет `false` и шаблон не будет применен
    { block: 'para' },
    'link',
    { block: 'link', elem: 'text' }
]
```

### elem
```js
/**
 * @param {String} name имя элемента
 */
elem(name)
```
Проверка элемента. В качестве elemName можно использовать [`'*'`](https://github.com/bem/bem-xjst/wiki/runtime#wildcard-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D1%8B).


### mod
```js
/**
 * @param {String} modName имя модификатора блока
 * @param {String|Boolean} modVal значение модификатора блока
 */
mod(modName, modVal)
```
Проверка значения модификатора блока.

На узел, в котором описан блок с модификатором будут применены шаблоны и на этот блок и шаблоны на этот блок с подходящими модификаторами:
Пример:
```js
{ block: 'page', mods: { type: 'index' } }
```
Шаблоны:
```js
block('page').tag()('body');
block('page').mod('type', 'index').mix()({ block: 'mixed' });
```
Оба шаблона будут применены. Результат будет:
```html
<body class="page page_type_index mixed"></body>
```


### elemMod
```js
/**
 * @param {String} elemModName имя модификатора элемента
 * @param {String|Boolean} elemModVal значение модификатора элемента
 */
elemMod(elemModName, elemModVal)
```
Проверка значения модификатора элемента.

На узел, в котором описан элемент с модификатором будут применены шаблоны и на этот элемент и шаблоны на этот элемент с подходящими модификаторами:
Пример:
```js
{ block: 'page', elem: 'content', mods: { type: 'index' } }
```
Шаблоны:
```js
block('page').elem('content').tag()('body');
block('page').elem('content').mod('type', 'index').mix()({ block: 'mixed' });
```
Оба шаблона будут применены. Результат будет:
```html
<body class="page__content page__content_type_index mixed"></body>
```


### match
```js
/**
 * @param {Function} функция возвращающая Boolean 
 */
match(function() { return … })
```
Проверка произвольного условия. В контексте функции будут доступны все [поля доступные в теле шаблона](https://github.com/bem/bem-xjst/wiki/templates-context). Функция должна возвращать `Boolean`, любой другой тип будет приведен к `Boolean`. 

Порядок проверки `match` гарантируется. Порядок проверки остальных предикатов не важен.
 
```js
block('*').match(function() { return false; })(
    // Тело этого шаблона не будет вызвано, потому что условие возвратило `false`
    ...
);
```

### Цепочки подпредикатов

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

### Вложенные подпредикаты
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


## Тело шаблона
Тело шаблона — инструкции по генерации результата работы шаблонизатора над текущим узлом BEMJSON-а.

Шаблонизация каждого узла входных данных состоит из фаз, называемых режимами. Каждый режим отвечает за генерацию отдельного фрагмента результата. Например, для BEMHTML это может быть HTML-тег, HTML-класс, HTML-атрибуты, содержание тега и т.д.

```html
<!-- Режим `def` -->
<div <!-- открывающий и закрывающий элемент HTML-тега зависит от режима `tag` -->
    class="
        link   <!-- имя БЭМ-cущности строится из полей block, mods, elem, elemMods -->
        mixed  <!-- режим `mix` -->
        cls    <!-- режим `cls` -->
        i-bem  <!-- режим `js` -->
    "

    <!-- режим `bem` -->
    data-bem='{"link":{}}'

    <!-- режим `attr` -->
    id="my-dom-node"
>
    Содержимое тега <!-- режим `content` -->
</div> <!-- закрывающий элемент тега тоже зависит от режим `tag` -->
```

Подробное описание каждой режим мы рассмотрим ниже. А пока, уделим внимание их синтаксису.

Каждый режим это вызов функции. Нельзя передавать аргументы в сам режим. Тело шаблона это отдельный вызов функции, которая ожидает аргумент.

```js
// Неправильно:
block('b').content('test'); 
// Будет брошена ошибка BEMHTML error: Predicate should not have arguments

// Правильно:
block('b').content()('test');
```

Для входных данных:
```js
{ block: 'link', url: 'https://yandex.ru', content: 'Яндекс' }
```
И шаблона:
```js
block('link')(
    tag()('a'),
    attrs()(function() {
        return { href: this.ctx.url };
    })
);
```
Результат шаблонизации BEMHTML будет: 
```html
<a class="link" href="https://yandex.ru">Яндекс</a>
```

### Описание стандартных режимов

* [def](#def)
* [tag](#tag)
* [attrs](#attrs)
* [content](#content)
* [mix](#mix)
* [js](#js)
* [bem](#bem)
* [cls](#cls)
* [once](#once)
* [replace](#replace)
* [wrap](#wrap)
* [Пользовательские режимы](#%D0%9F%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D1%81%D0%BA%D0%B8%D0%B5-%D0%BC%D0%BE%D0%B4%D1%8B)

#### `def`

```js
/**
 * @param {function|Array|Object[]} value
 */
def()(value)
```
Особый статус имеет режим `def` (сокращение от default), которая отвечает за генерацию результата в целом. В рамках этого режима задан набор и порядок прохождения остальных режимов, а также определена процедура сборки финального представления HTML-элемента или BEMJSON из фрагментов, сгенерированных в остальных режимах. 

Режим является особым и не стоит использовать его без особой надобности. Пользовательский шаблон переопределяющий `def` отключает вызовы остальных режимов по умолчанию.

#### `tag`
```js
/**
 * @param {Function|String} name
 */
tag()(name)
```
HTML-тег. `false` или `''` укажет движку BEMHTML пропустить этап генерации HTML-тега. По умолчанию `div`.


#### `attrs`
```js
/**
 * @param {function|Object} value
 */
attrs()(value)
``` 
Хеш с HTML-атрибутами. Значения атрибутов [будут экранированны функцией attrEscape](https://github.com/bem/bem-xjst/wiki/templates-context#attrescape).


#### `content`
```js
/**
 * @param {*} value
 */
content()(value)
``` 
Дочерние узлы. По умолчанию будет взято из поля content текущего узла BEMJSON.

#### `mix`
```js
/**
 * @param {function|Object|Object[]} mixed
 */
mix()(mixed)
```
БЭМ-сущности, которые нужно [примиксовать](https://ru.bem.info/method/key-concepts/#Микс) к текущей.

Пример использования:
```
block('link').mix()({ block: 'mixed' });
block('button').mix()([ { block: 'mixed' }, { block: 'control' } ]);
block('header').mix()(function() { return { block: 'mixed' }; });
```

#### `js`
```js
/**
 * @param {function|Boolean|Object} value
 */
js()(value)
``` 
JS-параметры. Если значение не falsy, то миксует `i-bem` и добавляет содержимое в JS-параметры. [Подробнее про i-bem и JS-параметры](https://ru.bem.info/technology/i-bem/v2/i-bem-js-params/#Синтаксис-передачи-параметров). Данные [будут экранированны функцией jsAttrEscape](https://github.com/bem/bem-xjst/wiki/templates-context#jsattrescape).


#### `bem`
```js
/**
 * @param {function|Boolean} value
 */
bem()(value)
``` 
Указывает шаблонизатору нужно ли добавлять классы и js-параметры для самой БЭМ-сущности и её миксов. По умолчанию `true`.

#### `cls`
```js
/**
 * @param {function|String} value
 */
cls()(value)
``` 
Добавить произвольный HTML-класс не относящийся к предметной области БЭМ.


### Режимы-хелперы

#### `once`
Для одноразового применения шаблонов. Если шаблон выполнился один раз, то он больше не будет вызван в рамках одного вызова [apply](https://github.com/bem/bem-xjst/wiki/runtime#apply). Пример:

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

#### `replace`
Для подмены текущего узла (сматчились на узел, а рендерим произвольную сущность). Пример:
```js
// BEMJSON
{ block: 'resource' }
```
Шаблоны:
```js
block('link').tag()('a');
block('resource').replace()({ block: 'link' });
```
Результат шаблонизации BEMHTML:
```html
<a class="link"></a>
```
`replace` нельзя использовать для замены себя с оберткой, иначе будет бесконечный цикл.

#### `wrap`
Обернуть текущий узел в экстра разметку в целях HTML-верстки.

Пример:
```js
// BEMJSON
{
    block: 'quote',
    content: 'Docendo discimus'
}
```
Шаблон:
```js
block('quote').wrap()(function() {
    return {
        block: 'wrap',
        content: this.ctx
    };
});
```
Результат шаблонизации BEMHTML:
```html
<div class="wrap">
    <div class="quote">Docendo discimus</div>
</div>
```

## Пользовательские режимы
Вы можете определить свой режим и использовать её в теле шаблона. Пример:
```js
// BEMJSON
{ block: 'control', name: 'username', value: 'miripiruni' }
```
Шаблон:
```js
block('control')(
    mode('id')('username-control'), // Пользовательский режим с именем id
    content()(function() {
        return [
            {
                elem: 'label',
                attrs: { for: apply('id') } // Вызов пользовательского режима
            },
            {
                elem: 'input',
                attrs: {
                    name: this.ctx.name,
                    value: this.ctx.value,
                    id: apply('id'),  // Вызов пользовательского режима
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
    <input class="control__input" name="username" 
        value="miripiruni" id="username-control" />
</div>
```

Подробнее про [apply()](https://github.com/bem/bem-xjst/wiki/runtime#apply).

## BEMTREE

Движком BEMTREE используются только пользовательские режимы, а так же [def](#def), [content](#content). Остальные режимы описанные в документации выше применимы только к BEMHTML.

Читать далее: [что доступно в теле шаблона?](https://github.com/bem/bem-xjst/wiki/templates-context)