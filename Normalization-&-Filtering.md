This page describes the **normalization and filtering** steps in CmpStr, which are applied to all input data before any [metric](./Similarity-Metrics) or [phonetic processing](./Phonetic-Algorithms). Both mechanisms are essential for robust, language-agnostic, and application-specific string comparison.

## Normalization

Normalization is the process of transforming input text into a canonical form according to a set of `flags`. This step ensures that superficial differences (such as case, whitespace, or diacritics) do not affect the comparison result. Normalization is performed before filtering and can be used independently of the rest of the CmpStr API.

Normalization in CmpStr is handled by the `Normalizer` class. It supports both single strings and arrays of strings. The normalization process is defined by a string of flags, each representing a specific transformation. The normalization pipeline is compiled and cached for each unique flag combination, and results are cached in a hashtable for efficiency.

When using CmpStr, normalization is automatically applied if flags are set via options or `setFlags()`. The normalization step is always performed before filtering and phonetic processing.

### Supported Flags

- `d` Normalize to NFD (Normalization Form Decomposed)
- `u` Normalize to NFC (Normalization Form Composed)
- `x` Normalize to NFKC (Normalization Form Compatibility Composed)
- `w` Collapse whitespace (replace multiple spaces with a single space)
- `t` Trim leading and trailing whitespace
- `r` Remove double characters (e.g., "ll" → "l")
- `s` Remove punctuation and special characters
- `k` Remove non-letter characters
- `n` Remove non-number characters
- `i` Case insensitive (convert to lowercase)

### Example Usage

```ts
import { Normalizer } from 'cmpstr';

const input = '  Café Müller!! ';
const flags = 'ditws';

const normalized = Normalizer.normalize( input, flags );
// result: 'cafe muller'
```

### Asynchronous Normalization

For large datasets or non-blocking workflows, normalization can be performed asynchronously:

```ts
const result = await Normalizer.normalizeAsync( [ 'Hallo', '  hELLo', 'hey ', ' HolA ' ], 'iwt' );
// result: [ 'hallo', 'hello', 'hey', 'hola' ]
```

_Try yourself at [OneCompiler](https://onecompiler.com/nodejs/43mn3e8zh)_

## Filtering

Filtering provides a flexible, extensible mechanism to further process or transform input strings before [comparison](./Comparison-Modes). Filters can be used to implement custom cleaning, tokenization, or domain-specific preprocessing logic.

Filters are managed by the `Filter` class. Each filter is associated with a `hook` (a named processing stage, e.g., `input`) and has an unique `ID`, a function, and options such as priority and activation state. Multiple filters can be attached to the same hook and are executed in order of priority.

A filter function receives a `string` and returns a `string` (synchronous) or a `Promise<string>` (asynchronous):

```ts
type FilterFn = ( input: string ) => string;
```

### Managing Filters

Filters can be added, paused, resumed, removed, or listed at runtime. This allows users to customize the preprocessing pipeline for different use cases.

```ts
import { CmpStr } from 'cmpstr';

// Replace all digits from input strings by an asterix (`*`)
CmpStr.filter.add( 'input', 'digits2Asterix', s => s.replace( /\d+/g, '*' ), { priority: 5 } );

// Pauses, resumes or removes the filter
CmpStr.filter.pause( 'input', 'digits2Asterix' );
CmpStr.filter.resume( 'input', 'digits2Asterix' );
CmpStr.filter.remove( 'input', 'digits2Asterix' );
```

_Try yourself at [OneCompiler](https://onecompiler.com/nodejs/43mn3nfxk)_

### Listing Filters

Added filters for a specific hook can be listed using the following API method:

```ts
const activeFilters = CmpStr.filter.list( 'input', true ); // list only active filters
const allFilters = CmpStr.filter.list( 'input' ); // list all the filters
```

### Clearing Filters

If wanted, all filters for a specific hook or even all hooks can be removed using the following command.

```ts
CmpStr.filter.clear( 'input' ); // remove all filters for the 'input' hook
CmpStr.filter.clear(); // remove all filters globally
```

### Filter Options

- `priority` Determines the order in which filters are applied (lower number = higher priority, default: `10`).
- `active` Whether the filter is currently active (default: `true`).
- `overrideable` Whether the filter can be replaced by another filter with the same `ID` (default: `true`).

## Normalization & Filtering Pipeline

When using CmpStr, normalization and filtering are performed in sequence for all input data before any [metric processing](./Comparison-Modes). The order is:

1. **Normalization** (according to flags)
2. **Filtering** (all active filters for the relevant `input` hook)
3. **Phonetic processing** (if configured)

This ensures that all comparison operations are performed on consistently prepared data.