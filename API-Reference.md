This page provides a structured overview of the `CmpStr` class and its available methods. Each method is documented with its expected parameters, return values, and typical usage. All methods are accessible via an instance of `CmpStr`, which is created using the static `CmpStr.create()` factory method.

The API is designed to be consistent and type-safe, supporting both synchronous and [asynchronous operations](./Asynchronous-API).

Use this reference as a guide when integrating or [extending CmpStr](./Extending-CmpStr) in your own projects.

## Instantiation and Options

### Creating an Instance

A new `CmpStr` instance is created using the static `create()` method. This method accepts an optional configuration object or serialized object string that sets the initial behavior of all comparison and matching operations.

```ts
import { CmpStr } from 'cmpstr';

const cmp = CmpStr.create( {
  metric: 'levenshtein',
  flags: 'itw',
  removeZero: true
} );
```

If no configuration is passed, default values are used. The instance can be modified later through various configuration methods.

### Working with Options

All configuration in CmpStr is managed through a options object. These options define the behavior of core methods like `test()`, `match()`, `compare()` and others. They serve as a persistent base configuration for the instance.

Every core method can additionally accept a per-call options object. These values override the instance’s default configuration only for that specific operation, without altering the global state.

```ts
cmp.test( 'apple', 'Apfel' ); // uses global options
cmp.test( 'apple', 'Apfel', { flags: 'i' } ); // overrides flags locally for this call
```

Internally, options are deeply merged and accessed using dot-notation paths, making it flexible to update nested structures.

### Managing the Configuration

- `setOptions ( options: CmpStrOptions ) : this`  
  Replaces the entire configuration object with a new one.

- `mergeOptions ( options: CmpStrOptions ) : this`  
  Merges new values into the existing configuration. This is the recommended method for partial updates.

- `setOption ( path: string, value: any ) : this`  
  Updates a single option using a dot-separated path (e.g., `processors.phonetic`).

- `setSerializedOptions ( json: string ) : this`  
  Loads a JSON string as a new configuration.

- `rmvOption ( path: string ) : this`  
  Removes a specific option from the configuration.

- `getOptions () : CmpStrOptions`  
  Returns the full current options object.

- `getOption ( path: string ) : any`  
  Retrieves the value at a specific path.

- `getSerializedOptions () : string`  
  Returns the current configuration as a JSON string.

- `reset () : this`  
  Clears the entire configuration and resets the instance to its default state.

- `clone () : CmpStr`  
  Creates a shallow copy of the current instance, including its configuration.

### Common Configuration Fields

Some of the most relevant configuration keys include:

- `metric` Specifies the [similarity algorithm](./Similarity-Metrics) (e.g., `levenshtein`, `jaroWinkler`, `dice`).
- `flags` A string controlling [normalization behavior](./Normalization-&-Filtering) (e.g., `i` for case-insensitive, `d` to remove numbers).
- `processors` An object to define additional preprocessing, such as [phonetic mappings](./Phonetic-Algorithms).
- `raw` If true, returns detailed result structures, including the metrics raw data.
- `removeZero` If enabled, filters out results with a similarity score of zero from batch operations.
- `output` Controls whether the comparison results reflect the original input (`orig`) or the normalized form (`prep`).
- `safeEmpty` If enabled, empty input arrays or strings will return an empty array instead of throwing an error.

By understanding and managing these options, CmpStr can be tailored to a wide variety of matching and comparison tasks with minimal setup.

## Metric and Preprocessing Configuration

In order to maintain fine-grained control over the behaviour of CmpStr instances, special methods can be used to set or reset central options such as similarity metrics, normalization and preprocessing.

Like the general configuration methods, all methods in this area can be chained, i.e. they return the instance (`this`) and can be combined in a single expression sequence. This makes setup or specific changes during use particularly easy:

```ts
const cmp = CmpStr.create()
  .setMetric( 'levenshtein' )
  .setFlags( 'i' )
  .setProcessors( { phonetic: { algo: 'soundex' } } )
  .setRaw( true );
```

In this example, a new instance will be created using the Levenshtein distance ignoring upper/lower case, applying phonetic preprocessing based on Soundex and returning complete raw data for comparison.

The following methods are available:

- `setMetric ( name: string ) : this`  
  Specifies the similarity metric to be used. The value passed must correspond to the name of a supported metric, e.g. ‘jaccard’, ‘jaroWinkler’, ‘dice’, ‘levenshtein’, etc.

- `setFlags ( flags: NormalizeFlags ) : this`  
  Defines normalization flags, e.g. `i` for case insensitivity or `d` for removing numeric characters. Several flags can be passed in combination.

- `rmvFlags () : this`  
  Removes set flags from the configuration.

- `setProcessors ( processors: CmpStrProcessors ) : this`  
  Defines preprocessing options such as phonetic algorithms (`soundex`, `metaphone` etc.). These are automatically applied to both inputs for each comparison.

- `rmvProcessors () : this`  
  Removes all set preprocessing options from the instance configuration.

- `setRaw ( enable: boolean ) : this`  
  If activated, CmpStr methods return structured raw data (including the raw data from the used metric). This can be helpful for further analyses.

Due to the distinct separation and targeted setting of these parameters, CmpStr instances can be adapted very precisely to specific requirements without having to pass a complete option object each time. The chainability also facilitates a compact and easy-to-read configuration.

## Core Comparison Methods

The `CmpStr` class provides a variety of [comparison methods](./Comparison-Modes) designed to handle both simple string comparisons and more complex batch operations. All methods are built on a consistent interface and support instance-level configuration, which can be temporarily overridden using method-level options.

Each method accepts at least the following parameters:

- `a` The source input — either a single string or an array of strings.
- `b` The target input — also a string or array of strings.
- `opt` (optional) A configuration object that temporarily overrides instance-level options for this specific call.

Internally, all methods apply normalization, preprocessing, and scoring according to the current configuration. The results can either be returned in structured form (with metadata and traceability) or as raw numeric values, depending on the raw setting.

### Single Comparison

These methods are used to compare two individual strings:

- `test ( a: string, b: string, opt? ) : CmpStrResult | MetricResultSingle`  
  Compares `a` and `b` and returns a structured result object containing the original or normalized source and target values along with the computed match score. If `raw` mode is enabled, the output includes additional detail from the underlying metric.

- `compare ( a: string, b: string, opt? ) : number`  
  Performs the same comparison as test, but returns only the numeric similarity score (this will be a value between `0` and `1`).

### Batch and Pairwise Comparison

These methods allow multiple comparisons at once, either across all combinations or pairwise:

- `batchTest ( a: MetricInput, b: MetricInput, opt? ) : CmpStrResult[] | MetricResultBatch`  
  Performs a full cross-comparison between every element in `a` and every element in `b`. Returns an array of result objects, one for each combination.

- `batchSorted ( a: MetricInput, b: MetricInput, dir = 'desc', opt? ) : CmpStrResult[] | MetricResultBatch`  
  Like `batchTest`, but the results are sorted by similarity score in descending or ascending order (`dir` can be `desc` or `asc`).

- `pairs ( a: MetricInput, b: MetricInput, opt? ) : CmpStrResult[] | MetricResultBatch`  
  Compares elements at the same index in `a` and `b`. Both inputs must be arrays of equal length. This is useful when comparing parallel datasets or synchronized inputs.

- `match ( a: MetricInput, b: MetricInput, threshold: number, opt? ) : CmpStrResult[] | MetricResultBatch`  
  Returns only those results where the similarity score is equal to or greater than the given `threshold`. Results are returned in descending order.

- `closest ( a: MetricInput, b: MetricInput, n = 1, opt? ) : CmpStrResult[] | MetricResultBatch`  
  Selects the `n` closest matches from the full batch result. Ties are resolved by score order.

- `furthest ( a: MetricInput, b: MetricInput, n = 1, opt? ) : CmpStrResult[] | MetricResultBatch`  
  Selects the `n` least similar matches (i.e. lowest scoring pairs) from the batch.

### Matrix

- `matrix ( input: string[], opt? ) : number[][]`  
  Computes a similarity matrix for all combinations of elements in the input array. Each value represents the similarity score between a pair of strings. The result is a 2D matrix of shape `[n][n]`, where `n` is the number of inputs.

## Phonetic and Text Utilities

In addition to its comparison capabilities, the CmpStr library provides specialized text utilities that support phonetic analysis and normalized string searches. These methods are helpful when building preprocessing pipelines, search features, or custom match logic beyond similarity scoring.

- `phoneticIndex ( input: string, algo?: string, opt?: PhoneticOptions ) : string`  
  Computes the [phonetic representation](./Phonetic-Algorithms) (or “index”) of the given input string using either a specified algorithm (such as Soundex, Metaphone, Cologne, etc.) or the default algorithm configured on the instance. Optional parameters allow further customization. This function is useful for grouping phonetically similar terms across languages or spelling variations.

- `search ( needle: string, haystack: string[], flags?: NormalizeFlags, processors?: CmpStrProcessors ) : string[]`  
  Performs a filtered and normalized substring search across the `haystack` array. Each entry is processed and normalized using the provided flags and processors. Returns all elements that match the normalized `needle`. This method is lightweight and does not compute similarity scores — ideal for fast, rule-based searches.

## Static Utilities

The CmpStr class also exposes a set of static utilities that provide advanced functionality, including [text inspection and diffing](./Diff-&-Text-Analysis), registry access, and cache management. These tools are decoupled from instance-level configuration and can be used independently across various parts of an application.

- `CmpStr.analyze ( input: string ) : TextAnalyzer`  
  Returns a `TextAnalyzer` instance that can provide structural information about the input string — such as token counts, character groups, numeric patterns, or potential normalization suggestions. Useful for diagnostics, reporting, or adaptive preprocessing.

- `CmpStr.diff ( a: string, b: string, opt?: DiffOptions ) : DiffChecker`  
  Returns a `DiffChecker` instance for creating unified text diffs between two strings. This tool allows for visual or programmatic inspection of changes, similarities, or transformation paths, and supports custom diff algorithms through options.

- `CmpStr.filter`  
  Static interface for global normalization [filter management](./Normalization-&-Filtering) (`add`, `remove`, `pause`, `resume`, `list`, `clear`). Filters can be used to dynamically extend or modify the normalization pipeline.

- `CmpStr.metric`  
  Static interface to the global [metric registry](./Similarity-Metrics). Provides the ability to register new metrics (`add`), remove existing ones (`remove`), check if a metric exists (`has`) and list all registered metric identifiers (`list`). This mechanism makes the system [extensible](./Extending-CmpStr) with custom similarity scoring algorithms.

- `CmpStr.phonetic`  
  Static access to [phonetic registry and mapping management](./Phonetic-Algorithms). You can register new phonetic algorithms, retrieve available options, or modify algorithm behavior globally.

- `CmpStr.profiler`  
  Provides static access to global profiling and benchmarking services. Useful for analyzing the performance of normalization, comparison, or processing steps across large datasets.

- `CmpStr.clearCache`  
  Clears internal caches used by the normalizer, metric system, and phonetic processor modules. This is useful for development, debugging, or dynamic updates in long-running processes.

## Parameters and Return Types

The CmpStr API is designed with flexibility in mind, offering consistent and predictable input and output types across all core and utility methods. This allows developers to work with both individual strings and string collections, and to adapt result processing to the level of detail required.

### Input Types

- `MetricInput` Mostly all comparison methods accept either a single string or an array of strings (`string[]`) as input. This applies to both the `a` and `b` parameters. Internally, these are normalized to consistent array formats, allowing batch comparisons, one-to-many checks, or full matrix evaluations.
- `CmpStrOptions` Many methods optionally accept a configuration object that overrides instance-level settings for a specific call. This object can include a custom metric, normalization flags, processor settings, phonetic parameters, and more. It provides fine-grained control over each operation without affecting the global configuration.

### Return Types

- `CmpStrResult` This is the default structured result returned by most comparison methods. It includes: `{ source: string; target: string; match: number; }`. It is ideal for practical matching and user-facing feedback, balancing clarity with performance.
- `MetricResultSingle` Returned when `raw` mode is enabled or when using metric methods directly. This represents the internal result object returned by the underlying metric implementation and may include additional metadata, distance scores, or alignment information depending on the metric.
- `MetricResultBatch` A batch-level result, consisting of an array of `MetricResultSingle` objects. Used when working with `raw` metric output in multi-string comparisons. This format is well-suited for diagnostics, performance profiling, or advanced filtering scenarios.

## Example Usage

Here you will find a simple usage example that showcases some of the methods:

```ts
import { CmpStr } from 'cmpstr';

const cmp = CmpStr.create( { metric: 'levenshtein', flags: 'i' } );

const result = cmp.test( 'kITTen', 'Sitting' );
// result: { source: 'kITTen', target: 'Sitting', match: 0.57142… }

const batch = cmp.batchTest( [ 'hello', 'Hallo' ], [ 'hey', 'hola' ] );
// batch: [ { source: 'hello', target: 'hey', match: 0.4 }, … ]

const sorted = cmp.batchSorted( [ 'foo', 'bar' ], [ 'baz', 'foo' ] );
// sorted: [ { source: 'foo', target: 'foo', match: 1 }, … ]

const matrix = cmp.matrix( [ 'foo', 'bar', 'baz' ] );
// matrix: [ [ 1, 0, 0 ], [ 0, 1, 0.666… ], [ 0, 0.666…, 1 ] ]
```

## Notes

- All methods are chainable where applicable.
- Options can be set globally on the instance or per call.
- By default, all results are formatted as `{ source, target, match }`. Set `raw: true` in options to receive raw metric results.
- For [asynchronous processing](./Asynchronous-API), use `CmpStrAsync`.

Refer to the other Wiki pages for details on [metrics](./Similarity-Metrics), [phonetic algorithms](./Phonetic-Algorithms), [normalization](./Normalization-&-Filtering), and [advanced usage](./Extending-CmpStr).