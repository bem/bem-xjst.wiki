# Входные данные — BEMJSON

## Введение
Фактически любой JS-объект уже можно считать BEMJSON-ом. Но, чтобы управлять результатом шаблонизации нам понадобятся стандартные поля, которые BEM-XJST ожидает.

## Соглашение о стандартных полях BEMJSON

### block

`block` {String} имя блока. Пример:

```js
{ block: 'page' }
```

### content

`content` {*} Дочерние узлы. Пример:
```js
{
    block: 'page'
    content: [
        { block: 'header'},
        { block: 'content', content: '…' },
        '© 2017'
    ]
}
```

### mods

`mods` {Object} хеш модификаторов блока. Ключами могу быть любые валидные ключи для js-объектов. Значениями могут быть строки или булев тип. Пример:
```js
// BEMJSON
{
    block: 'tab',
    mods: { name: 'index', visible: true }
}
// Результат шаблонизации BEMHTML: '<div class="tab tab_name_index tab_visible"></div>'
```

На узел, в котором описан блок с модификатором будут матчится шаблоны и на этот блок и шаблоны на этот блок с подходящими модификаторами:
```js
block('page').tag()('body');
block('page').mod('type', 'index').mix()({ block: 'mixed' });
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
// Результат шаблонизации BEMHTML: '<div class="control__input control__input_type_search"></div>'
```


### elem
`elem` {String} имя элемента. Пример:
```js
{
    block: 'page',
    content: {
        // В этом узле блок указывать не обязательно, он будет взят из контекста (page).
        elem: 'header'
    }
}
```


### elemMods

`elemMods` {Object}  хеш модификаторов элемента. `elemMods` не будет учитываться если не указан элемент.
```js
{
    block: 'page',
    elem: 'header',
    elemMods: { type: 'search' }
}
```


### js

`js` {Boolean|Object} js-параметры. Если значение не falsy, то миксует i-bem и добавляет содержимое в js-параметры.
```js
{
   block: 'link',
   js: true
}
// Результат: '<div class="link i-bem" data-bem='{"link":{}}'></div>'
```

Значения будут экранированы:
```js
{
   block: 'link',
   js: { title: 'film "Sid&Nancy"' }
}
// Результат: '<div class="link i-bem" data-bem='{"link":{title:"&#39;Sid&amp;Nancy&#39;"}}'></div>'
```

### mix

`mix` {Object|Array} БЭМ-сущности, которые нужно примиксовать к текущей.
```js
{
    block: 'link',
    mix: { block: 'controller' }
}
// Результат: '<div class="link controller"></div>'
``` 


### attrs

`attrs` {Object} хеш HTML-атрибутов. Все значения будут экранированы. Пример:
```js
{
    attrs: {
        id: 'anchor',
        name: 'Мультфильм "Tom & Jerry"'
    }
}
// Результат: '<div id="anchor" name="Мультфильм &quot;Tom &amp; Jerry&quot;"></div>'
```


### bem

`bem` {Boolean} указывает шаблонизатору нужно ли пропустить этап генерации HTML-класса с именем БЭМ-сущности.
```js
{
    block: 'menu',
    elem: 'item',
    bem: false
}
// Результат: '<div></div>'
```


### cls

`cls` {String} HTML-класс не пренадлежащий к БЭМ-предметной области (блок-элемент-модификатор). Примером использования может послужить применение [микроформатов](http://microformats.org/) и семантической разметки из [schema.org](https://schema.org/).

```js
{
    block: 'user',
    cls: 'vcard',
    content: 'Андрей Линде'
}
// Результат: '<div class="user vcard">Андрей Линде</div>'
```

### tag

`tag` {String|*} HTML-тег. `null`, `0`, `NaN`, `false`, `''` укажет движку BEMHTML пропустить этап генерации HTML-тега.
```js
{
    tag: false,
    content: 'start'
}
// В результате шаблонизации BEMHTML будет строка 'start'
```

### Пользовательские поля

Вы можете добавлять любые другие поля с данными, чтобы потом обработать их теле шаблона по своему усмотрению.

## Примеры BEMJSON

Пример 1: элемент с модификатором
```js
{
  block: 'control',
  mods: { type: 'nav', visible: true },
  elem: 'input',
  elemMods: { type: 'search' }
}
// В результате шаблонизации BEMHTML:
'<div class="control control__input_type_search"></div>'
```

### Пример 2: Блок `map` с атрибутом `id` и включенной поддержкой `i-bem`
```js
{
  block: 'map',
  js: true,
  attrs: { id: 'metro' }
}
// В результате шаблонизации BEMHTML:
'<div class="map i-bem" data-bem='{"map":{}}' id="metro"></div>'
```

### Пример 4: дерево БЭМ-сущностей
```js
{
  block: 'page',
  content: [
    {
      block: 'header',
      content: {
        block: 'link',
        content: 'Logo',
        attrs: { href: '/' }
       }
    },
    {
      block: 'content',
      mix: { block: 'page', elem: 'content' },
      content: '…'
    }
    {
      block: 'footer',
      content: '© 2016'
    }
  ]
}
```


***

Читать далее: [шаблоны](https://github.com/bem/bem-xjst/wiki/templates)