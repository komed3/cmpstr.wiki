Welcome to the official documentation for **CmpStr** – a modern, extensible, and highly abstracted TypeScript library for [advanced string comparison and similarity measurement](./Similarity-Metrics), [phonetic indexing](./Phonetic-Algorithms), [normalization and filtering](./Normalization-&-Filtering), as well as [basic text analysis](./Diff-&-Text-Analysis).

CmpStr is designed for both high-level application development and research, offering a [unified API](./API-Overview) for single, [batch and pairwise operations](./Batch-&-Pairwise-Operations). The library is [modular](./Extending-CmpStr), lightweight, and supports both synchronous and [asynchronous workflows](./Asynchronous-API).

## Introduction

This library offers a [unified interface](./API-Overview) for performing string similarity, distance measurement, and matching operations. It features a [pluggable metric system](./Similarity-Metrics) supporting a wide range of algorithms, including [Levenshtein](./Similarity-Metrics#levenshtein-distance), [Jaro-Winkler](./Similarity-Metrics#jaro-winkler-distance), [Cosine](./Similarity-Metrics#cosine-similarity), [Dice](./Similarity-Metrics#dice-sørensen-coefficient), [Hamming](./Similarity-Metrics#hamming-distance), [Longest Common Subsequence](./Similarity-Metrics#lcs) (LCS), and many more.

Built-in support for [phonetic algorithms](./Phonetic-Algorithms) such as [Cologne Phonetics](./Phonetic-Algorithms#cologne-phonetics), [Soundex](./Phonetic-Algorithms#soundex) and [Metaphone](./Phonetic-Algorithms#metaphone) is seamlessly integrated and comes with a flexible phonetic mapping registry. A highly configurable [normalization and filtering pipeline](./Normalization-&-Filtering) ensures consistent preprocessing across use cases.

The API supports [single, batch and pairwise comparisons](./Batch-&-Pairwise-Operations), delivering type-safe, detailed results for both precision and reliability. Thanks to extended functionality through phonetic search, indexing and comparison, applications can handle intelligent matching based on pronunciation.

In addition, the library includes a rich set of [text analysis utilities](./Diff-&-Text-Analysis), as well as an tool for unified diff generation and difference reporting.

Designed with modern development in mind, it provides full TypeScript type safety, extensibility, and an [asynchronous API](./Asynchronous-API), making it ideal for high-performance and scalable workloads.

## Why using CmpStr?

CmpStr is designed to provide robust string comparison capabilities while remaining highly modular and extensible. Whether you're building a name matcher, search engine, data cleaner, or NLP tool — it will adapt to your use case.

## Getting Started

Integrate CmpStr into your project — ready to go in just a few minutes. [Install the npm package](./Installation-&-Setup), import the CmpStr library and use all the functions offered by the API. CmpStr is available for [browser environments](./Installation-&-Setup#browser), supports both [ESM](./Installation-&-Setup#typescript--esm) and [CommonJS](./Installation-&-Setup#commonjs), and does not require any third-party packages.

Read the [guide to get started quickly](./Quick-Start) and learn how CmpStr can be used in different settings. Questions or problems? Visit the [FAQ](./FAQ) or [open an issue](https://github.com/komed3/cmpstr/issues). Find out what's changed with the latest release by checking out [the changelog](./Changelog).