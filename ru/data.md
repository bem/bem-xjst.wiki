# Входные данные — BEMJSON

## Введение
Фактически любой JS-объект уже можно считать BEMJSON-ом. Но, чтобы управлять результатом шаблонизации нам понадобятся стандартные поля, которые BEM-XJST ожидает.

## Соглашение о стандартных полях BEMJSON
1. `block` {String} имя блока
1. `mods` {Object} хеш модификаторов блока  (не будет учитываться если не указан блок)
1. `elem` {String} имя элемента
1. `elemMods` {Object}  хеш модификаторов элемента (не будет учитываться если не указан элемент)
1. `content` {*} содержимое сущности
1. `js` {Boolean|Object} js-параметры (если не falsy, то миксует i-bem и добавляет содержимое в js-параметры)
1. `mix` {Object|Array} сущности, которые нужно примиксовать к текущей 
1. `attrs` {Object} хеш HTML-атрибутов
1. `bem` {Boolean} нужно ли рендерить HTML-класс с именем БЭМ-сущности
1. `cls` {String} HTML-класс
1. `tag` {String} HTML-тег (`null`, `0`, `NaN`, `false`, `''` укажет шаблонизатору не выводить тег)

Вы можете добавлять любые другие поля с данными, чтобы потом обработать их теле шаблона по своему усмотрению.

## Примеры BEMJSON

Пример 1: элемент с модификатором
```js
{
  block: 'control',
  elem: 'input',
  elemMods: { type: 'search' }
}
// В результате шаблонизации BEMHTML:
'<div class="control__input_type_search"></div>'
```

### Пример 2: параграф с атрибутом `id` и включенной поддержкой `i-bem`
```js
{
  block: 'para',
  tag: 'p',
  js: true,
  content: 'test',
  attrs: { id: 'uniq' }
}
// В результате шаблонизации BEMHTML:
'<p class="para i-bem" data-bem=\'{"para":{}}\' id="uniq">test</p>'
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