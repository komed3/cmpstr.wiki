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

### Jaro-Winkler Distance

The Jaro-Winkler similarity focuses on the number and order of common characters between two strings, with increased weight given to common prefixes. It’s particularly effective for name matching or deduplication tasks where slight differences at the end of strings can be tolerated.

To use it in CmpStr, set the metric to `jaroWinkler`.

_Wikipedia: [Jaro–Winkler distance](https://en.wikipedia.org/wiki/Jaro%E2%80%93Winkler_distance)_

### Dice-Sørensen Coefficient

The Dice coefficient compares the bigram (2-character substring) overlap between two strings. The formula emphasizes shared character sequences and is frequently used in information retrieval and string clustering scenarios.

To use it in CmpStr, set the metric to `dice`.

_Wikipedia: [Dice-Sørensen Coefficient](https://en.wikipedia.org/wiki/Dice-S%C3%B8rensen_coefficient)_

### Jaccard Index

The Jaccard index measures the size of the intersection divided by the union of two sets, typically sets of tokens, characters, or n-grams. This metric is widely used in duplicate detection, clustering algorithms, and even plagiarism detection.

To use it in CmpStr, set the metric to `jaccard`.

_Wikipedia: [Jaccard index](https://en.wikipedia.org/wiki/Jaccard_index)_

### Cosine Similarity

Cosine similarity treats strings as high-dimensional vectors (often based on n-gram frequency) and computes the cosine of the angle between them. It's particularly useful in natural language processing and document comparison tasks, as it accounts for length normalization.

To use it in CmpStr, set the metric to `cosine`.

**Options:**

- `delimiter` The character to split terms (default `space`).

_Wikipedia: [Cosine similarity](https://en.wikipedia.org/wiki/Cosine_similarity)_

### Hamming Distance

The Hamming distance measures the number of differing characters at corresponding positions between two strings of equal length. It's commonly used in error detection, digital transmission, and bitwise comparison.

To use it in CmpStr, set the metric to `hamming`. **Note:** strings must be of equal length.

**Options:**

- `pad` If the strings have different lengths, the shorter one is filled with these characters.

_Wikipedia: [Hamming distance](https://en.wikipedia.org/wiki/Hamming_distance)_

### Longest Common Subsequence (LCS)

The Longest Common Subsequence identifies the longest series of characters that appear left-to-right (but not necessarily contiguously) in both strings. It’s widely used in tools like diff, in version control systems, and in bioinformatics.

To use it in CmpStr, set the metric to `lcs`.

_Wikipedia: [Longest common subsequence](https://en.wikipedia.org/wiki/Longest_common_subsequence)_

### Needleman-Wunsch Algorithm

The Needleman-Wunsch algorithm is a dynamic programming method for global sequence alignment. Unlike Levenshtein, it considers gap penalties and scoring matrices, making it ideal for biological sequence alignment such as DNA or protein chains.

To use it in CmpStr, set the metric to `needlemanWunsch`.

**Options:**

- `match` Score if the sequences are identical (default `1`).
- `mismatch` Penalty when the characters are different (default `-1`).
- `gap` Penalty for a space inserting to align (default `-1`).

_Wikipedia: [Needleman–Wunsch algorithm](https://en.wikipedia.org/wiki/Needleman%E2%80%93Wunsch_algorithm)_

### Smith-Waterman Algorithm

The Smith-Waterman algorithm performs local alignment by identifying the most similar subsequence between two strings, rather than aligning the entire sequences. This makes it useful in bioinformatics when comparing conserved regions in genes or proteins.

To use it in CmpStr, set the metric to `smithWaterman`.

**Options:**

- `match` Score if the sequences are identical (default `2`).
- `mismatch` Penalty when the characters are different (default `-1`).
- `gap` Penalty for a space inserting to align (default `-2`).

_Wikipedia: [Smith–Waterman algorithm](https://en.wikipedia.org/wiki/Smith%E2%80%93Waterman_algorithm)_

### q-Gram Distance

The q-Gram distance calculates the number of shared substrings (q-grams) of fixed length `q`. It’s often used in approximate string matching and has advantages in performance for indexing-based searches.

To use it in CmpStr, set the metric to `qGram`.

**Options:**

- `q` Defines the length of the q-grams used by the algorithm (default `2`).

_Wikipedia: [n-gram](https://en.wikipedia.org/wiki/N-gram)_

## Further Reading

For details on how to register or extend custom metrics, see the [corresponding Wiki page](./Extending-CmpStr).

For advanced configuration options, refer to the [API reference](./API-Reference).