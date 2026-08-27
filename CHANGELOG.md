# Dziennik Zmian (Changelog)

Wszystkie istotne zmiany w projekcie są dokumentowane w tym pliku zgodnie ze standardem [Keep a Changelog](https://keepachangelog.com/pl/1.1.0/) oraz [Semantic Versioning](https://semver.org/lang/pl/).

---

## [0.1.0] - 2026-08-27

### Added
- initialize monorepo template repository
- add 2nd level structure (packages/schemas, packages/ui, packages/config, docs/architecture, docs/api, tests/e2e) and status system
- add pull request template
- add .cursorrules for AI agents

### Changed
- remove dead assets and tools folders, update README and rules
- remove duplicate global rules, link to devex-standards SSOT, add ADR and project rule templates
- remove redundant .cursorrules in favor of native .agents/rules/

### Fixed
- format clickable markdown links in README
- replace relative cross-repo links with full GitHub URLs

### Miscellaneous
- make directory structure table fully clickable
- add folder status badges to all README files
- add STANDARDS.md bridge to template-monorepo
- remove duplicate links in tables
- streamline tables to clean 2-column format
- align PR templates with .agents/rules standard and specific repo context
- remove self-referencing breadcrumb from template root

---
