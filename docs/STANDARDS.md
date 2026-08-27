[Strona główna](../README.md) > [Dokumentacja](README.md) > [Standardy](STANDARDS.md)

---

# Standardy Inżynieryjne Projektu (Monorepo)

Niniejszy projekt został zainicjalizowany na bazie szablonu **[template-monorepo](https://github.com/kacperczeczot/template-monorepo)** i bezwzględnie przestrzega globalnych reguł zdefiniowanych w centralnej Konstytucji **[devex-standards](https://github.com/kacperczeczot/devex-standards)**.

---

## 1. Zgodność ze Standardami Zewnętrznymi

| Standard | Implementacja w Projekcie | Oficjalna Specyfikacja |
| :--- | :--- | :--- |
| **Conventional Commits** | Commitlint + Husky (język angielski w commitach) | [conventionalcommits.org](https://www.conventionalcommits.org/pl/v1.0.0/) |
| **Semantic Versioning** | SemVer (`MAJOR.MINOR.PATCH`) + tagi `vX.Y.Z` | [semver.org](https://semver.org/lang/pl/) |
| **Keep a Changelog** | [`CHANGELOG.md`](../CHANGELOG.md) wg specyfikacji 1.1.0 | [keepachangelog.com](https://keepachangelog.com/pl/1.1.0/) |
| **ADR** | Rejestr w [`docs/adr/`](adr/README.md) na podstawie wzorca `0000-*.md` | [adr.github.io](https://adr.github.io/) |
| **EditorConfig** | [`.editorconfig`](../.editorconfig) w root dla spójności IDE | [editorconfig.org](https://editorconfig.org/) |
| **TSDoc / Doxygen** | Dokumentacja publicznych interfejsów w `packages/` i `apps/` | [tsdoc.org](https://tsdoc.org/) |

---

## 2. Bramki Jakościowe i Pokrycie Testami (Pragmatic Coverage)

Workspace stosuje zasadę pragmatycznego pokrycia per warstwa (brak gonienia ogólnego %):
- **Współdzielone schematy i rdzeń (`packages/schemas`, `core`):** docelowo ≥ 85%
- **Backend / serwisy (`apps/api`):** docelowo ≥ 75%
- **Aplikacje klienckie i widoki:** weryfikacja przez testy E2E ([`tests/e2e/`](../tests/e2e/README.md))

---

## 3. Nadrzędne Źródło Prawdy (SSOT)
Szczegółowe zasady kodu (Zod, Result Object, CSS Modules, Czystość Root, Reguły AI) dziedziczone są z:
👉 **[devex-standards / Architecture Rules](https://github.com/kacperczeczot/devex-standards/blob/main/docs/architecture/RULES.md)**
👉 **[devex-standards / Tooling Rules](https://github.com/kacperczeczot/devex-standards/blob/main/docs/tooling/RULES.md)**
