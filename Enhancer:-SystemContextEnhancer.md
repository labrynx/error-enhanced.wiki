*File: [`system-context.enhancer.ts`](https://github.com/labrynx/error-enhanced/blob/main/src/lib/tools/enhancers/system-context.enhancer.ts)*

## Overview

The `SystemContextEnhancer` class enriches error objects with system-level context information. It includes details about the operating environment, system hardware, and the Node.js runtime. This class is particularly useful for diagnosing issues that may be dependent on the system where the error occurred.

## Properties

| Property        | Description                                                                            |
|-----------------|----------------------------------------------------------------------------------------|
| `environment`  | The application environment (e.g., "production," "development"). Default is 'unknown'. |
| `nodeVersion`  | The installed Node.js version.                                                         |
| `hostname`     | The system's hostname.                                                                 |
| `cpuArch`      | The system's CPU architecture.                                                         |
| `osType`       | The type of the operating system.                                                      |
| `osRelease`    | The release version of the operating system.                                           |
| `systemUptime` | The system's uptime in seconds.                                                        |

## Methods

### `setEnvironment(environment: string)`

Sets the application environment. Validates if it's a valid string.

**Usage Example**:

```typescript
const systemContext = new SystemContextEnhancer();
systemContext.setEnvironment('production');
```

### `refreshSystemInfo()`

Refreshes the system uptime information. Useful when you need the most up-to-date info.

**Usage Example**:

```typescript
systemContext.refreshSystemInfo();
```

## Getters

### `environment`

Returns the current application environment.

### `nodeVersion`

Returns the installed Node.js version.

### `hostname`

Returns the system's hostname.

### `cpuArch`

Returns the system's CPU architecture.

### `osType`

Returns the type of the operating system.

### `osRelease`

Returns the release version of the operating system.

### `systemUptime`

Returns the system's uptime in seconds.

## Common Use-Cases

- **Debugging**: The class is useful for debugging errors that may be system-specific.
- **Monitoring**: Can be used in system monitoring solutions to add contextual information about the environment.

## FAQs

### What happens if I set an invalid environment?

An error will be thrown indicating that the environment string is not valid.

### Does this class automatically update system uptime?

No, you'll need to call `refreshSystemInfo()` to update the system uptime.

---
