This page provides an overview of all built-in string similarity and distance metrics supported by CmpStr. These metrics are implemented as independent classes that inherit from the abstract `Metric` base class, ensuring a [consistent API](./API-Reference) and behavior across different comparison strategies.

All metrics can be selected using the corresponding ID (e.g., `levenshtein`, `jaccard`, `cosine`) either via the options parameter or dynamically via `.setMetric()`. To learn how to register custom metrics, visit [extending CmpStr](./Extending-CmpStr) within the Wiki.

## How Metrics Work in CmpStr

At the core of CmpStr's metric system is the `Metric` base class, which provides a unified structure for all similarity calculations. Each concrete metric subclass implements a `compute()` method, which performs the actual similarity or distance calculation. All results are normalized to return a similarity score between `0` (no similarity) and `1` (identical), regardless of the underlying algorithm.

CmpStr handles various [comparison modes](./Comparison-Modes) — including single, batch, and pairwise operations — and supports optional [normalization, filtering](./Normalization-&-Filtering), and [phonetic preprocessing](./Phonetic-Algorithms). Results are automatically cached for efficiency in large-scale comparisons.

## Built-In Metrics

### Levenshtein Distance

The Levenshtein distance calculates the minimum number of single-character edits (insertions, deletions, or substitutions) needed to transform one string into another. It is one of the most fundamental and widely used edit distance algorithms, ideal for fuzzy string matching, spell-checking systems, or DNA sequence comparison.

To use it in CmpStr, set the metric to `levenshtein`.

_Wikipedia: [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance)_

### Damerau-Levenshtein Distance

An extension of the Levenshtein metric, the Damerau-Levenshtein distance includes adjacent character transpositions as a single operation. This makes it more robust for detecting common typos like "teh" vs. "the".

To use it in CmpStr, set the metric to `damerau`.

_Wikipedia: [Damerau–Levenshtein distance](https://en.wikipedia.org/wiki/Damerau%E2%80%93Levenshtein_distance)_

### Jaro-Winkler Similarity

The Jaro-Winkler similarity focuses on the number and order of common characters between two strings, with increased weight given to common prefixes. It’s particularly effective for name matching or deduplication tasks where slight differences at the end of strings can be tolerated.

To use it in CmpStr, set the metric to `jaroWinkler`.

_Wikipedia: [Jaro–Winkler distance](https://en.wikipedia.org/wiki/Jaro%E2%80%93Winkler_distance)_