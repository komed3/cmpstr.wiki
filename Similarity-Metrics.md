This page provides an overview of all built-in string similarity and distance metrics supported by **CmpStr**. Each metric is implemented as an independent class inheriting from the abstract `Metric` base class, ensuring a [consistent API](./API-Reference) and uniform behavior across different comparison strategies.

All metrics can be selected by their identifier (for example `levenshtein`, `jaccard`, or `cosine`) either via the options object at instantiation time or dynamically using `.setMetric()`. Information on registering custom metrics can be found in the [Extending CmpStr](./Extending-CmpStr) section of the Wiki.

## How Metrics Work in CmpStr

At the core of CmpStr’s metric system is the `Metric` base class, which defines a common structure for all similarity and distance calculations. Each concrete metric implements a `compute()` method responsible for the actual comparison logic.

Regardless of the underlying algorithm, all metrics return a normalized similarity score in the range `0` (no similarity) to `1` (identical match). Distance-based algorithms are internally transformed to conform to this unified scale.

CmpStr supports multiple [comparison modes](./Comparison-Modes), including single, batch, and pairwise operations. Metrics can be combined with optional [normalization and filtering](./Normalization-&-Filtering) steps as well as [phonetic preprocessing](./Phonetic-Algorithms). Intermediate results are cached automatically to improve performance in repeated or large-scale comparisons.

## Built-In Metrics

### Levenshtein Distance

The Levenshtein distance measures the minimum number of single-character edits (insertions, deletions, or substitutions) required to transform one string into another. It is one of the most widely used edit distance algorithms and is well suited for fuzzy matching, spell checking, and approximate string comparison.

- Metric ID: `levenshtein`
- Wikipedia: _[Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance)_

### Damerau-Levenshtein Distance

The Damerau–Levenshtein distance extends the Levenshtein metric by treating adjacent character transpositions as a single edit operation. This makes it more robust for detecting common typing errors such as `"teh"` vs. `"the"`.

- Metric ID: `damerau`
- Wikipedia: _[Damerau–Levenshtein distance](https://en.wikipedia.org/wiki/Damerau%E2%80%93Levenshtein_distance)_

### Jaro-Winkler Distance

The Jaro–Winkler similarity metric evaluates the number and order of matching characters between two strings, giving additional weight to common prefixes. It is particularly effective for short strings such as personal names.

- Metric ID: `jaroWinkler`
- Wikipedia: _[Jaro–Winkler distance](https://en.wikipedia.org/wiki/Jaro%E2%80%93Winkler_distance)_

### Dice-Sørensen Coefficient

The Dice–Sørensen coefficient compares the overlap of character bigrams between two strings. It emphasizes shared sequences and is frequently used in information retrieval, clustering, and approximate matching tasks.

- Metric ID: `dice`
- Wikipedia: _[Dice-Sørensen Coefficient](https://en.wikipedia.org/wiki/Dice-S%C3%B8rensen_coefficient)_

### Jaccard Index

The Jaccard index computes the ratio between the intersection and the union of two sets, commonly derived from tokens, characters, or n-grams. It is widely used in duplicate detection, clustering, similarity analysis, and even plagiarism detection.

- Metric ID: `jaccard`
- Wikipedia: _[Jaccard index](https://en.wikipedia.org/wiki/Jaccard_index)_

### Cosine Similarity

Cosine similarity represents strings as high-dimensional vectors (typically based on token or n-gram frequencies) and calculates the cosine of the angle between them. This metric is especially useful for document-level comparisons and natural language processing tasks.

- Metric ID: `cosine`
- Wikipedia: _[Cosine similarity](https://en.wikipedia.org/wiki/Cosine_similarity)_

**Options:**

- `delimiter` The character to split terms (default: `space`).

### Hamming Distance

The Hamming distance counts the number of positions at which corresponding characters differ. It is defined only for strings of equal length and is commonly used in error detection and low-level comparison scenarios.

- Metric ID: `hamming`
- Note: Strings must be of equal length
- Wikipedia: _[Hamming distance](https://en.wikipedia.org/wiki/Hamming_distance)_

**Options:**

- `pad` Character used to pad the shorter string if lengths differ

### Longest Common Subsequence (LCS)

The Longest Common Subsequence algorithm identifies the longest sequence of characters that appears in both strings in the same order, but not necessarily contiguously. It forms the basis of many diff tools and comparison utilities.

- Metric ID: `lcs`
- Wikipedia: _[Longest common subsequence](https://en.wikipedia.org/wiki/Longest_common_subsequence)_

### Needleman-Wunsch Algorithm

The Needleman–Wunsch algorithm performs global sequence alignment using dynamic programming. By applying match scores and gap penalties, it is well suited for biological sequence comparison such as DNA or protein alignment.

- Metric ID: `needlemanWunsch`
- Wikipedia: _[Needleman–Wunsch algorithm](https://en.wikipedia.org/wiki/Needleman%E2%80%93Wunsch_algorithm)_

**Options:**

- `match` Score for matching characters (default: `1`)
- `mismatch` Penalty for non-matching characters (default: `-1`).
- `gap` Penalty for gap insertion (default: `-1`).

### Smith-Waterman Algorithm

The Smith–Waterman algorithm performs local sequence alignment by identifying the most similar subsections between two strings. This makes it especially useful for detecting conserved regions within longer sequences.

- Metric ID: `smithWaterman`
- Wikipedia: _[Smith–Waterman algorithm](https://en.wikipedia.org/wiki/Smith%E2%80%93Waterman_algorithm)_

**Options:**

- `match` Score for matching characters (default: `2`).
- `mismatch` Penalty for non-matching characters (default: `-1`).
- `gap` Penalty for gap insertion (default: `-2`).

### q-Gram Distance

The q-gram distance measures similarity based on overlapping substrings of fixed length q. It is commonly used in approximate string matching and indexing-based search systems due to its favorable performance characteristics.

- Metric ID: `qGram`
- Wikipedia: _[n-gram](https://en.wikipedia.org/wiki/N-gram)_

**Options:**

- `q` Length of each q-gram (default: `2`).

## Further Reading

To learn how to register or implement custom metrics, see [Extending CmpStr](./Extending-CmpStr).

For advanced configuration and option handling, refer to the [API reference](./API-Reference).