---
title: repeats | 配置
outline: deep
---

# repeats

- **类型:** `number`
- **默认值:** `0`
- **命令行终端:** `--repeats=<number>`

无论结果如何，每个测试都会重复运行指定的次数。使用 [`repeats`](/api/test#repeats) 测试选项的测试将优先于此值。

<<<<<<< HEAD
<!-- TODO: translation -->

适用于验证测试在多次运行中的稳定性。如果测试在任何一次重复中失败，整个测试将被报告为失败。A failure that reaches the [`bail`](/config/bail) limit stops the next repeats. If a repeat calls `skip()`, Vitest skips only this repeat. The test is skipped only if all of its repeats are skipped.
=======
This is useful for verifying that tests are stable across multiple runs. If a test fails on any repetition, the whole test is reported as failed. A failure that reaches the [`bail`](/config/bail) limit stops the next repeats. If a repeat calls `skip()`, Vitest skips only that repeat. The test is skipped only if all of its repeats are skipped.
>>>>>>> ec49d2dce0a2f3ce8fcb20b4a7a1c7c75919e3d5

Each repeat gets its own seed for [`context.random`](/api/random) and [`vi.useFakeRandom`](/api/vi#vi-usefakerandom). See [Seeded Tests](/guide/seeded-tests/).

Because the test option takes precedence, `--repeats` does not change a test with its own `repeats`. To run more repeats of some tests in one CI job, set `repeats` on a [tag](/guide/test-tags) in the config instead of on the tests:

```ts [vitest.config.ts]
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    tags: [
      { name: 'simulation', repeats: process.env.NIGHTLY ? 1999 : 99 },
    ],
  },
})
```
