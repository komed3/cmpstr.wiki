This page describes the **normalization and filtering** steps in CmpStr, which are applied to all input data before any [metric](./Similarity-Metrics) or [phonetic processing](./Phonetic-Algorithms). Both mechanisms are essential for robust, language-agnostic, and application-specific string comparison.

## Normalization

Normalization is the process of transforming input text into a canonical form according to a set of `flags`. This step ensures that superficial differences (such as case, whitespace, or diacritics) do not affect the comparison result. Normalization is performed before filtering and can be used independently of the rest of the CmpStr API.

Normalization in CmpStr is handled by the `Normalizer` class. It supports both single strings and arrays of strings. The normalization process is defined by a string of flags, each representing a specific transformation. The normalization pipeline is compiled and cached for each unique flag combination, and results are cached in a hashtable for efficiency.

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