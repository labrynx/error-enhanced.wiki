## Prerequisites

- Node.js >= 14.x
- TypeScript >= 4.x

## Installation

To install the Error Enhanced package, run the following command in your terminal:

```bash
npm install error-enhanced
```

## Basic Usage

Here's a quick example to show you how to create an enhanced error object:

```typescript
import { ErrorEnhanced, IdentifiersEnhancer, SeverityLevel } from 'error-enhanced';

// Create a new enhanced error object
const error = new ErrorEnhanced([
  new IdentifiersEnhancer()
]);

// Set enhanced properties
error
  .setErrorCode(404)
  .setSeverity(SeverityLevel.HIGH);

// Access enhanced properties
console.log(error.id);  // Unique identifier
console.log(error.severity);  // Severity level
```

## Next Steps

- [Enhancers](https://github.com/labrynx/error-enhanced/wiki/Enhancers): Dive into the different enhancer classes available in the library. Enhancers add extra functionalities and data to your error objects.
- [Utilities](https://github.com/labrynx/error-enhanced/wiki/Utilities): Explore utility classes that provide convenience methods for common error handling tasks.
- [Enums](https://github.com/labrynx/error-enhanced/wiki/Enums): Learn about the various enums used in Error Enhanced for categorizing and setting the severity of errors.
- [Interfaces](https://github.com/labrynx/error-enhanced/wiki/Interfaces): Understand the strongly-typed interfaces for enhanced error objects. Knowing the interfaces will help you get the most out of the library's type safety features.

---
