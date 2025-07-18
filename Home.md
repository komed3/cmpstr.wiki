Welcome to the official documentation of **CmpStr** — a modern, modular and abstracted TypeScript library for [advanced string matching and similarity calculations](./Similarity-Metrics), [phonetic indexing](./Phonetic-Algorithms), [normalization and filtering](./Normalization-&-Filtering) and [basic text analysis](./Diff-&-Text-Analysis).

CmpStr targets applications for development and research environments and offers a centralized [API](./API-Reference) for [single, batch and pairwise comparisons](./Comparison-Modes). The library is lightweight, [extensible](./Extending-CmpStr) and supports both synchronous and [asynchronous processes](./Asynchronous-API).

## Introduction

CmpStr provides a [uniform interface](./API-Reference) for similarity calculations, distance measurements and comparison operations. The [extensible metrics system](./Similarity-Metrics) includes numerous methods such as [Levenshtein](./Similarity-Metrics#levenshtein-distance), [Jaro-Winkler](./Similarity-Metrics#jaro-winkler-distance), [Cosine](./Similarity-Metrics#cosine-similarity), [Dice](./Similarity-Metrics#dice-sørensen-coefficient), [Hamming](./Similarity-Metrics#hamming-distance) or the [Longest Common Subsequence](./Similarity-Metrics#longest-common-subsequence-lcs) (LCS).

It also supports a range of [phonetic methods](./Phonetic-Algorithms) such as [Cologne Phonetics](./Phonetic-Algorithms#cologne-phonetics), [Soundex](./Phonetic-Algorithms#soundex) and [Metaphone](./Phonetic-Algorithms#metaphone). A customizable registration structure facilitates the management of phonetic mappings. A flexible [normalization and filtering pipeline](./Normalization-&-Filtering) ensures consistent pre-processing steps.

The API allows precise [single, batch and pair comparisons](./Operation-Modes) with post-processed or raw outputs for various use cases. Phonetic searching and matching can also be used to recognize voice-based similarities.

Furthermore, various [tools for text analysis](./Diff-&-Text-Analysis) allow for easy analysis, e.g. number of words, average sentence length, readability index, word histogram and much more. The diff tool included in the package cannot replace Diffutils or similar software, but offers a quick and mostly sufficient look on diffs between two texts using the well-known unified diff layout.

CmpStr is designed for modern development requirements and offers complete TypeScript typing, extensibility and an [asynchronous API](./Asynchronous-API) for high-performance workflows.

## Why use CmpStr?

CmpStr provides flexible and precise string comparisons and can be integrated into a wide range of contexts – whether for searching, detecting duplicates, data cleansing or language-related processing.

## CLI Tool

Try out or use CmpStr on the terminal. Install the [CLI version](https://github.com/komed3/cmpstr-cli) and use many features of CmpStr directly on the console via the cmpstr command. Many options and parameters also make the command suitable for scripts and automatic processing.

## First Steps

Integrating the library into your project is straightforward: [Install the npm package](./installation-&-setup), import CmpStr and use the provided functions. The package supports [browser environments](./Installation-&-Setup#browser) as well as [ESM](./Installation-&-Setup#typescript--esm) and [CommonJS](./Installation-&-Setup#commonjs) without relying on external dependencies.

The [quick start guide](./Quick-Start) shows how the library can be used in various scenarios. If you have any questions, the [FAQ](./FAQ) will help, or open an [Issue on GitHub](https://github.com/komed3/cmpstr/issues) if you encounter bugs, problems or just have a nice idea to implement into CmpStr. Information about the latest updates can be found in the [Changelog](./Changelog).