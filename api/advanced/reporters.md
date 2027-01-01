# 报告器 {#reporters}

::: warning
这是一个高级 API。如果我们只想配置内置的报告器，请阅读 ["报告器"](/guide/reporters) 指南。
:::

Vitest 拥有自己的测试运行生命周期。这些生命周期通过报告器的方法来表示：

<<<<<<< HEAD
<!--@include: ./reporters-life-cycle.md-->
=======
- [`onInit`](#oninit)
- [`onTestRunStart`](#ontestrunstart)
  - [`onTestModuleQueued`](#ontestmodulequeued)
  - [`onTestModuleCollected`](#ontestmodulecollected)
  - [`onTestModuleStart`](#ontestmodulestart)
    - [`onTestSuiteReady`](#ontestsuiteready)
      - [`onHookStart(beforeAll)`](#onhookstart)
      - [`onHookEnd(beforeAll)`](#onhookend)
        - [`onTestCaseReady`](#ontestcaseready)
          - [`onTestCaseAnnotate`](#ontestcaseannotate) <Version>3.2.0</Version> <Deprecated />
          - [`onTestCaseArtifactRecord`](#ontestcaseartifactrecord) <Version>4.0.11</Version>
          - [`onHookStart(beforeEach)`](#onhookstart)
          - [`onHookEnd(beforeEach)`](#onhookend)
          - [`onHookStart(afterEach)`](#onhookstart)
          - [`onHookEnd(afterEach)`](#onhookend)
          - [`onTestCaseShrink`](#ontestcaseshrink) <Version>5.2.0</Version>
        - [`onTestCaseResult`](#ontestcaseresult)
      - [`onHookStart(afterAll)`](#onhookstart)
      - [`onHookEnd(afterAll)`](#onhookend)
    - [`onTestSuiteResult`](#ontestsuiteresult)
  - [`onTestModuleEnd`](#ontestmoduleend)
  - [`onCoverage`](#oncoverage)
- [`onTestRunEnd`](#ontestrunend)
>>>>>>> ec49d2dce0a2f3ce8fcb20b4a7a1c7c75919e3d5

除非被跳过，否则单个模块中的测试和 reporters 将按顺序报告。所有跳过的测试将在 reporters 测试套件或模块的末尾报告。

请注意，由于测试模块可以并行运行，Vitest 将并行报告它们。

本指南列出了所有支持的报告器方法。不过，别忘了，与其创建自己的 报告器 ，我们可以 [扩展现有的报告器](/guide/advanced/reporters)：

```ts [custom-reporter.js]
import { BaseReporter } from 'vitest/node'

export default class CustomReporter extends BaseReporter {
  onTestRunEnd(testModules, errors) {
    console.log(testModule.length, 'tests finished running')
    super.onTestRunEnd(testModules, errors)
  }
}
```

## onInit

```ts
function onInit(vitest: Vitest): Awaitable<void>
```

当 [Vitest](/api/advanced/vitest) 初始化或启动时，但在测试被过滤之前，会调用此方法。

::: info
在内部，这个方法在 [`vitest.start`](/api/advanced/vitest#start)、[`vitest.standalone`](/api/advanced/vitest#standalone) 或 [`vitest.mergeReports`](/api/advanced/vitest#mergereports) 中调用。例如，如果我们使用 API，请确保根据我们的需要调用其中一个，然后再调用 [`vitest.runTestSpecifications`](/api/advanced/vitest#runtestspecifications)。内置的 CLI 将始终按正确的顺序运行方法。
:::

请注意，我们还可以通过 [`project`](/api/advanced/test-project) 属性从测试用例、套件和测试模块中访问 `vitest` 实例，但在此方法中存储对 `vitest` 的引用也可能有用。

::: details 示例
```ts
import type { Reporter, TestSpecification, Vitest } from 'vitest/node'

class MyReporter implements Reporter {
  private vitest!: Vitest

  onInit(vitest: Vitest) {
    this.vitest = vitest
  }

  onTestRunStart(specifications: TestSpecification[]) {
    console.log(
      specifications.length,
      'test files will run in',
      this.vitest.config.root,
    )
  }
}

export default new MyReporter()
```

:::

## onBrowserInit {#onbrowserinit}

```ts
function onBrowserInit(project: TestProject): Awaitable<void>
```

当浏览器实例初始化时调用此方法。它接收为其初始化浏览器的项目的实例。调用此方法时，`project.browser` 将始终被定义。

## onTestRunStart

```ts
function onTestRunStart(
  specifications: TestSpecification[]
): Awaitable<void>
```

当新的测试运行开始时调用此方法。它接收计划运行的 [TestSpecification](/api/advanced/test-specification) 数组。此数组是只读的，仅用于信息目的。

如果 Vitest 没有找到任何要运行的测试文件，此事件将以空数组调用，然后 [`onTestRunEnd`](#ontestrunend) 将立即被调用。

::: details 示例
```ts
import type { Reporter, TestSpecification } from 'vitest/node'

class MyReporter implements Reporter {
  onTestRunStart(specifications: TestSpecification[]) {
    console.log(specifications.length, 'test files will run')
  }
}

export default new MyReporter()
```

:::

## onTestRunEnd

```ts
function onTestRunEnd(
  testModules: ReadonlyArray<TestModule>,
  unhandledErrors: ReadonlyArray<SerializedError>,
  reason: TestRunEndReason
): Awaitable<void>
```

当所有测试完成运行并且覆盖率合并了所有报告（如果启用）时调用此方法。请注意，我们可以在 [`onCoverage`](#oncoverage) 钩子中获取覆盖率信息。

它接收一个只读的测试模块列表。我们可以通过 [`testModule.children`](/api/advanced/test-collection) 属性遍历它以报告状态和错误（如果有）。

第二个参数是 Vitest 无法归因于任何测试的未处理错误的只读列表。这些错误可能发生在测试运行之外，例如插件中的错误，或者在测试运行中作为未等待函数的副作用（例如，在测试完成后抛出错误的超时）。

第三个参数指示测试运行结束的原因：

- `passed`: 测试运行正常结束，没有错误
- `failed`: 测试运行至少有一个错误（由于收集期间的语法错误或测试执行期间的实际错误）
- `interrupted`: 测试被 [`vitest.cancelCurrentRun`](/api/advanced/vitest#cancelcurrentrun) 调用或在终端中按下 `Ctrl+C` 中断（请注意，在这种情况下仍然有可能导致测试失败）

如果 Vitest 没有找到任何要运行的测试文件，此事件将以空的模块和错误数组调用，状态将取决于 [`config.passWithNoTests`](/config/passwithnotests) 的值。

::: details 示例
```ts
import type {
  Reporter,
  SerializedError,
  TestModule,
  TestRunEndReason,
  TestSpecification
} from 'vitest/node'

class MyReporter implements Reporter {
  onTestRunEnd(
    testModules: ReadonlyArray<TestModule>,
    unhandledErrors: ReadonlyArray<SerializedError>,
    reason: TestRunEndReason,
  ) {
    if (reason === 'passed') {
      testModules.forEach(module => console.log(module.moduleId, 'succeeded'))
    }
    else if (reason === 'failed') {
      // 注意，这将跳过套件中可能的错误
      // 我们可以从 testSuite.errors() 中获取它们
      for (const testCase of testModules.children.allTests()) {
        if (testCase.result().state === 'failed') {
          console.log(testCase.fullName, 'in', testCase.module.moduleId, 'failed')
          console.log(testCase.result().errors)
        }
      }
    }
    else {
      console.log('test run was interrupted, skipping report')
    }
  }
}

export default new MyReporter()
```

:::

## onCoverage

```ts
function onCoverage(coverage: unknown): Awaitable<void>
```

当覆盖率结果处理完毕后调用此钩子。覆盖率提供者的报告器在此钩子之后调用。`coverage` 的类型取决于 `coverage.provider`。对于 Vitest 的默认内置提供者，我们可以从 `@vitest/istanbul-lib-coverage` 包中导入类型：

```ts
import type { CoverageMap } from '@vitest/istanbul-lib-coverage'

declare function onCoverage(coverage: CoverageMap): Awaitable<void>
```

如果 Vitest 没有执行任何覆盖率，则不会调用此钩子。

## onTestModuleQueued

```ts
function onTestModuleQueued(testModule: TestModule): Awaitable<void>
```

在 Vitest 导入设置文件和测试模块本身之前调用此方法。这意味着 `testModule` 还没有 [`children`](/api/advanced/test-suite#children)，但我们可以开始将其报告为下一个要运行的测试。

## onTestModuleCollected

```ts
function onTestModuleCollected(testModule: TestModule): Awaitable<void>
```

当文件中的所有测试都被收集时调用此方法，这意味着 [`testModule.children`](/api/advanced/test-suite#children) 集合已填充，但测试还没有任何结果。

## onTestModuleStart

```ts
function onTestModuleStart(testModule: TestModule): Awaitable<void>
```

在 [`onTestModuleCollected`](#ontestmodulecollected) 之后立即调用此方法，除非 Vitest 在收集模式下运行（[`vitest.collect()`](/api/advanced/vitest#collect) 或 CLI 中的 `vitest collect`），在这种情况下，根本不会调用它，因为没有要运行的测试。

## onTestModuleEnd

```ts
function onTestModuleEnd(testModule: TestModule): Awaitable<void>
```

当模块中的每个测试完成运行时调用此方法。这意味着 [`testModule.children`](/api/advanced/test-suite#children) 中的每个测试都将有一个不等于 `pending` 的 `test.result()`。

## onHookStart

```ts
function onHookStart(context: ReportedHookContext): Awaitable<void>
```

当以下任何钩子开始运行时调用此方法：

- `beforeAll`
- `afterAll`
- `beforeEach`
- `afterEach`

如果 `beforeAll` 或 `afterAll` 开始，`entity` 将是 [`TestSuite`](/api/advanced/test-suite) 或 [`TestModule`](/api/advanced/test-module)。

如果 `beforeEach` 或 `afterEach` 开始，`entity` 将始终是 [`TestCase`](/api/advanced/test-case)。

::: warning
如果钩子在测试运行期间没有运行，则不会调用 `onHookStart` 方法。
:::

## onHookEnd

```ts
function onHookEnd(context: ReportedHookContext): Awaitable<void>
```

当以下任何钩子完成运行时调用此方法：

- `beforeAll`
- `afterAll`
- `beforeEach`
- `afterEach`

如果 `beforeAll` 或 `afterAll` 完成，`entity` 将是 [`TestSuite`](/api/advanced/test-suite) 或 [`TestModule`](/api/advanced/test-module)。

如果 `beforeEach` 或 `afterEach` 完成，`entity` 将始终是 [`TestCase`](/api/advanced/test-case)。

::: warning
如果钩子在测试运行期间没有运行，则不会调用 `onHookEnd` 方法。
:::

## onTestSuiteReady

```ts
function onTestSuiteReady(testSuite: TestSuite): Awaitable<void>
```

在套件开始运行其测试之前调用此方法。如果套件被跳过，也会调用此方法。

如果文件没有任何套件，则不会调用此方法。考虑使用 `onTestModuleStart` 来覆盖此用例。

## onTestSuiteResult

```ts
function onTestSuiteResult(testSuite: TestSuite): Awaitable<void>
```

在套件完成运行测试后调用此方法。如果套件被跳过，也会调用此方法。

如果文件没有任何套件，则不会调用此方法。考虑使用 `onTestModuleEnd` 来覆盖此用例。

## onTestCaseReady

```ts
function onTestCaseReady(testCase: TestCase): Awaitable<void>
```

在测试开始运行或被跳过之前调用此方法。请注意，`beforeEach` 和 `afterEach` 钩子被视为测试的一部分，因为它们可能会影响结果。

::: warning
请注意，当调用 `onTestCaseReady` 时，[`testCase.result()`](/api/advanced/test-case#result) 可能已经具有 `passed` 或 `failed` 状态。如果测试运行得太快，并且 `onTestCaseReady` 和 `onTestCaseResult` 被安排在同一微任务中运行，则可能发生这种情况。
:::

## onTestCaseResult

```ts
function onTestCaseResult(testCase: TestCase): Awaitable<void>
```

当测试完成运行或刚刚被跳过时调用此方法。请注意，如果有 `afterEach` 钩子，这将在 `afterEach` 钩子完成后调用。

此时，[`testCase.result()`](/api/advanced/test-case#result) 已不再是挂起状态。

## onTestCaseAnnotate <Version>3.2.0</Version> <Deprecated /> {#ontestcaseannotate}

::: warning
This hook will be removed in the next major version. Annotations will be reported via [`onTestCaseArtifactRecord`](#ontestcaseartifactrecord) with the `vitest:annotation` type instead.

Until then, `onTestCaseArtifactRecord` does not receive annotations. To support both versions, implement both hooks:

```ts
class MyReporter implements Reporter {
  onTestCaseAnnotate(testCase: TestCase, annotation: TestAnnotation) {
    // report the annotation
  }

  onTestCaseArtifactRecord(testCase: TestCase, artifact: TestArtifact) {
    if (artifact.type === 'vitest:annotation') {
      this.onTestCaseAnnotate(testCase, artifact.annotation)
    }
  }
}
```
:::

```ts
function onTestCaseAnnotate(
  testCase: TestCase,
  annotation: TestAnnotation,
): Awaitable<void>
```

`onTestCaseAnnotate` 是与 [`context.annotate`](/guide/test-context#annotate) 方法配套使用的钩子。当你在测试中调用 annotate 后， Vitest 会将注解内容序列化，并将其发送到主线程，从而让报告器可以处理这些附加信息。

如果在注解中指定了文件路径， Vitest 会将附件保存到一个独立的目录（该目录通过 [`attachmentsDir`](/config/attachmentsdir) 配置），并自动更新 path 属性，使其指向存储后的文件位置。

## onTestCaseArtifactRecord <Version>4.0.11</Version> {#ontestcaseartifactrecord}

```ts
function onTestCaseArtifactRecord(
  testCase: TestCase,
  artifact: TestArtifact,
): Awaitable<void>
```

`onTestCaseArtifactRecord` 钩子与 [`recordArtifact`](/api/advanced/artifacts#recordartifact) 工具相关联。当调用 `recordArtifact` 时，Vitest 会将其序列化并将相同的附件发送到主线程，报告器可以在那里与其交互。

如果指定了路径，Vitest 会将其存储在单独的目录中（由 [`attachmentsDir`](/config/attachmentsdir) 配置），并修改 `path` 属性以引用它。

<<<<<<< HEAD
注意：注解，[即使它们是基于此功能构建的](/api/advanced/artifacts#relationship-with-annotations)，出于向后兼容性原因，在下一个主要版本之前不会触发此钩子，也不会出现在 `task.artifacts` 数组中。
=======
Note: annotations, [even though they're built on top of this feature](/api/advanced/artifacts#relationship-with-annotations), won't hit this hook and won't appear in the `task.artifacts` array for backwards compatibility reasons until the next major version.

## onTestCaseShrink <Version>5.2.0</Version> {#ontestcaseshrink}

```ts
function onTestCaseShrink(
  testCase: TestCase,
  progress: TestShrinkProgress,
): Awaitable<void>

interface TestShrinkProgress {
  // the count of runs so far
  runs: number
  // the count of random values of the simplest input so far
  values: number
  // the count of random values of the failed attempt
  initialValues: number
}
```

Vitest calls this method when [shrinking](/guide/seeded-tests/shrinking) of a failed test starts, and then at most once every 100 ms. The calls happen only between runs of the test, so a slow test is reported less often. Each shrinking run calls the `beforeEach`, `afterEach` and `aroundEach` hooks again, so Vitest also calls [`onHookStart`](#onhookstart) and [`onHookEnd`](#onhookend) for each run, as for a retry.

Shrinking runs do not report their logs, annotations and artifacts. Only the last run, which runs the shrunk input again, calls `onUserConsoleLog`, [`onTestCaseAnnotate`](#ontestcaseannotate) and [`onTestCaseArtifactRecord`](#ontestcaseartifactrecord).

When shrinking ends, Vitest calls [`onTestCaseResult`](#ontestcaseresult), and the attempt has the result in [`shrink`](/api/advanced/test-case#attempts).
>>>>>>> ec49d2dce0a2f3ce8fcb20b4a7a1c7c75919e3d5
