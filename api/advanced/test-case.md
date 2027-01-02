# TestCase

`TestCase` 类表示单个测试。此类仅在主线程中可用。如果你正在处理运行时任务，请参阅 [“运行器 API”](/api/advanced/runner#tasks)。

`TestCase` 实例始终有一个值为 `test` 的 `type` 属性。你可以使用它来区分不同的任务类型：

```ts
if (task.type === 'test') {
  task // TestCase
}
```

## project

这引用了测试所属的 [`TestProject`](/api/advanced/test-project)。

## module

这是对定义测试的 [`TestModule`](/api/advanced/test-module) 的直接引用。

## name

这是传递给 `test` 函数的测试名称。

```ts
import { test } from 'vitest'

// [!code word:'the validation works correctly']
test('the validation works correctly', () => {
  // ...
})
```

## fullName

包括所有父套件并用 `>` 符号分隔的测试名称。此测试的完整名称为 "the validation logic > the validation works correctly"：

```ts
import { describe, test } from 'vitest'

// [!code word:'the validation works correctly']
// [!code word:'the validation logic']
describe('the validation logic', () => {
  test('the validation works correctly', () => {
    // ...
  })
})
```

## id

这是测试的唯一标识符。此 ID 是确定性的，在多次运行中相同的测试将具有相同的 ID。ID 基于 [project](/api/advanced/test-project) 名称、模块 ID 和测试顺序。

ID 的格式如下：

```
1223128da3_0_0
^^^^^^^^^^ the file hash
           ^ suite index
             ^ test index
```

::: tip
你可以使用 `vitest/node` 中的 `generateFileHash` 函数来生成文件哈希，该函数自 Vitest 3 起可用：

```ts
import { generateFileHash } from 'vitest/node'

const hash = generateFileHash(
  '/file/path.js', // 相对路径
  undefined // 未设置项目名称或 `undefined`
)
```

:::

::: danger
不要尝试解析 ID。它可能以连字符开头，例如：`-1223128da3_0_0_0`。
:::

## location

测试在模块中定义的位置。只有在配置中启用了 [`includeTaskLocation`](/config/includetasklocation) 时才会收集位置信息。请注意，如果使用了 `--reporter=html`、`--ui` 或 `--browser` 参数，此选项会自动启用。

此测试的位置将等于 `{ line: 3, column: 1 }`：

```ts:line-numbers {3}
import { test } from 'vitest'

test('the validation works correctly', () => {
  // ...
})
```

## parent

父级 [suite](/api/advanced/test-suite)。如果测试是直接在 [模块](/api/advanced/test-module) 内调用的，则父级将是模块本身。

## options

```ts
interface TaskOptions {
  readonly each: boolean | undefined
  readonly fails: boolean | undefined
  readonly concurrent: boolean | undefined
  readonly shuffle: boolean | undefined
  readonly retry: number | undefined
  readonly repeats: number | undefined
  readonly tags: string[] | undefined
  readonly timeout: number | undefined
  readonly mode: 'run' | 'only' | 'skip' | 'todo'
}
```

收集测试时使用的选项。

## tags <Version>4.1.0</Version> {#tags}

隐式或显式分配给测试的 [标签](/guide/test-tags)。

## ok

```ts
function ok(): boolean
```

检查测试是否未使套件失败。如果测试尚未完成或被跳过，它将返回 `true`。

## meta

```ts
function meta(): TaskMeta
```

在测试执行期间附加到测试上的自定义 [元数据](/api/advanced/metadata)。我们可以在测试运行期间通过给 `ctx.task.meta` 对象分配属性来附加元数据。

```ts {3,6}
import { test } from 'vitest'

test('the validation works correctly', ({ task }) => {
  // ...

  task.meta.decorated = false
})
```

如果测试尚未运行完毕，元数据将是一个空对象，除非它定义了静态元数据：

```ts
test('the validation works correctly', { meta: { decorated: true } })
```

自 Vitest 4.1 起，Vitest 会继承定义在 [套件](/api/advanced/test-suite) 上的 [`meta`](/api/advanced/test-suite#meta) 属性。

## result

```ts
function result(): TestResult
```

测试结果。如果测试尚未完成或刚刚开始收集，等于 `TestResultPending` ：

```ts
export interface TestResultPending {
  /**
   * 测试已收集，但尚未完成运行。
   */
  readonly state: 'pending'
  /**
   * 待定测试没有错误。
   */
  readonly errors: undefined
}
```

如果测试被跳过，返回值将是 `TestResultSkipped`：

```ts
interface TestResultSkipped {
  /**
   * 使用 `skip` 或 `todo` 参数跳过测试。
   * 你可以在 `options.mode` 选项中查看使用的是哪种模式。
   */
  readonly state: 'skipped'
  /**
   * 跳过的测试没有错误。
   */
  readonly errors: undefined
  /**
   * 传给 `ctx.skip(note)` 的自定义注释。
   */
  readonly note: string | undefined
}
```

::: tip
如果测试因为其他测试有 `only` 参数而被跳过，则 `options.mode` 将等于 `skip`。
:::

如果测试失败，返回值将是 `TestResultFailed`：

```ts
interface TestResultFailed {
  /**
   * 测试执行失败。
   */
  readonly state: 'failed'
  /**
   * 测试执行过程中出现的错误。
   */
  readonly errors: ReadonlyArray<TestError>
}
```

如果测试通过，返回值将是 `TestResultPassed`：

```ts
interface TestResultPassed {
  /**
   * 测试成功通过。
   */
  readonly state: 'passed'
  /**
   * 测试执行过程中出现的错误。
   */
  readonly errors: ReadonlyArray<TestError> | undefined
}
```

<!-- TODO: translation -->

::: warning
请注意，状态为 `passed` 的测试仍可能附带有错误——如果 `retry` 至少触发了一次，这种情况就可能发生。Use [`attempts()`](#attempts) to see which run produced each error.
:::

The errors of a [replay](#attempts) of a failed seed are not in `errors`. They are only in the attempt of the replay, so each failed run has its errors once in `errors`.

## diagnostic

```ts
function diagnostic(): TestDiagnostic | undefined
```

有关测试的有用信息，例如持续时间、内存使用等：

```ts
interface TestDiagnostic {
  /**
   * 如果测试持续时间超过 `slowTestThreshold`。
   */
  readonly slow: boolean
  /**
   * 测试使用的内存量（字节）。
   * 只有使用 `logHeapUsage` 参数执行测试时，该值才可用。
   */
  readonly heap: number | undefined
  /**
   * 执行测试所需的时间（毫秒）。
   */
  readonly duration: number
  /**
   * 测试开始的时间（毫秒）。
   */
  readonly startTime: number
  /**
   * 测试重试的次数。
   */
  readonly retryCount: number
  /**
   * 重复测试的次数，由 `repeats` 选项设置。
   * 如果测试在重复过程中失败，且未配置 `retry`，则该值可以更小。
   */
  readonly repeatCount: number
  /**
   * 如果第二次重试时测试通过。
   */
  readonly flaky: boolean
}
```

::: info
如果测试尚未被安排运行，`diagnostic()` 将返回 `undefined`。
:::

<!-- TODO: translation -->

## attempts <Version>5.1.0</Version> {#attempts}

```ts
function attempts(): ReadonlyArray<TestAttempt>
```

Results of every run of the test, in execution order. A test runs more than once when [`retry`](/config/retry) or [`repeats`](/api/test#repeats) is configured, and each run produces one entry. Unlike `result()`, which only reports the final outcome and merges errors from all runs except the replays of failed seeds, each attempt keeps its own state, errors and timing.

```ts
interface TestAttempt {
  /**
   * The state of this attempt. `fails` tests are already inverted,
   * so an expected failure is reported as `passed`.
   */
  readonly state: 'passed' | 'failed' | 'skipped'
  /**
   * Errors thrown during this attempt only.
   */
  readonly errors: ReadonlyArray<TestError> | undefined
  /**
   * How long in milliseconds the attempt took to run.
   */
  readonly duration: number
  /**
   * Time in milliseconds when the attempt started.
   */
  readonly startTime: number
  /**
   * The zero-based retry index within the current repeat.
   */
  readonly retryIndex: number
  /**
   * The zero-based repeat index.
   */
  readonly repeatIndex: number
  /**
   * Whether the attempt is the second run of a failed seed. It is not a
   * retry, although it has a `retryIndex` of 1. Its errors are only in this
   * attempt, not in `result().errors`.
   */
  readonly replay: boolean
  /**
   * The seed of `context.random` as 16 hexadecimal digits, if the attempt
   * used it or the functions of `vi.useFakeRandom()`.
   */
  readonly seed: string | undefined
  /**
   * The zero-based index of the entry in the `examples` option, if the
   * attempt ran an example. The examples run before the other repeats, and an
   * example has no seed.
   */
  readonly example: number | undefined
  /**
   * The result of shrinking: the simplest random input that fails in the same way.
   * The errors of every run of the seed are the errors of that input.
   */
  readonly shrink: TestAttemptShrink | undefined
}
```

For example, a test with `retry: 2` that passes on its third run returns:

```ts
[
  { state: 'failed', retryIndex: 0, repeatIndex: 0, errors: [/* ... */] },
  { state: 'failed', retryIndex: 1, repeatIndex: 0, errors: [/* ... */] },
  { state: 'passed', retryIndex: 2, repeatIndex: 0, errors: undefined },
]
```

With [`repeats`](/api/test#repeats), each repeat gets its own seed. Without `retry`, a failed repeat that used its seed runs one more time to check that it fails with the same error. This replay has `replay: true` and `retryIndex: 1`, but it does not count in `diagnostic().retryCount`. Its errors are only in its attempt, not in [`result().errors`](#result):

```ts
[
  { state: 'passed', retryIndex: 0, repeatIndex: 0, seed: 'aae92fc53aaa1d2e' },
  { state: 'failed', retryIndex: 0, repeatIndex: 1, seed: '3fa2c9e1b07d5a44' },
  { state: 'failed', retryIndex: 1, repeatIndex: 1, replay: true, seed: '3fa2c9e1b07d5a44' },
  { state: 'passed', retryIndex: 0, repeatIndex: 2, seed: '5fd3dabb6d1efc9f' },
]
```

After [shrinking](/guide/seeded-tests/shrinking), the last run of the failed seed has `shrink`, and the runs of the seed have the errors of the shrunk input:

```ts
[
  {
    state: 'failed',
    retryIndex: 0,
    repeatIndex: 0,
    seed: '4b22ec81796e2c5c',
    errors: [/* expected [] to deeply equal [ 501 ] */],
  },
  // the second run of the failed seed
  {
    state: 'failed',
    retryIndex: 1,
    repeatIndex: 0,
    replay: true,
    seed: '4b22ec81796e2c5c',
    errors: [/* expected [] to deeply equal [ 501 ] */],
    shrink: {
      tape: 'AQEAAwKr1arVAtHf-sAH',
      shrunk: true,
      timedOut: false,
      originalError: 'AssertionError: expected [ 142, 500, 432 ] to deeply equal [ 142, 891, 914, 546, 714, 500, 432 ]',
      values: 3,
      initialValues: 15,
      runs: 163,
      duration: 412,
      calls: [{ text: 'jobs → [ 501 ]' }],
      callCount: 1,
      reproduced: true,
      example: '{ jobs: [501] }',
    },
  },
]
```

```ts
interface TestAttemptShrink {
  /**
   * `'timeout'` if shrinking did not run, because the test timed out:
   * each shrinking run can take the full timeout.
   */
  skipped?: 'timeout'
  /**
   * The random values of the shrunk input. Replay it with
   * `--replay-seed <seed>:<tape>`, or keep it as `'<seed>:<tape>'` in
   * `seeds`. Only an attempt that shrunk has it.
   */
  tape?: string
  /** Whether shrinking found a simpler input that fails in the same way. */
  shrunk: boolean
  /** Shrinking stopped at the time limit, so a simpler input can exist. */
  timedOut: boolean
  /** The run was cancelled during shrinking, so a simpler input can exist. */
  cancelled?: boolean
  /** The first line of the first error of the failed attempt. */
  originalError?: string
  /** The count of random values of the shrunk input. */
  values: number
  /** The count of random values of the failed attempt. */
  initialValues: number
  /** The count of shrinking runs. */
  runs: number
  /** How long shrinking took, in milliseconds. */
  duration: number
  /**
   * At most 10 random values of the shrunk input in the order of the calls:
   * the value of each outer `span` and `many`, each other call, the call of
   * each fake random function, and each fake timer that the seed changed.
   * Above 10, the values that are not the simplest ones come first.
   */
  calls: {
    /** The call with its arguments and its result. */
    text: string
    /** The place of a call without a label in the code. */
    location?: { file: string; line: number; column: number }
    /** The count of equal calls that follow each other at the same place. */
    count?: number
  }[]
  /** The count of lines of the random values of the shrunk input. */
  callCount: number
  /** Whether the last run of the shrunk input failed in the same way. */
  reproduced: boolean
  /**
   * The values of the outer `span` and `many` calls of the shrunk input as
   * the text of an entry of the `examples` option, if the test read every
   * random value in them and each value has a literal. A long entry has more
   * lines.
   */
  example?: string
}
```

::: info
`attempts()` returns an empty array if the test has not run yet.
:::

## annotations

```ts
function annotations(): ReadonlyArray<TestAnnotation>
```

通过 [`task.annotate`](/guide/test-context#annotate) API，在测试执行过程中添加的 [测试注释](/guide/test-annotations)。

<!-- TODO: translation -->

Each annotation has the `retryIndex` and `repeatIndex` of the [attempt](#attempts) that added it. The output of a failed test shows only the annotations of the attempts with the shown error.

## artifacts <Version>4.0.11</Version> {#artifacts}

```ts
function artifacts(): ReadonlyArray<TestArtifact>
```

通过 `recordArtifact` API，在测试执行过程中记录的 [测试产物](/api/advanced/artifacts)。

## toTestSpecification <Version>4.1.0</Version> {#totestspecification}

```ts
function toTestSpecification(): TestSpecification
```

返回一个新的 [TestSpecification](/api/advanced/test-specification)，可用于过滤或运行此特定测试用例。

## logs <Version>5.0.0</Version> {#logs}

```ts
function logs(): ReadonlyArray<UserConsoleLog>
```

测试执行期间记录的 console 日志。

<!-- TODO: translation -->

```ts
interface UserConsoleLog {
  /**
   * The printed text.
   */
  content: string
  /**
   * The stack trace of the console call. Set only when `printConsoleTrace` is enabled.
   */
  origin?: string
  /**
   * Whether the log comes from browser mode.
   */
  browser?: boolean
  type: 'stdout' | 'stderr'
  /**
   * The id of the task that printed the log.
   */
  taskId?: string
  /**
   * Time in milliseconds when the log was printed.
   */
  time: number
  size: number
  /**
   * The zero-based retry index of the attempt that printed the log.
   */
  retryIndex?: number
  /**
   * The zero-based repeat index of the attempt that printed the log.
   */
  repeatIndex?: number
}
```
