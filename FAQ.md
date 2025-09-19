This page addresses common questions and issues when using the **CmpStr** npm package. If your question is not answered here, please refer to the [API Reference](./API-Reference), [Extending CmpStr](./Extending-CmpStr), or open an [issue on GitHub](https://github.com/komed3/cmpstr/issues).

## Frequently Asked Questions

### How do I install CmpStr?

See the [Installation & Setup](./Installation-&-Setup) page for details. In short:

```bash
npm install cmpstr
```

### How do I compare two strings for similarity?

Use the **CmpStr** class:

```ts
import { CmpStr } from 'cmpstr';

const cmp = CmpStr.create( { metric: 'levenshtein' } );
const result = cmp.test( 'kitten', 'sitting' );
```

See [Quick Start](./Quick-Start) and [API Reference](./API-Reference) for more.

### How do I use a different metric or phonetic algorithm?

Set the `metric` or `processors.phonetic` option when creating or configuring your **CmpStr** instance.

See [Similarity Metrics](./Similarity-Metrics) and [Phonetic Algorithms](./Phonetic-Algorithms) for available features.

### How do I normalize or filter input data?

Set the flags option for normalization, or use the filter system for custom preprocessing.

See [Normalization & Filtering](./Normalization-&-Filtering).

### How do I extend **CmpStr** with my own metric or phonetic algorithm?

Use the extension API via `cmpstr/root`.

See [Extending CmpStr](./Extending-CmpStr) for a step-by-step guide.

### Can I use CmpStr asynchronously?

Yes, use the `CmpStrAsync` class for Promise-based, non-blocking operations.

See [Asynchronous API](./Asynchronous-API).

### How do I contribute or request a feature?

Open an [issue](https://github.com/komed3/cmpstr/issues) or fork the code from GitHub.

Pull requests are welcome for bugfixes and relevant new features.

## Troubleshooting

### I get an error: “No mapping specified for phonetic algorithm”

Make sure you specify a valid `map` option for your phonetic algorithm, or use the default mapping provided.

Example:

```ts
cmp.setProcessors( { phonetic: { algo: 'soundex', opt: { map: 'en' } } } );
```

### I get an error: “Cannot set property … of …” when using options

This may be due to incorrect option merging or a bug in your code.

Ensure you are not passing primitives or frozen objects as options.

If you encounter this with the package itself, please [report an issue](https://github.com/komed3/cmpstr/issues).

### Why do I get an error when passing empty arrays or strings?

By default, **CmpStr** throws an error if you pass empty input arrays or strings, as no comparison can be performed.

You can enable a “safe” mode by setting the `safeEmpty` option to return an empty array instead of throwing:`

```ts
const cmp = CmpStr.create( { safeEmpty: true } );
cmp.batchTest( [], [ 'foo' ] ); // returns []
```

### Why is my custom metric/phonetic algorithm not recognized?

Make sure you register your extension at runtime using the appropriate registry (`MetricRegistry`, `PhoneticRegistry`).

Do not modify files inside `node_modules/cmpstr`.

See [Extending CmpStr](./Extending-CmpStr) for details.

### How do I debug normalization or filtering issues?

Use the `Normalizer` and `Filter` classes directly to test your pipeline.

Check the [Normalization & Filtering](./Normalization-&-Filtering) page for examples and troubleshooting tips.

### How do I get help or report a bug?

First, check the [API Reference](./API-Reference) and relevant documentation pages.

If the issue persists, open an [issue on GitHub](https://github.com/komed3/cmpstr/issues) with a minimal reproducible example.

### Where can I find the changelog and license?

See the [Changelog](./Changelog) and [License & Credits](./License-&-Credits) pages.

## Still Need Help?

If your question is not answered here, please:

- Review the [API Reference](./API-Reference) and documentation pages.
- Search or open an [issue on GitHub](https://github.com/komed3/cmpstr/issues).

**CmpStr is actively maintained and community feedback is welcome!**