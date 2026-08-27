[Strona główna](README.md)

---

# Monorepo Project Template

Oficjalny szablon startowy dla wielomodułowych platform, systemów mikroserwisowych oraz projektów multi-target w naszym ekosystemie.

---

## 1. Struktura Katalogów

Projekt ściśle przestrzega zamkniętego kanonu katalogu `root` w modelu **Monorepo**:

```text
├── apps/          # Aplikacje i moduły wykonawcze (web, mobile, game, sim)
├── packages/      # Współdzielone biblioteki (UI, schematy, logi, core)
├── tests/         # Globalne testy integracyjne / E2E
├── docs/          # Dokumentacja projektowa, GDD, ADR-y
├── data/          # Lokalne bazy SQLite, zrzuty JSON, dane dev (ignorowane)
├── scripts/       # Automatyzacja workspace'u (Node.js, bash)
└── .agents/       # Reguły i instrukcje dla systemów AI
```

> [!CAUTION]
> **Zakaz Samowolki Folderowej i Plikowej**
> Tworzenie jakichkolwiek innych folderów w `root` (w tym folderu `src/`) jest zabronione. W korzeniu nie mogą również znajdować się żadne luźne pliki z kodem źródłowym ani danymi.

---

## 2. Dokumentacja Projektu

| Sekcja | Ścieżka | Opis |
| :--- | :--- | :--- |
| [Baza Dokumentacji](docs/README.md) | [docs/README.md](docs/README.md) | Centralny hub dokumentacji |
| [Architektura](docs/architecture/RULES.md) | [docs/architecture/RULES.md](docs/architecture/RULES.md) | Reguły architektoniczne i czystość kodu |
| [Rejestr Decyzji (ADR)](docs/adr/README.md) | [docs/adr/README.md](docs/adr/README.md) | Rejestr Decyzji Architektonicznych |
| [Reguły AI](.agents/rules/universal.md) | [.agents/rules/universal.md](.agents/rules/universal.md) | Standardy współpracy z AI |
