---
name: testing-conventions
description: Write, review, and run software tests. Use when choosing test coverage or adding regression tests.
---

# Testing conventions

1. **Use the existing test setup.** Check nearby tests and documented commands for the runner, file placement, naming, and fixture conventions.
2. **Choose the smallest test that exercises the behavior.** Use unit tests for isolated logic, integration tests for behavior that depends on components working together, and end-to-end tests for critical user flows.
3. **Group related tests by intent.** Categorize tests into positive, negative, and edge cases. Use top-level `describe` blocks with names that explain the behavior being tested, not just the category. Never nest `describe` blocks.
4. **Assert observable outcomes.** Prefer public behavior over private state or internal call order. For a bug fix, verify the regression test fails before the fix when practical.
5. **Write self-documenting tests.** A test should show what the feature does without making readers consult the implementation. Use descriptive names, clear inputs, and explicit assertions to show the scenario and expected behavior.
6. **Keep tests independent.** Avoid relying on shared mutable state or test order.
7. **Parameterize data, not behavior.** Vary inputs and expected results only when the test logic stays the same and grouping the cases makes them easier to read and maintain. Prefer a little duplication over an abstraction that obscures the test.
8. **Run targeted tests first.** Then run the relevant broader suite. Report failures and anything you couldn't run.

See [testing examples](references/examples.md) for file layout and parameterized tests.
