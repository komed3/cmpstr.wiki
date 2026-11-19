Here, all releases, updates, improvements and bug fixes during the lifecycle of the library are kept in a structured overview.

The change log serves as a historical reference, a guide for upgrades and helps users to understand what has changed, why it has changed and how to adapt to new versions.

## vers. 3.0

### ✅ [`3.4.1`](https://github.com/komed3/cmpstr/releases/tag/v3.4.1) – Nov 19, 2026

This patch release focuses on fixing several issues in CmpStr's phonetic algorithms and options handling. It corrects Soundex behavior and prevents unintended mutations of both default and instance configuration when applying per-call options.

**Changes & Fixes**

- **Fix:** Corrected Soundex output length ([#187](https://github.com/komed3/cmpstr/pull/187))
- **Fix:** Corrected Soundex handling of H and W ([#188](https://github.com/komed3/cmpstr/pull/188))
- **Fix:** Prevented mutation of static default options ([#189](https://github.com/komed3/cmpstr/pull/189))
- **Fix:** Prevented per-call options from mutating instance configuration ([#191](https://github.com/komed3/cmpstr/pull/191))
- **Dependencies:** Updated development dependencies

Full Changelog: [`v3.4.0...v3.4.1`](https://github.com/komed3/cmpstr/compare/v3.4.0...v3.4.1)

### ⚠️ [`3.4.0`](https://github.com/komed3/cmpstr/releases/tag/v3.4.0) – Sep 15, 2026

One of the **final major updates for CmpStr v3** addresses the RingPool fix discussed in [#152](https://github.com/komed3/cmpstr/issues/152) and [#153](https://github.com/komed3/cmpstr/pull/153), preventing incorrect reuse of pool buffers. In addition, a comprehensive code rework was carried out to modernize CmpStr, improve its internal structure, and resolve various minor issues.

**Changes & Fixes**

- **Fix:** RingPool populating the pool with the same buffer by @nadalaba ([#153](https://github.com/komed3/cmpstr/pull/153))
- **Code rework:** Modernized and cleaned up the codebase with various minor improvements and fixes by @komed3 ([#156](https://github.com/komed3/cmpstr/pull/156))
- **Exports:** Built-in similarity metrics and phonetic algorithms are now available directly from the cmpstr root export
- **Dependencies:** Updated development dependencies

**Looking Ahead to CmpStr v4**

The development of **CmpStr v4** is planned for late 2026 and 2027 and will bring a number of substantial changes to the library. `DiffChecker` and `TextAnalyzer` are planned to be removed from CmpStr to further sharpen its focus on string comparison and similarity. They may eventually continue as separate npm packages. The new major version will also introduce a more pipeline-oriented architecture, providing greater control and a more explicit flow of operations.

Performance will remain a major focus, with further improvements to both execution time and memory usage. CmpStr v4 will also take the opportunity to provide stronger and more precise TypeScript types, alongside various architectural and API improvements. As a major version, CmpStr v4 will contain significant **breaking changes** and is intended as a cleaner, more focused and more modern foundation for the future development of the library.


Full Changelog: [`v3.3.0...v3.4.0`](https://github.com/komed3/cmpstr/compare/v3.3.0...v3.4.0)

### ❌ [`3.3.0`](https://github.com/komed3/cmpstr/releases/tag/v3.3.0) – Mar 18, 2026

The CmpStr 3.3 quality update focuses on **performance improvements** and **internal refinements**. This includes new **bundle exports** and added **validation for options**. Internal stress tests show a **performance boost** of 10%+ thanks to improved filter and normalization pipelines, the redesigned hash table, and faster pooling.

**What’s New**

- Validator for CmpStr options in class `OptionsValidator` implemented ([#100](https://github.com/komed3/cmpstr/pull/100))
- New exports `cmpstr/bundle` and `cmpstr/bundle/min` added to `package.json`
- `ErrorCode` enum added
- New `RingPool` type `arr[]` added

**Changes & Fixes**

- Overall performance improvements and bug fixes ([#101](https://github.com/komed3/cmpstr/pull/101))
- `DeepMerge` utility rewritten to static class methods
- `CmpStr.matrix()` and `CmpStrAsync.matrix()` computation optimized
  **Note:** Methods now only work with symmetric metrics!
- Bug fix in `Metric` and `Phonetic` classes: cache key handling fixed when `false` is returned
- Bug fix in `Phonetic.applyRules()`: rule for string end now evaluated correctly
- `Errors` utility revised: improved error chaining and renamed methods
- Improved pipelines for `Filter` and `Normalizer`
- Pointer calculation fixed in `Pool.acquire()`
- Type definition fix in `createFromRegistry` function
- Improved performance in `StructuredData` class

**Announcement**

The `TextAnalyzer` and `DiffChecker` utilities will be **moved to separate packages** with the next update in order to streamline the CmpStr code. Stay tuned for the upcoming release of **CmpStr 4.0**, which will feature a complete redesign of the library.

Full Changelog: [`v3.2.2...v3.3.0`](https://github.com/komed3/cmpstr/compare/v3.2.2...v3.3.0)

### ❌ [`3.2.2`](https://github.com/komed3/cmpstr/releases/tag/v3.2.2) – Mar 11, 2026

New patch provides **revised error handling to consistently capture errors** across the project. Additional critical code locations have been wrapped for error logging. **Sourcemap files are no longer generated** to reduce build time and size. If you still require them, please [report here](https://github.com/komed3/cmpstr/issues).

**What’s New**

- New, consistent error handling using built-in utility ([#99](https://github.com/komed3/cmpstr/pull/99))
- Error handling added to critical parts of the code

**Changes & Fixes**

- Build no longer provides source map files to reduce bundle size
- Build times improved significantly
- Upgraded dev dependencies to their latest versions

**Known ToDo’s**

- Supported input validation for CmpStr settings

Full Changelog: [`v3.2.1...v3.2.2`](https://github.com/komed3/cmpstr/compare/v3.2.1...v3.2.2)

### ❌ [`3.2.1`](https://github.com/komed3/cmpstr/releases/tag/v3.2.1) – Jan 30, 2026

This small patch covers just a **few fixes** following the major v3.2 update. Notable change includes the **deployment of [technical documentation](https://komed3.github.io/cmpstr)** for all classes, methods, functions, and types, providing developers with deep insight into the architecture of CmpStr.

**What’s New**
- Technical documentation, generated via Typedoc, deployed on GitHub pages
- New `FilterHook` type introduced as a literal union with autocompletion of internally defined hooks
- New method `Filter.clearPipeline()` added

**Changes & Fixes**
- Type fix: `StructuredDataResult.key` corrected from `string | number | symbol` to `keyof T`
- Dev dependencies updated to latest versions

**Known ToDo’s**
- Entirely revised error handling to provide more precise error messages

Full Changelog: [`v3.2.0...v3.2.1`](https://github.com/komed3/cmpstr/compare/v3.2.0...v3.2.1)

### ❌ [`3.2.0`](https://github.com/komed3/cmpstr/releases/tag/v3.2.0) – Jan 22, 2026

This release focuses on a **comprehensive internal overhaul** with a **strong emphasis on performance, correctness, and long-term maintainability**. While the public API changes are deliberately minimal, large parts of the **internal architecture were refined**, resulting in **faster execution, improved caching behavior, better memory safety**, and more predictable results across synchronous and asynchronous workflows.

---

**What’s New**

*Public API:*

* Added `Filter.has()` to check for the existence of registered filters per hook
* Introduced unified return type aliases for comparison operations:
  * `ResultLike`, `BatchResultLike`
  * `StructuredResultLike`
* Renamed `TextAnalyzer.getUnicodeStats()` to `TextAnalyzer.getUnicodeCodepoints()`
* Added new `TextAnalyzer` metrics:
  * `getAvgSyllablesPerWord()`
  * `getMedianSyllablesPerWord()`

*Root / Advanced Access:*

* Exposed `Hasher.fastFNV1a()` for high-performance hashing use cases

---

**Changes & Fixes**

*Performance & Memory:*

* Eliminated potential memory leaks by guarding pool allocations with `try / finally`
* Replaced `Uint16Array` with `Int32Array` to correctly handle negative values
* Improved performance through static `RegExp` construction
* Optimized score-based metrics (Needleman–Wunsch, Smith–Waterman) using `Int32Array`
* Reduced local allocations in hash generators for faster execution
* Added optional LRU support to hash tables and fixed overflow detection
* Replaced modulo operations with bit masking for pool pointer arithmetic

*Caching & Correctness:*

* Fixed incorrect cache hits for metrics and phonetic algorithms with differing options
* Added missing cache layer in async phonetic index computation
* Performed input swapping (shorter string first) for symmetric metrics before cache lookup
* Fixed incorrect handling of the phonetic `middle` rule
* Normalizer now uses canonicalized flags to improve cache efficiency

*Internal Architecture:*

* Filters now use per-hook `Map` instances for faster lookup
* Filters precompute execution pipelines per hook to reduce runtime overhead
* DeepMerge utility optimized via linear traversal and path caching
* Pool implementation fixed pointer positioning and improved utilization
* Profiler now selects predefined timing and memory functions based on the detected runtime environment
* Registry and profiler services are now frozen via `Object.freeze()`

*TextAnalyzer Improvements:*

* Significant performance gains through caching
* Improved handling of special characters and Unicode edge cases

*Type System & Documentation:*

* Refined TypeScript types across the codebase
* Updated inline documentation to reflect the new internal structure

---

**Tooling, CI & Project Maintenance**

* Full codebase refactor (`+2,600` / `-2,400` lines changed)
* Performance-focused pull request: **[vers. 3.2 / performance enhancement](https://github.com/komed3/cmpstr/pull/83)**
* All CI checks and internal test suites passed
* TypeScript configuration migrated to `NodeNext`
* Expanded and improved linting rules
* Development dependencies updated to their latest versions
* Test coverage expanded to 70 tests, including edge cases
* Added dedicated stress test suite
* Documentation updates:
  * Revised `README.md`
  * Added `SECURITY.md`
  * Added `CONTRIBUTING.md`

---

**CmpStr v3.2.0** is a performance- and quality-driven release that strengthens the foundation of the library while keeping the public API stable. It prepares the project for future feature work without compromising determinism or reliability.


Full Changelog: [`v3.1.1...v3.2.0`](https://github.com/komed3/cmpstr/compare/v3.1.1...v3.2.0)

### ❌ [`3.1.1`](https://github.com/komed3/cmpstr/releases/tag/v3.1.1) – Jan 19, 2026

This patch addresses handling of duplicate key values within structured data, e.g.:

```json
[ { "id": 631, "name": "John" }, { "id": 2141, "name": "Peter" }, { "id": 3419, "name": "John" } ]
```

Now they're mapped internally and put together just like the original after processing.

**Changes & Fixes**

- Handling duplicate values within structured data
- Using [package-verify](https://npmjs.com/package-verify) to check valid tarball contents
- Minor performance tweaks in `Hasher` and `Pool`

Full Changelog: [`v3.1.0...v3.1.1`](https://github.com/komed3/cmpstr/compare/v3.1.0...v3.1.1)

### ❌ [`3.1.0`](https://github.com/komed3/cmpstr/releases/tag/v3.1.0) – Jan 17, 2026

**Version 3.1** marks the **first big update for CmpStr** since its major code overhaul. In addition to several bug fixes and minor adjustments, the most notable new feature adds **support for structured data** while performing similarity search.

The **API has been expanded** with corresponding methods, both synchronously and asynchronously, now offering simplified handling of passed array objects.

**Please note:** This feature is new and hasn't been tested yet.

**What’s New**

- Dealing with structured data ([#82](https://github.com/komed3/cmpstr/pull/82))

**Changes & Fixes**

- Return types for API methods now default to `any` for easier handling
- Added new Pool type `string[]`
- TypeScript types revised and adapted
- Root export for browser bundles (includes all important classes)
- Dev dependencies updated to their latest versions
- Workflow files updated, Node.js version set to 24.x.
- Use OIDC for secure publishing

Full Changelog: [`v3.0.4...v3.1.0`](https://github.com/komed3/cmpstr/compare/v3.0.4...v3.1.0)

### ❌ [`3.0.4`](https://github.com/komed3/cmpstr/releases/tag/v3.0.4) – Sep 15, 2025

The patch provides access to essential classes, methods, and utilities using the specific `cmpstr/root` entry point. This allows third-party developers to effortlessly enhance CmpStr with supplementary metrics and phonetics while ensuring type consistency. Additionally, the deprecated module resolution `node` has been updated to `node16`, exports and rollup definitions have been improved, and the package size has been considerably minimized through optimized and cleaned-up builds.

**Changes & Fixes**

- Developer entry point for accessing classes, methods and utilities added
- Cleaned up builds with smaller package size
- Deprecated module resolution `node` replaced with `node16`
- Export order and minor rollup fixes

Full Changelog: [`v3.0.3...v3.0.4`](https://github.com/komed3/cmpstr/compare/v3.0.3...v3.0.4)

### ❌ [`3.0.3`](https://github.com/komed3/cmpstr/releases/tag/v3.0.3) – Aug 13, 2025

This minor release introduces a new **fail-safe mode** for handling **empty inputs**. To utilize this feature, set `safeEmpty: true`, which will return `[]` in cases where one or both inputs might be empty. When `safeEmpty` is enabled, empty input arrays or strings will yield an empty array rather than generating an error. The default behavior remains unchanged.

**Changes & Fixes**

- Fail safe mode for empty inputs added
- Minor fixes and dependency updates

Full Changelog: [`v3.0.2...v3.0.3`](https://github.com/komed3/cmpstr/compare/v3.0.2...v3.0.3)

### ❌ [`3.0.2`](https://github.com/komed3/cmpstr/releases/tag/v3.0.2) – Jul 20, 2025

This update is expected to make CJS/EMS and TypeScript type declarations more stable for development environment. In addition to minor fixes and updated dependencies, version 3.0.2 implements Caverphone as an additional phonetic algorithm. To improve phonetic handling, mappings receive additional instructions and patterns (using regular syntax), as well as improved, hierarchical loading of options.

**Changes & Fixes**

- Hierarchical loading of phonetic options improved
- Phonetic mappings can now define additional options
- Introduce patterns to phonetic mapping
- Caverphone phonetic algorithm added
- `dist/ems` file extention fixed
- `package.json` fixed for module/type usage
- Minor fixes and dependency updates

Full Changelog: [`v3.0.1...v3.0.2`](https://github.com/komed3/cmpstr/compare/v3.0.1...v3.0.2)

### ❌ [`3.0.1`](https://github.com/komed3/cmpstr/releases/tag/v3.0.1) – Jun 14, 2025

This patch fixes issues with CommonJS and cleans up `package.json` to remove duplicate entries for `main`, `types` and `module`. CmpStr now requires Node.js version 18 or later.

Changes & Fixes

- Remove duplicate package.json entry by [@lamualfa](https://github.com/lamualfa) in [#6](https://github.com/komed3/cmpstr/pull/6)
- CmpStr now requires Node.js version 18 or later

Full Changelog: [`v3.0.0...v3.0.1`](https://github.com/komed3/cmpstr/compare/v3.0.0...v3.0.1)

### ❌ [`3.0.0`](https://github.com/komed3/cmpstr/releases/tag/v3.0.0) – Jun 12, 2025

**Version 3.0** marks a complete architectural overhaul of the CmpStr package and initiates its final and stable development phase. This release introduces a **fully rewritten, object-oriented codebase**, now developed entirely in **TypeScript**. The transition enables strict type safety across all components and significantly improves integration in modern development environments, particularly when used with type-aware IDEs.

> [!WARNING]
> **Breaking Change Notice:** This release introduces a fully redesigned API. All method names, return types, and usage patterns have been revised. You must update your integration code completely to remain compatible with CmpStr v3.0.
> 
> No backward compatibility with earlier versions is provided. Please consult the [documentation](https://github.com/komed3/cmpstr/wiki) before upgrading.

**Highlights and Technical Improvements**

- Fully object-oriented design for clean, modular architecture.
- Modern TypeScript foundation, enabling strong typings, future-proof syntax, and enhanced IDE support.
- More than ten built-in string similarity metrics, including Levenshtein, Jaro-Winkler, Sørensen-Dice, Cosine, and others.
- Phonetic algorithms (e.g., Soundex, Metaphone) are now modularized and act as optional preprocessing layers.
- Flexible metric registry and normalization pipeline, fully configurable and extensible.
- Efficient internal caching via optimized hash maps (e.g., for normalized strings and repeated metric calls).
- Diff module included: offers a structured diff view for comparing string differences.
- Text analysis module for lightweight introspection and profiling of string inputs.
- Optimized for speed and memory efficiency, with zero external runtime dependencies.
- Flat and minimal installation – a single package, ready to use without additional configuration.

**API Modernization**

All core functionalities are now provided via a streamlined and consistent API, available in both synchronous and asynchronous variants. Features include:

- Fine-grained control over normalization, phonetic preprocessing, and metric scoring.
- Full batch, pairwise, and matrix-based comparisons.
- Threshold-based filtering and top-N matching operations.
- Static utilities for filter, metric, and phonetic registry management.
- Strong separation of concerns between data processing and metric computation.

Version `3.0.x` is stable, maintainable, and designed for long-term use in both small-scale applications and large-scale text analytics pipelines. While this version requires a significant migration from previous releases, it lays the groundwork for a reliable and efficient string comparison framework suitable for modern development needs.

Please refer to the [quick start guide](./Quick-Start) and [API reference](./API-Reference) for more details.

Full Changelog: [`v2.0.3...v3.0.0`](https://github.com/komed3/cmpstr/compare/v2.0.3...v3.0.0)

## vers. 2.0

### ❌ [`2.0.3`](https://github.com/komed3/cmpstr/releases/tag/v2.0.3) – Apr 9, 2025

This minor release fixes issues related to the TypeScript declaration and reworks the listFilter method.

Changes & Fixes

- Minor fixes for TypeScript declaration
- Method `listFilter()` only returns active filter names for `activeOnly=true`.

Full Changelog: [`v2.0.2...v2.0.3`](https://github.com/komed3/cmpstr/compare/v2.0.2...v2.0.3)

### ❌ [`2.0.2`](https://github.com/komed3/cmpstr/releases/tag/v2.0.2) – Apr 8, 2025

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

### ❌ [`2.0.1`](https://github.com/komed3/cmpstr/releases/tag/v2.0.1) – Apr 7, 2025

This minor release introduces TypeScript definitions for the CmpStr package, improving type safety and enhancing the developer experience. Developers using TypeScript or modern IDEs will now benefit from autocompletion, inline documentation, and compile-time error checking.

Full Changelog: [`v2.0.0...v2.0.1`](https://github.com/komed3/cmpstr/compare/v2.0.0...v2.0.1)

### ❌ [`2.0.0`](https://github.com/komed3/cmpstr/releases/tag/v2.0.0) – Apr 7, 2025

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

### ❌ [`1.0.3`](https://github.com/komed3/cmpstr/releases/tag/v1.0.3) – Dec 27, 2023

**Patch notes:**

- Add `threshold` to specify the minimum required similarity

Full Changelog: [`v1.0.2...v1.0.3`](https://github.com/komed3/cmpstr/compare/v1.0.2...v1.0.3)

### ❌ [`1.0.2`](https://github.com/komed3/cmpstr/releases/tag/v1.0.2) – Oct 23, 2023

**Patch notes:**

- add normalize options `i` and `s`
- minor fixes

Full Changelog: [`v1.0.1...v1.0.2`](https://github.com/komed3/cmpstr/compare/v1.0.1...v1.0.2)

### ❌ [`1.0.1`](https://github.com/komed3/cmpstr/releases/tag/v1.0.1) – Oct 22, 2023

Initial release of the CmpStr library for calculating string similarity.