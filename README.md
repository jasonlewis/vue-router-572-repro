# Vue Router 5.7.2 typed-router plugin reproduction

## Reproduce

Tested with Node.js 24.22.1.

```sh
npm ci
npm run check
```

Expected: the type-check succeeds.

Actual: the plugin throws `TypeError: ast.forEachChild is not a function`, and
`vue-tsc` reports TS1360 on `App.vue`.

Changing only `vue-router` to `5.7.1` and reinstalling makes the check pass.
The regression was introduced in [vuejs/router#3024](https://github.com/vuejs/router/pull/3024).
