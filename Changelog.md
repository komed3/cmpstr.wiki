Here, all releases, updates, improvements and bug fixes during the lifecycle of the library are kept in a structured overview.

The change log serves as a historical reference, a guide for upgrades and helps users to understand what has changed, why it has changed and how to adapt to new versions.

## vers. 2.0

### :warning: [`2.0.3`](https://github.com/komed3/cmpstr/releases/tag/v2.0.3) – Apr 9, 2025

This minor release fixes issues related to the TypeScript declaration and reworks the listFilter method.

Changes & Fixes

- Minor fixes for TypeScript declaration
- Method `listFilter()` only returns active filter names for `activeOnly=true`.

Full Changelog: [`v2.0.2...v2.0.3`](https://github.com/komed3/cmpstr/compare/v2.0.2...v2.0.3)

### :x: [`2.0.2`](https://github.com/komed3/cmpstr/releases/tag/v2.0.2) – Apr 8, 2025

This release introduces several optimizations, new features and bug fixes to improve the performance, usability, and flexibility of the CmpStr package.

What’s New

- New public methods `getStr()`, `getAlgo()` and `getFlags()` added.
- Added `normalizeAsync()` to the asynchronous class.
- The `normalize()` and `normalizeAsync()` methods now support batch processing.

Changes & Fixes

- Global variables and critical methods are now private, avoiding manipulation.
- Improved performance for determining ready state and loading algorithms by global variables.
- Method `listAlgo()` only returns loaded algorithm names for `loadedOnly=true`.

Full Changelog: [`v2.0.1...v2.0.2`](https://github.com/komed3/cmpstr/compare/v2.0.1...v2.0.2)

### :x: [`2.0.1`](https://github.com/komed3/cmpstr/releases/tag/v2.0.1) – Apr 7, 2025

This minor release introduces TypeScript definitions for the CmpStr package, improving type safety and enhancing the developer experience. Developers using TypeScript or modern IDEs will now benefit from autocompletion, inline documentation, and compile-time error checking.

Full Changelog: [`v2.0.0...v2.0.1`](https://github.com/komed3/cmpstr/compare/v2.0.0...v2.0.1)

### :x: [`2.0.0`](https://github.com/komed3/cmpstr/releases/tag/v2.0.0) – Apr 7, 2025

The cmpstr package has been completely reworked to provide a more powerful, flexible, and user-friendly experience.

New Features:

- Added phonetic search with the soundex algorithm.
- Introduced CmpStrAsync for asynchronous workflows.
- Support for custom algorithms and normalization filters with priority and pause/resume functionality.
- Improved, user-friendly error handling.

Performance Improvements:

- Optimized normalization with caching and efficient flag handling.
- Lazy-loading of algorithms for reduced memory usage.

Enhanced Usability:

- Global flags for normalization.
- Centralized trivial checks for consistency.
- Comprehensive documentation with examples.
- Methods now accept a config object for optional parameters (e.g., `flags`, `threshold`, `options`).

Full Changelog: [`v1.0.3...v2.0.0`](https://github.com/komed3/cmpstr/compare/v1.0.3...v2.0.0)

## vers. 1.0

### :x: [`1.0.3`](https://github.com/komed3/cmpstr/releases/tag/v1.0.3) – Dec 27, 2023

**Patch notes:**

- Add `threshold` to specify the minimum required similarity

Full Changelog: [`v1.0.2...v1.0.3`](https://github.com/komed3/cmpstr/compare/v1.0.2...v1.0.3)

### :x: [`1.0.2`](https://github.com/komed3/cmpstr/releases/tag/v1.0.2) – Oct 23, 2023

**Patch notes:**

- add normalize options `i` and `s`
- minor fixes

Full Changelog: [`v1.0.1...v1.0.2`](https://github.com/komed3/cmpstr/compare/v1.0.1...v1.0.2)

### :x: [`1.0.1`](https://github.com/komed3/cmpstr/releases/tag/v1.0.1) – Oct 22, 2023

Initial release of the CmpStr library for calculating string similarity.