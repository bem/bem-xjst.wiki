[v8.0.0 release notes](https://github.com/bem/bem-xjst/releases/v8.0.0)

## Steps to migrate

1. You need to replace `mix()` to  `addMix()`, `attrs()` to `addAttrs()`, `js()` to  `addJs()`. Behaviour will be the same.

2. If you develop common library you must use `add*`-modes as users may need to extend template values via BEMJSON.

3. You should use `mix()` or `attrs()` to override third-party code (for example from block library) to skip mixes or attributes that you don’t need.