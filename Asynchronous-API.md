For scenarios involving large datasets, high-latency metrics, or deferred computation (e.g., via Web Workers or remote metric services), CmpStr provides a fully asynchronous API. These methods mirror the [synchronous core functions](./API-Reference) in terms of naming, parameters, and return structures — with the key difference being that all results are returned as `Promise` objects.

Asynchronous comparison is especially useful when performance or responsiveness is a concern, such as in UI-bound environments or when chaining computations across I/O boundaries.

## Instantiation and Options

Instances are created analogously to the synchronous API:

```ts
const cmpAsync = CmpStrAsync.create( options? );
```

All option management methods (`setOptions`, `mergeOptions`, `setOption`, etc.) are inherited from `CmpStr` and behave identically.

## Asynchronous Methods

Below you will find all the methods provided by the asynchronous CmpStr API. Remember using `await` or `.then()` to get the results.

### Single and Pairwise Comparison

- `testAsync ( a: string, b: string, opt? ) : Promise<CmpStrResult | MetricResultSingle>`  
  Asynchronously compares two strings and returns a detailed result object. Supports optional per-call overrides.

- `compareAsync ( a: string, b: string, opt? ) : Promise<number>`  
  Returns only the similarity score as a `Promise<number>`.

- `pairsAsync ( a: MetricInput, b: MetricInput, opt? ) : Promise<CmpStrResult[] | MetricResultBatch>`  
  Asynchronously performs index-wise pair comparisons between `a[i]` and `b[i]`. Arrays must be of equal length.

### Batch and Sorted Comparison

- `batchTestAsync ( a: MetricInput, b: MetricInput, opt? ) : Promise<CmpStrResult[] | MetricResultBatch>`  
  Asynchronously compares all combinations of input strings (`a × b`). Useful for full cross-set evaluations.

- `batchSortedAsync ( a: MetricInput, b: MetricInput, dir = 'desc', opt? ) : Promise<CmpStrResult[] | MetricResultBatch>`  
  Same as `batchTestAsync`, but returns the result array sorted by score in descending or ascending order.

### Threshold and Top-N Queries

- `matchAsync ( a: MetricInput, b: MetricInput, threshold: number, opt? ) : Promise<CmpStrResult[] | MetricResultBatch>`  
  Returns all comparisons where the similarity score is greater than or equal to the given `threshold`.

- `closestAsync ( a: MetricInput, b: MetricInput, n = 1, opt? ) : Promise<CmpStrResult[] | MetricResultBatch>`  
  Returns the `n` closest matches with the highest scores.

- `furthestAsync ( a: MetricInput, b: MetricInput, n = 1, opt? ) : Promise<CmpStrResult[] | MetricResultBatch>`  
  Returns the `n` furthest matches with the lowest scores.

### Matrix Computation

- `matrixAsync ( input: string[], opt? ) : Promise<number[][]>`  
  Asynchronously computes a similarity matrix for all pairwise combinations in the input array. Returns a two-dimensional array of scores.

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