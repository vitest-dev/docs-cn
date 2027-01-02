---
title: 报告器 | 指南
outline: deep
---

# 报告器 {#reporters}

Vitest 提供了几种内置报告器，以不同格式显示测试输出，以及使用自定义报告器的能力。你可以使用 `--reporter` 命令行选项，或者在你的 `outputFile` [配置选项](/config/reporters) 中加入 `reporters` 属性来选择不同的报告器。如果未指定报告器，Vitest 将根据运行环境 [自动选择报告器](#default-configuration)。

通过命令行使用报告器:

```bash
npx vitest --reporter=verbose
```

通过配置文件 [`vitest.config.ts`](/config/) 使用报告器:

```ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    reporters: ['verbose'],
  },
})
```

某些报告器可以通过传递附加选项进行自定义。具体选项将在下面的章节中介绍。

```ts
export default defineConfig({
  test: {
    reporters: ['default', ['junit', { suiteName: 'UI tests' }]],
  },
})
```

## 默认配置 {#default-configuration}

当未配置 `reporters` 时，Vitest 使用以下报告器：

- 在普通终端运行时使用 [`default`](#default-reporter)
- 当 Vitest 检测到 AI 编码智能体时使用 [`minimal`](#minimal-reporter)
- 当 `process.env.GITHUB_ACTIONS === 'true'` 时会额外添加 [`github-actions`](#github-actions-reporter)

<<<<<<< HEAD
如果你自行配置报告器列表，配置的列表会替换默认列表。如果想保留 Vitest 默认配置的同时添加报告器，请扩展 `configDefaults.reporters`：
=======
### Disabling Agent Detection <Version>5.2.0</Version> {#disabling-agent-detection}

Vitest detects an AI coding agent with [`std-env`](https://github.com/unjs/std-env), which recognizes popular agents and the `AI_AGENT` environment variable. Set the `VITEST_NO_AGENT` environment variable to any non-empty value to turn the detection off. Vitest then uses the same defaults as in a normal terminal run:

```bash
VITEST_NO_AGENT=1 vitest
```

If you configure your own reporters, the configured list replaces the default list. To add a reporter while keeping Vitest's defaults, extend `configDefaults.reporters`:
>>>>>>> c82e108511c1cde725d95cf9a338261892531758

```ts
import { configDefaults, defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    reporters: ['json', ...configDefaults.reporters],
  },
})
```

## 报告器输出 {#reporter-output}

默认情况下，Vitest 报告器会将结果输出到终端。`json`、`junit` 和 `html` 报告器除外，它们会将结果写入 `.vitest/` 下各自的默认位置：

- `json` 写入 `.vitest/json/output.json`
- `junit` 写入 `.vitest/junit/output.xml`
- `html` 写入 `.vitest/index.html`

你可以在 Vitest 配置文件或 CLI 中通过 [`outputFile` 配置项](/config/outputfile) 更改 `json` 和 `junit` 的输出位置。`html` 报告器则使用自身的 [`outputDir`](#html-reporter) 选项。

:::code-group

```bash [CLI]
npx vitest --reporter=json --outputFile=./test-output.json
```

```ts [vitest.config.ts]
export default defineConfig({
  test: {
    reporters: ['json'],
    outputFile: './test-output.json',
  },
})
```

:::

`json` 和 `junit` 报告器也支持在报告器选项中设置 `outputFile`，其优先级高于顶层的 `outputFile` 配置：

```ts [vitest.config.ts]
export default defineConfig({
  test: {
    reporters: [['json', { outputFile: './test-output.json' }]],
  },
})
```

如果要将报告打印到终端，而不是写入文件，可以为 `json` 或 `junit` 报告器启用 `stdout` 选项。设置 `outputFile` 时 `stdout` 会被忽略：

```ts [vitest.config.ts]
export default defineConfig({
  test: {
    reporters: [['json', { stdout: true }]],
  },
})
```

::: warning
启用 `stdout` 后，报告内容可能会与其他直接写入终端的输出混杂在一起。例如，测试文件中的 `process.stdout.write`，或全局初始化文件等主进程日志，都可能导致 JSON 或 XML 无法解析。如果需要通过程序读取报告，建议使用默认的文件输出方式。
:::

## 组合报告器 {#combining-reporters}

你可以同时使用多个报告器，并以不同格式打印测试结果。

例如:

```bash
npx vitest --reporter=json --reporter=default
```

```ts
import { configDefaults, defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    reporters: ['json', ...configDefaults.reporters],
    outputFile: './test-output.json'
  },
})
```

上面的示例将同时把测试结果以默认样式打印到终端，和以 JSON 格式写入指定的输出文件。

使用多个报告器时，还可以指定多个输出文件，如下所示:

```ts
export default defineConfig({
  test: {
    reporters: ['junit', 'json', 'verbose'],
    outputFile: {
      junit: './junit-report.xml',
      json: './json-report.json',
    },
  },
})
```

这个示例将编写单独的 JSON 和 XML 报告，并将详细报告打印到终端。

## 内置报告器 {#built-in-reporters}

### 默认报告器 {#default-reporter}

`default` 报告器会在底部显示当前运行中的测试摘要及其状态。某个测试套件一旦通过，其状态就会显示在摘要上方。

我们可以通过配置报告器来禁用摘要：

:::code-group

```ts [vitest.config.ts]
export default defineConfig({
  test: {
    reporters: [
      ['default', { summary: false }]
    ]
  },
})
```

:::

项目中的测试输出示例:

```bash
 ✓ test/example-1.test.ts (5 tests | 1 skipped) 306ms
 ✓ test/example-2.test.ts (5 tests | 1 skipped) 307ms

 ❯ test/example-3.test.ts 3/5
 ❯ test/example-4.test.ts 1/5

 Test Files 2 passed (4)
      Tests 10 passed | 3 skipped (65)
   Start at 11:01:36
   Duration 2.00s
```

测试完成后的最终输出:

```bash
 ✓ test/example-1.test.ts (5 tests | 1 skipped) 306ms
 ✓ test/example-2.test.ts (5 tests | 1 skipped) 307ms
 ✓ test/example-3.test.ts (5 tests | 1 skipped) 307ms
 ✓ test/example-4.test.ts (5 tests | 1 skipped) 307ms

 Test Files  4 passed (4)
      Tests  16 passed | 4 skipped (20)
   Start at  12:34:32
   Duration  1.26s (transform 35ms, setup 1ms, collect 90ms, tests 1.47s, environment 0ms, prepare 267ms)
```

如果只有一个测试文件在运行，Vitest 会输出该文件完整的测试树，这类似于 [`树状报告器`](#tree-reporter)。如果文件中存在至少一个失败的测试，默认报告器同样会打印测试树。

```bash
✓ __tests__/file1.test.ts (2) 725ms
   ✓ first test file (2) 725ms
     ✓ 2 + 2 should equal 4
     ✓ 4 - 2 should equal 2

 Test Files  1 passed (1)
      Tests  2 passed (2)
   Start at  12:34:32
   Duration  1.26s (transform 35ms, setup 1ms, collect 90ms, tests 1.47s, environment 0ms, prepare 267ms)
```

### 详细报告器 {#verbose-reporter}

详细报告器会在每个测试用例完成后打印出来。它不会单独报告套件或文件。如果启用了 `--includeTaskLocation`，它还会在输出中包含每个测试的位置。与 `default` 报告器类似，你可以通过配置报告器来禁用摘要。

除此之外，`verbose` 报告器会立即打印测试错误消息。完整的测试错误会在测试运行结束时报告。

这是唯一一个在测试未失败时报告 [注释](/guide/test-annotations) 的终端报告器。

:::code-group

```bash [CLI]
npx vitest --reporter=verbose
```

```ts [vitest.config.ts]
export default defineConfig({
  test: {
    reporters: [
      ['verbose', { summary: false }]
    ]
  },
})
```

:::

输出示例:

```bash
✓ __tests__/file1.test.ts > first test file > 2 + 2 should equal 4 1ms
✓ __tests__/file1.test.ts > first test file > 4 - 2 should equal 2 1ms
✓ __tests__/file2.test.ts > second test file > 1 + 1 should equal 2 1ms
✓ __tests__/file2.test.ts > second test file > 2 - 1 should equal 1 1ms

 Test Files  2 passed (2)
      Tests  4 passed (4)
   Start at  12:34:32
   Duration  1.26s (transform 35ms, setup 1ms, collect 90ms, tests 1.47s, environment 0ms, prepare 267ms)
```

一个带有 `--includeTaskLocation` 参数的示例：

```bash
✓ __tests__/file1.test.ts:2 > first test file > 2 + 2 should equal 4 1ms
✓ __tests__/file1.test.ts:3 > first test file > 4 - 2 should equal 2 1ms
✓ __tests__/file2.test.ts:2 > second test file > 1 + 1 should equal 2 1ms
✓ __tests__/file2.test.ts:3 > second test file > 2 - 1 should equal 1 1ms

 Test Files  2 passed (2)
      Tests  4 passed (4)
   Start at  12:34:32
   Duration  1.26s (transform 35ms, setup 1ms, collect 90ms, tests 1.47s, environment 0ms, prepare 267ms)
```

### 树状报告器 {#tree-reporter}

树状报告器与 `default` 报告器相同，但它还会在套件完成后显示每个单独的测试。与 `default` 报告器类似，你可以通过配置报告器来禁用摘要。

:::code-group

```bash [CLI]
npx vitest --reporter=tree
```

```ts [vitest.config.ts]
export default defineConfig({
  test: {
    reporters: [
      ['tree', { summary: false }]
    ]
  },
})
```

:::

使用默认 `slowTestThreshold: 300` 的情况下，测试进行中的示例输出：

```bash
 ✓ __tests__/example-1.test.ts (2) 725ms
   ✓ first test file (2) 725ms
     ✓ 2 + 2 should equal 4
     ✓ 4 - 2 should equal 2

 ❯ test/example-2.test.ts 3/5
   ↳ should run longer than three seconds 1.57s
 ❯ test/example-3.test.ts 1/5

 Test Files 2 passed (4)
      Tests 10 passed | 3 skipped (65)
   Start at 11:01:36
   Duration 2.00s
```

测试套件通过后的终端最终输出示例:

```bash
✓ __tests__/file1.test.ts (2) 725ms
   ✓ first test file (2) 725ms
     ✓ 2 + 2 should equal 4
     ✓ 4 - 2 should equal 2
✓ __tests__/file2.test.ts (2) 746ms
  ✓ second test file (2) 746ms
    ✓ 1 + 1 should equal 2
    ✓ 2 - 1 should equal 1

 Test Files  2 passed (2)
      Tests  4 passed (4)
   Start at  12:34:32
   Duration  1.26s (transform 35ms, setup 1ms, collect 90ms, tests 1.47s, environment 0ms, prepare 267ms)
```

### Dot 报告器 {#dot-reporter}

每当一个测试完成时，就会打印一个点，以最小化输出量，同时让你看到所有执行过的测试。只有当测试失败时才会显示详细信息，并在最后提供套件的汇总。

:::code-group

```bash [CLI]
npx vitest --reporter=dot
```

```ts [vitest.config.ts]
export default defineConfig({
  test: {
    reporters: ['dot'],
  },
})
```

:::

测试套件通过后的终端最终输出示例:

```bash
....

 Test Files  2 passed (2)
      Tests  4 passed (4)
   Start at  12:34:32
   Duration  1.26s (transform 35ms, setup 1ms, collect 90ms, tests 1.47s, environment 0ms, prepare 267ms)
```

### JUnit 报告器 {#junit-reporter}

<<<<<<< HEAD
<!-- TODO: translation -->

以 JUnit XML 格式输出测试结果报告。A test that failed with [seeds](/guide/seeded-tests#seeds-in-reports) also has the seeds and a replay command.报告默认写入 `.vitest/junit/output.xml`。如果要更改输出位置，请使用 [`outputFile`](/config/outputfile) 配置项或报告器自身的 `outputFile` 选项。如果要改为输出到终端，请启用报告器的 [`stdout`](#reporter-output) 选项。
=======
Outputs a report of the test results in JUnit XML format. By default it is written to `.vitest/junit/output.xml`. To write it elsewhere, use the [`outputFile`](/config/outputfile) configuration option or the reporter's own `outputFile` option. To print it to the terminal instead, set the reporter's [`stdout`](#reporter-output) option.
>>>>>>> c82e108511c1cde725d95cf9a338261892531758

:::code-group

```bash [CLI]
npx vitest --reporter=junit
```

```ts [vitest.config.ts]
export default defineConfig({
  test: {
    reporters: ['junit'],
  },
})
```

:::

JUnit XML 报告示例:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<testsuites name="vitest tests" tests="2" failures="1" errors="0" time="0.503">
    <testsuite name="__tests__/test-file-1.test.ts" timestamp="2023-10-19T17:41:58.580Z" hostname="My-Computer.local" tests="2" failures="1" errors="0" skipped="0" time="0.013">
        <testcase classname="__tests__/test-file-1.test.ts" name="first test file &gt; 2 + 2 should equal 4" time="0.01">
            <failure message="expected 5 to be 4 // Object.is equality" type="AssertionError">
AssertionError: expected 5 to be 4 // Object.is equality
 ❯ __tests__/test-file-1.test.ts:20:28
            </failure>
        </testcase>
        <testcase classname="__tests__/test-file-1.test.ts" name="first test file &gt; 4 - 2 should equal 2" time="0">
        </testcase>
    </testsuite>
</testsuites>
```

<<<<<<< HEAD
输出的 XML 包含嵌套的 `testsuites` → `testsuite` → `testcase` 标签。你可以通过以下选项自定义报告器的行为：
=======
A test that failed with [seeds](/guide/seeded-tests/failed-seeds) has a `vitest.seed` property for each failed seed, and the seed details at the end of its first `<failure>`. The test suite has the seed of the run in `vitest.runSeed`. A shortened example:

```xml
<testsuite name="src/queue.test.ts" tests="1" failures="1" errors="0" skipped="0">
    <properties>
        <property name="vitest.runSeed" value="0">
        </property>
    </properties>
    <testcase classname="src/queue.test.ts" name="the queue keeps every job">
        <properties>
            <property name="vitest.seed" value="46f01f11a800ae42">
            </property>
        </properties>
        <failure message="expected [ 63 ] to deeply equal [ 575, 63 ]" type="AssertionError">
AssertionError: expected [ 63 ] to deeply equal [ 575, 63 ]

     Failed  71 of 100 runs
     Replay  vitest run src/queue.test.ts -t &apos;^the queue keeps every job$&apos; --seed 0 --replay-seed 46f01f11a800ae42
        </failure>
    </testcase>
</testsuite>
```

The output XML contains nested `testsuites` → `testsuite` → `testcase` tags. You can customize the reporter's behaviour with the following options:
>>>>>>> c82e108511c1cde725d95cf9a338261892531758

| 选项                   | 描述                                                                      | 默认值                     |
| ---------------------- | ------------------------------------------------------------------------- | -------------------------- |
| `suiteName`            | `<testsuites>` 的 `name` 属性                                             | `"vitest tests"`           |
| `suiteNameTemplate`    | `<testsuite>` 的 `name` 属性模板。接受带有占位符的字符串或函数。          | 相对文件路径               |
| `classnameTemplate`    | `<testcase>` 的 `classname` 属性模板。接受带有占位符的字符串或函数。      | 相对文件路径               |
| `titleTemplate`        | `<testcase>` 的 `name` 属性模板。接受带有占位符的字符串或函数。           | 包含祖先层级的完整测试标题 |
| `ancestorSeparator`    | 在 `{classname}` 占位符和默认测试标题中连接祖先描述块名称时使用的分隔符。 | `" > "`                    |
| `addFileAttribute`     | 为每个 `<testcase>` 添加 `file` 属性。                                    | `false`                    |
| `includeConsoleOutput` | 包含 `<system-out>`/`<system-err>` 控制台输出。                           | `true`                     |
| `stackTrace`           | 在 `<failure>` 元素中包含堆栈跟踪。                                       | `true`                     |

以下占位符可用于 `suiteNameTemplate`：

- `{title}` – 第一个顶级 `describe` 块的名称；当没有顶级 `describe` 时回退到文件基本名
- `{filename}` – 从根目录开始的相对文件路径（例如 `src/foo.test.ts`）
- `{filepath}` – 绝对文件路径
- `{basename}` – 不带目录的文件名（例如 `foo.test.ts`）
- `{displayName}` – Vitest 项目名称

以下占位符可用于 `classnameTemplate` 和 `titleTemplate`：

- `{classname}` – 由 `ancestorSeparator` 连接的祖先 `describe` 块名称（例如 `outer > inner`）
- `{title}` – 叶子测试标题（传递给 `it`/`test` 的字符串）
- `{suitename}` – 顶级 `describe` 块名称，当测试没有封闭的 `describe` 时为空字符串
- `{filename}` – 从根目录开始的相对文件路径
- `{filepath}` – 绝对文件路径
- `{basename}` – 不带目录的文件名
- `{displayName}` – Vitest 项目名称

::: tip
`{filename}` 遵循 Vitest 的约定，解析为从项目根目录开始的 **相对路径**（例如 `src/foo.test.ts`）。这与 jest-junit 不同，在 jest-junit 中 `{filename}` 是纯文件名。使用 `{basename}` 来获取仅文件名。
:::

```ts
export default defineConfig({
  test: {
    reporters: [
      ['junit', {
        suiteName: 'My Test Suite',
        // 使用第一个顶级 describe 块名称作为 testsuite 名称
        suiteNameTemplate: '{title}',
        // classname = 祖先 describe 链
        classnameTemplate: '{classname}',
        // name = 仅叶子测试标题（与 jest-junit 兼容）
        titleTemplate: '{title}',
        ancestorSeparator: ' > ',
      }]
    ]
  },
})
```

基于函数的模板接收所有可用变量，并可以返回任意字符串：

```ts
export default defineConfig({
  test: {
    reporters: [
      ['junit', {
        classnameTemplate: ({ classname, filename }) =>
          classname ? `${filename}::${classname}` : filename,
        titleTemplate: ({ suitename, title }) =>
          suitename ? `[${suitename}] ${title}` : title,
      }]
    ]
  },
})
```

输出的 XML 包含嵌套的 `testsuites` 和 `testcase` 标记。你可以使用环境变量 `VITEST_JUNIT_SUITE_NAME` 和 `VITEST_JUNIT_CLASSNAME` 分别配置它们的名称和类名属性。

<<<<<<< HEAD
### JSON 报告器 {#json-reporter}

<!-- TODO: translation -->

以兼容 Jest `--json` 选项的 JSON 格式生成测试结果报告。A test that failed with [seeds](/guide/seeded-tests#seeds-in-reports) also has `failedSeeds`.报告默认写入 `.vitest/json/output.json`。如果要更改输出位置，请使用 [`outputFile`](/config/outputfile) 配置项或报告器自身的 `outputFile` 选项。如果要改为输出到终端，请启用报告器的 [`stdout`](#reporter-output) 选项。
=======
Generates a report of the test results in a JSON format compatible with Jest's `--json` option. By default it is written to `.vitest/json/output.json`. To write it elsewhere, use the [`outputFile`](/config/outputfile) configuration option or the reporter's own `outputFile` option. To print it to the terminal instead, set the reporter's [`stdout`](#reporter-output) option.
>>>>>>> c82e108511c1cde725d95cf9a338261892531758

:::code-group

```bash [CLI]
npx vitest --reporter=json
```

```ts [vitest.config.ts]
export default defineConfig({
  test: {
    reporters: ['json'],
  },
})
```

:::

JSON 报告示例:

```json
{
  "numTotalTestSuites": 4,
  "numPassedTestSuites": 2,
  "numFailedTestSuites": 1,
  "numPendingTestSuites": 1,
  "numTotalTests": 4,
  "numPassedTests": 1,
  "numFailedTests": 1,
  "numPendingTests": 1,
  "numTodoTests": 1,
  "startTime": 1697737019307,
  "success": false,
  "testResults": [
    {
      "assertionResults": [
        {
          "ancestorTitles": ["", "first test file"],
          "fullName": " first test file 2 + 2 should equal 4",
          "status": "failed",
          "title": "2 + 2 should equal 4",
          "duration": 9,
          "failureMessages": ["expected 5 to be 4 // Object.is equality"],
          "location": {
            "line": 20,
            "column": 28
          },
          "meta": {}
        }
      ],
      "startTime": 1697737019787,
      "endTime": 1697737019797,
      "status": "failed",
      "message": "",
      "name": "/root-directory/__tests__/test-file-1.test.ts"
    }
  ],
  "coverageMap": {}
}
```

::: info
自 Vitest 3 起，如果启用了代码覆盖率功能，JSON 报告器会在 `coverageMap` 中包含覆盖率信息。
:::

<<<<<<< HEAD
每个断言结果中的 `meta` 字段可以通过 `filterMeta` 报告器选项进行过滤。它接收每个字段的键和值，并应返回 false 以便将该字段从报告中排除：
=======
The report has the seed of the run in `runSeed`. A test that failed with [seeds](/guide/seeded-tests/failed-seeds) has a `failedSeeds` list in its assertion result, with one entry for each failed seed:

```json
{
  "seed": "46f01f11a800ae42",
  "repeatIndex": 0,
  "runs": 2,
  "reproducedRuns": 2,
  "command": "vitest run src/queue.test.ts -t '^the queue keeps every job$' --seed 0 --replay-seed 46f01f11a800ae42",
  "failureIndex": 0
}
```

| Field                       | Meaning                                                                                   |
| --------------------------- | ----------------------------------------------------------------------------------------- |
| `seed`                      | The failed seed                                                                           |
| `repeatIndex`               | The index of the repeat that used the seed                                                |
| `runs`, `reproducedRuns`    | The count of runs of the seed, and the count of runs that failed with the same error      |
| `command`                   | The replay command                                                                        |
| `failureIndex`              | The index of the error in `failureMessages`                                               |
| `tape`, `example`, `shrink` | The shrunk input and the numbers of [shrinking](/guide/seeded-tests/shrinking), if it ran |

The `meta` field in each assertion result can be filtered via the `filterMeta` reporter option. It receives the key and value of each field and should return a falsy value to exclude the field from the report:
>>>>>>> c82e108511c1cde725d95cf9a338261892531758

```ts
export default defineConfig({
  test: {
    reporters: [
      ['json', {
        filterMeta: (key, value) => key !== 'internalField',
      }]
    ]
  },
})
```

### HTML 报告器 {#html-reporter}

Generates a static version of [Vitest UI](/guide/ui) for reviewing completed test runs. See the [HTML Reporter guide](/guide/ui#html-reporter) for local preview, CI artifacts, and sharing workflows.

The report artifact root can be specified using the reporter's `outputDir` option and the report entry is written to `<outputDir>/index.html`. By default `outputDir` is the shared Vitest artifact directory `.vitest`.

Use `singleFile` to produce one portable HTML file. See [Share as a Single File](/guide/ui#share-as-a-single-file) for configuration and limitations.

:::code-group

```bash [CLI]
npx vitest --reporter=html
```

```ts [vitest.config.ts]
export default defineConfig({
  test: {
    reporters: ['html'],
  },
})
```
:::

### TAP 报告器 {#tap-reporter}

<<<<<<< HEAD
<!-- TODO: translation -->

按照 [Test Anything Protocol](https://testanything.org/)（TAP）输出报告。A test that failed with [seeds](/guide/seeded-tests#seeds-in-reports) also has comments with the seeds and a replay command.
=======
Outputs a report following [Test Anything Protocol](https://testanything.org/) (TAP).
>>>>>>> c82e108511c1cde725d95cf9a338261892531758

:::code-group

```bash [CLI]
npx vitest --reporter=tap
```

```ts [vitest.config.ts]
export default defineConfig({
  test: {
    reporters: ['tap'],
  },
})
```

:::

TAP 报告示例:

```bash
TAP version 13
1..1
not ok 1 - __tests__/test-file-1.test.ts # time=14.00ms {
    1..1
    not ok 1 - first test file # time=13.00ms {
        1..2
        not ok 1 - 2 + 2 should equal 4 # time=11.00ms
            ---
            error:
                name: "AssertionError"
                message: "expected 5 to be 4 // Object.is equality"
            at: "/root-directory/__tests__/test-file-1.test.ts:20:28"
            actual: "5"
            expected: "4"
            ...
        ok 2 - 4 - 2 should equal 2 # time=1.00ms
    }
}
```

<<<<<<< HEAD
### TAP 扁平报告器 {#tap-flat-reporter}
=======
A test that failed with [seeds](/guide/seeded-tests/failed-seeds) has comments with the seed details after its error:

```bash
        # failed: 71 of 100 runs
        # replay: vitest run src/queue.test.ts -t '^the queue keeps every job$' --seed 0 --replay-seed 46f01f11a800ae42
```

### TAP Flat Reporter
>>>>>>> c82e108511c1cde725d95cf9a338261892531758

输出 TAP 扁平报告。与 `TAP Reporter` 一样，测试结果的格式遵循 TAP 标准，但测试套件的格式是扁平列表，而不是嵌套层次结构。

:::code-group

```bash [CLI]
npx vitest --reporter=tap-flat
```

```ts [vitest.config.ts]
export default defineConfig({
  test: {
    reporters: ['tap-flat'],
  },
})
```

:::

TAP 扁平报告示例:

```bash
TAP version 13
1..2
not ok 1 - __tests__/test-file-1.test.ts > first test file > 2 + 2 should equal 4 # time=11.00ms
    ---
    error:
        name: "AssertionError"
        message: "expected 5 to be 4 // Object.is equality"
    at: "/root-directory/__tests__/test-file-1.test.ts:20:28"
    actual: "5"
    expected: "4"
    ...
ok 2 - __tests__/test-file-1.test.ts > first test file > 4 - 2 should equal 2 # time=0.00ms
```

### Hanging process 报告器 {#hanging-process-reporter}

展示任何妨碍 Vitest 安全退出的 hanging processes ，`hanging-process` 报告器本身不显示测试结果，但可与其他报告器结合使用，以便在测试运行时监控进程。使用这个报告器可能会消耗大量资源，因此通常应保留用于在 Vitest 无法正常退出进程的情况下进行调试的目的。

:::code-group

```bash [CLI]
npx vitest --reporter=hanging-process
```

```ts [vitest.config.ts]
export default defineConfig({
  test: {
    reporters: ['hanging-process'],
  },
})
```

:::

### GitHub Actions 报告器 {#github-actions-reporter}

输出 [工作流命令](https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions#setting-an-error-message) 为测试失败提供注释。当 `process.env.GITHUB_ACTIONS === 'true'` 时（在 GitHub Actions 环境中），此报告器会 [自动启用](#default-configuration)。

<img alt="GitHub Actions" img-dark src="https://github.com/vitest-dev/vitest/assets/4232207/336cddc2-df6b-4b8a-8e72-4d00010e37f5">
<img alt="GitHub Actions" img-light src="https://github.com/vitest-dev/vitest/assets/4232207/ce8447c1-0eab-4fe1-abef-d0d322290dca">

你可以使用 `onWritePath` 选项自定义在 [GitHub 的注释命令格式](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/workflow-commands-for-github-actions) 中打印的文件路径。适用于在容器化环境（如 Docker）中运行 Vitest，因为容器内的文件路径可能与 GitHub Actions 环境中的路径不一致。

```ts
export default defineConfig({
  test: {
    reporters: process.env.GITHUB_ACTIONS === 'true'
      ? [
          'default',
          ['github-actions', { onWritePath(path) {
            return path.replace(/^\/app\//, `${process.env.GITHUB_WORKSPACE}/`)
          } }],
        ]
      : ['default'],
  },
})
```

如果你正在使用 [Annotations API](/guide/test-annotations)，报告器会将这些注释内联显示在 GitHub UI 界面中。你可以通过设置 `displayAnnotations` 为 `false` 将功能禁用：

```ts
export default defineConfig({
  test: {
    reporters: [
      ['github-actions', { displayAnnotations: false }],
    ],
  },
})
```

<<<<<<< HEAD
<!-- TODO: translation -->

The GitHub Actions reporter automatically generates a [Job Summary](https://github.blog/news-insights/product-news/supercharging-github-actions-with-job-summaries/) with an overview of your test results. The summary includes test file and test case statistics and the run seed, highlights flaky tests that required retries, and lists the replay commands of tests that failed with [seeds](/guide/seeded-tests#seeds-in-reports).
=======
The GitHub Actions reporter automatically generates a [Job Summary](https://github.blog/news-insights/product-news/supercharging-github-actions-with-job-summaries/) with an overview of your test results. The summary includes test file and test case statistics and the run seed, highlights flaky tests that required retries, and lists the replay commands of tests that failed with [seeds](/guide/seeded-tests/failed-seeds#seeds-in-reports).
>>>>>>> c82e108511c1cde725d95cf9a338261892531758

<img alt="GitHub Actions 任务摘要" img-dark src="/github-actions-job-summary-dark.png">
<img alt="GitHub Actions 任务摘要" img-light src="/github-actions-job-summary-light.png">

任务摘要默认启用，并写入 `$GITHUB_STEP_SUMMARY` 指定的路径。你可以使用 `jobSummary.outputPath` 选项来覆盖它：

```ts
export default defineConfig({
  test: {
    reporters: [
      ['github-actions', {
        jobSummary: {
          outputPath: '/home/runner/jobs/summary/step',
        },
      }],
    ],
  },
})
```

要禁用任务摘要：

```ts
export default defineConfig({
  test: {
    reporters: [
      ['github-actions', { jobSummary: { enabled: false } }],
    ],
  },
})
```

当设置了 [`test.name`](/config/name) 时，任务摘要标题默认为 `Vitest Test Report` 或 `(${test.name}) Vitest Test Report`。

你可以通过设置 `jobSummary.title` 来自定义标题，以区分追加到同一任务摘要的多个 Vitest 调用。请注意，使用自定义标题时，`test.name` 将不再显示。

```ts
export default defineConfig({
  test: {
    reporters: [
      ['github-actions', {
        jobSummary: {
          title: 'My Test Report',
        },
      }],
    ],
  },
})
```

摘要中的容易失败测试部分会包含永久 URL 链接，可将测试名称直接链接到 GitHub 上对应的源码行。这些链接会利用 GitHubActions 提供的环境变量（`$GITHUB_REPOSITORY`、`$GITHUB_SHA` 和 `$GITHUB_WORKSPACE`）自动生成，因此在大多数情况下无需额外配置。

如果你需要覆盖这些值：例如，在容器或自定义环境中运行时——可以通过 `fileLinks` 选项进行自定义：

- `repository`：GitHub 仓库，格式为 `owner/repo`。默认为 `process.env.GITHUB_REPOSITORY`。
- `commitHash`：用于永久链接 URL 的提交 SHA。默认为 `process.env.GITHUB_SHA`。
- `workspacePath`：磁盘上仓库根目录的绝对路径。用于计算永久链接 URL 的相对文件路径。默认为 `process.env.GITHUB_WORKSPACE`。

这三个值都必填可用才能生成链接。

```ts
export default defineConfig({
  test: {
    reporters: [
      ['github-actions', {
        jobSummary: {
          fileLinks: {
            repository: 'owner/repo',
            commitHash: 'abcdefg',
            workspacePath: '/home/runner/work/repo/',
          },
        },
      }],
    ],
  },
})
```

### 精简报告器 {#minimal-reporter}

- **别名:** `agent`

输出一份精简报告，只包含失败的测试及其错误信息。通过测试的控制台日志和摘要部分也会被一并隐藏。

::: tip 智能体报告器
此报告器针对 AI 编程助手和基于 LLM 的工作流程进行了优化，以减少词元使用量。当 Vitest 检测到它在 AI 智能体编程内部运行时，它会 [自动启用](#default-configuration)。

:::code-group

```bash [CLI]
npx vitest --reporter=minimal
```

```ts [vitest.config.ts]
export default defineConfig({
  test: {
    reporters: ['minimal']
  },
})
```

:::

### Blob 报告器 {#blob-reporter}

将测试结果存储在计算机上，以便以后可以使用 [`--merge-reports`](/guide/cli#merge-reports) 命令进行合并。
默认情况下，将所有结果存储在 `.vitest/blob/` 文件夹中，但可以用 `--outputFile` 或 `--outputFile.blob` 参数覆盖。

```bash
npx vitest --reporter=blob --outputFile=reports/blob-1.json
```

如果你在不同的机器上使用 [`--shard`](/guide/cli#shard) 参数运行 Vitest，或者跨多个环境（例如，linux/macos/windows）运行，我们建议使用此报告器。所有 blob 报告都可以在 CI 流水线结束时使用 `--merge-reports` 命令合并到任何报告中：

```bash
npx vitest --merge-reports=reports --reporter=json --reporter=default
```

在多个环境中运行相同的测试时，使用 `VITEST_BLOB_LABEL` 环境变量来区分每个环境的 blob。Vitest 在合并时读取标签并分别显示结果：

```bash
VITEST_BLOB_LABEL=linux vitest run --reporter=blob
```

你也可以通过 blob 报告器参数传递标签。这比 `VITEST_BLOB_LABEL` 具有更高的优先级。

```ts [vitest.config.ts]
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    reporters: [
      ['blob', { label: 'linux' }],
    ],
  },
})
```

Blob 报告器输出不包含基于文件的 [附件](/api/advanced/artifacts#testattachment)。
在使用此功能时，请确保在 CI 中合并 blob 报告的同时，一并处理 [`attachmentsDir`](/config/attachmentsdir)。

::: tip
`--reporter=blob` 和 `--merge-reports` 这两个选项在监听模式下均不可用。
:::

## 自定义报告器 {#custom-reporters}

你可以使用从 NPM 安装的第三方自定义报告器，方法是在 `reporter` 选项中指定它们的软件包名称:

:::code-group

```bash [CLI]
npx vitest --reporter=some-published-vitest-reporter
```

```ts [vitest.config.ts]
export default defineConfig({
  test: {
    reporters: ['some-published-vitest-reporter'],
  },
})
```

:::

此外，你还可以定义自己的 [自定义报告器](/guide/advanced/reporters)，并通过指定文件路径来使用它们:

```bash
npx vitest --reporter=./path/to/reporter.ts
```

自定义报告器应实现 [报告器接口](https://github.com/vitest-dev/vitest/blob/main/packages/vitest/src/node/types/reporter.ts)。
