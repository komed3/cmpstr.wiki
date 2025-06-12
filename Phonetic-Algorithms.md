This page describes the built-in **phonetic algorithms** available in CmpStr, their role as preprocessors, and how they are integrated and used within the [API](./API-Reference). It also lists available mappings and explains the configuration options. For information on adding custom phonetic algorithms or mappings, see the [extending CmpStr](./Extending-CmpStr) page.

## Purpose and Integration of Phonetic Algorithms

Phonetic algorithms in CmpStr serve as **preprocessors** that transform input strings into phonetic codes before similarity comparison. This enables matching of words that sound similar but may be spelled differently, which is especially useful for name matching, deduplication, and fuzzy search.

Phonetic processing is fully integrated into the CmpStr pipeline. By specifying a phonetic algorithm in the options or via `setProcessors( { phonetic: … } )`, all core API functions (such as `test()`, `batchTest()`, `pairs()`, etc.) will automatically apply phonetic preprocessing to the input before running the [selected metric](./Similarity-Metrics). This design allows the same API to be used for both standard and phonetic-aware comparisons.

## How Phonetic Algorithms Work in CmpStr

Phonetic algorithms in CmpStr are implemented as subclasses of the abstract `Phonetic` class. Each algorithm uses a combination of:

- **Character-to-code mappings:** Assigns a code (digit or letter) to each character.
- **Rule sets:** Context-sensitive rules that modify or override the mapping based on character position, neighbors, or patterns.
- **Index generation:** The algorithm processes each word, applies mappings and rules, and generates a phonetic code (the "index").

Mappings and rules are language- and algorithm-specific. The phonetic index is typically a string (or array of strings) that represents the pronunciation of the input.

## Configuration Options

Phonetic algorithms accept the following options (see `PhoneticOptions`):

- `map` The mapping ID to use (see below).
- `delimiter` Delimiter for splitting/joining words (default: `space`).
- `length` Maximum length of the output code (`-1` for unlimited).
- `pad` Padding character for output codes.
- `dedupe` Whether to remove duplicate codes in the output.

Example:

```ts
const cmp = CmpStr.create().setProcessors( {
  phonetic: { algo: 'soundex', opt: { map: 'de', length: 6 } }
} );
```