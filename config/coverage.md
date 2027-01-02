---
title: coverage | 配置
outline: deep
---

# coverage <CRoot /> {#coverage}

你可以选择 [`v8`](/guide/coverage#v8-provider)、[`istanbul`](/guide/coverage#istanbul-provider) 或 [自定义代码覆盖率工具](/guide/coverage#custom-coverage-provider) 来进行代码覆盖率统计。

你可以通过点符号向 CLI 提供覆盖率选项：

```sh
npx vitest --coverage.enabled --coverage.provider=istanbul
```

::: warning
如果你使用点符号配置覆盖率选项，别忘了指定 `--coverage.enabled`。在这种情况下，不要只提供单个 `--coverage` 选项。
:::

## coverage.provider

- **类型:** `'v8' | 'istanbul' | 'custom'`
- **默认值:** `'v8'`
- **命令行终端:** `--coverage.provider=<provider>`

使用 `provider` 选择收集测试覆盖率的工具。

## coverage.enabled

- **类型:** `boolean`
- **默认值:** `false`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.enabled`, `--coverage.enabled=false`

是否启用收集测试覆盖率。可以使用 `--coverage` 覆盖 CLI 选项。

## coverage.include

- **类型:** `string[]`
- **默认值:** 在执行测试过程中所引入的文件
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.include=<pattern>`, `--coverage.include=<pattern1> --coverage.include=<pattern2>`

以 glob 模式指定需要统计覆盖率的文件列表。默认情况下，仅包含被测试覆盖的文件。

建议在匹配规则中传递文件扩展名。

规则会与项目中每个文件相对于项目根目录路径进行匹配。不含 glob 通配符的匹配规则会被当作目录处理，并匹配该目录下的所有内容，因此 `include: ['src']` 等同于 `include: ['src/**']`。

更多示例请参阅 [在覆盖率报告中包含和排除文件](/guide/coverage#including-and-excluding-files-from-coverage-report)。

## coverage.exclude

- **类型:** `string[]`
- **默认值:** `[]`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.exclude=<path>`, `--coverage.exclude=<path1> --coverage.exclude=<path2>`

以 glob 模式指定从代码覆盖率中排除的文件列表。匹配方式与 [`coverage.include`](#coverage-include) 相似。

更多示例请参阅 [在覆盖率报告中包含和排除文件](/guide/coverage#including-and-excluding-files-from-coverage-report)。

## coverage.clean

- **类型:** `boolean`
- **默认值:** `true`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.clean`, `--coverage.clean=false`

运行测试前清除代码覆盖率结果。

## coverage.cleanOnRerun

- **类型:** `boolean`
- **默认值:** `true`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.cleanOnRerun`, `--coverage.cleanOnRerun=false`

在 watch 模式重新运行时清除代码覆盖率报告。设为 `false` 可在 watch 模式下保留上一次运行的代码覆盖率结果。

## coverage.reportsDirectory

- **类型:** `string`
- **默认值:** `'./coverage'`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.reportsDirectory=<path>`

::: warning
如果启用了（默认值）`coverage.clean`，Vitest 会在运行测试前删除此目录。
:::

用于写入代码覆盖率报告的目录。

## coverage.reporter

- **类型:** `string | string[] | [string, {}][]`
- **默认值:** `['text', 'html', 'clover', 'json']`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.reporter=<reporter>`, `--coverage.reporter=<reporter1> --coverage.reporter=<reporter2>`

要使用的代码覆盖率报告器。所有报告器的详细列表请参阅 [istanbul 文档](https://istanbul.js.org/docs/advanced/alternative-reporters/)。关于报告器特定选项的详细信息请参阅 [`@vitest/istanbul-lib-report`](https://github.com/vitest-dev/istanbuljs/tree/main/packages/istanbul-lib-report/src/reports)。

报告器有三种不同的类型：

- 单个报告器：`{ reporter: 'html' }`
- 不带选项的多个报告器：`{ reporter: ['html', 'json'] }`
- 带有报告器选项的单个或多个报告器：
  <!-- eslint-skip -->
  ```ts
  {
    reporter: [
      ['lcov', { 'projectRoot': './src' }],
      ['json', { 'file': 'coverage.json' }],
      ['text']
    ]
  }
  ```

你也可以传递自定义代码覆盖率报告器。更多信息请参阅 [指南 | 自定义代码覆盖率报告器](/guide/coverage#custom-coverage-reporter)。

```ts
  {
    reporter: [
       // 使用 NPM 包名指定报告器
      '@vitest/custom-coverage-reporter',
      ['@vitest/custom-coverage-reporter', { someOption: true }],

      // 使用本地路径指定报告器
      '/absolute/path/to/custom-reporter.cjs',
      ['/absolute/path/to/custom-reporter.cjs', { someOption: true }],
    ]
  }
```

你可以在 Vitest UI 模式中查看代码覆盖率报告。更多详情请参阅 [Vitest UI Coverage](/guide/coverage#vitest-ui)。

<<<<<<< HEAD
::: tip AI 智能体编程
当 Vitest 检测到运行环境为 AI 智能体编程环境时，会自动启用 `text-summary` 报告器，并对 `text` 报告器设置 `skipFull: true` 以减少输出内容，从而降低词元的消耗。
=======
::: tip AI coding agents
When Vitest detects it is running inside an AI coding agent, it automatically adds the `text-summary` reporter and sets `skipFull: true` on the `text` reporter to reduce output and minimize token usage. Set `VITEST_NO_AGENT=1` to [turn off the detection](/guide/reporters#disabling-agent-detection).
>>>>>>> c82e108511c1cde725d95cf9a338261892531758
:::

## coverage.reportOnFailure {#coverage-reportonfailure}

- **类型:** `boolean`
- **默认值:** `false`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.reportOnFailure`, `--coverage.reportOnFailure=false`

即使测试失败也生成代码覆盖率报告。

## coverage.allowExternal

- **类型:** `boolean`
- **默认值:** `false`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.allowExternal`, `--coverage.allowExternal=false`

收集 [项目根路径](/config/root) 以外文件的代码覆盖率。

## coverage.excludeAfterRemap

- **类型:** `boolean`
- **默认值:** `false`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.excludeAfterRemap`, `--coverage.excludeAfterRemap=false`

在覆盖率数据已重新映射回原始源代码后，再次应用排除规则。
适用于源文件经过转译且可能包含非源文件的 source map 的情况。

当发现某些文件即使匹配了 `coverage.exclude` 模式仍出现在报告中时，请使用此选项。

## coverage.skipFull

- **类型:** `boolean`
- **默认值:** `false`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.skipFull`, `--coverage.skipFull=false`

是否显示语句、分支和函数覆盖率达到 100% 的文件。

## coverage.thresholds

覆盖率阈值选项。

如果阈值设置为正数，将被解释为要求的最低代码覆盖率百分比。例如，将行阈值设置为 `90` 意味着必须覆盖 90% 的行。

如果阈值设置为负数，将被视为允许的最大未覆盖项目数。例如，将行阈值设置为 `-10` 意味着未覆盖的行数不得超过 10 行。

```ts
{
  coverage: {
    thresholds: {
      // 要求函数覆盖率达到 90%
      functions: 90,

      // 要求未覆盖代码行数不超过 10 行
      lines: -10,
    }
  }
}
```

### coverage.thresholds.lines

- **类型:** `number`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.thresholds.lines=<number>`

行数（lines）全局阈值。

### coverage.thresholds.functions

- **类型:** `number`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.thresholds.functions=<number>`

函数（functions）全局阈值。

### coverage.thresholds.branches

- **类型:** `number`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.thresholds.branches=<number>`

分支（branches）全局阈值。

### coverage.thresholds.statements

- **类型:** `number`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.thresholds.statements=<number>`

语句（statements）全局阈值。

### coverage.thresholds.mcdc <Version>5.2.0</Version> {#coverage-thresholds-mcdc}

- **Type:** `number`
- **Available for providers:** `'istanbul'`
- **CLI:** `--coverage.thresholds.mcdc=<number>`

Global threshold for MC/DC conditions. Checked only when the coverage has MC/DC data, which [`coverage.mcdc`](#coverage-mcdc) enables.

### coverage.thresholds.perFile

<<<<<<< HEAD
- **类型:** `boolean | { 100?: boolean, lines?: number, functions?: number, branches?: number, statements?: number }`
- **默认值:** `false`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.thresholds.perFile`, `--coverage.thresholds.perFile=false`
=======
- **Type:** `boolean | { 100?: boolean, lines?: number, functions?: number, branches?: number, statements?: number, mcdc?: number }`
- **Default:** `false`
- **Available for providers:** `'v8' | 'istanbul'`
- **CLI:** `--coverage.thresholds.perFile`, `--coverage.thresholds.perFile=false`
>>>>>>> c82e108511c1cde725d95cf9a338261892531758

当设置为 `true` 时，每个文件都会根据顶层阈值进行检查，而不是根据项目范围的聚合值。当设置为对象时，两者都会检查：聚合值根据顶层阈值检查，每个文件根据这些按文件最小值检查。

```ts
{
  coverage: {
    thresholds: {
      lines: 80,
      functions: 80,
      branches: 80,
      statements: 80,
      perFile: {
        lines: 50,
        functions: 50,
        branches: 50,
        statements: 50,
      },
    }
  }
}
```

<<<<<<< HEAD
对象中也接受 `{ 100: true }` 作为将所有四个指标设置为 `100` 的快捷方式：
=======
`{ 100: true }` is also accepted inside the object as a shortcut for setting all metrics, including MC/DC, to `100`:
>>>>>>> c82e108511c1cde725d95cf9a338261892531758

```ts
{
  coverage: {
    thresholds: {
      lines: 80,
      perFile: {
        100: true,
      },
    }
  }
}
```

`perFile` 也可以设置在单独的 [全局模式阈值](/config/coverage#coverage-thresholds-glob-pattern) 上。全局模式 **不会** 继承顶层的 `perFile`；需要在每个全局模式上显式设置它。

```ts
{
  coverage: {
    thresholds: {
      perFile: true,
      lines: 80,

      'src/utils/**': {
        lines: 90,
        perFile: true,
      },
    }
  }
}
```

### coverage.thresholds.autoUpdate

- **类型:** `boolean | function`
- **默认值:** `false`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.thresholds.autoUpdate=<boolean>`

<<<<<<< HEAD
当实际覆盖率超过配置阈值时，自动将 `lines`、`functions`、`branches` 和 `statements` 的阈值更新到配置文件中。
此选项适用于覆盖率提高时保持阈值不变。
=======
Update all threshold values `lines`, `functions`, `branches`, `statements` and `mcdc` to configuration file when current coverage is better than the configured thresholds.
This option helps to maintain thresholds when coverage is improved.
>>>>>>> c82e108511c1cde725d95cf9a338261892531758

你也可以通过传入函数自定义阈值更新值的格式，该函数将新的阈值作为第一个参数传入，将先前的阈值作为第二个参数传入：

```ts
{
  coverage: {
    thresholds: {
      // 记录变更并更新，不含小数位。
      autoUpdate: (newThreshold, previousThreshold) => {
        console.log(`Updated threshold from ${previousThreshold} to ${newThreshold}`)
        return Math.floor(newThreshold)
      },

      // 95.85 -> 95
      functions: 95,
    }
  }
}
```

### coverage.thresholds.100

- **类型:** `boolean`
- **默认值:** `false`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.thresholds.100`, `--coverage.thresholds.100=false`

<<<<<<< HEAD
将全局阈值设置为 100。
这是 `--coverage.thresholds.lines 100 --coverage.thresholds.functions 100 --coverage.thresholds.branches 100 --coverage.thresholds.statements 100` 的快捷方式。

### coverage.thresholds[glob-pattern]

- **类型:** `{ statements?: number, functions?: number, branches?: number, lines?: number, perFile?: boolean | object }`
- **默认值:** `undefined`
- **可用的测试提供者:** `'v8' | 'istanbul'`
=======
Sets global thresholds to 100.
Shortcut for `--coverage.thresholds.lines 100 --coverage.thresholds.functions 100 --coverage.thresholds.branches 100 --coverage.thresholds.statements 100 --coverage.thresholds.mcdc 100`.

### coverage.thresholds[glob-pattern]

- **Type:** `{ statements?: number, functions?: number, branches?: number, lines?: number, mcdc?: number, perFile?: boolean | object }`
- **Default:** `undefined`
- **Available for providers:** `'v8' | 'istanbul'`
>>>>>>> c82e108511c1cde725d95cf9a338261892531758

设置与 glob 模式匹配的文件的阈值。

每个全局模式可以设置自己的 `perFile`（`boolean | object`），其检查方式与顶层 `perFile` 完全相同，但作用域限定在匹配的文件上。全局模式不会继承顶层的 `perFile`，需要为每个全局模式单独设置。

::: tip 注意
Vitest 会将所有文件（包括匹配 glob 模式的文件）计入全局覆盖率阈值计算。
此做法与 Jest 不同。
:::

```ts
{
  coverage: {
    thresholds: {
      // 所有文件的阈值
      functions: 95,
      branches: 70,

      // 对匹配 glob 模式的文件设置独立阈值
      'src/utils/**.ts': {
        statements: 95,
        functions: 90,
        branches: 85,
        lines: 80,
        // 每个匹配的文件都必须单独达到上述阈值
        perFile: true,
      },

      // 匹配此模式的文件仅设置行覆盖率阈值
      // 不继承全局阈值
      '**/math.ts': {
        lines: 100,
      }
    }
  }
}
```

### coverage.thresholds[glob-pattern].100

- **类型:** `boolean`
- **默认值:** `false`
- **可用的测试提供者:** `'v8' | 'istanbul'`

为匹配 glob 模式的文件设置 100% 覆盖率阈值。

```ts
{
  coverage: {
    thresholds: {
      // 所有文件的阈值
      functions: 95,
      branches: 70,

      // 全局模式匹配阈值
      'src/utils/**.ts': { 100: true },
      '**/math.ts': { 100: true }
    }
  }
}
```

## coverage.ignoreClassMethods

- **类型:** `string[]`
- **默认值:** `[]`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.ignoreClassMethods=<method>`

设置为要忽略覆盖率的类方法名称数组。
更多信息请参阅 [istanbul 文档](https://github.com/istanbuljs/nyc#ignoring-methods)。

## coverage.mcdc <Version>5.2.0</Version> {#coverage-mcdc}

- **Type:** `boolean`
- **Default:** `false`
- **Available for providers:** `'istanbul'`
- **CLI:** `--coverage.mcdc`, `--coverage.mcdc=false`

Collect modified condition/decision coverage (MC/DC) of `&&` and `||` expressions.

Branch coverage can reach 100% even when tests don't show that each part of a logical expression matters. Take this function:

```ts
function canEnter(isMember: boolean, hasTicket: boolean) {
  return isMember || hasTicket
}

test('entry', () => {
  expect(canEnter(true, false)).toBe(true)
  expect(canEnter(false, false)).toBe(false)
})
```

Every branch is covered, but no test shows that `hasTicket` affects the result: if `|| hasTicket` was removed from the expression, the tests would still pass.

<<< ./snippets/mcdc-text-report.ansi [Coverage report]

MC/DC counts the conditions of `&&` and `||` expressions, here `isMember` and `hasTicket`. A condition is covered when two tests differ in that condition only and get a different result. Conditions that are not evaluated because of short-circuiting, like `hasTicket` when `isMember` is `true`, don't count as differences. Here `isMember` is covered, but `hasTicket` needs a test like `canEnter(false, true)`.

| #   | `isMember` | `hasTicket`   | Result  | Tested by                |
| --- | ---------- | ------------- | ------- | ------------------------ |
| 1   | `true`     | not evaluated | `true`  | `canEnter(true, false)`  |
| 2   | `false`    | `false`       | `false` | `canEnter(false, false)` |
| 3   | `false`    | `true`        | `true`  | ❌ missing               |

| Condition   | Branch coverage: evaluated? | MC/DC: pair where only this condition differs and the result changes |
| ----------- | --------------------------- | -------------------------------------------------------------------- |
| `isMember`  | ✅ in #1 and #2             | ✅ #1 ↔ #2                                                           |
| `hasTicket` | ✅ in #2                    | ❌ needs #2 ↔ #3                                                     |
| **Total**   | **100%**                    | **50%**                                                              |

### What Counts as a Condition {#coverage-mcdc-conditions}

Only the operands that tests can change are counted, so that the result reflects real decisions in the code:

- `&&` and `||` expressions are checked. `??` checks for `null` and `undefined` instead of truthiness, so a whole `??` expression is a single condition, like `options.retry ?? true` in `isOnline && (options.retry ?? true)`. Branch coverage still shows whether each side of `??` was run.
- Operands whose truthiness is always the same are not conditions: literals, template strings with text, objects, arrays, functions, classes, JSX elements, and `new` and `typeof` expressions. In `isWide && isTall && 'wide'`, only `isWide` and `isTall` are conditions. Variables that always have such a value are not conditions either: functions and classes declared in the file, and `const` variables of constant values, when the name is declared only once in the file and nothing assigns to it.
- Operands that can't change the result are left out: the ones that constants make unreachable, like `isAdmin` in `true || isAdmin`, and all operands of expressions whose result is always the same. `options || {}` and `options.lookup || defaultLookup`, where `defaultLookup` is a function declaration, are always truthy, so they have no conditions.
- When the value of an expression is not used, the last operand is the action rather than a condition. In the statement `isEnabled && hasListener && notify()`, `isEnabled` and `hasListener` are the conditions, and the outcome is whether `notify()` was called.
- Expressions that can be evaluated in more than 128 ways are not counted, and don't show in the reports.
- Each operand is its own condition, even when operands depend on each other. In `(isAdmin && canEdit) || (!isAdmin && isOwner)`, `!isAdmin` can't change while `isAdmin` stays the same, so it can never be covered. Write such expressions without repeating the variable, like `isAdmin ? canEdit : isOwner`, or add an ignore hint to the condition.
- A condition with an [ignore hint](/guide/coverage#ignoring-code), like `/* istanbul ignore next */` before it, is not counted. Its test cases still count for the other conditions of the expression.

::: tip
Conditions are found from the code of each file alone. Types and the values of other files are not known, so an operand that is always truthy in practice can still count as a condition. Here `noop` is a function declared in the same file, so `onChange || noop` is always truthy and has no conditions:

```ts
function noop() {}

export function subscribe(onChange?: () => void) {
  const listener = onChange || noop
                            // ^^^^ Not a condition: constant in the scope
  listeners.add(listener)
}
```

When `noop` is imported, its value is not known, so `onChange` and `noop` are both conditions. Neither of them can be covered, since `onChange || noop` is never falsy:

```ts
import { noop } from './utils'

export function subscribe(onChange?: () => void) {
  const listener = onChange || noop
                            // ^^^^ Counts as condition
  listeners.add(listener)
}
```

The same happens with types, like `user.settings || defaults` when `settings` is always an object. Remove the operands that aren't needed, or add an [ignore hint](/guide/coverage#ignoring-code) to them.
:::

## coverage.ignoreNode <Version>5.1.0</Version> {#coverage-ignorenode}

- **Type:** `(node: Node, type: 'function' | 'statement' | 'branch') => boolean | 'ignore-this-and-nested-nodes' | void`
- **Available for providers:** `'v8'`

Filter to ignore code from coverage based on its AST node. Vitest calls it for each node of the transformed code, together with the kind of coverage the node counts for. Return `true` to ignore the node, or `'ignore-this-and-nested-nodes'` to also ignore all nodes inside it.

This is useful for code that doesn't exist in the source file and can't carry an [ignore hint](/guide/coverage#ignoring-code), like code that compilers or other plugins generate. Since the nodes come from the code after Vite's transforms, the filter sees exactly what the plugins generated.

Vitest's built-in filters run first, so nodes that Vitest already ignores, like its own transform artifacts, are never passed to this function.

```ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    coverage: {
      provider: 'v8',
      ignoreNode: (node, type) =>
        type === 'statement'
        && node.type === 'ExpressionStatement'
        && node.expression.type === 'CallExpression'
        && node.expression.callee.type === 'Identifier'
        && node.expression.callee.name === '__generatedHelper',
    },
  },
})
```

## coverage.watermarks

- **类型:**

```ts
{
  statements?: [number, number],
  functions?: [number, number],
  branches?: [number, number],
  lines?: [number, number],
  mcdc?: [number, number]
}
```

- **默认值:**

```ts
{
  statements: [50, 80],
  functions: [50, 80],
  branches: [50, 80],
  lines: [50, 80],
  mcdc: [50, 80]
}
```

- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.watermarks.statements=50,80`, `--coverage.watermarks.branches=50,80`

<<<<<<< HEAD
语句、行、分支和函数的阈值标记。更多信息请参阅 [istanbul 文档](https://github.com/istanbuljs/nyc#high-and-low-watermarks)。
=======
Watermarks for statements, lines, branches, functions and MC/DC. See [istanbul documentation](https://github.com/istanbuljs/nyc#high-and-low-watermarks) for more information.
>>>>>>> c82e108511c1cde725d95cf9a338261892531758

## coverage.processingConcurrency

- **类型:** `boolean`
- **默认值:** `Math.min(20, os.availableParallelism())`
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.processingConcurrency=<number>`

处理代码覆盖率结果时使用的并发限制。

## coverage.instrumenter <Version type="experimental">4.1.5</Version> {#coverage-instrumenter}

- **类型:** `(options: InstrumenterOptions) => CoverageInstrumenter`
- **可用的测试提供者:** `'istanbul'`

用于替代默认 `@vitest/istanbul-lib-instrument` 的自定义检测器工厂函数。Vitest 在初始化期间调用该工厂函数一次，并对每个文件复用返回的检测器。Istanbul 管道的其余部分（收集、合并、报告）保持不变。

该工厂函数接收包含 Vitest 运行时覆盖率设置的 `InstrumenterOptions` 对象，必须返回实现 `CoverageInstrumenter` 接口的对象。两种类型均从 `vitest/node` 导出。

```ts
interface InstrumenterOptions {
  coverageVariable: string
  coverageGlobalScope: string
  coverageGlobalScopeFunc: boolean
  ignoreClassMethods: string[]
}

interface CoverageInstrumenter {
  instrumentSync: (code: string, filename: string, inputSourceMap?: any) => string
  lastSourceMap: () => any
  lastFileCoverage: () => any
}
```

```ts
import { defineConfig } from 'vitest/config'
import { createInstrumenter } from '@vitest/some-custom-instrumenter'

export default defineConfig({
  test: {
    coverage: {
      provider: 'istanbul',
      instrumenter: options => createInstrumenter(options),
    }
  }
})
```

## coverage.customProviderModule

- **类型:** `string`
- **可用的测试提供者:** `'custom'`
- **命令行终端:** `--coverage.customProviderModule=<path or module name>`

指定自定义代码覆盖率驱动模块的模块名或路径。更多信息请参阅 [指南 - 自定义覆盖率提供者](/guide/coverage#custom-coverage-provider)。

## coverage.htmlDir

- **类型:** `string`
- **默认值:** 从 `html`、`html-spa` 或 `lcov` 代码覆盖率报告器自动推断
- **命令行终端:** `--coverage.htmlDir=<path>`

要在 [UI 模式](/guide/ui) 和 [HTML 报告器](/guide/reporters.html#html-reporter) 中提供的 HTML 代码覆盖率输出目录。

使用内置代码覆盖率报告器生成 HTML 输出（`html`、`html-spa` 和 `lcov`）时会自动配置此项。使用自定义代码覆盖率报告器时，使用此选项可覆盖为自定义代码覆盖率报告位置。

注意，设置此选项不会更改代码覆盖率 HTML 报告的生成位置。要更改目录，请配置 `coverage.reporter` 选项。

## coverage.changed

- **类型:** `boolean | string`
- **默认值:** `false` (inherits from `test.changed`)
- **可用的测试提供者:** `'v8' | 'istanbul'`
- **命令行终端:** `--coverage.changed`, `--coverage.changed=<commit/branch>`

仅收集自指定提交或分支以来更改的文件的代码覆盖率。设置为 `true` 时，使用已暂存和未暂存的更改。

## coverage.autoAttachSubprocess <Version>5.0.0</Version> {#coverage-autoattachsubprocess}

- **类型:** `boolean`
- **默认值:** `false`
- **可用的测试提供者:** `'v8'`
- **命令行终端:** `--coverage.autoAttachSubprocess`

跟踪测试运行期间生成的 `node:child_process` 和 `node:worker_threads` 的覆盖率。

请注意，此选项有一定的性能开销，因为它在内部使用了 [`NODE_V8_COVERAGE`](https://nodejs.org/api/cli#node-v8-coveragedir)。这会触发 Node 在文件系统上写入大量不必要的文件。
