---
name: testing-conventions
description: Write, review, and run software tests. Use when choosing test coverage or adding regression tests.
---

# Testing conventions

1. **Use the existing test setup.** Check nearby tests and documented commands for the runner, file placement, naming, and fixture conventions.
2. **Choose the smallest test that exercises the behavior.** Use unit tests for isolated logic, integration tests for behavior that depends on components working together, and end-to-end tests for critical user flows.
3. **Categorize tests by intent.** Use `describe` blocks or consistent test names to make each case clear:
   - **Success case:** Verify the expected result for typical valid input.
   - **Failure case:** Verify how the code handles invalid input or errors.
   - **Edge case:** Verify behavior at boundaries or under unusual conditions.
4. **Assert observable outcomes.** Prefer public behavior over private state or internal call order. For a bug fix, verify the regression test fails before the fix when practical.
5. **Write self-documenting tests.** A test should show what the feature does without making readers consult the implementation. Use descriptive names, clear inputs, and explicit assertions to show the scenario and expected behavior.
6. **Keep tests independent.** Parameterize cases that share assertions, and avoid relying on shared mutable state or test order.
7. **Run targeted tests first.** Then run the relevant broader suite. Report failures and anything you couldn't run.

See [testing examples](references/examples.md) for file layout and parameterized tests.
