# Входные данные — BEMJSON

## Введение
BEMJSON — простой JS-объект, соблюдающий соглашения о стандартных полях, которые ожидает увидеть шаблонизатор BEM-XJST. Так же в BEMJSON могут быть любые другие поля (пользовательские).

## Соглашение о полях BEMJSON
* `block` {String} имя блока
* `mods` {Object} хеш модификаторов блока  (не будет учитываться если не указан блок)
* `elem` {String} имя элемента
* `elemMods` {Object}  хеш модификаторов элемента (не будет учитываться если не указан элемент)
* `content` {*} содержимое сущности
* `js` {Boolean|Object} js-параметры (если не falsy, то миксует i-bem и добавляет содержимое в js-параметры)
* `mix` {Object|Array} сущности, которые нужно примиксовать к текущей 
* `attrs` {Object} хеш аттрибутов
* `bem` {Boolean} нужно ли рендерить HTML-класс с именем БЭМ-сущности
* `cls` {String} HTML-класс
* `tag` {String} HTML-тег (пустая строка укажет шаблонизатору не выводить тег)

Пользователь может добавлять любые другие поля с данными на своё усмотрение, чтобы потом использовать их в теле шаблона.

## Примеры

Пример 1: control__input_type_search
```js
{
  block: 'control',
  elem: 'input',
  elemMods: { type: 'search' }
}
```

Пример 2: параграф с id и i-bem
```js
{
  block: 'para',
  tag: 'p',
  js: true,
  content: 'test',
  attrs: { id: 'uniq' }
}
// В результате шаблонизации по умолчанию:
<p class="para i-bem" data-bem='{"para":{}}' id="uniq">test</p>
```

Пример 3: простой текст на выходе
```js
{ tag: '', content: 'stop' }
// В результате шаблонизации по умолчанию выведет просто `stop`
```

Пример 4: дерево БЭМ-сущностей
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
      content: '...'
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