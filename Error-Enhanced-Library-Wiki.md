## Table of Contents 

[Overview](#overview) | [Installation](#installation) | [Features](#features) | [Enhancers](#enhancers) | [Utilities](#utilities) | [Example Usage](#example-usage) | [Full Example](#full-example) | [Contributing](#contributing) | [Changelog](#changelog)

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

### IdentifiersEnhancer

Enriches error objects with unique identifiers and other contextual information. [Read more](IdentifiersEnhancer.md)

### SystemContextEnhancer

Adds system-level context to error objects. [Read more](SystemContextEnhancer.md)

### UserInfoEnhancer

Includes user-related information in error objects. [Read more](UserInfoEnhancer.md)

### HttpStatusEnhancer

Incorporates HTTP request-related details to error objects. [Read more](HttpStatusEnhancer.md)

### ErrorAnalysisEnhancer

Offers a detailed analysis of error origins, like file, line, and column. [Read more](ErrorAnalysisEnhancer.md)

## Utilities

### FilterUtility

Filters out unused properties from the error object. [Read more](FilterUtility.md)

### SerializersUtility

Provides methods to serialize error objects into various formats such as JSON, CSV, XML, and YAML. [Read more](SerializersUtility.md)

## Example Usage

Step-by-step guide to create an enriched error object, using all the available features and utilities. [Read more](ExampleUsage.md)

## Full Example

For a complete example, check out the [examples folder](https://github.com/labrynx/error-enhanced/tree/main/examples).

## Contributing

Interested in contributing? Please check our [Contributing Guidelines](CONTRIBUTING.md).

## Changelog

For a detailed list of changes, please refer to [CHANGELOG.md](CHANGELOG.md).

---