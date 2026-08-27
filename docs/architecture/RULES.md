[Strona główna](../../README.md) > [Dokumentacja](../README.md) > [Architektura](RULES.md)

---

# Architektura i Konwencje Kodu

## 1. Strażnik Granic (Boundary Guardian) - Zod
Wszelkie dane przekraczające granice systemów (IPC, API, pliki konfiguracyjne) muszą być rygorystycznie walidowane przy użyciu biblioteki `zod`. Schematy umieszczane są we współdzielonym pakiecie (np. `packages/schemas`), a typy TypeScript są generowane automatycznie (`z.infer`).

## 2. Obsługa Błędów - Result Object
W logice domenowej stosujemy jawny wzorzec `Result Object` zamiast niekontrolowanego rzucania wyjątków:
`type Result<T, E> = { ok: true; data: T } | { ok: false; error: E; code?: string };`

## 3. Architektura Kolokacji i Modularyzacji
Kod dzielimy na autonomiczne aplikacje w `apps/` oraz reużywalne biblioteki w `packages/`. Wewnątrz komponentów stosujemy kolokację logiki, stylów (CSS Modules) i testów jednostkowych.

## 4. Czystość Katalogu Root i Konwencje Monorepo
Katalog główny (`root`) służy wyłącznie jako tablica rozdzielcza dla narzędzi workspace'u (`pnpm-workspace.yaml`, `turbo.json`). Obowiązują następujące reguły:

- **Brak `assets/` i `tools/` w root:** W monorepo zasoby należą do poszczególnych aplikacji lub współdzielonych pakietów UI (`packages/ui/assets`). Narzędzia stanowią dedykowane paczki w `packages/` lub skrypty w `scripts/`.
- **ZAKAZ umieszczania kodu w root:** Cały kod wykonawczy musi znajdować się wewnątrz `apps/` oraz `packages/` (brak `src/` w root).
- **ZAKAZ umieszczania danych w root:** Wszelkie zrzuty i bazy lokalne muszą trafiać do `data/`.
- **ZAKAZ luźnej dokumentacji:** W root dopuszczalna jest wyłącznie "Złota Trójca" (`README.md`, `LICENSE`, `CHANGELOG.md`/`STATUS.md`). Wszelkie inne dokumenty lądują w `docs/`.
