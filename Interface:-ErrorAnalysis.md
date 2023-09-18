## Introduction

The `ErrorAnalysis` interface is an integral part of the Error Enhanced library, aimed at providing in-depth analysis of the error event. This includes capturing the original error, file information, line numbers, function names, and more. The detailed data gathered through this interface can be invaluable for debugging and root cause analysis.

## Properties

| Property        | Type          | Description                                                                                               |
|-----------------|---------------|-----------------------------------------------------------------------------------------------------------|
| `originalError` | `Error \| null` | A read-only property representing the original error object, if available.                                 |
| `fileInfo`      | `string`      | A read-only property indicating the file where the error originated.                                       |
| `lineNumber`    | `number`      | A read-only property indicating the line number where the error occurred.                                  |
| `columnNumber`  | `number`      | A read-only property indicating the column number where the error occurred.                                |
| `functionName`  | `string`      | A read-only property describing the function where the error was thrown.                                   |
| `typeName`      | `string`      | A read-only property describing the type that the error belongs to.                                        |
| `methodName`    | `string`      | A read-only property describing the method where the error occurred.                                       |
| `fullStack`     | `string[]`    | A read-only array containing the full stack trace of the error.                                            |

## Methods

| Method                           | Return Type | Description                                                           |
|----------------------------------|-------------|-----------------------------------------------------------------------|
| `setOriginalError(originalError: Error)` | `this`   | Sets the original error object. Allows for method chaining.            |

## Example Usage

```typescript
const error = new ErrorEnhanced([
  new ErrorAnalysisEnhancer()
]);

// Setting properties
error.setOriginalError(new Error('Something went wrong'));

// Accessing properties
console.log(error.originalError);  // Original Error object
console.log(error.fileInfo);  // File information
```

## Best Practices

- Use `setOriginalError` to set the original error object for better root cause analysis.
- Inspect properties like `fileInfo`, `lineNumber`, and `fullStack` for a comprehensive understanding of the error event.

## Conclusion

The `ErrorAnalysis` interface provides a structured approach to capturing in-depth error diagnostics. It's a key component for effective error management and debugging.

---

> Next steps:
> 
> Further explore other core components like:
> - **[Identifiers](https://github.com/labrynx/error-enhanced/wiki/Interface:-Identifiers)**
> - **[HttpStatus](https://github.com/labrynx/error-enhanced/wiki/Interface:-HttpStatus)**
> - **[SystemContext](https://github.com/labrynx/error-enhanced/wiki/Interface:-SystemContext)**
> - **[UserInfo](https://github.com/labrynx/error-enhanced/wiki/Interface:-UserInfo)**
> - **[Filter](https://github.com/labrynx/error-enhanced/wiki/Interface:-Filter)**
> - **[Serializers](https://github.com/labrynx/error-enhanced/wiki/Interface:-Serializers)**

---
