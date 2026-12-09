# Changelog

All notable changes to this project are documented in this file. The format follows Keep a Changelog, and the project uses Semantic Versioning.

## [0.1.0] - 2026-12-09

First public release.

### Added

- Six provider-free project-memory tools: catalog, details, write, edit, history, and retire.
- Schema-2 persistence under `.pi/project-exploration-memory/` with a catalog plus Markdown documents, integrity checks, lifecycle statuses, and structured warnings.
- Source-evidence expansion and whole-file freshness for project-relative `path#Lstart-Lend` references.
- `[[pem:slug]]` prompt macros with Markdown protection, a 64 KiB transformed-input limit, and fail-closed handling.
- Bundled `project-exploration-memory`, `project-memory-reading`, and `project-memory-subagent-delegation` skills.
- MIT license, repository metadata, and release documentation.

### Changed

- Symlinks are allowed in memory paths and for source reads. Lexical project containment, regular-file checks, and strict UTF-8 decoding remain enforced.
