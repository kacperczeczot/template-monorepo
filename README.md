[Strona główna](README.md)

---

# Monorepo Project Template

Oficjalny szablon startowy dla wielomodułowych platform, systemów mikroserwisowych oraz projektów multi-target w naszym ekosystemie.

---

## 1. Struktura Katalogów i Statusy

Projekt ściśle przestrzega zamkniętego kanonu katalogu `root` w modelu **Monorepo**. Szablon udostępnia ustandaryzowaną strukturę (z nadwyżką), w której każdy folder posiada określony status:

| Katalog | Status | Kiedy stosować? |
| :--- | :--- | :--- |
| [apps/](apps/README.md) | 🔴 `[WYMAGANY]` | Zawsze — aplikacje i moduły wykonawcze (web, desktop, api, mobile) |
| [packages/](packages/README.md) | 🔴 `[WYMAGANY]` | Zawsze — współdzielone moduły (w tym [schemas/](packages/schemas/README.md), [config/](packages/config/README.md)) |
| [docs/](docs/README.md) | 🔴 `[WYMAGANY]` | Zawsze — dokumentacja platformy, [rejestr ADR](docs/adr/README.md) |
| [tests/](tests/README.md) | 🟡 `[ZALECANY]` | Gdy workspace posiada globalne testy [E2E](tests/e2e/README.md) łączące moduły |
| [scripts/](scripts/README.md) | 🟡 `[ZALECANY]` | Gdy workspace posiada skrypty automatyzacji CI, deploymentu lub migracji |
| [data/](data/README.md) | ⚪ `[OPCJONALNY]` | Gdy workspace współdzieli lokalne pliki bazy SQLite, zrzuty JSON lub cache |
| [.agents/](.agents/rules/project.md) | 🔴 `[WYMAGANY]` | Zawsze — reguły i wytyczne domenowe dla systemów AI |

> [!CAUTION]
> **Zakaz Samowolki Folderowej i Plikowej**
> Tworzenie jakichkolwiek innych folderów w `root` (w tym `src/`, `assets/`, `tools/`) jest zabronione. W korzeniu nie mogą również znajdować się żadne luźne pliki z kodem źródłowym ani danymi.

---

## 2. Dokumentacja i Standardy

| Sekcja | Ścieżka | Opis |
| :--- | :--- | :--- |
| [Standardy Projektu](docs/STANDARDS.md) | [docs/STANDARDS.md](docs/STANDARDS.md) | Deklaracja zgodności ze standardami, progi testów |
| [Dokumentacja Projektu](docs/README.md) | [docs/README.md](docs/README.md) | Centralny hub dokumentacji workspace'u |
| [Rejestr Decyzji (ADR)](docs/adr/README.md) | [docs/adr/README.md](docs/adr/README.md) | Rejestr Decyzji Architektonicznych |
| [Globalne Standardy DevEx](../devex-standards/README.md) | [devex-standards](../devex-standards/README.md) | Nadrzędne reguły inżynieryjne (Zod, Result, Root) |
| [Reguły AI Projektu](.agents/rules/project.md) | [.agents/rules/project.md](.agents/rules/project.md) | Wytyczne domenowe dla asystentów AI |
