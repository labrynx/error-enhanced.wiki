### Testing in Error Enhanced

#### Introduction

Welcome to the Testing guide for the `Error Enhanced` package. Effective testing is an integral part of maintaining code quality and ensuring the functionality of your enhancements or bug fixes. This guide will walk you through our testing methodology, tools, and best practices to help you get started with writing and running tests for `Error Enhanced`.

---

#### Testing Framework

We primarily use [Jest](https://jestjs.io/) as our testing framework due to its flexibility, ease of use, and integration with TypeScript.

#### Running Tests

To run the existing test suite, execute the following command:

```bash
npm run test
```

This will execute all unit and integration tests, providing a summary of test cases that passed or failed.

---

#### Writing Unit Tests

Unit tests focus on testing individual modules or functions in isolation. When writing unit tests for `Error Enhanced`, make sure to:

1. Cover all edge cases.
2. Check for both expected successes and failures.

Example:

```typescript
import { ErrorEnhanced, IdentifiersEnhancer } from 'error-enhanced';

describe('IdentifiersEnhancer', () => {
  it('should generate a unique identifier', () => {
    const error = new ErrorEnhanced([
      new IdentifiersEnhancer()
    ]);

    expect(typeof error.id).toBe('string');
    expect(error.id).toHaveLength(36);  // Assuming UUID
  });
});
```

#### Writing Integration Tests

Integration tests aim to test the interaction between multiple components. These tests are crucial for ensuring that the various enhancers and utilities work well together.

Example:

```typescript
import { ErrorEnhanced, IdentifiersEnhancer, SeverityLevel } from 'error-enhanced';

describe('Integration Test', () => {
  it('should correctly set and retrieve enhanced properties', () => {
    const error = new ErrorEnhanced([
      new IdentifiersEnhancer()
    ]);

    error.setErrorCode(404).setSeverity(SeverityLevel.HIGH);

    expect(error.id).toBeDefined();
    expect(error.errorCode).toBe(404);
    expect(error.severity).toBe(SeverityLevel.HIGH);
  });
});
```

---

#### Best Practices

- Always write tests before fixing a bug or adding a new feature.
- Keep your tests small and focused.
- Mock external dependencies to ensure tests run quickly and are not flaky.

---

>For any further questions or issues, please consult the [FAQs](https://github.com/labrynx/error-enhanced/wiki/FAQ) or feel free to contribute to the [repository](https://github.com/labrynx/error-enhanced).
>
>Feel free to navigate through other topics using the sidebar, or you can return to the [Home](https://github.com/labrynx/error-enhanced/wiki) page for an overview.

---
