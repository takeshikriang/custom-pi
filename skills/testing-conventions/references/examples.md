# Examples

Apply these patterns using the host project's test runner and conventions. The code samples use Vitest, but the same approach works with other runners.

## Follow the existing test layout

Some projects colocate tests with source files; others use a separate test directory. In the second case, mirroring the source path makes related tests easier to find. For example, under `src/features/cart/`:

```text
utils/parse-quantity.ts
tests/utils/parse-quantity.test.ts
```

## Split a suite when it gets hard to scan

Start with one file. If a suite grows, split it by behavior, such as `parse-quantity.valid.test.ts` and `parse-quantity.invalid.test.ts`. If both files need the same fixtures, move them into a shared helper such as `parse-quantity.test-setup.ts`. Create fresh mutable fixtures for each test.

## Group related tests by behavior

Categorize tests into positive, negative, and edge cases. Use a top-level `describe` block for each group, and name it after the behavior it covers rather than the category.

```ts
import { describe, expect, it } from 'vitest'

import { parseQuantity } from '../../utils/parse-quantity'

// Positive cases
describe('parseQuantity accepts typical whole quantities', () => {
  it('converts the input to a number', () => {
    expect(parseQuantity('3')).toBe(3)
  })
})

// Negative cases
describe('parseQuantity rejects fractional quantities', () => {
  it('throws a range error for a decimal', () => {
    expect(() => parseQuantity('1.5')).toThrow(RangeError)
  })
})

// Edge cases
describe('parseQuantity handles the minimum quantity', () => {
  it('accepts one', () => {
    expect(parseQuantity('1')).toBe(1)
  })
})
```

## Parameterize data, not behavior

Use parameterized tests when only the inputs or expected results vary and grouping the cases makes them easier to read and maintain. Keep behaviors with different test logic in separate tests, even if that means repeating a few lines. Give each case a descriptive name. In Vitest, use `it.each`:

```ts
import { describe, expect, it } from 'vitest'

import { parseQuantity } from '../../utils/parse-quantity'

describe('parseQuantity', () => {
  it('returns a number for a positive whole quantity', () => {
    expect(parseQuantity('3')).toBe(3)
  })

  it.each([
    { input: '', reason: 'a blank quantity' },
    { input: '0', reason: 'zero' },
    { input: '1.5', reason: 'a fractional quantity' },
  ])('rejects $reason', ({ input }) => {
    expect(() => parseQuantity(input)).toThrow(RangeError)
  })
})
```
