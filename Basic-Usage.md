## Creating an Enhanced Error Object

Here's a simple example demonstrating how to create an enhanced error object:

```typescript
import { ErrorEnhanced, IdentifiersEnhancer, SeverityLevel } from 'error-enhanced';

// Instantiate a new enhanced error object
const error = new ErrorEnhanced([
  new IdentifiersEnhancer()
]);
```

## Setting Properties

You can set various properties like the error code and severity level:

```typescript
error
  .setErrorCode(404)
  .setSeverity(SeverityLevel.HIGH);
```

## Accessing Properties

You can easily retrieve the properties you've set:

```typescript
console.log(error.id);  // Outputs a unique identifier for the error
console.log(error.severity);  // Outputs the severity level, e.g., "HIGH"
```

---

> **Next Steps**: 
>
>Now that you have a basic understanding, consider exploring the following areas to get more out of the Error Enhanced library:
> - **[Enhancers](https://github.com/labrynx/error-enhanced/wiki/Enhancers)**: Familiarize yourself with the different enhancer classes that add extra functionalities and data to your error objects.
> - **[Utilities](https://github.com/labrynx/error-enhanced/wiki/Utilities)**: Discover utility classes that offer convenience methods for routine error-handling tasks.
> - **[Enums](https://github.com/labrynx/error-enhanced/wiki/Enums)**: Learn about the enums provided for error categorization and severity setting.
> - **[Interfaces](https://github.com/labrynx/error-enhanced/wiki/Interfaces)**: Gain an understanding of the strongly-typed interfaces designed for enhanced error objects. Understanding these interfaces will help you leverage the library's type safety features more effectively.

---
