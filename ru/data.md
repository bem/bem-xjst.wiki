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

`js` {Boolean|Object} js-параметры (если не falsy, то миксует i-bem и добавляет содержимое в js-параметры)

### mix

`mix` {Object|Array} сущности, которые нужно примиксовать к текущей 


### attrs

`attrs` {Object} хеш HTML-атрибутов


### bem

`bem` {Boolean} нужно ли рендерить HTML-класс с именем БЭМ-сущности

### cls

`cls` {String} HTML-класс

### tag

`tag` {String} HTML-тег (`null`, `0`, `NaN`, `false`, `''` укажет шаблонизатору не выводить тег)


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

### Пример 3: простой текст на выходе
```js
{ tag: '', content: 'start' }
// В результате шаблонизации BEMHTML: 
'start' 
// Так как tag === '', то BEMHTML пропустить этап генерации HTML-тега.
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