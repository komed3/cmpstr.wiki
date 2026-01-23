Introduced in version 3.1, **CmpStr** provides built-in support for **structured data comparisons**. This allows arrays of arbitrary objects to be compared using one of their properties, while preserving full access to the original objects in the result set.

Structured data processing is implemented internally by the `StructuredData` utility class, exported by `cmpstr/root`. It acts as a thin orchestration layer between object extraction, string comparison, and result reconstruction.

This page explains how structured data comparisons are implemented internally, how results are normalized and rebuilt, and how this integrates with CmpStr’s comparison modes.

## Core Concept

Structured data processing in CmpStr follows a three-step pipeline:

1. **Extraction** – Convert object properties into plain string arrays
2. **Comparison** – Delegate string comparison to existing CmpStr batch functions
3. **Reconstruction** – Reattach original objects and metadata to results

At no point are comparison algorithms duplicated or modified. Structured data support is strictly an adapter layer on top of the existing comparison engine.