---
title: restoreRandom | Config
outline: deep
---

<<<<<<< HEAD
<!-- TODO: translation -->

# restoreRandom <Experimental /> <Version type="experimental">5.2.0</Version> {#restorerandom}
=======
# restoreRandom <Version>5.2.0</Version> {#restorerandom}
>>>>>>> ec49d2dce0a2f3ce8fcb20b4a7a1c7c75919e3d5

- **Type:** `boolean`
- **Default:** `false`

Should Vitest automatically call [`vi.useRealRandom()`](/api/vi#vi-userealrandom) before each test. Then each test starts with the real `Math.random`, `crypto` and `node:crypto` functions, also if an earlier test called [`vi.useFakeRandom()`](/api/vi#vi-usefakerandom) and did not restore them.

```js [vitest.config.js]
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    restoreRandom: true,
  },
})
```

Vitest restores the functions before the `beforeEach` hooks, so a `beforeEach` hook can call `vi.useFakeRandom()`. A call at the top level of a file or in `beforeAll` has no effect in the tests.

Vitest restores only the global functions and `node:crypto`. A module that kept a reference to the fake functions when it loaded, for example lodash after a setup file called `vi.useFakeRandom()`, still returns seeded values.

This option cannot be used together with [`fakeRandom.enableGlobally`](/config/fakerandom#fakerandom-enableglobally).
