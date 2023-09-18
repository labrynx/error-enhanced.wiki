## Overview

Welcome to the wiki of `error-enhanced`, a TypeScript library designed to improve error handling in Node.js applications. This library provides a modular approach to enrich error objects with comprehensive metadata, helping developers debug, log, and enhance application robustness.

## Installation

Before you can use this library, make sure you have Node.js and npm installed. Then run:

```bash
npm install error-enhanced
```

## Features

- Modular architecture for customized error handling
- Extensive validation to maintain data integrity
- Filtering of unused properties for optimized error objects
- Support for multiple serialization formats
- Detailed documentation for each feature and utility

## Enhancers

| Enhancer                                    | Description                                                                                     |
|:-------------------------------------------:|-------------------------------------------------------------------------------------------------|
| [IdentifiersEnhancer](https://github.com/labrynx/error-enhanced/wiki/Enhancer:-IdentifiersEnhancer) | Enriches error objects with unique identifiers and other contextual information.                |
| [SystemContextEnhancer](https://github.com/labrynx/error-enhanced/wiki/Enhancer:-SystemContextEnhancer) | Adds system-level context to error objects.                                                      |
| [UserInfoEnhancer](https://github.com/labrynx/error-enhanced/wiki/Enhancer:-UserInfoEnhancer)       | Includes user-related information in error objects.                                              |
| [HttpStatusEnhancer](https://github.com/labrynx/error-enhanced/wiki/Enhancer:-HttpStatusEnhancer)   | Incorporates HTTP request-related details to error objects.                                      |
| [ErrorAnalysisEnhancer](https://github.com/labrynx/error-enhanced/wiki/Enhancer:-ErrorAnalysisEnhancer) | Offers a detailed analysis of error origins, like file, line, and column.                        |

## Utilities

| Utility                                     | Description                                                                                     |
|:-------------------------------------------:|-------------------------------------------------------------------------------------------------|
| [FilterUtility](https://github.com/labrynx/error-enhanced/wiki/Utility:-FilterUtility)             | Filters out unused properties from the error object.                                             |
| [SerializersUtility](https://github.com/labrynx/error-enhanced/wiki/Utility:-SerializersUtility)   | Provides methods to serialize error objects into various formats such as JSON, CSV, XML, and YAML.|

## Enums

| Enum                                                                 | Description                                                                                                                                                 |
|:--------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Category](https://github.com/labrynx/error-enhanced/wiki/Enum:-Category)          | Enumerates different categories to which an error can belong. These categories help in sorting and managing errors more effectively. Examples include "NETWORK", "DATABASE", etc. |
| [SeverityLevel](https://github.com/labrynx/error-enhanced/wiki/Enum:-SeverityLevel) | Specifies the severity of an error. It has levels like "LOW", "MEDIUM", "HIGH", and "CRITICAL", which help in understanding the urgency of an error and the kind of attention it demands. |
| [HttpMethods](https://github.com/labrynx/error-enhanced/wiki/Enum:-HttpMethods)     | Lists the HTTP methods such as "GET", "POST", "PUT", etc. Useful for defining and checking the HTTP method used in API calls.                                 |
| [HttpStatusCodes](https://github.com/labrynx/error-enhanced/wiki/Enum:-HttpStatusCodes) | Enumerates various HTTP status codes, categorized as "1XX", "2XX", "3XX", "4XX", and "5XX". This helps in setting or identifying the HTTP response status. |

## Example Usage

Step-by-step guide to create an enriched error object, using all the available features and utilities. [Read more](ExampleUsage)

## Full Example

For a complete example, check out the [examples folder](https://github.com/labrynx/error-enhanced/tree/main/examples).

---