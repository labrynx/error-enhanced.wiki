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

Por supuesto, aquí tienes las tablas separadas para "Enhancers" y "Utilities", con las dos columnas de la derecha:

### Enhancers

| Enhancer                                    | Description                                                                                     |
|:-------------------------------------------:|-------------------------------------------------------------------------------------------------|
| [IdentifiersEnhancer](#identifiersenhancer) | Enriches error objects with unique identifiers and other contextual information.                |
| [SystemContextEnhancer](#systemcontextenhancer) | Adds system-level context to error objects.                                                      |
| [UserInfoEnhancer](#userinfoenhancer)       | Includes user-related information in error objects.                                              |
| [HttpStatusEnhancer](#httpstatusenhancer)   | Incorporates HTTP request-related details to error objects.                                      |
| [ErrorAnalysisEnhancer](#erroranalysisenhancer) | Offers a detailed analysis of error origins, like file, line, and column.                        |

## Utilities

| Utility                                     | Description                                                                                     |
|:-------------------------------------------:|-------------------------------------------------------------------------------------------------|
| [FilterUtility](#filterutility)             | Filters out unused properties from the error object.                                             |
| [SerializersUtility](#serializersutility)   | Provides methods to serialize error objects into various formats such as JSON, CSV, XML, and YAML.|

## Example Usage

Step-by-step guide to create an enriched error object, using all the available features and utilities. [Read more](ExampleUsage)

## Full Example

For a complete example, check out the [examples folder](https://github.com/labrynx/error-enhanced/tree/main/examples).

---