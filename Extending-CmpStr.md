This page explains how to extend the **CmpStr** npm package with your own [metrics](./Similarity-Metrics), [phonetic algorithms](./Phonetic-Algorithms), or phonetic mappings, without modifying the package source code.

**CmpStr** is designed to be extensible at runtime: you can register new features in your own project after importing the package. If you have ideas for new features that could benefit others, you are encouraged to [open an issue on GitHub](https://github.com/komed3/cmpstr/issues); relevant contributions may be included in future releases.

**If you want to contribute to the package, fork the repository and submit a pull request with your changes.**

## Accessing Development Entry Point

To develop your own metrics or phonetic algorithms, use the special development entry point, which exposes the necessary base classes and registries:

```ts
// CommonJS
const { ... } = require( 'cmpstr/root' );

// ES Modules / TypeScript
import { ... } from 'cmpstr/root';
```

This will give you access to the following utilities:

### Utilities to implement new metrics

- **MetricRegistry**: Metric registry service for managing metric implementations.
- **Metric**: Abstract class representing a generic string metric.
- **MetricCls**: Type definition for a class constructor that extends the Metric class.

### Utilities to implement new phonetic algorithms and mappings

- **PhoneticRegistry**: Phonetic registry service for managing phonetic algorithm implementations.
- **PhoneticMappingRegistry**: Registry for managing phonetic character mappings.
- **Phonetic**: Abstract class representing a generic phonetic algorithm.
- **PhoneticCls**: Type definition for a class constructor that extends the Phonetic class.

### Additional utilities and components

- **DeepMerge**: Methods for deep merging objects.
- **Filter**: Filter class used before comparing strings.
- **HashTable**: Hash table implementation to optimize lookups.
- **Pool**: Object pool implementation to optimize memory usage.
- **Profiler**: Simple profiler for measuring execution time of code blocks.

## Adding Custom Metrics

_WORK IN PROGRESS_

## Adding Custom Phonetic Algorithms

_WORK IN PROGRESS_

## Adding Custom Phonetic Mappings

_WORK IN PROGRESS_