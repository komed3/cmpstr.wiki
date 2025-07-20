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

## Built-in Phonetic Algorithms in CmpStr

CmpStr provides several built-in phonetic algorithms as listed below.

### Soundex (`soundex`)

Soundex is one of the oldest phonetic algorithms, designed to encode English words based on how they sound rather than how they are written. It works by retaining the first letter of a word and mapping subsequent consonants to digits according to predefined rules, while vowels and some consonants are ignored. Soundex is particularly common in genealogical applications and name-matching systems.

CmpStr supports both English and German variants of Soundex, selectable via the map option (`en` for English, `de` for German). You can also customize the length of the resulting code (default is `4`), define a padding character if necessary, and choose whether to remove duplicate codes across multiple words. The word delimiter (by default, a `space`) controls how multi-word strings are processed.

_Wikipedia: [Soundex](https://en.wikipedia.org/wiki/Soundex)_

### Cologne Phonetics (`cologne`)

Also known as _Kölner Phonetik_, this algorithm is optimized specifically for the German language. Cologne phonetics assigns numeric values to individual letters based on pronunciation patterns common in German, making it ideal for comparing names, addresses, or terms in German-speaking contexts.

In CmpStr, this algorithm is available under the ID `cologne` with a single mapping (`default`). Like other phonetic modules, it allows you to define a word delimiter and choose whether to eliminate duplicate phonetic codes from multi-word input. The output length is unlimited by default but can be capped using the length option. This algorithm is recommended for all German-language projects requiring phonetic normalization.

_Wikipedia: [Cologne phonetics](https://en.wikipedia.org/wiki/Cologne_phonetics)_

### Metaphone (`metaphone`)

Metaphone offers a more sophisticated alternative to Soundex, with rules that more accurately reflect English pronunciation. It handles consonant groups, silent letters, and vowel sounds with greater nuance, making it especially useful for search engines, spelling correction, and general-purpose English-language fuzzy matching.

CmpStr includes the original BASIC-inspired `en90` mapping from its inventor Lawrence Philips. The default configuration produces unpadded codes of unlimited length without removing duplicates — useful for debugging or detailed linguistic analysis.

_Wikipedia: [Metaphone](https://en.wikipedia.org/wiki/Metaphone)_

### Caverphone (`caverphone`)

The Caverphone, utilized in the fields of linguistics and computing, is a phonetic matching algorithm designed to match English names with their corresponding sounds. It was initially created to analyze a specialized dataset compiled between 1893 and 1938 in southern Dunedin, New Zealand. Originating from a concept akin to metaphone, it has since evolved to handle and process general English.

CmpStr implements both versions 1.0 (`en1`) and 2.0 (`en2`) of the Caverphone algorithm.

_Wikipedia: [Caverphone](https://en.wikipedia.org/wiki/Caverphone)_

## Using Phonetic Algorithms in CmpStr

To enable phonetic preprocessing, set the `phonetic` processor in the options:

```ts
cmp.setProcessors( { phonetic: { algo: 'metaphone' } } );
```

All comparison methods (`test()`, `batchTest()`, `pairs()`, etc.) will then operate on the phonetic codes instead of the raw input. The original `input` is preserved in the result object for reference.

You can also compute the phonetic index directly:

```ts
const code = cmp.phoneticIndex( 'Schmidt', 'cologne' ); // e.g., "862"
```

To list available phonetic algorithms and mappings:

```ts
CmpStr.phonetic.list(); // [ 'soundex', 'cologne', 'metaphone', 'caverphone' ]
CmpStr.phonetic.map.list( 'soundex' ); // [ 'en', 'de' ]
```

To add or manage custom algorithms/mappings, see [Extending CmpStr](./Extending-CmpStr).