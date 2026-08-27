[Strona główna](../README.md) > [packages](README.md)

---

# `packages/` (Współdzielone Pakiety i Biblioteki)

* **Status:** 🔴 `[WYMAGANY]`

Katalog przeznaczony na współdzielony kod, paczki narzędziowe, schematy danych i biblioteki konsumowane przez aplikacje w `apps/`.

---

## Podział Pakietów (Poziom 2)

| Podkatalog | Ścieżka | Status | Przeznaczenie |
| :--- | :--- | :--- | :--- |
| [Współdzielone Schematy](schemas/README.md) | [packages/schemas/](schemas/README.md) | 🔴 `[WYMAGANY]` | Strażnik Granic (Zod), DTO, walidacja i typy TypeScript |
| [Konfiguracje Workspace](config/README.md) | [packages/config/](config/README.md) | 🟡 `[ZALECANY]` | Współdzielone konfiguracje TypeScript, ESLint, Prettier |
| [Współdzielony UI](ui/README.md) | [packages/ui/](ui/README.md) | ⚪ `[OPCJONALNY]` | Komponenty React / Web, style, design system i lokalne ikony |
