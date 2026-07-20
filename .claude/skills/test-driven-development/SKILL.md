# Test-Driven Development (TDD) Summary

## Core Principle
"Write a failing test before writing the code that makes it pass." Tests serve as proof of functionality—intuition alone is insufficient.

## Key Workflow: RED → GREEN → REFACTOR

1. **RED**: Create a test that fails because the feature doesn't exist yet
2. **GREEN**: Write minimal code to make the test pass
3. **REFACTOR**: Improve implementation while keeping tests passing

## The Prove-It Pattern for Bug Fixes

When a bug is reported, first write a test demonstrating the problem. This confirms the bug exists before attempting fixes, then validates the solution afterward.

## Test Pyramid Distribution

Organize testing effort across levels:
- **Unit tests** (~80%): Fast, isolated logic
- **Integration tests** (~15%): Component interactions, API boundaries  
- **E2E tests** (~5%): Critical user flows only

## Best Practices

- **Test state outcomes, not method interactions** to avoid brittle tests that break during refactoring
- **Favor DAMP over DRY** in test code—each test should read as self-contained documentation
- **Prefer real implementations** over mocks; use mocks sparingly at external boundaries
- **Follow Arrange-Act-Assert** structure for clarity
- **One assertion per concept** keeps tests focused and failures clear

## Anti-Patterns to Avoid

- Testing implementation details instead of behavior
- Over-mocking dependencies
- Flaky or order-dependent tests
- Snapshot abuse without review
- Poor test isolation

## Browser Testing

For web applications, combine unit tests with Chrome DevTools MCP for runtime verification: console inspection, DOM structure, network requests, and visual confirmation.
