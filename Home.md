Welcome to the official documentation of **CmpStr** — a modern, modular, and fully typed TypeScript library for advanced string comparison and similarity analysis. It combines [similarity metrics](./Similarity-Metrics), [phonetic indexing](./Phonetic-Algorithms), [normalization and filtering](./Normalization-&-Filtering), and [basic text analysis](./Diff-&-Text-Analysis) into a single, consistent API.

The library is designed for development and research environments and supports a wide range of comparison workflows, including [single, batch, and pairwise comparisons](./Comparison-Modes). CmpStr is lightweight, extensible, and available as both a [synchronous](./API-Reference) and an [asynchronous API](./Asynchronous-API).

Check out the [technical documentation](https://komed3.github.io/cmpstr) created with TypeDoc, which exposes all classes, methods and types.

## Introduction

CmpStr provides a [uniform interface](./API-Reference) for similarity calculations, distance measurements and comparison operations. Its [extensible metrics system](./Similarity-Metrics) includes well-known algorithms such as [Levenshtein](./Similarity-Metrics#levenshtein-distance), [Jaro-Winkler](./Similarity-Metrics#jaro-winkler-distance), [Cosine](./Similarity-Metrics#cosine-similarity), [Dice](./Similarity-Metrics#dice-sørensen-coefficient), [Hamming](./Similarity-Metrics#hamming-distance), and the [Longest Common Subsequence](./Similarity-Metrics#longest-common-subsequence-lcs) (LCS).

In addition to metric-based comparison, CmpStr supports multiple [phonetic algorithms](./Phonetic-Algorithms), including [Cologne Phonetics](./Phonetic-Algorithms#cologne-phonetics-cologne), [Soundex](./Phonetic-Algorithms#soundex-soundex), and [Metaphone](./Phonetic-Algorithms#metaphone-metaphone). A flexible registration and configuration system allows custom phonetic algorithms and [mappings](./Extending-CmpStr#adding-custom-phonetic-mappings) to be integrated seamlessly.

A configurable [normalization and filtering pipeline](./Normalization-&-Filtering) ensures consistent and reproducible input preprocessing. This enables reliable comparisons across heterogeneous data sources and text formats.

The API supports precise [single, batch, and pairwise comparison modes](./Comparison-Modes), with both raw and post-processed result formats. Phonetic search and comparison can be combined with metric-based approaches to identify pronunciation-based similarities.

CmpStr also includes tools for [text analysis and diffing](./Diff-&-Text-Analysis), such as word and sentence statistics, frequency analysis, readability metrics, and unified-diff style text comparison. While the diff tool is not intended to replace dedicated diff utilities, it provides a practical and lightweight solution for programmatic text comparison.

Designed for modern TypeScript projects, CmpStr offers full type safety, a modular architecture, and an optional asynchronous API for non-blocking and high-performance workflows.

## Why use CmpStr?

CmpStr enables flexible and precise string comparison across many domains. Typical use cases include search and ranking, duplicate detection, data cleansing, linguistic analysis, and similarity-based matching in structured or unstructured data.

## CLI Tool

CmpStr can also be used directly from the command line. The [CmpStr CLI](https://github.com/komed3/cmpstr-cli) exposes many core features of the library via the cmpstr command and is suitable for interactive use, scripting, and automated processing.

## First Steps

Getting started with CmpStr is straightforward: [install the npm package](./Installation-&-Setup), import the library, and begin comparing strings. CmpStr supports [browser environments](./Installation-&-Setup#browser) as well as [ESM](./Installation-&-Setup#typescript--esm) and [CommonJS](./Installation-&-Setup#commonjs), without relying on external runtime dependencies.

The [Quick Start guide](./Quick-Start) provides concise examples for common usage scenarios. For additional help, consult the [FAQ](./FAQ) or open an [issue on GitHub](https://github.com/komed3/cmpstr/issues) to report bugs, ask questions, or suggest improvements. Information about recent changes is available in the [Changelog](./Changelog).