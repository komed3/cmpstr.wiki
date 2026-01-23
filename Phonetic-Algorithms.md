This page provides an overview of the built-in phonetic algorithms available in **CmpStr**, their role as preprocessors, and how they are integrated into the [API](./API-Reference). It also documents available mappings and configuration options. For information on adding custom phonetic algorithms or mappings, see [Extending CmpStr](./Extending-CmpStr).

## Purpose and Integration of Phonetic Algorithms

Phonetic algorithms in CmpStr act as preprocessors that transform input strings into phonetic representations before similarity comparison. This enables reliable matching of terms that sound alike but differ in spelling, which is particularly useful for name matching, deduplication, and fuzzy search scenarios.

Phonetic processing is fully integrated into the CmpStr pipeline. When a phonetic algorithm is configured via the options object or through `setProcessors( { phonetic: … } )`, all core comparison methods (such as `.test()`, `.batchTest()`, `.pairs()`, and related APIs) automatically apply phonetic preprocessing before invoking the [selected metric](./Similarity-Metrics). This design allows phonetic-aware and standard comparisons to share the same API surface.

## How Phonetic Algorithms Work in CmpStr

Phonetic algorithms in CmpStr are implemented as subclasses of the abstract `Phonetic` base class. Each implementation typically consists of:

- **Character-to-code mappings:** Rules that map characters to numeric or symbolic codes.
- **Rule sets:** Context-sensitive transformations based on character position, surrounding characters, or language-specific patterns.
- **Index generation:** A processing step that applies mappings and rules to generate a phonetic code (the “index”).

Mappings and rule sets are both language- and algorithm-specific. The resulting phonetic index is usually a string, or an array of strings in the case of multi-word input.

## Configuration Options

All phonetic algorithms accept a shared set of configuration options (see `PhoneticOptions`):

- `map` Mapping identifier to use (see mappings below)
- `delimiter` Delimiter used to split and join words (default: `space`)
- `length` Maximum length of the generated code (`-1` for unlimited)
- `pad` Padding character for output codes
- `dedupe` Whether to remove duplicate codes in multi-word output

Example:

```ts
const cmp = CmpStr.create().setProcessors( {
  phonetic: { algo: 'soundex', opt: { map: 'de', length: 6 } }
} );
```

## Built-in Phonetic Algorithms in CmpStr

CmpStr ships with the following phonetic algorithms:

### Soundex (`soundex`)

Soundex is one of the oldest phonetic algorithms and was originally designed for English. It encodes words based on pronunciation by retaining the first letter and mapping subsequent consonants to digits, while ignoring vowels and certain consonants.

CmpStr supports both English and German Soundex variants, selectable via the `map` option (`en` and `de`). The output length can be configured (default: `4`), a padding character may be specified, and duplicate codes across multi-word input can optionally be removed. The `delimiter` option controls how multi-word strings are split prior to processing.

_Wikipedia: [Soundex](https://en.wikipedia.org/wiki/Soundex)_

### Cologne Phonetics (`cologne`)

Also known as _Kölner Phonetik_, this algorithm is specifically optimized for the German language. It assigns numeric values to characters based on German pronunciation rules, making it well suited for comparing names, addresses, and terms in German-language datasets.

In CmpStr, Cologne phonetics is available under the ID `cologne` with a single default mapping. As with other phonetic algorithms, word splitting, deduplication, and output length can be configured. For German-language projects, this algorithm is generally the recommended default.

_Wikipedia: [Cologne phonetics](https://en.wikipedia.org/wiki/Cologne_phonetics)_

### Metaphone (`metaphone`)

Metaphone is a more advanced phonetic algorithm than Soundex and provides a closer approximation of English pronunciation. It accounts for silent letters, consonant clusters, and phonetic context, making it suitable for search engines, spell checking, and general-purpose fuzzy matching.

CmpStr includes the original `en90` mapping described by Lawrence Philips. By default, codes are unpadded, unlimited in length, and duplicates are preserved, which can be useful for inspection and analysis.

_Wikipedia: [Metaphone](https://en.wikipedia.org/wiki/Metaphone)_  
_See: [BASIC implementation by Philips](https://gist.github.com/Rostepher/b688f709587ac145a0b3)_

### Caverphone (`caverphone`)

Caverphone is a phonetic matching algorithm developed to match English names based on pronunciation. It originated from research on historical census data from southern Dunedin, New Zealand, and later evolved into a more general-purpose English phonetic algorithm.

CmpStr implements both Caverphone 1.0 (`en1`) and 2.0 (`en2`).

_Wikipedia: [Caverphone](https://en.wikipedia.org/wiki/Caverphone)_

## Using Phonetic Algorithms in CmpStr

To enable phonetic preprocessing, configure the `phonetic` processor:

```ts
cmp.setProcessors( { phonetic: { algo: 'metaphone' } } );
```

Once enabled, all comparison methods (`.test()`, `.batchTest()`, `.pairs()`, etc.) operate on the phonetic representations instead of the raw input values. The original input strings are preserved in the result objects for traceability.

CmpStr also generate phonetic codes directly without performing a comparison:

```ts
const code = cmp.phoneticIndex( 'Schmidt', 'cologne' ); // e.g., "862"
```

To inspect available algorithms and mappings:

```ts
CmpStr.phonetic.list(); // [ 'soundex', 'cologne', 'metaphone', 'caverphone' ]
CmpStr.phonetic.map.list( 'soundex' ); // [ 'en', 'de' ]
```

For custom phonetic algorithms or mappings, refer to [Extending CmpStr](./Extending-CmpStr).