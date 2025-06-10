Welcome to **CmpStr**, a [highly customizable and extensible](./Extending-CmpStr) string comparison toolkit for JavaScript written in TypeScript. It’s designed to support both [fuzzy matching](./Metrics-&-Algorithms) and exact comparison scenarios, including [phonetic algorithms](./Phonetic-Algorithms), [advanced normalization](./Normalization-&-Filtering) and [phonetic algorithms](./Phonetic-Algorithms) alongside with [text analysis and diffing](./Diff-&-Text-Analysis).

**This guide will walk you through the most essential features, so you can get up and running within minutes.**

For detailed reference documentation, please visit the [API Overview](./API-Overview).

## Installation

To begin using CmpStr in your project, install the package via npm:

```sh
npm install cmpstr
```

You can also load the precompiled browser bundles via [jsDelivr](https://www.jsdelivr.com/) or directly from the `dist/` folder. For detailed instructions on all installation options (ESM, CommonJS, UMD), refer to the [Installation & Setup](./Installation-&-Setup) page.

## Basic Usage

The core entry point of the library is the `CmpStr` class. It accepts a list of known strings (candidates), a matching algorithm, and optional configuration parameters.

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

For full feature descriptions visit [API Overview](./API-Overview).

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

Visit [Asynchronous API](./Asynchronous-API) for a detailled API overview.

## Core Concepts & Usage Tips

CmpStr offers a modular and layered architecture that encourages configurability. Below are some of the most important features to be aware of.

### Normalization & Filtering (Input Preprocessing)

To ensure reliable and consistent results, inputs are typically preprocessed before comparison. This includes trimming, case conversion, removal of diacritics, and more. In addition, more advanced filter functions can be injected into the preprocessor.

Get informed about using [Normalization & Filtering](./Normalization-&-Filtering).

### Built-in Algorithms

CmpStr supports a variety of string similarity metrics, each with unique characteristics:

- Levenshtein – edit distance based metric
- Dice-Sørensen – bigram-based similarity
- Jaro-Winkler – useful for short strings or names
- and many more

All algorithms follow a common scoring system between `0` (no match) and `1` (perfect match). You can also register your own metric function.

More details available under [Metrics & Algorithms](./Metrics-&-Algorithms).

## Profiling & Diagnostics

CmpStr supports performance profiling via its own `Profiler`. This is especially useful in environments where precision and performance matter, such as search engines or identity resolution systems. The profiler is written for memory efficiency and performance, works in all environments and has no significant impact on the speed of processing. Time data is always given in milliseconds (ms) and the memory usage in bytes. Disabled by default, the profiler can be activated with the following command and will then be available for all modules:

```ts
CmpStr.profiler.enable();
```

To retrieve a complete, structured report, get the last entry from the profiler log or empty the profiler cache, use the following utilities:

```ts
CmpStr.profiler.report(); // full report
CmpStr.profiler.last(); // last profiler entry
CmpStr.profiler.clear(); // clear cache
```

The following command can be used to display the time and total memory utilization of all logged events:

```ts
CmpStr.profiler.total();
// { time: 0.3796…, mem: 25696 }
```

Please note that faulty, unusable or even missing results may occur on some platforms or in certain browser environments when measuring memory consumption. Fallback is always `0` in this case.

## Diffing & Text Analysis

CmpStr goes beyond simple comparisons. It offers tools for performing in-depth analyses without installing other third-party packages:

- TextAnalyzer – analyzes token frequency, length, uniqueness, etc.
- DiffChecker – line by line or word-based differences

More about it, visit [Diff & Text Analysis](./Diff-&-Text-Analysis).