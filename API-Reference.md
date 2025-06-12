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

By understanding and managing these options, CmpStr can be tailored to a wide variety of matching and comparison tasks with minimal setup.