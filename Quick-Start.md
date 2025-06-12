**This guide provides a concise introduction to working with CmpStr**. It covers the essential steps required to install the library, understand its core concepts, and perform basic operations such as string comparison and normalization. The examples are designed to be minimal and practical, allowing you to get started within a few minutes. No prior knowledge of the internal architecture is necessary — the focus is on applying the API in real scenarios.

For detailed reference documentation, please visit the [API Reference](./API-Reference).

## Installation

To begin using CmpStr in your project, install the package via npm:

```sh
npm install cmpstr
```

You can also load the precompiled browser bundles via [jsDelivr](https://www.jsdelivr.com/) or directly from the `dist/` folder. For detailed instructions on all installation options (ESM, CommonJS, UMD), refer to the [Installation & Setup](./Installation-&-Setup) page.

## Basic Usage

The core entry point of the library is the `CmpStr` class. To perform a basic similarity check, import the CmpStr class and create an instance using the `.create()` method. You can configure the comparison by [specifying a metric](./Similarity-Metrics) (e.g., `levenshtein`) and optional [normalization flags](./Normalization-&-Filtering) such as `i` for case-insensitive matching.

### Minimal Synchronous Usage

```ts
import { CmpStr } from 'cmpstr';

const cmp = CmpStr.create( {
  metric: 'levenshtein', // use Levenshtein distance
  flags: 'i' // case-insensitive
} );

console.log( cmp.test( 'hello', 'Hallo' ) );
// { source: 'hello', target: 'Hallo', match: 0.8 }

console.log( cmp.batchTest( [ 'hello', 'hola' ], 'Hallo', { raw: true } ) );
/**
 * [
 *   { metric: 'levenshtein', a: 'hello', b: 'Hallo', res: 0.8, raw: { dist: 1, maxLen: 5 } },
 *   { metric: 'levenshtein', a: 'hola', b: 'Hallo', res: 0.4, raw: { dist: 3, maxLen: 5 } }
 * ]
 */

console.log( cmp.compare( 'hello', 'Hallo' ) );
// 0.8
```

Here, the input strings are normalized (case-insensitive) and then compared using `.test()` (single run) and `.batchTest()`. With `.compare()` you will only get the single comparision similarity value `(0..1)`.

For full feature descriptions visit [API Reference](./API-Reference).

### Asynchronous Usage

For larger datasets or I/O-heavy workflows (e.g., when integrating into APIs or database queries), you can use the asynchronous API:

```ts
import { CmpStrAsync } from 'cmpstr';

const cmp = CmpStrAsync.create().setProcessors( {
  phonetic: { algo: 'soundex' }
} );

const result = await cmp.searchAsync( 'Maier', [
  'Meyer', 'Müller', 'Miller', 'Meyers', 'Meier'
] );

console.log( result );
// [ 'Meyer', 'Meier' ]
```

The async variant supports the same API as `CmpStr`, but allows for `await`able methods and more scalable logic. You can use `.searchAsync()`, `.testAsync()`, `.phoneticIndexAsync()` and many more to process data in non-blocking workflows.

Visit [Asynchronous API](./Asynchronous-API) for a detailled API reference.

## Core Concepts & Usage Tips

CmpStr follows a modular, layered design that emphasizes flexibility and clarity in text comparison workflows. The following concepts are central to working effectively with the library.

### Normalization & Filtering (Input Preprocessing)

Before any comparison is performed, input strings typically go through a normalization process. This may include operations such as trimming whitespace, converting to lowercase, or removing diacritics. The preprocessing pipeline is configurable, and custom filters can be added as needed to fit specific requirements.

Get informed about using [Normalization & Filtering](./Normalization-&-Filtering).

### Built-in Algorithms

A range of comparison algorithms is available, each with different behaviors and use cases. Examples include:

- [Levenshtein](./MSimilarity-Metrics#levenshtein-distance) – edit distance based metric
- [Dice-Sørensen](./Similarity-Metrics#dice-sørensen-coefficient) – bigram-based similarity
- [Jaro-Winkler](./Similarity-Metrics#jaro-winkler-distance) – useful for short strings or names
- and many more

All metrics return scores on a normalized scale from `0` (no similarity) to `1` (identical). You can also register [custom metric functions](./Extending-CmpStr) if needed.

More details available under [Similarity Metrics](./Similarity-Metrics).

## Profiling & Diagnostics

CmpStr includes a built-in profiler that can be used to gather performance and diagnostic data. This is particularly useful in contexts where execution time and resource usage are relevant, such as search systems or identity matching workflows.

The profiler is memory-efficient and designed for minimal runtime overhead. It collects data across all modules and works in both Node.js and browser environments. Timing results are reported in milliseconds (ms), and memory usage in bytes. Note that memory data may be unavailable or inaccurate in some browsers or restricted environments. In such cases, memory usage defaults to `0`.

The profiler is disabled by default. To activate it:

```ts
CmpStr.profiler.enable();
```

You can retrieve diagnostic data using the following methods:

```ts
CmpStr.profiler.report(); // full report (array of entries)
CmpStr.profiler.last();   // most recent entry
CmpStr.profiler.clear();  // reset log
CmpStr.profiler.total();  // summary of total time and memory
// Example: { time: 0.38, mem: 25696 }
```

Profiling can be enabled at any time during runtime and remains active until explicitly disabled again.

## Diffing & Text Analysis

CmpStr also includes additional utilities for text-based analysis and comparison. While not central to the core comparison functionality, these modules can be useful in various scenarios without requiring external dependencies:

- **TextAnalyzer** – analyzes token frequency, length, reading time, histograms, etc.
- **DiffChecker** – highlights differences between strings, either line-by-line or word-based

More about it, visit [Diff & Text Analysis](./Diff-&-Text-Analysis).