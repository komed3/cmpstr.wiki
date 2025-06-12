Here, all releases, updates, improvements and bug fixes during the lifecycle of the library are kept in a structured overview.

The change log serves as a historical reference, a guide for upgrades and helps users to understand what has changed, why it has changed and how to adapt to new versions.

## vers. 2.0

### [`2.0.0`](https://github.com/komed3/cmpstr/releases/tag/v2.0.0) – Apr 7, 2025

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

## vers. 1.0

### [`1.0.3`](https://github.com/komed3/cmpstr/releases/tag/v1.0.3) – Dec 27, 2023

**Patch notes:**

- Add `threshold` to specify the minimum required similarity

Full Changelog: [`v1.0.2...v1.0.3`](https://github.com/komed3/cmpstr/compare/v1.0.2...v1.0.3)

### [`1.0.2`](https://github.com/komed3/cmpstr/releases/tag/v1.0.2) – Oct 23, 2023

**Patch notes:**

- add normalize options `i` and `s`
- minor fixes

Full Changelog: [`v1.0.1...v1.0.2`](https://github.com/komed3/cmpstr/compare/v1.0.1...v1.0.2)

### [`1.0.1`](https://github.com/komed3/cmpstr/releases/tag/v1.0.1) – Oct 22, 2023

Initial release.