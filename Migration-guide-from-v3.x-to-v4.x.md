[v4.0.0 release notes](https://github.com/bem/bem-xjst/releases/v4.0.0)

## Steps to migrate

1. Use 

```js
block('b1').wrap()(function() {
  return {
    block: 'wrap',
    content: this.ctx
  };
});
```

instead of 

```js
block('b1').wrap().def()(function() {
  return applyCtx({
    block: 'wrap',
    content: this.ctx
  });
});
```