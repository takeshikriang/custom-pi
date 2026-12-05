---
name: typescript-conventions
description: Use when writing or reviewing TypeScript code to keep imports, types, control flow, and parameters consistent.
---

# TypeScript conventions

- [Imports](references/examples.md#import-sorting): External, then monorepo, then relative. Alphabetize within groups and separate them with blank lines.
- [Object types](references/examples.md#interfaces-and-type-aliases): Prefer `interface` for object shapes. Use `type` for unions, intersections, mapped types, and utility types.
- [Missing values](references/examples.md#undefined-over-null): Prefer `undefined` over `null`.
- [Optional properties](references/examples.md#optional-properties): No `null` in `?` properties. With `exactOptionalPropertyTypes`, add `| undefined` only if explicit assignment is allowed.
- [Guard clauses](references/examples.md#guard-clauses): Return early instead of nesting `if` blocks.
- [Switch statements](references/examples.md#switch-over-complex-conditionals): Prefer `switch` over complex `if` chains or nested conditions.
- [Switch braces](references/examples.md#switch-case-blocks): Wrap each `case` and `default` body in braces.
- [Async code](references/examples.md#async-code): Prefer `async`/`await` over promise chains. Avoid nested async blocks.
- [Parameters](references/examples.md#pass-only-necessary-arguments): Pass only what the function needs, not the whole object.
