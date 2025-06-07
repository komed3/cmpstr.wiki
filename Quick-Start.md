Welcome to **CmpStr**, a highly customizable and extensible string comparison toolkit for JavaScript and TypeScript. It’s designed to support both fuzzy matching and exact comparison scenarios, including phonetic algorithms, advanced normalization, and real-time diffing.

This guide will walk you through the most essential features, so you can get up and running within minutes.

For detailed reference documentation, please visit the [API Overview](./API-Overview) and explore the other Wiki pages.

## Why use CmpStr?

CmpStr is designed to provide robust string comparison capabilities while remaining highly modular and extensible. Whether you're building a name matcher, search engine, data cleaner, or NLP tool — it will adapt to your use case.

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

const cmp = new CmpStr( [ 'hello', 'hola' ], 'levenshtein', {
  normalizeFlags: 'i' // case-insensitive
} );

console.log( cmp.test( 'Hallo' ) );
// { source: 'hello', target: 'hallo', match: 0.8 }

console.log( cmp.test( 'Hallo', { raw: true } ) );
// { metric: 'levenshtein', a: 'hello', b: 'hallo', res: 0.8, raw: { dist: 1, maxLen: 5 } }

console.log( cmp.compare( 'Hallo' ) );
// 0.8
```

Here, the input string `"Hallo"` is normalized (case-insensitive), and compared to the first of the provided candidates using `.test()`. With `.compare()` you will only get the single comparision value `(0..1)`.

For full feature descriptions visit [API Overview](./API-Overview).

### Asynchronous Usage

For larger datasets or I/O-heavy workflows (e.g. when integrating into APIs or database queries), you can use the asynchronous variant:

```ts
import { CmpStrAsync } from 'cmpstr';

const cmp = new CmpStrAsync( [
  'Meyer', 'Müller', 'Miller', 'Meyers', 'Meier'
] );

cmp.setPhonetic( 'soundex' );

const result = await cmp.phoneticSearchAsync( 'Maier' );

console.log( result );
// [ 'Meyer', 'Meier' ]
```

The async variant supports the same API as `CmpStr`, but allows for `await`able methods and more scalable logic. You can use `.searchAsync()`, `.testAsync()`, `.phoneticSearchAsync()`, and many more to process data in non-blocking workflows.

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

- DiffChecker – character-by-character differences, optionally normalized
- TextAnalyzer – analyzes token frequency, length, uniqueness, etc.

More about it, visit [Diff & Text Analysis](./Diff-&-Text-Analysis).