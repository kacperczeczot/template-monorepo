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

## 4. Czystość Katalogu Root
Katalog główny (`root`) służy wyłącznie jako tablica rozdzielcza dla narzędzi i konfiguracji (`pnpm-workspace.yaml`, `turbo.json`). Zakazuje się tworzenia nowych folderów w root (w tym `src/`) oraz umieszczania w nim luźnych plików z kodem źródłowym czy danymi.
