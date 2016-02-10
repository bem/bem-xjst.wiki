# Входные данные — BEMJSON

## Введение
BEMJSON — простой JS-объект, соблюдающий соглашения о стандартных полях, которые ожидает увидеть шаблонизатор BEM-XJST. Так же в BEMJSON могут быть любые другие поля (пользовательские).

## Стандартные поля BEMJSON
* block {String} имя блока
* mods {Object} хеш модификаторов блока
* elem {String} имя элемента
* elemMods {Object}
* content {*} содержимое сущности
* js {Boolean|Object}
* mix {Object|Array} сужности, которые нужно примиксовать к текущей 
* attrs {Object} хеш аттрибутов
* bem {Boolean} нужно ли рендерить HTML-класс с именем БЭМ-сущности
* cls {String} HTML-класс
* tag {String} HTML-тег