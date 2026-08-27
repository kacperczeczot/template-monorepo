[Strona główna](../README.md) > [Dokumentacja](README.md)

---

# Dokumentacja Projektu (Monorepo)

Katalog przeznaczony na dokumentację merytoryczną, architekturę systemową oraz specyfikacje całego workspace'u i jego aplikacji.

---

## 1. Struktura i Podkatalogi Dokumentacji

| Sekcja | Ścieżka | Status | Kiedy stosować? |
| :--- | :--- | :--- | :--- |
| [Standardy Inżynieryjne](STANDARDS.md) | [docs/STANDARDS.md](STANDARDS.md) | 🔴 `[WYMAGANY]` | Zgodność ze standardami zewnętrznymi, progi coverage, link do SSOT |
| [Rejestr Decyzji (ADR)](adr/README.md) | [docs/adr/](adr/README.md) | 🔴 `[WYMAGANY]` | W każdym monorepo do rejestrowania kluczowych wyborów architektonicznych |
| [Architektura Systemu](architecture/README.md) | [docs/architecture/](architecture/README.md) | 🟡 `[ZALECANY]` | Diagramy C4, przepływy danych między aplikacjami a serwisami |
| [Specyfikacje API](api/README.md) | [docs/api/](api/README.md) | ⚪ `[OPCJONALNY]` | Gdy workspace wystawia publiczne/wewnętrzne kontrakty API (OpenAPI, GraphQL, gRPC) |

---

## 2. Standardy Inżynieryjne (Globalne)

Projekt dziedziczy wszystkie fundamentalne standardy architektoniczne, zasady czystości kodu oraz reguły AI z centralnego repozytorium:
👉 [Standardy Architektury i DevEx (devex-standards)](../../devex-standards/docs/README.md)
