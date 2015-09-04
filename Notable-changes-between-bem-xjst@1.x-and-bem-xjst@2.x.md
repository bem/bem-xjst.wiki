With new compiler came new responsibility, the following breaking (or just surprising) changes were made.

## return values

Default (`def()`) mode of templates MUST return a string now. This string will represent the result of the template execution and will be added to the final HTML output.

```js
block('b1').def()(function() {
  return applyNext();
});
```

## `this._` no more

All helpers have finally migrated to the `this` from `this._`. From now on `this._` will be `undefined`.

```js
block('b1').content()(function() {
  return this.extend({
    block: 'b2'
  }, {
    tag: 'a'
  });
});
```

## `mode('')` no more

Empty mode (`mode('')`) is no longer supported. Template authors are advised to use `oninit` instead:

```js
oninit(function(exports) {
  var proto = exports.BEMContext.prototype;

  proto.cleverSubstring = function cleverSubstring() {
    // ...
  };
});
```

`oninit` is called only once during template compilation.

In case (**ONLY IN THIS CASE**) where template author may need to do something for every block, one should use wildcard block (`block('*')`):

```js
// Will make all blocks have `a` tag
block('*').tag()('a');

// Will wrap all HTML tags in `{` and `}`
block('*').def()(function() {
  return '{' + applyNext() + '}';
});
```

NOTE: This should be used only as the last resort method. The price for using `block('*')` is reduced performance.

## `block(...)` is required in all templates

It is now required to specify block predicate (`block('...')`) in every template.

**VALID:**
```js
block('b1')(
  tag()('a'),
  content()({ block: 'b2' })
);
```

**INVALID:**
```js
match(function() { return this.my.custom.match }).tag()('a');
```

## `this._str` is gone

HTML chunks are no longer pushed to `this._str`. If data needs to be flushed - special `_flush` method should be added to the `BEMContext` prototype.

```js
oninit(function(exports) {
  var proto = exports.BEMContext.prototype;

  proto._flush = function _flush(string) {
    // Send chunk directly to client
    // NOTE: This is just an example, no actual socket implementation
    // is provided by bem-xjst
    socket.send(string);

    // `_flush()` MUST return string value:
    //   * returning input string will make `_flush` act as no-op
    //   * any returned string will be present in resulting HTML
    return '';
  };
});
```

Blocks with overridden `def()` mode, will be flushed in a single chunk (including their contents), unless `.def().xjstOptions({ flush: true })` is used as a predicate.