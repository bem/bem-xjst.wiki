# Входные данные — BEMJSON

## Введение
Любой JS-объект уже можно считать BEMJSON-ом. Но, чтобы управлять результатом шаблонизации нам понадобятся стандартные поля, которые bem-xjst ожидает.

## Соглашение о стандартных полях BEMJSON

* [block](#block)
* [elem](#elem)
* [mods](#mods)
* [elemMods](#elemMods)
* [content](#content)
* [mix](#mix)
* [bem](#bem)
* [js](#js)
* [attrs](#attrs)
* [cls](#cls)
* [tag](#tag)
* [Пользовательские поля](#%D0%9F%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D1%81%D0%BA%D0%B8%D0%B5-%D0%BF%D0%BE%D0%BB%D1%8F)


### block

`block` _{String}_ имя блока. Пример:

```js
{ block: 'page' }
```

### elem
`elem` _{String}_ имя элемента. Пример:
```js
{
    block: 'page',
    content: {
        // В этом узле блок указывать не обязательно, он будет взят из контекста (page).
        elem: 'header'
    }
}
```

### mods

`mods` _{Object}_ хеш модификаторов блока. Ключами могу быть любые валидные ключи для JS-объектов. Значения могут быть типа `String` или `Boolean`. Пример:
```js
// BEMJSON
{
    block: 'tab',
    mods: { name: 'index', visible: true }
}
```
Результат шаблонизации BEMHTML:
```html
<div class="tab tab_name_index tab_visible"></div>
```


`mods` будет проигнорирован если указаны `elem` и `elemMods`. Пример:
```js
// BEMJSON
{
    block: 'control',
    // Будет проигнорирован так как указаны elem и elemMods
    mods: { type: 'nav' },
    elem: 'input', 
    elemMods: { type: 'search' }
}
```

Результат шаблонизации BEMHTML:
```html
<div class="control__input control__input_type_search"></div>
```


### elemMods

`elemMods` _{Object}_ хеш модификаторов элемента. `elemMods` не будет учитываться если не указан элемент.
```js
{
    block: 'page',
    elem: 'header',
    elemMods: { type: 'search' }
}
```


### content

`content` _{*}_ Дочерние узлы. Пример:
```js
{
    block: 'page'
    content: [
        { block: 'header'},
        { block: 'article', content: '…' },
        '© 2017'
    ]
}
```


### mix

`mix` _{Object|Object[]}_ БЭМ-сущности, которые нужно примиксовать к текущей.
```js
{
    block: 'link',
    mix: { block: 'controller' }
}
```
Результат шаблонизации BEMHTML:
```html
<div class="link controller"></div>
``` 

### js

`js` _{Boolean|Object}_ JS-параметры. Если значение не falsy, то миксует `i-bem` и добавляет содержимое в JS-параметры.
```js
{
   block: 'link',
   js: true
}
```
Результат шаблонизации BEMHTML:
```html
<div class="link i-bem" data-bem='{"link":{}}'></div>
```

Значения будут экранированы:
```js
{
   block: 'link',
   js: { title: 'film "Sid & Nancy"' }
}
```
Результат шаблонизации BEMHTML:
```html
<div class="link i-bem" data-bem='{"link":{title:"&#39;Sid &amp; Nancy&#39;"}}'></div>
```


### bem

`bem` {Boolean} указывает шаблонизатору нужно ли пропустить этап генерации HTML-класса с именем БЭМ-сущности.
```js
{
    block: 'menu',
    elem: 'item',
    bem: false
}
```
Результат шаблонизации BEMHTML:
```html
<div></div>
```


### attrs

`attrs` _{Object}_ хеш HTML-атрибутов. Все значения будут экранированы. Пример:
```js
{
    attrs: {
        id: 'anchor',
        name: 'Мультфильм "Tom & Jerry"'
    }
}
```
Результат шаблонизации BEMHTML:
```html
<div id="anchor" name="Мультфильм &quot;Tom &amp; Jerry&quot;"></div>
```


### cls

`cls` _{String}_ HTML-класс не пренадлежащий к БЭМ-предметной области (блок-элемент-модификатор). Например, применение [микроформатов](http://microformats.org/) или семантической разметки из [schema.org](https://schema.org/).

```js
{
    block: 'user',
    cls: 'vcard',
    content: 'Андрей Линде'
}
```
Результат шаблонизации BEMHTML:
```html
<div class="user vcard">Андрей Линде</div>
```


### tag

`tag` _{Boolean|String}_ HTML-тег. `false` или `''` укажет движку BEMHTML пропустить этап генерации HTML-тега.
```js
{
    tag: false,
    content: 'start'
}
```
Результат шаблонизации BEMHTML:
```html
start
```


### Пользовательские поля

Вы можете добавлять любые другие поля с данными, чтобы потом обработать их теле шаблона по своему усмотрению. Пример:
```js
{
    block: 'link'
    url: '/',
    target: '_blank'
}
```

***

Читать далее: [шаблоны](https://github.com/bem/bem-xjst/wiki/templates)