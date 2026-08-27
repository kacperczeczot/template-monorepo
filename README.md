[Strona główna](README.md)

---

# Monorepo Project Template

Oficjalny szablon startowy dla wielomodułowych platform, systemów mikroserwisowych oraz projektów multi-target w naszym ekosystemie.

---

## 1. Struktura Katalogów

Projekt ściśle przestrzega zamkniętego kanonu katalogu `root` w modelu **Monorepo**:

| Katalog | Opis |
| :--- | :--- |
| [apps/](apps/README.md) | Aplikacje i moduły wykonawcze (web, mobile, game, sim) |
| [packages/](packages/README.md) | Współdzielone biblioteki (UI, schematy, logi, core) |
| [tests/](tests/README.md) | Globalne testy integracyjne / E2E |
| [docs/](docs/README.md) | Dokumentacja projektowa, GDD, ADR-y |
| [data/](data/README.md) | Lokalne bazy SQLite, zrzuty JSON, dane dev (ignorowane) |
| [scripts/](scripts/README.md) | Automatyzacja workspace'u (Node.js, bash) |
| [.agents/](.agents/rules/project.md) | Reguły i instrukcje domenowe dla systemów AI |

> [!CAUTION]
> **Zakaz Samowolki Folderowej i Plikowej**
> Tworzenie jakichkolwiek innych folderów w `root` (w tym folderu `src/`) jest zabronione. W korzeniu nie mogą również znajdować się żadne luźne pliki z kodem źródłowym ani danymi.

---

## 2. Dokumentacja i Standardy

| Sekcja | Ścieżka | Opis |
| :--- | :--- | :--- |
| [Dokumentacja Projektu](docs/README.md) | [docs/README.md](docs/README.md) | Centralny hub dokumentacji workspace'u |
| [Rejestr Decyzji (ADR)](docs/adr/README.md) | [docs/adr/README.md](docs/adr/README.md) | Rejestr Decyzji Architektonicznych |
| [Globalne Standardy DevEx](../devex-standards/README.md) | [devex-standards](../devex-standards/README.md) | Nadrzędne reguły inżynieryjne (Zod, Result, Root) |
| [Reguły AI Projektu](.agents/rules/project.md) | [.agents/rules/project.md](.agents/rules/project.md) | Wytyczne domenowe dla asystentów AI |
