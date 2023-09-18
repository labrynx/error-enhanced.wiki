## File

- [`error-analysis.enhancer.ts`](https://github.com/labrynx/error-enhanced/blob/main/src/lib/tools/enhancers/error-analysis.enhancer.ts)

## Overview

The `ErrorAnalysisEnhancer` class extends the capabilities of standard JavaScript `Error` objects by providing enriched error information. This includes details like the originating file, line number, column number, function name, and more. The class is a component of the `error-enhanced` library and is intended to facilitate more granular error tracking and debugging.

## Properties

| Property        | Description                                                                |
|-----------------|----------------------------------------------------------------------------|
| `originalError` | Holds the original `Error` object. Defaults to `null`.                     |
| `fileInfo`      | The file where the error originated. Defaults to an empty string.          |
| `lineNumber`    | The line number where the error occurred. Defaults to `-1`.                |
| `columnNumber`  | The column number where the error occurred. Defaults to `-1`.              |
| `functionName`  | The function where the error occurred. Defaults to an empty string.        |
| `typeName`      | The type or class name involved in the error. Defaults to an empty string. |
| `methodName`    | The specific method where the error occurred. Defaults to an empty string. |
| `fullStack`     | The full stack trace of the error. Defaults to an empty array.             |

## Methods

### `setOriginalError(originalError: Error)`

Sets the original error object and triggers the internal extraction of detailed error information.

**Usage Example**:

```typescript
const enhancedError = new ErrorAnalysisEnhancer();
enhancedError.setOriginalError(new Error("Something went wrong"));
```

### `originalError: Error | null`

A getter method that returns the original `Error` object.

### Private Methods

- **`_extractErrorInfo()`**: Extracts detailed error information from the original error's stack trace.
  
- **`_findFirstRelevantStack(stackList: string[])`**: Finds the first relevant stack entry from a given stack trace.

## Getters

- `fileInfo`
- `lineNumber`
- `columnNumber`
- `functionName`
- `typeName`
- `methodName`
- `fullStack`

## Common Use-Cases

- **Debugging**: Provides more granular information for debugging.
- **Error Logging**: Enhanced error details can be useful for logging systems.
- **Error Analysis**: Facilitates in-depth error analysis by providing additional information.

## FAQs

### What happens if no original error is set?

If no original error is set, all properties like `_fileInfo`, `_lineNumber`, etc., will retain their default values.

### How do I retrieve the full stack trace?

You can use the `fullStack` getter to retrieve the complete stack trace of the error.

---
