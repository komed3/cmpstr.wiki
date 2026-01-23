Introduced in version 3.1, **CmpStr** provides built-in support for **structured data comparisons**. This allows arrays of arbitrary objects to be compared using one of their properties, while preserving full access to the original objects in the result set.

Structured data processing is implemented internally by the `StructuredData` utility class, exported by `cmpstr/root`. It acts as a thin orchestration layer between object extraction, string comparison, and result reconstruction.

This page explains how structured data comparisons are implemented internally, how results are normalized and rebuilt, and how this integrates with CmpStr’s comparison modes.

## Core Concept

Structured data processing in CmpStr follows a three-step pipeline:

1. **Extraction** – Convert object properties into plain string arrays
2. **Comparison** – Delegate string comparison to existing CmpStr batch functions
3. **Reconstruction** – Reattach original objects and metadata to results

At no point are comparison algorithms duplicated or modified.  
Structured data support is strictly an adapter layer on top of the existing comparison engine.

## `StructuredData` Factory

Internally, structured processing is handled by the generic class:

```ts
StructuredData<T, R>
```

Instances are created via the factory method:

```ts
StructuredData.create( data, key )
```

Where:

- `data` is an array of arbitrary objects
- `key` is the property used for string extraction and comparison
- `T` represents the object type
- `R` represents the raw metric result type (if exposed)

The instance stores **only references** to the original data and key.  
No preprocessing or copying is performed at construction time.

## Property Extraction

Before any comparison takes place, object properties are extracted into string arrays.

**Extraction Rules:**

- Values are read using the configured property key
- Strings are passed through unchanged
- Non-string values are coerced via `String( value )`
- `null` and `undefined` are converted to empty strings

Extraction is implemented via:

- `extract()` for the primary dataset
- `extractFrom()` for secondary or foreign datasets

To reduce allocation overhead, extracted arrays are obtained from a shared array pool and released immediately after use.