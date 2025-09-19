This page explains how to extend the **CmpStr** npm package with your own [metrics](./Similarity-Metrics), [phonetic algorithms](./Phonetic-Algorithms), or phonetic mappings, without modifying the package source code.

**CmpStr** is designed to be extensible at runtime: you can register new features in your own project after importing the package. If you have ideas for new features that could benefit others, you are encouraged to [open an issue on GitHub](https://github.com/komed3/cmpstr/issues); relevant contributions may be included in future releases.

**If you want to contribute to the package, fork the repository and submit a pull request with your changes.**

## Accessing Development Entry Point

To develop your own metrics or phonetic algorithms, use the special development entry point, which exposes the necessary base classes and registries:

```ts
// CommonJS
const { ... } = require( 'cmpstr/root' );

// ES Modules / TypeScript
import { ... } from 'cmpstr/root';
```

This will give you access to the following utilities:

### Utilities to implement new metrics

- **MetricRegistry**: Metric registry service for managing metric implementations.
- **Metric**: Abstract class representing a generic string metric.
- **MetricCls**: Type definition for a class constructor that extends the Metric class.

### Utilities to implement new phonetic algorithms and mappings

- **PhoneticRegistry**: Phonetic registry service for managing phonetic algorithm implementations.
- **PhoneticMappingRegistry**: Registry for managing phonetic character mappings.
- **Phonetic**: Abstract class representing a generic phonetic algorithm.
- **PhoneticCls**: Type definition for a class constructor that extends the Phonetic class.

### Additional utilities and components

- **DeepMerge**: Methods for deep merging objects.
- **Filter**: Class used for adding filters.
- **HashTable**: Hash table implementation to optimize lookups.
- **Pool**: Object pool implementation to optimize memory usage.
- **Profiler**: Simple profiler for measuring execution time of code blocks.

## Adding Custom Metrics

To add a new metric extending **CmpStr**, follow these steps:

### 1. Subclass the `Metric` base class

Create a new class that extends the abstract `Metric` class. You must implement at least the `compute()` method, which receives two strings and their lengths, and returns the `MetricCompute<R>` object with a normalized similarity score (`res` between `0` and `1`).

```ts
import {
  type MetricInput, type MetricOptions, type MetricCompute,
  Metric, MetricRegistry
} from 'cmpstr/root';

class MyMetric extends Metric {

  constructor (
    a: MetricInput, b: MetricInput,
    opt: MetricOptions = {}
  ) {

    super( 'myMetric', a, b, opt, true );

  }

  protected override compute (
    a: string, b: string,
    m: number, n: number,
    maxLen: number
  ) : MetricCompute<R> {

    // Example implementation
    return { res: a === b ? 1 : 0 };

  }

}
```

You may also override protected methods such as `preCompute()` for trivial cases, or add your own helpers.

### 2. Register your metric

Register your metric with a unique name using the registry:

```ts
MetricRegistry.add( 'myMetric', MyMetric );
```

You can now use `myMetric` as the metric name in all **CmpStr** API calls, e.g.:

```ts
import { CmpStr } from 'cmpstr';

const cmp = CmpStr.create( { metric: 'myMetric' } );
const result = cmp.test( 'foo', 'bar' );
```

### 3. Advanced features

- Override `preCompute()` to handle trivial or shortcut cases (e.g., identical strings).
- Use options via the `constructor` if your metric supports configuration. Set `symmetric` (the fifth parameter of the `super()` call) to `true` if your metric is symmetric, meaning `metric(a, b) === metric(b, a)`.
- See the built-in metrics (e.g., Levenshtein, Dice, Cosine) for more advanced patterns.

## Adding Custom Phonetic Algorithms

To implement a new phonetic algorithm, follow these steps:

### 1. Subclass the `Phonetic` base class

Create a new class that extends `Phonetic`. You won't need to implement any methods unless you want to customize the behavior. At a minimum, set up the `constructor` to call the parent with your algorithm name and options. Override the `default` static property to set default options for your algorithm, e.g., default mapping, delimiter, length, padding, and deduplication.

```ts
import {
  type PhoneticOptions,
  Phonetic, PhoneticRegistry, PhoneticMappingRegistry
} from 'cmpstr/root';

class MyPhonetic extends Phonetic {

  protected static override default: PhoneticOptions = {
    map: 'en', delimiter: ' ', length: 4, pad: '0', dedupe: true
  };

  constructor ( opt: PhoneticOptions = {} ) {

    super( 'myPhonetic', opt );

  }

}
```

### 2. Configure phonetic algorithm

The main work of phonetic algorithms is done via character mappings, which you will need to define and register separately (see next section). You can also override methods like `encode()` or `adjustCode()` if your algorithm requires special handling before or after applying the mappings.

**Key methods you may override:**

If your algorithm requires special handling, you can override these methods:

- `encode ( word: string ) : string`  
  Main method to encode a string into its phonetic representation.
- `adjustCode ( code: string, chars: string[] ) : string`  
  Optional method to adjust the final phonetic code (e.g., truncation, padding).
- `mapChar ( char: string, i: number, chars: string[], charLen: number, lastCode: string | null, map: Record<string, string> ) : string | undefined`  
  Method to map individual characters using the provided mapping.

### 3. Register your phonetic algorithm

Register your phonetic algorithm with a unique name:

```ts
PhoneticRegistry.add( 'myPhonetic', MyPhonetic );
```

Now you can use `myPhonetic` as the phonetic algorithm name in **CmpStr** API calls:

```ts
import { CmpStr } from 'cmpstr';

const cmp = CmpStr.create( {
  metric: 'dice',
  processors: {
    phonetic: { algo: 'myPhonetic' }
  }
} );

const result = cmp.test( 'foo', 'bar' );
```

## Adding Custom Phonetic Mappings

_WORK IN PROGRESS_