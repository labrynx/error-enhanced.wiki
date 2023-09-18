## Introduction

Interfaces in Error Enhanced serve as the blueprint for the enhanced Error objects. These strongly-typed contracts define what properties and methods should exist on the Error object once it has been extended by the various Enhancers.

## Why Interfaces?

The primary advantage of using interfaces is to enforce type safety and consistency. They allow developers to know what properties and methods are available on the enhanced Error objects, facilitating more robust and maintainable code.

## Available Interfaces

Below are some of the key interfaces in the Error Enhanced library:

### Identifiers

Defines properties for unique identification of errors. Typically includes fields like `id` and `errorCode`.

### HttpStatus

Focuses on HTTP-specific information, including properties like `statusCode` and `statusMessage`.

### SystemContext

Captures system-level information where the error occurred, such as the operating system, environment variables, and possibly even hardware specifications.

### UserInfo

Contains user-specific data related to the error, like `username` or `userId`, useful for debugging user-specific issues.

### ErrorAnalysis

Holds properties for categorizing the error based on its severity level, type, and other factors.

### Filter

Provides properties to filter the error data, possibly for logging or analytics purposes.

### Serializers

Defines methods for serializing the error object, useful for logging or transmitting over a network.

## Example: Unified Error Type

The interfaces are often combined to create a unified Error type that TypeScript recognizes, as shown below:

```typescript
type ErrorEnhancedType = Error &
  Identifiers &
  HttpStatus &
  SystemContext &
  UserInfo &
  ErrorAnalysis &
  Filter &
  Serializers;
```

This unified Error type can be used throughout the application, ensuring type safety and code consistency.

## Best Practices

- Always check for the existence of optional properties before accessing them.
- Use TypeScript's IntelliSense to discover available properties and methods on the enhanced Error object.

## Conclusion

Interfaces play a vital role in making Error Enhanced a robust and type-safe library for error management. Understanding these interfaces will help you to effectively use the library and create more maintainable code.

For more details, you can visit the individual pages for each interface.

---

>Next steps:
>
> You can explore the other core components like:
> - **[Enhancers](https://github.com/labrynx/error-enhanced/wiki/Enhancers)**
> - **[Utilities](https://github.com/labrynx/error-enhanced/wiki/Utilities)**
> - **[Enums](https://github.com/labrynx/error-enhanced/wiki/Enums)**

---
