# Welcome to the Error Enhanced Project Wiki

## Introduction

Welcome to the official wiki for the Error Enhanced library. This comprehensive guide is intended to serve as the central resource for developers looking to implement or understand the library's capabilities for advanced error management. Whether you're a novice trying to get started or an experienced developer looking for in-depth information, this wiki has you covered.

## What is Error Enhanced?

![Architectural Diagram](https://github.com/labrynx/error-enhanced/assets/26366705/24acd5f3-adfb-4d8e-baaf-0f05409085ca)

Error Enhanced is a TypeScript library that revolutionizes the concept of error handling in modern web applications. Unlike the conventional JavaScript `Error` object, Error Enhanced provides a unified error object equipped with rich features and metadata. This library addresses several challenges:

### Problems We Aim to Solve

- **Fragmented Error Handling**: Conventional error handling often results in fragmented and inconsistent code structures, making it difficult to maintain or debug.
- **Insufficient Error Context**: Standard JavaScript errors lack the metadata needed for effective debugging and error resolution.
- **Lack of Type Safety**: JavaScript's dynamic typing can introduce errors that are hard to catch during development but cause failures in production.

## Why Choose Error Enhanced?

### Streamlined Error Management

Error Enhanced consolidates various error properties into a single, type-safe object. This consolidation simplifies debugging, enhances code readability, and aids in maintainability.

### Modular and Extensible

The library's architecture is designed with extensibility in mind. It offers a suite of built-in "enhancers" that allow developers to extend error objects with functionalities such as HTTP status codes, user-specific data, and system context. Developers can also create custom enhancers to meet specific project requirements.

### Strong Type Safety with TypeScript

Error Enhanced is built on TypeScript, providing the benefits of static type checking. This feature reduces the likelihood of runtime errors and aids in producing robust, high-quality code.

### In-depth Metadata for Enhanced Debugging

Error Enhanced allows the attachment of a rich set of metadata to error objects, making error logs more insightful and aiding in quicker resolution of issues.

## Core Features

### Unification of Error Objects

![Error Object Structure](https://github.com/labrynx/error-enhanced/assets/26366705/ccbeb244-7e06-417e-a929-90ef5fecab55)

The library introduces a unified error object that serves as a single point of reference for all error-related information. This feature is particularly useful for large codebases and microservices architectures where error handling can become convoluted.

### Use of Enhancers for Dynamic Error Enrichment

![Enhancers Workflow](https://github.com/labrynx/error-enhanced/assets/26366705/e8fe1da7-6f91-411c-8655-231ba2cf9c01)

Enhancers are modular components that attach additional metadata to the base error object. These can range from HTTP information to user activity data, providing a fuller context for each error instance.

### Enum-based Error Categorization

The library offers predefined enums for consistent error categorization. These enums standardize the way errors are classified across different parts of an application, simplifying error handling routines.

| Category  | Description                                                    |
|----------------|----------------------------------------------------------------|
| ... |
| NETWORK        | Errors related to network issues, like timeouts or disconnects. |
| IO             | Errors related to Input/Output operations.                     |
| DATABASE       | Errors related to database operations, like queries or updates. |
| ... |

| SeverityLevel | Description                                                          |
|--------------------|----------------------------------------------------------------------|
| LOW                | Indicates a low-impact error that generally doesn't affect the system's functionality. |
| MEDIUM             | Indicates a moderate-impact error that may affect some minor functionalities. |
| HIGH               | Indicates a high-impact error that affects critical functionalities but doesn't halt the entire system. |
| CRITICAL           | Indicates a critical-impact error that demands immediate attention, potentially causing system outage. |

### Strongly Typed Interfaces

Error Enhanced leverages TypeScript to offer strongly-typed interfaces for the unified error object. These interfaces define the shape of the enhanced error, offering better compile-time checks and improved developer experience through IntelliSense support in IDEs.

## Quick Start Guide

If you're eager to integrate Error Enhanced into your project, the [Installation Guide](https://github.com/labrynx/error-enhanced/wiki/Installation) will provide you with all the steps to get started.

## Additional Resources

For further exploration, visit the dedicated pages for each core component:

- [Enhancers](https://github.com/labrynx/error-enhanced/wiki/Enhancers)
- [Utilities](https://github.com/labrynx/error-enhanced/wiki/Utilities)
- [Enums](https://github.com/labrynx/error-enhanced/wiki/Enums)
- [Interfaces](https://github.com/labrynx/error-enhanced/wiki/Interfaces)
- [Advanced Topics](https://github.com/labrynx/error-enhanced/wiki/Advanced-Topics)

---

We invite you to explore this wiki in detail to understand the full capabilities of the Error Enhanced library. For any queries or clarifications, you may refer to our [FAQ](https://github.com/labrynx/error-enhanced/wiki/FAQ) section.

Thank you for choosing Error Enhanced for your error management needs.