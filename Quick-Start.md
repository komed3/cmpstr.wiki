Welcome to **CmpStr**, a highly customizable and extensible string comparison toolkit for JavaScript and TypeScript. It’s designed to support both fuzzy matching and exact comparison scenarios, including phonetic algorithms, advanced normalization, and real-time diffing.

This guide will walk you through the most essential features, so you can get up and running within minutes.

For detailed reference documentation, please visit the [API Overview](./API-Overview) and explore the other Wiki pages.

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