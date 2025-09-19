This page addresses common questions and issues when using the **CmpStr** npm package. If your question is not answered here, please refer to the [API Reference](./API-Reference), [Extending CmpStr](./Extending-CmpStr), or open an [issue on GitHub](https://github.com/komed3/cmpstr/issues).

## Frequently Asked Questions

### How do I install CmpStr?

See the [Installation & Setup](./Installation-&-Setup) page for details.
 In short:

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
