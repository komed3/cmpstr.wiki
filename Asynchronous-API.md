The `CmpStrAsync` class provides a fully asynchronous, `Promise`-based API for string comparison, normalization, phonetic indexing, and text analysis. Its interface and options are closely aligned with the [synchronous API](./API-Reference), but all core methods return `Promises` and are suitable for large-scale, I/O-bound, or non-blocking workloads.

## Instantiation and Options

Instances are created analogously to the synchronous API:

```ts
const cmpAsync = CmpStrAsync.create( options? );
```

All option management methods (`setOptions`, `mergeOptions`, `setOption`, etc.) are inherited from `CmpStr` and behave identically.

## Example Usage

```ts
import { CmpStrAsync } from 'cmpstr';

const cmp = CmpStrAsync.create( { metric: 'levenshtein', flags: 'i' } );

const result = await cmp.testAsync( 'kITTen', 'Sitting' );
// result: { source: 'kITTen', target: 'Sitting', match: 0.57142… }

const batch = await cmp.batchTestAsync( [ 'hello', 'Hallo' ], [ 'hey', 'hola' ] );
// batch: [ { source: 'hello', target: 'hey', match: 0.4 }, … ]

const matrix = await cmp.matrixAsync( [ 'foo', 'bar', 'baz' ] );
// matrix:  [ [ 1, 0, 0 ], [ 0, 1, 0.666… ], [ 0, 0.666…, 1 ] ]
```

## Notes

- All options and configuration methods are inherited from the [synchrounous API](./API-Reference).
- All results are returned as `Promises`.
- The API is designed for use with `await` or `.then()` chaining.

Refer to the other Wiki pages for details on [metrics](./Similarity-Metrics), [phonetic algorithms](./Phonetic-Algorithms), [normalization](./Normalization-&-Filtering), and [advanced usage](./Extending-CmpStr).