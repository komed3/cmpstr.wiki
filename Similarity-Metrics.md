This page provides an overview of all built-in string similarity and distance metrics supported by CmpStr. These metrics are implemented as independent classes that inherit from the abstract `Metric` base class, ensuring a [consistent API](./API-Reference) and behavior across different comparison strategies.

All metrics can be selected using the corresponding ID (e.g., `levenshtein`, `jaccard`, `cosine`) either via the options parameter or dynamically via `.setMetric()`. To learn how to register custom metrics, visit [extending CmpStr](./Extending-CmpStr) within the Wiki.

## How Metrics Work in CmpStr

At the core of CmpStr's metric system is the `Metric` base class, which provides a unified structure for all similarity calculations. Each concrete metric subclass implements a `compute()` method, which performs the actual similarity or distance calculation. All results are normalized to return a similarity score between `0` (no similarity) and `1` (identical), regardless of the underlying algorithm.

CmpStr handles various [comparison modes](./Comparison-Modes) — including single, batch, and pairwise operations — and supports optional [normalization, filtering](./Normalization-&-Filtering), and [phonetic preprocessing](./Phonetic-Algorithms). Results are automatically cached for efficiency in large-scale comparisons.