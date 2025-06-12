This page explains the different **comparison modes** used internally by CmpStr for string [similarity calculations](./Similarity-Metrics). Understanding these modes helps clarify how the [API](./API-Reference) processes input data and produces results, especially when working with arrays or batch operations.

## Overview

CmpStr supports three main comparison modes:

- `single` Compares one source string with one target string.
- `batch` Compares all combinations of source and target strings (cross product).
- `pairwise` Compares each source string with the target string at the same index (element-wise).

The mode is determined automatically based on the API function called and the types of input provided. Users do not set the mode directly; instead, it is inferred from the context and function signature.

## Single Mode

Single mode is used when both the source and target are single strings. The result is a single similarity score or result object.

**Triggered by:**

- `test( a: string, b: string, opt? )`
- `compare( a: string, b: string, opt? )`
- `testAsync( a: string, b: string, opt? )`
- `compareAsync( a: string, b: string, opt? )`

**Behavior:**

- Only one comparison is performed.
- The result is a single object or value.

## Batch Mode

Batch mode is used when at least one of the inputs is an array. All possible combinations of source and target strings are compared (cross product).

**Triggered by:**

- `batchTest( a: MetricInput, b: MetricInput, opt? )`
- `batchSorted( a: MetricInput, b: MetricInput, opt? )`
- `match( a: MetricInput, b: MetricInput, threshold, opt? )`
- `closest( a: MetricInput, b: MetricInput, n, opt? )`
- `furthest( a: MetricInput, b: MetricInput, n, opt? )`
- `matrix( input: string[], opt? )`
- all corresponding `async` methods

**Behavior:**

- For each element in the source array, every element in the target array is compared.
- The result is an array of result objects, one for each combination.

## Pairwise Mode

Pairwise mode is used when both the source and target are arrays of equal length. Each source string is compared only with the target string at the same index.

**Triggered by:**

- `pairs( a: MetricInput, b: MetricInput, opt? )`
- `pairsAsync( a: MetricInput, b: MetricInput, opt? )`

**Behavior:**

- The number of comparisons equals the length of the arrays.
- Each result corresponds to a pair at the same index in the source and target arrays.
- If the arrays are not of equal length, an error is thrown.

## Notes

- All modes are available in both synchronous and asynchronous APIs.
- The result format is consistent across modes, with arrays returned for batch and pairwise operations.
- For more details on each function, refer to the [API reference](./API-Reference) page.