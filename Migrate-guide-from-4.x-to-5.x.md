[5.0.0 release notes](https://github.com/bem/bem-xjst/releases/tag/v5.0.0)


### `elemMatch` are deprecated
Please use `.elem('*').match(function() { ... })`.


### More than just bemhtml rendering

**BEM-XJST breaking changes**: BEM-XJST now supports two template engines — BEMHTML for getting HTML output and BEMTREE for getting BEMJSON.
Usage example:

```js
// v4.x
var bemxjst = require('bem-xjst');
// bemxjst are single render engine BEMHTML with compile() and generate() methods

// v5.x
var bemxjst = require('bem-xjst');
// Now bemjxst have two engine getters: bemhtml and bemtree
var bemhtml = bemxjst.bemhtml;

var templates = bemhtml.compile(...);
var HTML = templates.apply(/* BEMJSON */);
```