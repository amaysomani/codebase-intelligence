# Structural Analysis Architecture

**Project:** Codebase Intelligence  
**Document version:** 1.0  
**Status:** Design proposal — implementation not started

## 1. Purpose

Structural analysis converts the source snapshot produced by repository ingestion into searchable, revision-specific information about files, symbols, and relationships.

The initial deep-analysis languages are Python and TypeScript. Other files can still be detected and listed, but are not structurally analysed in the MVP.

## 2. Responsibilities and boundaries

Structural analysis starts only after ingestion has produced a validated file manifest.

It is responsible for:
- selecting supported source files;
- parsing source text without executing it;
- extracting symbols and source locations;
- extracting imports and exports;
- resolving relationships where static information is sufficient;
- recording parse limitations and analysis status.

It is not responsible for:
- executing repository code;
- guaranteeing runtime dependency discovery;
- inferring every dynamic call or runtime behaviour;
- generating natural-language explanations (a later retrieval/AI layer does that).

## 3. Parsing approach

Use Tree-sitter grammars for Python and TypeScript behind a common parser interface.

A language-specific adapter translates parser output into a shared internal representation. This keeps downstream indexing independent of language-specific syntax.

Conceptually:

```text
Ingested source files
        |
        v
Language detection
        |
        v
Python adapter / TypeScript adapter
        |
        v
Tree-sitter syntax tree
        |
        v
Common symbol + relationship representation
        |
        v
Structural index
```

A syntax tree is a structured representation of the code's grammatical parts. Tree-sitter can also recover useful structure from files with syntax errors, but those results must be marked as partial rather than treated as fully reliable.

## 4. Initial extraction scope

### Python

Extract, where present:
- module;
- class definitions;
- function and asynchronous function definitions;
- methods (functions nested in classes);
- import and from-import statements;
- source locations and relevant names.

### TypeScript

Extract, where present:
- module/file;
- class, interface, type alias and enum declarations;
- function declarations and methods;
- variable declarations where they define useful top-level symbols;
- import and export declarations;
- source locations and relevant names.

The exact syntax-node mapping belongs in each language adapter and should be covered by representative tests.

## 5. Common symbol model

Each extracted symbol should use a shared schema:

| Field | Meaning |
|---|---|
| repository_id | Repository that owns the symbol |
| commit_sha | Exact source revision |
| file_path | Normalised path of the source file |
| symbol_id | Deterministic identifier within the indexed revision |
| name | Declared name |
| qualified_name | Name including its enclosing module/class where available |
| kind | module, class, function, method, interface, type, enum, variable, etc. |
| language | python or typescript |
| start_line / end_line | 1-based source line range |
| start_byte / end_byte | Source byte range |
| visibility | public, private, or unknown where inferable |
| parse_status | complete or partial |

The deterministic identifier should be derived from revision identity and declaration identity/location. It is not promised to remain stable across arbitrary code edits; the commit SHA is part of its scope.

## 6. Relationship model

Represent relationships as directed edges between indexed entities.

Initial relationship types:

- **CONTAINS:** a module contains a class/function, or a class contains a method.
- **IMPORTS:** a file/module imports another module or symbol.
- **EXPORTS:** a module exposes a symbol through an export declaration or recognised public module convention.

Each edge should include:
- repository_id and commit_sha;
- source entity reference;
- target entity reference, if resolved;
- relationship type;
- source file and line location;
- resolution status (resolved, unresolved, or external).

For unresolved imports, preserve the original import text/module path. Do not fabricate a target symbol.

Function-call relationships may be added later as best-effort static information. They are excluded from the first structural-index contract because dynamic dispatch, reflection, aliases and runtime behaviour make complete resolution unreliable.

## 7. Import resolution

Import extraction and import resolution are separate operations.

1. **Extraction:** read the import statement and preserve its source location and original module specifier.
2. **Resolution:** attempt to map that specifier to a file or symbol in the same repository revision using language-specific rules.
3. **Classification:** mark it as internal, external, or unresolved.

Resolution must be conservative. If the system cannot establish a target confidently, it records an unresolved edge rather than guessing.

Python relative imports and TypeScript path aliases require language/configuration-aware handling. The MVP should support common straightforward cases first and explicitly report unsupported or ambiguous cases.

## 8. Storage proposal

Add two logical collections to the existing ingestion data model:

### repository_symbols
Stores one record per extracted symbol, scoped to a repository revision.

Recommended uniqueness: repository_id + commit_sha + symbol_id.

Useful indexes:
- repository_id + commit_sha + file_path;
- repository_id + commit_sha + name;
- repository_id + commit_sha + qualified_name.

### repository_relationships
Stores directed relationships between files/modules/symbols.

Recommended uniqueness: repository_id + commit_sha + source reference + target reference (or unresolved target key) + relationship type + source location.

Useful indexes:
- repository_id + commit_sha + source reference;
- repository_id + commit_sha + target reference;
- repository_id + commit_sha + relationship type.

These are logical schemas. Exact MongoDB BSON types, reference encoding, and index definitions will be finalised during implementation design.

## 9. Parse and analysis outcomes

Track analysis at file level:
- COMPLETED: parsed and extracted successfully;
- PARTIAL: useful structure extracted, but syntax errors or unsupported constructs were encountered;
- FAILED: the file could not be analysed;
- SKIPPED: unsupported language or excluded by policy.

Store safe diagnostic metadata such as parser error ranges and reason codes. Avoid storing entire source snippets in error logs.

A repository-level analysis summary should include counts by language and outcome, plus symbol and relationship totals.

## 10. Known limitations

- Static analysis cannot reliably determine all runtime behaviour.
- Dynamic imports, reflection, monkey-patching, generated code and runtime plugin loading may not be resolved.
- Import resolution can be ambiguous without project configuration.
- Syntax errors can produce partial trees and incomplete symbol extraction.
- TypeScript path aliases and Python package conventions need explicit support.
- The initial language set is deliberately limited to Python and TypeScript.

The UI and AI layer must communicate uncertainty and avoid presenting unresolved relationships as facts.

## 11. Representative acceptance tests

Before implementation is considered complete, test at least:
- Python module with functions, classes, methods and imports;
- Python relative import and unresolved external import;
- TypeScript module with functions, classes, interfaces, types and imports/exports;
- nested declarations and duplicate names in different scopes;
- syntax errors that still permit partial extraction;
- unsupported file extensions that are detected but skipped;
- correct line/byte locations and revision isolation.

## 12. Guiding principle

**Extract what can be established from source syntax, preserve where it came from, and label uncertainty instead of guessing.**

This document defines the design contract only. It does not authorise parser implementation or dependency installation by itself.
