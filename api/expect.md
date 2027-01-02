# expect

以下类型在下面的类型签名中被使用。

```ts
type Awaitable<T> = T | PromiseLike<T>
```

`expect` 用于创建断言。在此上下文中，`断言` 是可以被调用来验证一个语句的函数。Vitest 默认提供 `chai` 断言，同时也提供基于 chai 构建的兼容 `Jest` 的断言。自 Vitest 4.1 起，在进行 spy/mock 测试时，Vitest 还额外提供了 Chai 风格断言（如 [`expect(spy).to.have.been.called()`](#called)），与 Jest 风格断言（如 `expect(spy).toHaveBeenCalled()`）并存。与 `Jest` 不同，Vitest 支持将一条消息作为第二个参数传入，如果断言失败，错误信息将等于该消息。

```ts
export interface ExpectStatic
  extends Chai.ExpectStatic,
  Matchers<any>,
  AsymmetricMatchersContaining {
  <T>(actual: T, message?: string): Assertion<void, T>
  extend: (expects: MatchersObject) => void
  anything: () => any
  any: (constructor: unknown) => any
  getState: () => MatcherState
  setState: (state: Partial<MatcherState>) => void
  not: AsymmetricMatchersContaining
}
```

例如，此代码断言 `input` 值等于 `2`。 如果不是，assertions 将抛出错误，并且测试将失败。

```ts twoslash
import { expect } from 'vitest'

const input = Math.sqrt(4)

expect(input).to.equal(2) // chai API
expect(input).toBe(2) // jest API
```

从技术上讲，这个示例没有使用 [`test`](/api/test) 函数，因此在控制台中你将看到 Nodejs 错误而不是 Vitest 输出。 要了解更多关于 `test` 的信息，请参阅 [Test API](/api/test)。

此外，`expect` 可以静态地使用来访问匹配器函数，稍后将会介绍。

::: warning
如果表达式没有类型错误，则 `expect` 对测试类型没有影响。 如果你想使用 Vitest 作为 [类型检查器](/guide/testing-types)，请使用 [`expectTypeOf`](/api/expect-typeof) 或 [`assertType`](/api/assert-type)。
:::

## assert

- **类型:** `Chai.AssertStatic`

Vitest 将 Chai 的 [`assert` API](https://www.chaijs.com/api/assert/) 以 `expect.assert` 的形式重新导出。你可以在 [Assert API](/api/assert) 页面查看支持的方法。

如果你需要缩小类型范围时，这将特别有用，因为 `expect.to*` 方法不支持此功能：

```ts
interface Cat {
  __type: 'Cat'
  mew(): void
}
interface Dog {
  __type: 'Dog'
  bark(): void
}
type Animal = Cat | Dog

const animal: Animal = { __type: 'Dog', bark: () => {} }

expect.assert(animal.__type === 'Dog')
// 不显示类型错误！
expect(animal.bark()).toBeUndefined()
```

::: tip
注意，`expect.assert` 还支持其他缩小类型的方法（如：`assert.isDefined`，`assert.exists` 等）。
:::

## soft

- **类型:** `ExpectStatic & (actual: any) => Assertions`

`expect.soft` 的功能与 `expect` 类似，但它不会在断言失败时终止测试执行，而是继续运行并将失败标记为测试失败。 测试过程中遇到的所有错误都会显示出来，直到测试完成。

```ts
import { expect, test } from 'vitest'

test('expect.soft test', () => {
  expect.soft(1 + 1).toBe(3) // 将期望标记为失败并继续
  expect.soft(1 + 2).toBe(4) // 将期望标记为失败并继续
})
// 在执行结束后，报告器会报告这两个错误。
```

它也可以与 `expect` 一起使用。 如果 `expect` 断言失败，测试将终止并显示所有错误。

```ts
import { expect, test } from 'vitest'

test('expect.soft test', () => {
  expect.soft(1 + 1).toBe(3) // 将期望标记为失败并继续
  expect(1 + 2).toBe(4) // 测试失败并终止执行，所有先前错误将被输出
  expect.soft(1 + 3).toBe(5) // 不再执行
})
```

::: warning
`expect.soft` 只能在 [`test`](/api/test) 函数的内部使用。
:::

## poll

```ts
interface ExpectPoll extends ExpectStatic {
  (actual: (options: { signal: AbortSignal }) => T, options?: { interval?: number; timeout?: number; message?: string }): Promise<Assertions<Awaited<T>>>
}
```

`expect.poll` 会重新运行 _断言_，直到成功为止。你可以通过设置 `interval` 和 `timeout` 选项来配置 Vitest 的重试频率和等待时长。`timeout` 适用于整个轮询操作，包括尚未完成的回调和异步匹配器的执行。

回调函数会接收一个 `AbortSignal`，该信号会在轮询超时时被中止。
当轮询超时时，传给回调的 `AbortSignal` 会被中止。

如果在 `expect.poll` 回调中抛出错误，Vitest 将重试直到超时为止。

The `message` option describes what the poll waits for. If the poll fails, Vitest adds the message to the start of the error. The message also names the step in the [trace timeline](/config/experimental#experimental-tracetimeline).

```ts
await expect.poll(() => queue.count(), { message: 'queue drained' }).toBe(0)
// AssertionError: queue drained: expected 3 to be 0 // Object.is equality
```

If `vi.useFakeTimers` is used, `expect.poll` automatically calls `vi.advanceTimersByTime(interval)` after every failed attempt. See [Automatic Advancing](/guide/mocking/timers#automatic-advancing) for details.

```ts
import { expect, test } from 'vitest'

test('element exists', async () => {
  asyncInjectElement()

  await expect.poll(() => document.querySelector('.element')).toBeTruthy()
})
```

::: warning
`expect.poll` 使每个断言变为异步，因此我们需要等待它。自 Vitest 3 起，如果我们忘记等待，测试将以警告失败，提示我们需要这样做。

`expect.poll` 不适用于多个匹配器：

- 快照匹配器不受支持，因为它们总是成功的。如果你的情况不稳定，请考虑首先使用 [`vi.waitFor`](/api/vi#vi-waitfor) 解决：

```ts
import { expect, vi } from 'vitest'

const flakyValue = await vi.waitFor(() => getFlakyValue())
expect(flakyValue).toMatchSnapshot()
```

- `.resolves` 和 `.rejects` 不支持。如果它是异步的，`expect.poll` 已经在等待。
- `toThrow` 及其别名不受支持，因为 `expect.poll` 条件总是在匹配器获取值之前解析。
:::

## not

使用 `not` 将否定该断言。 例如，此代码断言 `input` 值不等于 `2`。 如果相等，断言将抛出错误，测试将失败。

```ts
import { expect, test } from 'vitest'

const input = Math.sqrt(16)

expect(input).not.to.equal(2) // chai API
expect(input).not.toBe(2) // jest API
```

## toBe

- **类型:** `(value: any) => Awaitable<void>`

`toBe` 可用于断言基元是否相等或对象共享相同的引用。 它相当于调用 `expect(Object.is(3, 3)).toBe(true)`。 如果对象不相同，但你想检查它们的结构是否相同，可以使用 [`toEqual`](#toequal)。

例如，下面的代码检查交易者是否有 13 个苹果。

```ts
import { expect, test } from 'vitest'

const stock = {
  type: 'apples',
  count: 13,
}

test('stock has 13 apples', () => {
  expect(stock.type).toBe('apples')
  expect(stock.count).toBe(13)
})

test('stocks are the same', () => {
  const refStock = stock // same reference

  expect(stock).toBe(refStock)
})
```

尽量不要将 `toBe` 与浮点数一起使用。 由于 JavaScript 对它们进行四舍五入，因此 `0.1 + 0.2` 并不严格是 `0.3`。 要可靠地断言浮点数，请使用 [`toBeCloseTo`](#tobecloseto) 断言。

## toBeCloseTo

- **类型:** `(value: number, numDigits?: number) => Awaitable<void>`

使用 `toBeCloseTo` 来比较浮点数。可选的 `numDigits` 参数用于限制小数点 _后_ 要检查的位数。`numDigits` 的默认值为 2。例如：

```ts
import { expect, test } from 'vitest'

test.fails('decimals are not equal in javascript', () => {
  expect(0.2 + 0.1).toBe(0.3) // 0.2 + 0.1 = 0.30000000000000004
})

test('decimals are rounded to 5 after the point', () => {
  // 0.2 + 0.1 等于 0.30000 | "000000000004" 被移除
  expect(0.2 + 0.1).toBeCloseTo(0.3, 5)
  // 没有从 0.30000000000000004 移除任何内容
  expect(0.2 + 0.1).not.toBeCloseTo(0.3, 50)
})
```

## toBeDefined

- **类型:** `() => Awaitable<void>`

`toBeDefined` 断言值不等于 `undefined`。有用的用例是检查函数是否有返回任何内容。

```ts
import { expect, test } from 'vitest'

function getApples() {
  return 3
}

test('function returned something', () => {
  expect(getApples()).toBeDefined()
})
```

## toBeUndefined

- **类型:** `() => Awaitable<void>`

与 `toBeDefined` 相反，`toBeUndefined` 断言值 _is_ 等于 `undefined`。有用的用例是检查函数是否没有返回任何东西。

```ts
import { expect, test } from 'vitest'

function getApplesFromStock(stock: string) {
  if (stock === 'Bill') {
    return 13
  }
}

test('mary doesn\'t have a stock', () => {
  expect(getApplesFromStock('Mary')).toBeUndefined()
})
```

## toBeTruthy

- **类型:** `() => Awaitable<void>`

`toBeTruthy` 断言值在转换为布尔值时为 true。如果你不关心值，只想知道它可以转换为 `true`，这将非常有用。

例如，假设有以下代码，我们不关心 `stocks.getInfo` 的返回值 - 它可能是一个复杂对象、一个字符串或其他任何值。代码仍然可以正常工作。

```ts
import { Stocks } from './stocks.js'

const stocks = new Stocks()
stocks.sync('Bill')
if (stocks.getInfo('Bill')) {
  stocks.sell('apples', 'Bill')
}
```

因此，如果要测试 `stocks.getInfo` 是否真实，可以这样写：

```ts
import { expect, test } from 'vitest'
import { Stocks } from './stocks.js'

const stocks = new Stocks()

test('if we know Bill stock, sell apples to him', () => {
  stocks.sync('Bill')
  expect(stocks.getInfo('Bill')).toBeTruthy()
})
```

除了 `false`、`null`、`undefined`、`NaN`、`0`、`-0`、`0n`、`""` 和 `document.all` 以外，JavaScript 中的一切都是真实的。

## toBeFalsy

- **类型:** `() => Awaitable<void>`

`toBeFalsy` 断言值在转换为布尔值时为 false。如果你不关心值，只想知道它可以转换为 `false`，这将非常有用。

例如，假设有以下代码，我们不关心 `stocks.stockFailed` 的返回值 - 它可能返回任何假值，但代码仍然可以正常工作。

```ts
import { Stocks } from './stocks.js'

const stocks = new Stocks()
stocks.sync('Bill')
if (!stocks.stockFailed('Bill')) {
  stocks.sell('apples', 'Bill')
}
```

因此，如果要测试 `stocks.stockFailed` 是否是虚假的，可以这样写：

```ts
import { expect, test } from 'vitest'
import { Stocks } from './stocks.js'

const stocks = new Stocks()

test('if Bill stock hasn\'t failed, sell apples to him', () => {
  stocks.syncStocks('Bill')
  expect(stocks.stockFailed('Bill')).toBeFalsy()
})
```

除了 `false`、`null`、`undefined`、`NaN`、`0`、`-0`、`0n`、`""` 和 `document.all` 以外，JavaScript 中的一切都是真实的。

## toBeNull

- **类型:** `() => Awaitable<void>`

`toBeNull` 只是断言某些内容是否为 `null`。`.toBe(null)` 的别名。

```ts
import { expect, test } from 'vitest'

function apples() {
  return null
}

test('we don\'t have apples', () => {
  expect(apples()).toBeNull()
})
```

## toBeNullable

- **类型:** `() => Awaitable<void>`

`toBeNullable` 简单地断言某些内容是否为 null（`null` 或 `undefined`）。

```ts
import { expect, test } from 'vitest'

function apples() {
  return null
}

function bananas() {
  return undefined
}

test('we don\'t have apples', () => {
  expect(apples()).toBeNullable()
})

test('we don\'t have bananas', () => {
  expect(bananas()).toBeNullable()
})
```

## toBeNaN

- **类型:** `() => Awaitable<void>`

`toBeNaN` 简单地断言某些内容是否为 `NaN`。toBe(NaN)` 的别名。

```ts
import { expect, test } from 'vitest'

let i = 0

function getApplesCount() {
  i++
  return i > 1 ? Number.NaN : i
}

test('getApplesCount has some unusual side effects...', () => {
  expect(getApplesCount()).not.toBeNaN()
  expect(getApplesCount()).toBeNaN()
})
```

## toBeOneOf

- **类型:** `(sample: Array<any> | Set<any>) => any`

<!-- TODO: translation -->

`toBeOneOf` 断言一个值是否与提供的数组或集合中的任意一个值相匹配。Values are compared with the same deep equality as [`toEqual`](#toequal).

::: warning 实验性功能
提供 `Set` 是一个实验性功能，可能会在未来版本中发生变化。
:::

```ts
import { expect, test } from 'vitest'

test('fruit is one of the allowed values', () => {
  expect(fruit).toBeOneOf(['apple', 'banana', 'orange'])
})
```

非对称匹配器在测试中为可能是 `null` 或 `undefined` 的可选属性时特别有用：

```ts
test('optional properties can be null or undefined', () => {
  const user = {
    firstName: 'John',
    middleName: undefined,
    lastName: 'Doe'
  }

  expect(user).toEqual({
    firstName: expect.any(String),
    middleName: expect.toBeOneOf([expect.any(String), undefined]),
    lastName: expect.any(String),
  })
})
```

::: tip
我们可以将 `expect.not` 与此 matcher 一起使用，以确保值与任何提供的选项不匹配。
:::

## toBeTypeOf

- **类型:** `(c: 'bigint' | 'boolean' | 'function' | 'number' | 'object' | 'string' | 'symbol' | 'undefined') => Awaitable<void>`

`toBeTypeOf` 断言实际值是否属于接收类型。

```ts
import { expect, test } from 'vitest'

const actual = 'stock'

test('stock is type of string', () => {
  expect(actual).toBeTypeOf('string')
})
```

::: warning
`toBeTypeOf` 底层使用原生 `typeof` 运算符（包含其固有特性），最显著的表现是 `null` 值会被判定为 `object` 类型。

```ts
test('toBeTypeOf cannot check for null or array', () => {
  expect(null).toBeTypeOf('object')
  expect([]).toBeTypeOf('object')
})
```

:::

## toBeInstanceOf

- **类型:** `(c: any) => Awaitable<void>`

`toBeInstanceOf` 断言实际值是否是接收类的实例。

```ts
import { expect, test } from 'vitest'
import { Stocks } from './stocks.js'

const stocks = new Stocks()

test('stocks are instance of Stocks', () => {
  expect(stocks).toBeInstanceOf(Stocks)
})
```

## toBeGreaterThan

- **类型:** `(n: number | bigint) => Awaitable<void>`

`toBeGreaterThan` 断言实际值是否大于接收值。如果数值相等，则测试失败。

```ts
import { expect, test } from 'vitest'
import { getApples } from './stocks.js'

test('have more than 10 apples', () => {
  expect(getApples()).toBeGreaterThan(10)
})
```

## toBeGreaterThanOrEqual

- **类型:** `(n: number | bigint) => Awaitable<void>`

`toBeGreaterThanOrEqual` 断言实际值是否大于或等于接收值。

```ts
import { expect, test } from 'vitest'
import { getApples } from './stocks.js'

test('have 11 apples or more', () => {
  expect(getApples()).toBeGreaterThanOrEqual(11)
})
```

## toBeLessThan

- **类型:** `(n: number | bigint) => Awaitable<void>`

`toBeLessThan` 断言实际值是否小于接收值。如果数值相等，则测试失败。

```ts
import { expect, test } from 'vitest'
import { getApples } from './stocks.js'

test('have less than 20 apples', () => {
  expect(getApples()).toBeLessThan(20)
})
```

## toBeLessThanOrEqual

- **类型:** `(n: number | bigint) => Awaitable<void>`

`toBeLessThanOrEqual` 断言实际值小于接收值或等于接收值。

```ts
import { expect, test } from 'vitest'
import { getApples } from './stocks.js'

test('have 11 apples or less', () => {
  expect(getApples()).toBeLessThanOrEqual(11)
})
```

## toEqual

- **类型:** `(received: any) => Awaitable<void>`

`toEqual` 断言实际值是否等于接收到的值，或者如果它是一个对象，则是否具有相同的结构（递归比较它们）。我们可以通过以下示例看到 `toEqual` 与 [`toBe`](#tobe) 之间的区别：

```ts
import { expect, test } from 'vitest'

const stockBill = {
  type: 'apples',
  count: 13,
}

const stockMary = {
  type: 'apples',
  count: 13,
}

test('stocks have the same properties', () => {
  expect(stockBill).toEqual(stockMary)
})

test('stocks are not the same', () => {
  expect(stockBill).not.toBe(stockMary)
})
```

::: warning
对于 `Error` 对象，非可枚举属性如 `name`、`message`、`cause` 和 `AggregateError.errors` 也会进行比较。对于 `Error.cause`，比较是不对称的：

```ts
// success
expect(new Error('hi', { cause: 'x' })).toEqual(new Error('hi'))

// fail
expect(new Error('hi')).toEqual(new Error('hi', { cause: 'x' }))
```

要测试是否抛出了某个异常，请使用 [`tothrow`](#tothrow) 断言。
:::

## toStrictEqual

- **类型:** `(received: any) => Awaitable<void>`

`toStrictEqual` 断言实际值是否等于接收到的值，或者如果它是一个对象（递归地比较它们）并且具有相同的类型，则具有相同的结构。

与 [`.toEqual`](#toequal) 的区别：

- 检查具有 `undefined` 属性的键。 例如，使用 `.toStrictEqual` 时，`{a: undefined, b: 2}` 与 `{b: 2}` 不匹配。
- 检查数组稀疏性。例如，使用 `.toStrictEqual` 时，`[, 1]` 与 `[undefined, 1]` 不匹配。
- 检查对象类型是否相等。例如，具有字段 `a` 和 ` b` 的类实例不等于具有字段 `a` 和 ` b` 的文字对象。

```ts
import { expect, test } from 'vitest'

class Stock {
  constructor(type) {
    this.type = type
  }
}

test('structurally the same, but semantically different', () => {
  expect(new Stock('apples')).toEqual({ type: 'apples' })
  expect(new Stock('apples')).not.toStrictEqual({ type: 'apples' })
})
```

## toContain

- **类型:** `(received: string) => Awaitable<void>`

`toContain` 断言实际值是否在数组中。`toContain` 还可以检查一个字符串是否是另一个字符串的子串。如果你在类似浏览器的环境中运行测试，这个断言还可以检查类是否包含在 `classList` 中，或者一个元素是否在另一个元素内部。

```ts
import { expect, test } from 'vitest'
import { getAllFruits } from './stocks.js'

test('the fruit list contains orange', () => {
  expect(getAllFruits()).toContain('orange')
})

test('pineapple contains apple', () => {
  expect('pineapple').toContain('apple')
})

test('the element contains a class and is contained', () => {
  const element = document.querySelector('#el')
  // element 有 class 属性 flex
  expect(element.classList).toContain('flex')
  // element 是 #wrapper 的子元素
  expect(document.querySelector('#wrapper')).toContain(element)
})
```

## toContainEqual

- **类型:** `(received: any) => Awaitable<void>`

`toContainEqual` 断言数组中是否包含具有特定结构和值的项。
它在每个元素内部的工作方式类似于 [`toEqual`](#toequal)。

```ts
import { expect, test } from 'vitest'
import { getFruitStock } from './stocks.js'

test('apple available', () => {
  expect(getFruitStock()).toContainEqual({ fruit: 'apple', count: 5 })
})
```

## toHaveLength

- **类型:** `(received: number) => Awaitable<void>`

`toHaveLength` 断言对象是否具有 `.length` 属性，并且该属性设置为特定的数值。

```ts
import { expect, test } from 'vitest'

test('toHaveLength', () => {
  expect('abc').toHaveLength(3)
  expect([1, 2, 3]).toHaveLength(3)

  expect('').not.toHaveLength(3) // 长度不为 3
  expect({ length: 3 }).toHaveLength(3)
})
```

## toHaveProperty

- **类型:** `(key: any, received?: any) => Awaitable<void>`

`toHaveProperty` 断言对象是否具有提供的引用 `key` 处的属性。

我们还可以提供一个可选的值参数，也称为深相等，就像 `toEqual` 匹配器一样，用于比较接收到的属性值。

```ts
import { expect, test } from 'vitest'

const invoice = {
  'isActive': true,
  'P.O': '12345',
  'customer': {
    first_name: 'John',
    last_name: 'Doe',
    location: 'China',
  },
  'total_amount': 5000,
  'items': [
    {
      type: 'apples',
      quantity: 10,
    },
    {
      type: 'oranges',
      quantity: 5,
    },
  ],
}

test('John Doe Invoice', () => {
  expect(invoice).toHaveProperty('isActive') // 断言对应的key存在
  expect(invoice).toHaveProperty('total_amount', 5000) // 断言对应的key存在，并且值相等

  expect(invoice).not.toHaveProperty('account') // 断言对应的key不存在

  // 使用点号进行深层引用
  expect(invoice).toHaveProperty('customer.first_name')
  expect(invoice).toHaveProperty('customer.last_name', 'Doe')
  expect(invoice).not.toHaveProperty('customer.location', 'India')

  // 使用含键名的数组进行深层引用
  expect(invoice).toHaveProperty('items[0].type', 'apples')
  expect(invoice).toHaveProperty('items.0.type', 'apples') // 也可以使用点号

  // 通过包含键路径的数组实现深层引用
  expect(invoice).toHaveProperty(['items', 0, 'type'], 'apples')
  expect(invoice).toHaveProperty(['items', '0', 'type'], 'apples') // 字符串表示法同样适用

  // 将键名包裹在数组中，避免其被解析为深层引用
  expect(invoice).toHaveProperty(['P.O'], '12345')

  // 对象属性的深度相等
  expect(invoice).toHaveProperty('items[0]', { type: 'apples', quantity: 10 })
})
```

## toMatch

- **类型:** `(received: string | regexp) => Awaitable<void>`

`toMatch` 断言字符串是否与正则表达式或字符串匹配。

```ts
import { expect, test } from 'vitest'

test('top fruits', () => {
  expect('top fruits include apple, orange and grape').toMatch(/apple/)
  expect('applefruits').toMatch('fruit') // toMatch 也接受字符串作为参数
})
```

## toMatchObject

- **类型:** `(received: object | array) => Awaitable<void>`

`toMatchObject` 断言对象是否匹配另一个对象的部分属性。

你同样可以传入一个对象数组。若希望验证两个数组的元素数量与顺序完全一致，这一点尤为方便；相反，`arrayContaining` 则允许实际收到的数组包含额外元素。

```ts
import { expect, test } from 'vitest'

const johnInvoice = {
  isActive: true,
  customer: {
    first_name: 'John',
    last_name: 'Doe',
    location: 'China',
  },
  total_amount: 5000,
  items: [
    {
      type: 'apples',
      quantity: 10,
    },
    {
      type: 'oranges',
      quantity: 5,
    },
  ],
}

const johnDetails = {
  customer: {
    first_name: 'John',
    last_name: 'Doe',
    location: 'China',
  },
}

test('invoice has john personal details', () => {
  expect(johnInvoice).toMatchObject(johnDetails)
})

test('the number of elements must match exactly', () => {
  // 断言对象数组匹配
  expect([{ foo: 'bar' }, { baz: 1 }]).toMatchObject([
    { foo: 'bar' },
    { baz: 1 },
  ])
})
```

## toThrow

- **类型:** `(recexpectedeived: any) => Awaitable<void>`

- **别名:** `toThrow` <Deprecated />

`toThrow` 断言函数在被调用时是否会抛出错误。

我们可以提供一个可选参数来测试是否抛出了特定的错误：

- `RegExp`: 错误消息匹配该模式
- `string`: 错误消息包含该子字符串
- 任何其他值：使用深度相等与抛出的值进行比较（等价于 `toEqual`）

::: tip
必须将代码包装在一个函数中，否则错误将无法被捕获，测试将失败。

这不适用于异步调用，因为 [rejects](#rejects) 正确地解开了 promise:

```ts
test('expect rejects toThrow', async ({ expect }) => {
  const promise = Promise.reject(new Error('Test'))
  await expect(promise).rejects.toThrow()
})
```

:::

例如，如果我们想要测试 `getFruitStock('pineapples')` 是否会抛出错误，我们可以这样写：

```ts
import { expect, test } from 'vitest'

function getFruitStock(type: string) {
  if (type === 'pineapples') {
    throw new Error('Pineapples are not in stock')
  }

  // 做一些其他的东西
}

test('throws on pineapples', () => {
  // 测试错误信息包含 “stock”，这两种写法是等效的
  expect(() => getFruitStock('pineapples')).toThrow(/stock/)
  expect(() => getFruitStock('pineapples')).toThrow('stock')

  // 测试确切的错误信息
  expect(() => getFruitStock('pineapples')).toThrow(
    /^Pineapples are not in stock$/,
  )

  expect(() => getFruitStock('pineapples')).toThrow(
    new Error('Pineapples are not in stock'),
  )
  expect(() => getFruitStock('pineapples')).toThrow(expect.objectContaining({
    message: 'Pineapples are not in stock',
  }))
})
```

::: tip
要测试异步函数，请与 [rejects](#rejects) 结合使用。

```js
function getAsyncFruitStock() {
  return Promise.reject(new Error('empty'))
}

test('throws on pineapples', async () => {
  await expect(() => getAsyncFruitStock()).rejects.toThrow('empty')
})
```

:::

::: tip
你也可以测试抛出的非 Error 值：

```ts
test('throws non-Error values', () => {
  expect(() => { throw 42 }).toThrow(42)
  expect(() => { throw { message: 'error' } }).toThrow({ message: 'error' })
})
```

:::

::: warning 使用假定时器时的未处理拒绝
当使用假定时器时，在 `vi.advanceTimersByTimeAsync` 调用期间被拒绝的异步函数会触发 [未处理的拒绝](https://nodejs.org/api/process.html#event-unhandledrejection)，即使你稍后使用 `.rejects.toThrow()` 进行断言。这是因为错误在 `expect` 链有机会捕获之前就被抛出了。

```ts
async function foo() {
  await new Promise(resolve => setTimeout(resolve, 100))
  throw new Error('boom')
}

test('rejects', async () => {
  const result = foo()

  await vi.advanceTimersByTimeAsync(100)

  // 断言虽然通过，但在 advanceTimersByTimeAsync 期间错误已经是 “未处理” 状态
  await expect(result).rejects.toThrow()
})
```

为避免这种情况，推荐使用 [`vi.setTimerTickMode('nextTimerAsync')`](/api/vi#vi-settimertickmode)，这样定时器会在 Promise 解决时自动触发，无需手动调用：

```ts
beforeEach(() => {
  vi.useFakeTimers()
  vi.setTimerTickMode('nextTimerAsync')
})

test('rejects', async () => {
  // 不需要 advanceTimersByTimeAsync，错误会被 rejects.toThrow() 捕获
  await expect(foo()).rejects.toThrow('boom')
})
```

或者，也可以在推进计时器 _之前_ 设置 `.rejects.toThrow()` 断言，这样就能立即处理失败情况：

```ts
test('rejects', async () => {
  const result = foo()
  const assertion = expect(result).rejects.toThrow('boom')

  await vi.advanceTimersByTimeAsync(100)
  await assertion
})
```

:::

## toMatchSnapshot

- **类型:** `<T>(shape?: Partial<T> | string, hint?: string) => void`

这样可以确保一个值与最近的快照匹配。

可以提供一个可选的 `hint` 字符串参数，它会附加到测试名称的末尾。尽管 Vitest 总是在快照名称的末尾附加一个数字，但简短的描述性提示可能比数字更有用，以区分单个 it 或 test 块中的多个快照。Vitest 会按名称在相应的 `.snap` 文件中对快照进行排序。

::: tip
当快照不匹配导致测试失败时，如果这种不匹配是预期的，我们可以按 `u` 键更新一次快照。或者可以传递 `-u` 或 `--update` 命令行选项，使 Vitest 总是重新更新测试。
:::

```ts
import { expect, test } from 'vitest'

test('matches snapshot', () => {
  const data = { foo: new Set(['bar', 'snapshot']) }
  expect(data).toMatchSnapshot()
})
```

当我们不需要完全兼容时，可以仅对对象的接口规范进行测试：

```ts
import { expect, test } from 'vitest'

test('matches snapshot', () => {
  const data = { foo: new Set(['bar', 'snapshot']) }
  expect(data).toMatchSnapshot({ foo: expect.any(Set) })
})
```

## toMatchInlineSnapshot

- **类型:** `<T>(shape?: Partial<T> | string, snapshot?: string, hint?: string) => void`

这确保了一个值与最近的快照相匹配。

Vitest 会在测试文件中的匹配器添加和更新内联快照字符串参数（而不是外部的 `.snap` 文件）。

```ts
import { expect, test } from 'vitest'

test('matches inline snapshot', () => {
  const data = { foo: new Set(['bar', 'snapshot']) }
  // Vitest 将在更新快照的同时更新以下内容
  expect(data).toMatchInlineSnapshot(`
    {
      "foo": Set {
        "bar",
        "snapshot",
      },
    }
  `)
})
```

当我们不需要完全兼容时，可以仅对对象的接口规范进行测试：

```ts
import { expect, test } from 'vitest'

test('matches snapshot', () => {
  const data = { foo: new Set(['bar', 'snapshot']) }
  expect(data).toMatchInlineSnapshot(
    { foo: expect.any(Set) },
    `
    {
      "foo": Any<Set>,
    }
  `
  )
})
```

## toMatchFileSnapshot {#tomatchfilesnapshot}

- **类型:** `<T>(filepath: string, hint?: string) => Promise<void>`

指定文件内容与快照进行比较或更新（而非使用 `.snap` 文件）。

```ts
import { expect, it } from 'vitest'

it('render basic', async () => {
  const result = renderHTML(h('div', { class: 'foo' }))
  await expect(result).toMatchFileSnapshot('./test/basic.output.html')
})
```

请注意，由于文件系统操作是异步的，我们需要在 `toMatchFileSnapshot()` 中使用 `await`。如果没有使用 `await`，Vitest 会将其视为 `expect.soft`，这意味着即使快照不匹配，代码在该语句之后也会继续运行。测试完成后，Vitest 会检查快照，如果有不匹配，测试将失败。

## toThrowErrorMatchingSnapshot

- **类型:** `(hint?: string) => void`

与 [`toMatchSnapshot`](#tomatchsnapshot) 相同，但期望的值与 [`toThrow`](#tothrow) 相同。

## toThrowErrorMatchingInlineSnapshot

- **类型:** `(snapshot?: string, hint?: string) => void`

与 [`toMatchInlineSnapshot`](#tomatchinlinesnapshot) 类似，但期望的值与 [`toThrow`](#toThrow) 相同。

## toMatchAriaSnapshot <Version>4.1.4</Version> {#tomatcharisnapshot}

- **类型:** `() => void`

捕获 DOM 元素的无障碍树，生成快照文件或将其与存储的快照进行比较。详情请参阅 [ARIA 快照指南](/guide/browser/aria-snapshots)。

```ts
import { expect, test } from 'vitest'

test('navigation accessibility', () => {
  document.body.innerHTML = `
    <nav aria-label="Actions">
      <button>Save</button>
      <button>Cancel</button>
    </nav>
  `
  expect(document.querySelector('nav')).toMatchAriaSnapshot()
})
```

## toMatchAriaInlineSnapshot <Version>4.1.4</Version> {#tomatchariainlinesnapshot}

- **类型:** `(snapshot?: string) => void`

与 [`toMatchAriaSnapshot`](#tomatcharisnapshot) 相同，但会将快照内联存储在测试文件中。详情请参阅 [ARIA 快照指南](/guide/browser/aria-snapshots)。

```ts
import { expect, test } from 'vitest'

test('user profile', () => {
  expect(document.body).toMatchAriaInlineSnapshot(`
    - heading "Dashboard" [level=1]
    - button /User \\d+/: Profile
  `)
})
```

## toHaveBeenCalled

- **类型:** `() => Awaitable<void>`

这个断言对于测试函数是否被调用非常有用。需要将一个 spy 函数传递给 `expect`。

```ts
import { expect, test, vi } from 'vitest'

const market = {
  buy(subject: string, amount: number) {
    // ...
  },
}

test('spy function', () => {
  const buySpy = vi.spyOn(market, 'buy')

  expect(buySpy).not.toHaveBeenCalled()

  market.buy('apples', 10)

  expect(buySpy).toHaveBeenCalled()
})
```

## toHaveBeenCalledTimes

- **类型:** `(amount: number) => Awaitable<void>`

这个断言检查函数是否被调用了特定次数。需要将一个 spy 函数传递给 `expect`。

```ts
import { expect, test, vi } from 'vitest'

const market = {
  buy(subject: string, amount: number) {
    // ...
  },
}

test('spy function called two times', () => {
  const buySpy = vi.spyOn(market, 'buy')

  market.buy('apples', 10)
  market.buy('apples', 20)

  expect(buySpy).toHaveBeenCalledTimes(2)
})
```

## toHaveBeenCalledWith

- **类型:** `(...args: any[]) => Awaitable<void>`

这个断言检查函数是否至少一次被调用，并带有特定的参数。需要将一个 spy 函数传递给 `expect`。

```ts
import { expect, test, vi } from 'vitest'

const market = {
  buy(subject: string, amount: number) {
    // ...
  },
}

test('spy function', () => {
  const buySpy = vi.spyOn(market, 'buy')

  market.buy('apples', 10)
  market.buy('apples', 20)

  expect(buySpy).toHaveBeenCalledWith('apples', 10)
  expect(buySpy).toHaveBeenCalledWith('apples', 20)
})
```

## toHaveBeenCalledBefore

- **类型:** `(mock: MockInstance, failIfNoFirstInvocation?: boolean) => Awaitable<void>`

这个断言检查一个 `Mock` 是否在另一个 `Mock` 之前被调用。

```ts
test('calls mock1 before mock2', () => {
  const mock1 = vi.fn()
  const mock2 = vi.fn()

  mock1()
  mock2()
  mock1()

  expect(mock1).toHaveBeenCalledBefore(mock2)
})
```

## toHaveBeenCalledAfter

- **类型:** `(mock: MockInstance, failIfNoFirstInvocation?: boolean) => Awaitable<void>`

这个断言检查一个 `Mock` 是否在另一个 `Mock` 之后被调用。

```ts
test('calls mock1 after mock2', () => {
  const mock1 = vi.fn()
  const mock2 = vi.fn()

  mock2()
  mock1()
  mock2()

  expect(mock1).toHaveBeenCalledAfter(mock2)
})
```

## toHaveBeenCalledExactlyOnceWith

- **类型:** `(...args: any[]) => Awaitable<void>`

这个断言检查函数是否恰好被调用了一次，并且带有特定的参数。需要将一个 spy 函数传递给 `expect`。

```ts
import { expect, test, vi } from 'vitest'

const market = {
  buy(subject: string, amount: number) {
    // ...
  },
}

test('spy function', () => {
  const buySpy = vi.spyOn(market, 'buy')

  market.buy('apples', 10)

  expect(buySpy).toHaveBeenCalledExactlyOnceWith('apples', 10)
})
```

## toHaveBeenLastCalledWith

- **类型:** `(...args: any[]) => Awaitable<void>`

这个断言检查函数在其最后一次调用时是否被传入了特定的参数。需要将一个 spy 函数传递给 `expect`。

```ts
import { expect, test, vi } from 'vitest'

const market = {
  buy(subject: string, amount: number) {
    // ...
  },
}

test('spy function', () => {
  const buySpy = vi.spyOn(market, 'buy')

  market.buy('apples', 10)
  market.buy('apples', 20)

  expect(buySpy).not.toHaveBeenLastCalledWith('apples', 10)
  expect(buySpy).toHaveBeenLastCalledWith('apples', 20)
})
```

## toHaveBeenNthCalledWith

- **类型:** `(time: number, ...args: any[]) => Awaitable<void>`

这个断言检查函数是否在特定的次数被调用时带有特定的参数。计数从 1 开始。因此，要检查第二次调用，我们需要写成 `.toHaveBeenNthCalledWith(2, ...)`。

需要将一个 spy 函数传递给 `expect`。

```ts
import { expect, test, vi } from 'vitest'

const market = {
  buy(subject: string, amount: number) {
    // ...
  },
}

test('first call of spy function called with right params', () => {
  const buySpy = vi.spyOn(market, 'buy')

  market.buy('apples', 10)
  market.buy('apples', 20)

  expect(buySpy).toHaveBeenNthCalledWith(1, 'apples', 10)
})
```

## toHaveReturned

- **类型:** `() => Awaitable<void>`

这个断言检查函数是否至少成功返回了一次值（ i.e. ，没有抛出错误）。需要将一个 spy 函数传递给 `expect`。

```ts
import { expect, test, vi } from 'vitest'

function getApplesPrice(amount: number) {
  const PRICE = 10
  return amount * PRICE
}

test('spy function returned a value', () => {
  const getPriceSpy = vi.fn(getApplesPrice)

  const price = getPriceSpy(10)

  expect(price).toBe(100)
  expect(getPriceSpy).toHaveReturned()
})
```

## toHaveReturnedTimes

- **类型:** `(amount: number) => Awaitable<void>`

这个断言检查函数是否在确切的次数内成功返回了值（ i.e. ，没有抛出错误）。需要将一个 spy 函数传递给 `expect`。

```ts
import { expect, test, vi } from 'vitest'

test('spy function returns a value two times', () => {
  const sell = vi.fn((product: string) => ({ product }))

  sell('apples')
  sell('bananas')

  expect(sell).toHaveReturnedTimes(2)
})
```

## toHaveReturnedWith

- **类型:** `(returnValue: any) => Awaitable<void>`

<!-- TODO: translation -->

我们可以调用这个断言来检查函数是否至少一次成功返回了带有特定参数的值。需要将一个 spy 函数传递给 `expect`。Values are compared with the same deep equality as [`toEqual`](#toequal).

```ts
import { expect, test, vi } from 'vitest'

test('spy function returns a product', () => {
  const sell = vi.fn((product: string) => ({ product }))

  sell('apples')

  expect(sell).toHaveReturnedWith({ product: 'apples' })
})
```

## toHaveLastReturnedWith

- **类型:** `(returnValue: any) => Awaitable<void>`

<!-- TODO: translation -->

我们可以使用这个断言来检查函数在最后一次被调用时是否成功返回了特定的值。需要将一个 spy 函数传递给 `expect`。Values are compared with the same deep equality as [`toEqual`](#toequal).

```ts
import { expect, test, vi } from 'vitest'

test('spy function returns bananas on a last call', () => {
  const sell = vi.fn((product: string) => ({ product }))

  sell('apples')
  sell('bananas')

  expect(sell).toHaveLastReturnedWith({ product: 'bananas' })
})
```

## toHaveNthReturnedWith

- **类型:** `(time: number, returnValue: any) => Awaitable<void>`

<!-- TODO: translation -->

我们可以调用这个断言来检查函数是否在特定的调用中成功返回了带有特定参数的值。需要将一个 spy 函数传递给 `expect`。Values are compared with the same deep equality as [`toEqual`](#toequal).

计数从 1 开始。因此，要检查第二个条目，你需要写 `.toHaveNthReturnedWith(2, ...)`。

```ts
import { expect, test, vi } from 'vitest'

test('spy function returns bananas on second call', () => {
  const sell = vi.fn((product: string) => ({ product }))

  sell('apples')
  sell('bananas')

  expect(sell).toHaveNthReturnedWith(2, { product: 'bananas' })
})
```

## toHaveResolved

- **类型:** `() => Awaitable<void>`

这个断言检查函数是否至少一次成功地解析了一个值（ i.e. ，没有被拒绝）。需要将一个 spy 函数传递给 `expect`。

如果函数返回了一个 promise ，但它还没有被解决，这个断言将会失败。

```ts
import { expect, test, vi } from 'vitest'
import db from './db/apples.js'

async function getApplesPrice(amount: number) {
  return amount * await db.get('price')
}

test('spy function resolved a value', async () => {
  const getPriceSpy = vi.fn(getApplesPrice)

  const price = await getPriceSpy(10)

  expect(price).toBe(100)
  expect(getPriceSpy).toHaveResolved()
})
```

## toHaveResolvedTimes

- **类型:** `(amount: number) => Awaitable<void>`

此断言检查函数是否已成功解析值精确次数（即未 reject）。需要将 spy 函数传递给 `expect`。

这只会计算已 resolved 的 promises。如果函数返回了一个 promise，但尚未 resolved，则不会计算在内。

```ts
import { expect, test, vi } from 'vitest'

test('spy function resolved a value two times', async () => {
  const sell = vi.fn((product: string) => Promise.resolve({ product }))

  await sell('apples')
  await sell('bananas')

  expect(sell).toHaveResolvedTimes(2)
})
```

## toHaveResolvedWith

- **类型:** `(returnValue: any) => Awaitable<void>`

<!-- TODO: translation -->

你可以调用此断言来检查函数是否至少成功解析过一次某个值。需要将 spy 函数传递给 `expect`。Values are compared with the same deep equality as [`toEqual`](#toequal).

如果函数返回了一个 promise，但尚未 resolved，则将会失败。

```ts
import { expect, test, vi } from 'vitest'

test('spy function resolved a product', async () => {
  const sell = vi.fn((product: string) => Promise.resolve({ product }))

  await sell('apples')

  expect(sell).toHaveResolvedWith({ product: 'apples' })
})
```

## toHaveLastResolvedWith

- **类型:** `(returnValue: any) => Awaitable<void>`

<!-- TODO: translation -->

你可以调用此断言来检查函数在上次调用时是否已成功解析某个值。需要将 spy 函数传递给 `expect`。Values are compared with the same deep equality as [`toEqual`](#toequal).

如果函数返回了一个 promise，但尚未 resolved，则将会失败。

```ts
import { expect, test, vi } from 'vitest'

test('spy function resolves bananas on a last call', async () => {
  const sell = vi.fn((product: string) => Promise.resolve({ product }))

  await sell('apples')
  await sell('bananas')

  expect(sell).toHaveLastResolvedWith({ product: 'bananas' })
})
```

## toHaveNthResolvedWith

- **类型:** `(time: number, returnValue: any) => Awaitable<void>`

<!-- TODO: translation -->

你可以调用此断言来检查函数在特定调用中是否成功解析了某个值。需要将一个 spy 函数传递给 `expect`。Values are compared with the same deep equality as [`toEqual`](#toequal).

如果函数返回了一个 promise，但尚未 resolved，则将会失败。

从 1 开始计数。因此，要检查第二个参数，你需要编写 `.toHaveNthResolvedWith(2, ...)`。

```ts
import { expect, test, vi } from 'vitest'

test('spy function returns bananas on second call', async () => {
  const sell = vi.fn((product: string) => Promise.resolve({ product }))

  await sell('apples')
  await sell('bananas')

  expect(sell).toHaveNthResolvedWith(2, { product: 'bananas' })
})
```

## toHaveBeenExhausted <Version>5.0.0</Version> {#tohavebeenexhausted}

- **类型:** `() => void`

此断言检查 [`vi.when`](/api/vi#vi-when) 链上注册的每个行为是否都已被消耗。当某个行为被调用次数达到其 `times` 选项指定的次数时，或者对于无限期生效的行为至少被调用一次时，该行为就被视为已消耗。

需要将 `vi.when` 返回的 `When` 链传递给 `expect`。

```ts
import { expect, test, vi } from 'vitest'

test('all behaviors were consumed', () => {
  const spy = vi.fn()
  const w = vi.when(spy)
    .calledWith(1)
    .thenReturnOnce('once')
    .calledWith(2)
    .thenReturn('always')

  expect(w).not.toHaveBeenExhausted()

  spy(1) // 消耗 `thenReturnOnce` 行为
  spy(2) // 满足 `thenReturn` 行为（至少被调用一次）

  expect(w).toHaveBeenExhausted()
})
```

::: warning
一个没有注册任何行为的 `When` 链永远不会被视为已消耗。只有当至少注册了一个带有关联操作 (`then*`) 的 `calledWith`，并且每个已注册的行为都已被完全消耗时，`toHaveBeenExhausted` 才会通过。
:::

## called <Version>4.1.0</Version> {#called}

- **类型:** `Assertion` (property, not a method)

这是一个检查 spy 函数是否至少被调用一次的 Chai 风格断言，等价于 `toHaveBeenCalled()`。

::: tip
这是一个遵循 sinon-chai 约定的属性断言。使用时无需括号：`expect(spy).to.have.been.called`
:::

```ts
import { expect, test, vi } from 'vitest'

test('spy was called', () => {
  const spy = vi.fn()

  spy()

  expect(spy).to.have.been.called
  expect(spy).to.not.have.been.called // 否定断言
})
```

## callCount <Version>4.1.0</Version> {#callcount}

- **类型:** `(count: number) => void`

Chai 风格断言，用于检查 spy 函数被调用的次数是否符合预期。等价于 `toHaveBeenCalledTimes(count)`。

```ts
import { expect, test, vi } from 'vitest'

test('spy call count', () => {
  const spy = vi.fn()

  spy()
  spy()
  spy()

  expect(spy).to.have.callCount(3)
})
```

## calledWith <Version>4.1.0</Version> {#calledwith}

- **类型:** `(...args: any[]) => void`

Chai 风格断言，用于检查 spy 函数是否至少以指定参数被调用过一次。等价于 `toHaveBeenCalledWith(...args)`。

```ts
import { expect, test, vi } from 'vitest'

test('spy called with arguments', () => {
  const spy = vi.fn()

  spy('apple', 10)
  spy('banana', 20)

  expect(spy).to.have.been.calledWith('apple', 10)
  expect(spy).to.have.been.calledWith('banana', 20)
})
```

## calledOnce <Version>4.1.0</Version> {#calledonce}

- **类型:** `Assertion` (property, not a method)

Chai 风格断言，用于检查 spy 函数是否恰好被调用了一次。等价于 `toHaveBeenCalledOnce()`。

::: tip
这是遵循 sinon-chai 约定的属性断言，使用时无需括号：`expect(spy).to.have.been.calledOnce`
:::

```ts
import { expect, test, vi } from 'vitest'

test('spy called once', () => {
  const spy = vi.fn()

  spy()

  expect(spy).to.have.been.calledOnce
})
```

## calledOnceWith <Version>4.1.0</Version> {#calledoncewith}

- **类型:** `(...args: any[]) => void`

Chai 风格断言，用于检查 spy 函数是否恰好以指定参数被调用了一次。等价于 `toHaveBeenCalledExactlyOnceWith(...args)`。

```ts
import { expect, test, vi } from 'vitest'

test('spy called once with arguments', () => {
  const spy = vi.fn()

  spy('apple', 10)

  expect(spy).to.have.been.calledOnceWith('apple', 10)
})
```

## calledTwice <Version>4.1.0</Version> {#calledtwice}

- **类型:** `Assertion` (property, not a method)

Chai 风格断言，用于检查 spy 函数是否恰好被调用了两次。等价于 `toHaveBeenCalledTimes(2)`。

::: tip
这是遵循 sinon-chai 约定的属性断言，使用时无需括号：`expect(spy).to.have.been.calledTwice`
:::

```ts
import { expect, test, vi } from 'vitest'

test('spy called twice', () => {
  const spy = vi.fn()

  spy()
  spy()

  expect(spy).to.have.been.calledTwice
})
```

## calledThrice <Version>4.1.0</Version> {#calledthrice}

- **类型:** `Assertion` (property, not a method)

Chai 风格断言，用于检查 spy 函数是否恰好被调用了三次。等价于 `toHaveBeenCalledTimes(3)`。

::: tip
这是遵循 sinon-chai 约定的属性断言，使用时无需括号：`expect(spy).to.have.been.calledThrice`
:::

```ts
import { expect, test, vi } from 'vitest'

test('spy called thrice', () => {
  const spy = vi.fn()

  spy()
  spy()
  spy()

  expect(spy).to.have.been.calledThrice
})
```

## lastCalledWith

- **类型:** `(...args: any[]) => void`

Chai 风格断言，用于检查 spy 函数最后一次调用是否使用了指定参数。等价于 `toHaveBeenLastCalledWith(...args)`。

```ts
import { expect, test, vi } from 'vitest'

test('spy last called with', () => {
  const spy = vi.fn()

  spy('apple', 10)
  spy('banana', 20)

  expect(spy).to.have.been.lastCalledWith('banana', 20)
})
```

## nthCalledWith

- **类型:** `(n: number, ...args: any[]) => void`

Chai 风格断言，用于检查 spy 函数第 n 次调用是否使用了指定参数。等价于 `toHaveBeenNthCalledWith(n, ...args)`。

```ts
import { expect, test, vi } from 'vitest'

test('spy nth called with', () => {
  const spy = vi.fn()

  spy('apple', 10)
  spy('banana', 20)
  spy('cherry', 30)

  expect(spy).to.have.been.nthCalledWith(2, 'banana', 20)
})
```

## returned <Version>4.1.0</Version> {#returned}

- **类型:** `(value: any) => void`

Chai 风格断言，用于检查 spy 函数是否至少返回过一次指定的值。等价于 `toHaveReturnedWith(value)`。

```ts
import { expect, test, vi } from 'vitest'

test('spy returned', () => {
  const spy = vi.fn(() => 'value')

  spy()

  expect(spy).to.have.returned('value')
})
```

## returnedWith <Version>4.1.0</Version> {#returnedwith}

- **类型:** `(value: any) => void`

Chai 风格断言，用于检查 spy 函数是否至少返回过一次指定的值。等价于 `toHaveReturnedWith(value)`。

```ts
import { expect, test, vi } from 'vitest'

test('spy returned with value', () => {
  const spy = vi.fn()
    .mockReturnValueOnce('apple')
    .mockReturnValueOnce('banana')

  spy()
  spy()

  expect(spy).to.have.returnedWith('apple')
  expect(spy).to.have.returnedWith('banana')
})
```

## returnedTimes <Version>4.1.0</Version> {#returnedtimes}

- **类型:** `(count: number) => void`

Chai 风格断言，用于检查 spy 函数成功返回的次数是否符合预期。等价于 `toHaveReturnedTimes(count)`。

```ts
import { expect, test, vi } from 'vitest'

test('spy returned times', () => {
  const spy = vi.fn(() => 'result')

  spy()
  spy()
  spy()

  expect(spy).to.have.returnedTimes(3)
})
```

## lastReturnedWith

- **类型:** `(value: any) => void`

Chai 风格断言，用于检查 spy 函数最后一次返回值是否与预期值匹配。等价于 `toHaveLastReturnedWith(value)`。

```ts
import { expect, test, vi } from 'vitest'

test('spy last returned with', () => {
  const spy = vi.fn()
    .mockReturnValueOnce('apple')
    .mockReturnValueOnce('banana')

  spy()
  spy()

  expect(spy).to.have.lastReturnedWith('banana')
})
```

## nthReturnedWith

- **类型:** `(n: number, value: any) => void`

Chai 风格断言，用于检查 spy 函数第 n 次返回值是否与预期值匹配。等价于 `toHaveNthReturnedWith(n, value)`。

```ts
import { expect, test, vi } from 'vitest'

test('spy nth returned with', () => {
  const spy = vi.fn()
    .mockReturnValueOnce('apple')
    .mockReturnValueOnce('banana')
    .mockReturnValueOnce('cherry')

  spy()
  spy()
  spy()

  expect(spy).to.have.nthReturnedWith(2, 'banana')
})
```

## calledBefore <Version>4.1.0</Version> {#calledbefore}

- **类型:** `(mock: MockInstance, failIfNoFirstInvocation?: boolean) => void`

Chai 风格断言，用于检查一个 spy 函数是否在另一个 spy 函数之前被调用。等价于 `toHaveBeenCalledBefore(mock, failIfNoFirstInvocation)`。

```ts
import { expect, test, vi } from 'vitest'

test('spy called before another', () => {
  const spy1 = vi.fn()
  const spy2 = vi.fn()

  spy1()
  spy2()

  expect(spy1).to.have.been.calledBefore(spy2)
})
```

## calledAfter <Version>4.1.0</Version> {#calledafter}

- **类型:** `(mock: MockInstance, failIfNoFirstInvocation?: boolean) => void`

Chai 风格断言，用于检查一个 spy 函数是否在另一个 spy 函数之后被调用。等价于 `toHaveBeenCalledAfter(mock, failIfNoFirstInvocation)`。

```ts
import { expect, test, vi } from 'vitest'

test('spy called after another', () => {
  const spy1 = vi.fn()
  const spy2 = vi.fn()

  spy1()
  spy2()

  expect(spy2).to.have.been.calledAfter(spy1)
})
```

::: tip 迁移指南
完整的从 Mocha+Chai+Sinon 迁移到 Vitest 的指南，请参阅 [迁移指南](/guide/migration/mocha)。
:::

## toSatisfy

- **类型:** `(predicate: (value: any) => boolean) => Awaitable<void>`

该断言检查一个值是否满足某个谓词（certain predicate）。

```ts
import { describe, expect, it } from 'vitest'

const isOdd = (value: number) => value % 2 !== 0

describe('toSatisfy()', () => {
  it('pass with 0', () => {
    expect(1).toSatisfy(isOdd)
  })

  it('pass with negation', () => {
    expect(2).not.toSatisfy(isOdd)
  })
})
```

## resolves

- **类型:** `Promisify<Assertions>`

`resolves` 旨在在断言异步代码时消除样板代码。使用它来从待定的 Promise 中解包值，并使用通常的断言来断言其值。如果 Promise 被拒绝，断言将失败。

它返回相同的 `Assertions` 对象，但所有匹配器现在都返回 `Promise`，因此我们需要使用 `await`。它也适用于 `chai` 断言。

例如，如果有一个函数，它发出 API 调用并返回一些数据，可以使用以下代码来断言其返回值：

```ts
import { expect, test } from 'vitest'

async function buyApples() {
  return fetch('/buy/apples').then(r => r.json())
}

test('buyApples returns new stock id', async () => {
  // toEqual 现在返回一个 Promise，调用时需添加 await
  await expect(buyApples()).resolves.toEqual({ id: 1 }) // jest API
  await expect(buyApples()).resolves.to.equal({ id: 1 }) // chai API
})
```

::: warning
如果断言没有被等待，测试将被标记为 "failed" 。
:::

## rejects

- **类型:** `Promisify<Assertions>`

`rejects` 旨在在断言异步代码时消除样板代码。使用它来解包 Promise 被拒绝的原因，并使用通常的断言来断言其值。如果 Promise 成功解决，断言将失败。

它返回相同的 `Assertions` 对象，但所有匹配器现在都返回 `Promise`，因此需要使用 `await`。它也适用于 `chai` 断言。

例如，如果有一个在调用时失败的函数，可以使用以下代码来断言失败的原因：

```ts
import { expect, test } from 'vitest'

async function buyApples(id) {
  if (!id) {
    throw new Error('no id')
  }
}

test('buyApples throws an error when no id provided', async () => {
  // toThrow 现在返回一个 Promise，调用时需添加 await
  await expect(buyApples()).rejects.toThrow('no id')
})
```

::: warning
如果断言没有被等待，测试将被标记为 "failed" 。
:::

## expect.assertions

- **类型:** `(count: number) => void`

在测试通过或失败后，验证在测试期间调用了特定数量的断言。一个有用的情况是检查异步代码是否被调用了。

例如，如果我们有一个异步调用了两个匹配器的函数，我们可以断言它们是否真的被调用了。

```ts
import { expect, test } from 'vitest'

async function doAsync(...cbs) {
  await Promise.all(cbs.map((cb, index) => cb({ index })))
}

test('all assertions are called', async () => {
  expect.assertions(2)
  function callback1(data) {
    expect(data).toBeTruthy()
  }
  function callback2(data) {
    expect(data).toBeTruthy()
  }

  await doAsync(callback1, callback2)
})
```

## expect.hasAssertions

- **类型:** `() => void`

在测试通过或失败后，验证在测试期间至少调用了一个断言。一个有用的情况是检查是否调用了异步代码。

例如，如果有一个调用回调的代码，我们可以在回调中进行断言，但是如果我们不检查是否调用了断言，测试将始终通过。

```ts
import { expect, test } from 'vitest'
import { db } from './db.js'

const cbs = []

function onSelect(cb) {
  cbs.push(cb)
}

// 在数据库查询操作之后，立即执行全部回调函数
function select(id) {
  return db.select({ id }).then((data) => {
    return Promise.all(cbs.map(cb => cb(data)))
  })
}

test('callback was called', async () => {
  expect.hasAssertions()
  onSelect((data) => {
    // 必须在 select 操作时调用
    expect(data).toBeTruthy()
  })
  // 若没有添加 await 测试将会失败
  // 若缺少 expect.hasAssertions(), 测试仍会通过
  await select(3)
})
```

## expect.sometimes <Version>5.2.0</Version> {#expect-sometimes}

- **Type:** `(condition: boolean, label: string) => void`

Marks a case that the repeats of a test must reach. In a test with [`repeats`](/api/test#repeats), Vitest fails the test if `condition` is `false` in every call with this `label` in all repeats. Use it to check that the [seeds](/guide/seeded-tests/) are testing the cases that you expect, for example a lost message:

```ts
import type { RandomSource } from 'vitest'
import { expect } from 'vitest'

export class SimulatedNetwork implements Network {
  private queue: Message[] = []

  constructor(private random: RandomSource) {}

  send(message: Message): void {
    const lost = this.random.bool(0.01)
    expect.sometimes(lost, 'a lost message')
    if (!lost) {
      this.queue.push(message)
    }
  }
}
```

A test that passes with every seed can still check less than you expect, for example if a bug in the simulation makes a fault impossible. If no repeat loses a message, the test fails at the first call with this label:

<<< ../guide/seeded-tests/snippets/never-reached.ansi [Output]

Then make the case more likely, or add repeats.

- The calls with the same label count together, also from other places in the code. The error shows the first call.
- Without `repeats`, or with [`--replay-seed`](/guide/cli#replay-seed), Vitest does not check the labels. The runs of [`seeds`](/api/test#seeds) and [`examples`](/api/test#examples) alone do not turn on the check. In a test with `repeats`, they count like the other repeats.
- Vitest knows a label only after a call with it. If no run calls `expect.sometimes` with a label, for example because the code returns before the call, Vitest does not report the label.
- The second run of a failed seed and the retries count. The [replay run](/guide/seeded-tests/debugging#a-failure-that-does-not-repeat) of a seed and [shrinking](/guide/seeded-tests/shrinking) runs do not count, because they are not reported.

::: warning
On Node.js 22 and in browser mode, use `expect` from the local [Test Context](/guide/test-context) in [concurrent tests](/api/test#test-concurrent), so that Vitest counts the call for the correct test. See [Concurrent Tests](/guide/test-context#concurrent-tests).
:::

## expect.unreachable

- **类型:** `(message?: string) => never`

这种方法用于断言某一行永远不会被执行。

例如，如果我们想要测试 `build()` 因为接收到没有 `src` 文件夹的目录而抛出异常，并且还要分别处理每个错误，我们可以这样做：

```ts
import { expect, test } from 'vitest'

async function build(dir) {
  if (dir.includes('no-src')) {
    throw new Error(`${dir}/src does not exist`)
  }
}

const errorDirs = [
  'no-src-folder',
  // ...
]

test.each(errorDirs)('build fails with "%s"', async (dir) => {
  try {
    await build(dir)
    expect.unreachable('Should not pass build')
  }
  catch (err: any) {
    expect(err).toBeInstanceOf(Error)
    expect(err.stack).toContain('build')

    switch (dir) {
      case 'no-src-folder':
        expect(err.message).toBe(`${dir}/src does not exist`)
        break
      default:
        // 必须覆盖所有错误测试场景
        expect.unreachable('All error test must be handled')
        break
    }
  }
})
```

## expect.fail

- **类型:** `(message?: string) => never`

显式地强制测试失败，并可附带可选的自定义消息。

例如，你可以在 `try/catch` 代码块中使用，确保它抛出了错误：

```ts
import { expect, test } from 'vitest'

test('fails when error is not thrown', async () => {
  try {
    await performAction()
    expect.fail('Expected performAction to throw an error')
  }
  catch (error) {
    expect(error).toBeInstanceOf(CustomError)
  }
})
```

## expect.anything

- **类型:** `() => any`

这个非对称匹配器会匹配除 `null` 与 `undefined` 以外的任何值；当你想确认某个属性确实存在，且其值并非空或缺失时，它尤为实用。

```ts
import { expect, test } from 'vitest'

test('object has "apples" key', () => {
  expect({ apples: 22 }).toEqual({ apples: expect.anything() })
})
```

## expect.any

- **类型:** `(constructor: unknown) => any`

这个不对称的匹配器在与相等性检查一起使用时，只有当该值是指定构造函数的实例时才会返回 `true`。
如果我们有一个每次生成的值，并且只想知道它是否存在，这将非常有用。

```ts
import { expect, test } from 'vitest'
import { generateId } from './generators.js'

test('"id" is a number', () => {
  expect({ id: generateId() }).toEqual({ id: expect.any(Number) })
})
```

## expect.closeTo {#expect-closeto}

- **类型:** `(expected: any, precision?: number) => any`

在比较对象属性或数组项中的浮点数时，`expect.closeTo` 非常有用。 如果需要比较数字，请改用 `.toBeCloseTo`。

可选的 `precision` 参数限制要检查小数点 **后** 的位数。 对于默认值 `2`，测试标准为 `Math.abs(expected - received) < 0.005 (that is, 10 ** -2 / 2)`。

例如，此测试以 5 位精度通过：

```js
test('compare float in object properties', () => {
  expect({
    title: '0.1 + 0.2',
    sum: 0.1 + 0.2,
  }).toEqual({
    title: '0.1 + 0.2',
    sum: expect.closeTo(0.3, 5),
  })
})
```

## expect.arrayContaining

- **类型:** `<T>(expected: T[]) => any`

与相等检查一起使用时，如果值是数组且包含指定项，则此非对称匹配器将返回 `true`。

```ts
import { expect, test } from 'vitest'

test('basket includes fuji', () => {
  const basket = {
    varieties: ['Empire', 'Fuji', 'Gala'],
    count: 3,
  }
  expect(basket).toEqual({
    count: 3,
    varieties: expect.arrayContaining(['Fuji']),
  })
})
```

::: tip
可以将 `expect.not` 与此匹配器一起使用来否定期望值。
:::

## expect.objectContaining

- **类型:** `(expected: any) => any`

当与相等检查一起使用时，如果值的接口规范相似，该非对称匹配器将返回 `true`。

```ts
import { expect, test } from 'vitest'

test('basket has empire apples', () => {
  const basket = {
    varieties: [
      {
        name: 'Empire',
        count: 1,
      },
    ],
  }
  expect(basket).toEqual({
    varieties: [expect.objectContaining({ name: 'Empire' })],
  })
})
```

::: tip
可以将 `expect.not` 与此匹配器一起使用，以否定预期值。
:::

## expect.stringContaining

- **类型:** `(expected: any) => any`

当与相等性检查一起使用时，这个不对称的匹配器将在值为字符串且包含指定子字符串时返回 `true`。

```ts
import { expect, test } from 'vitest'

test('variety has "Emp" in its name', () => {
  const variety = {
    name: 'Empire',
    count: 1,
  }
  expect(variety).toEqual({
    name: expect.stringContaining('Emp'),
    count: 1,
  })
})
```

::: tip
可以将 `expect.not` 与此匹配器一起使用，以否定预期值。
:::

## expect.stringMatching

- **类型:** `(expected: any) => any`

当与相等性检查一起使用时，这个不对称的匹配器将在值为字符串且包含指定子字符串，或者字符串与正则表达式匹配时返回 `true`。

```ts
import { expect, test } from 'vitest'

test('variety ends with "re"', () => {
  const variety = {
    name: 'Empire',
    count: 1,
  }
  expect(variety).toEqual({
    name: expect.stringMatching(/re$/),
    count: 1,
  })
})
```

::: tip
可以将 `expect.not` 与此匹配器一起使用，以否定预期值。
:::

## expect.schemaMatching

- **类型:** `(expected: StandardSchemaV1) => any`

当与相等性检查一起使用时，如果值与提供的 schema 匹配，此非对称匹配器将返回 `true`。schema 必须实现 [Standard Schema v1](https://standardschema.dev/) 规范。

```ts
import { expect, test } from 'vitest'
import { z } from 'zod'
import * as v from 'valibot'
import { type } from 'arktype'

test('email validation', () => {
  const user = { email: 'john@example.com' }

  // 使用 Zod
  expect(user).toEqual({
    email: expect.schemaMatching(z.string().email()),
  })

  // 使用 Valibot
  expect(user).toEqual({
    email: expect.schemaMatching(v.pipe(v.string(), v.email()))
  })

  // 使用 ArkType
  expect(user).toEqual({
    email: expect.schemaMatching(type('string.email')),
  })
})
```

::: tip
可以通过 `expect.not` 结合此匹配器来对期望值进行取反断言。
:::

## expect.addSnapshotSerializer

- **类型:** `(plugin: PrettyFormatPlugin) => void`

这个方法添加了在创建快照时调用的自定义序列化程序。这是一个高级功能 - 如果想了解更多，请阅读有关 [自定义序列化程序的指南](/guide/snapshot#custom-serializer)。

如果需要添加自定义序列化程序，应该在 [`setupFiles`](/config/setupfiles) 中调用此方法。这将影响每个快照。

::: tip
如果以前将 Vue CLI 与 Jest 一起使用，需要安装 [jest-serializer-vue](https://npmx.dev/package/jest-serializer-vue)。否则，快照将被包裹在一个字符串中，其中 `"` 是要转义的。
:::

## expect.extend

- **类型:** `(matchers: MatchersObject) => void`

我们可以使用自定义匹配器扩展默认匹配器。这个函数用于使用自定义匹配器扩展匹配器对象。

当我们以这种方式定义匹配器时，还会创建可以像 `expect.stringContaining` 一样使用的不对称匹配器。

```ts
import { expect, test } from 'vitest'

test('custom matchers', () => {
  expect.extend({
    toBeFoo(received) {
      const { isNot } = this
      return {
        message: () => `expected ${received} is${isNot ? ' not' : ''} foo`,
        pass: received === 'foo',
      }
    },
  })

  expect('foo').toBeFoo()
  expect({ foo: 'foo' }).toEqual({ foo: expect.toBeFoo() })
})
```

::: tip
如果希望匹配器出现在每个测试中，应该在 [`setupFiles`](/config/setupfiles) 中调用此方法。
:::

这个函数与 Jest 的 `expect.extend` 兼容，因此任何使用它来创建自定义匹配器的库都可以与 Vitest 一起使用。

如果正在使用 TypeScript，我们可以在环境声明文件（例如：`vitest.d.ts`）中使用下面的代码扩展默认的 `Matchers` 接口：

```ts
import 'vitest'

declare module 'vitest' {
  interface Matchers<R, T> {
    toBeFoo: () => R
  }
}
```

`R` is the assertion return type, and `T` is the type of the received value.

::: warning
不要忘记在 `tsconfig.json` 中包含环境声明文件。
:::

::: tip
如果想了解更多信息，请查看 [扩展匹配器](/guide/extending-matchers)。
:::

## expect.addEqualityTesters {#expect-addequalitytesters}

- **类型:** `(tester: Array<Tester>) => void`

你可以使用此方法定义自定义测试器（匹配器使用的方法），以测试两个对象是否相等。它与 Jest 的 `expect.addEqualityTesters` 兼容。

```ts
import { expect, test } from 'vitest'

class AnagramComparator {
  public word: string

  constructor(word: string) {
    this.word = word
  }

  equals(other: AnagramComparator): boolean {
    const cleanStr1 = this.word.replace(/ /g, '').toLowerCase()
    const cleanStr2 = other.word.replace(/ /g, '').toLowerCase()

    const sortedStr1 = cleanStr1.split('').sort().join('')
    const sortedStr2 = cleanStr2.split('').sort().join('')

    return sortedStr1 === sortedStr2
  }
}

function isAnagramComparator(a: unknown): a is AnagramComparator {
  return a instanceof AnagramComparator
}

function areAnagramsEqual(a: unknown, b: unknown): boolean | undefined {
  const isAAnagramComparator = isAnagramComparator(a)
  const isBAnagramComparator = isAnagramComparator(b)

  if (isAAnagramComparator && isBAnagramComparator) {
    return a.equals(b)
  }
  else if (isAAnagramComparator === isBAnagramComparator) {
    return undefined
  }
  else {
    return false
  }
}

expect.addEqualityTesters([areAnagramsEqual])

test('custom equality tester', () => {
  expect(new AnagramComparator('listen')).toEqual(
    new AnagramComparator('silent')
  )
})
```
