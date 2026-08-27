[Strona główna](../../README.md) > [packages](../README.md) > [schemas](README.md)

---

# `packages/schemas/` (Współdzielone Schematy i DTO)

* **Status:** 🔴 `[WYMAGANY]`

Katalog przeznaczony na jedno źródło prawdy dla typów i walidacji w workspace:
- Schematy biblioteki `zod` definiujące wszystkie dane przekraczające granice (API, IPC, formularze).
- Automatycznie generowane typy TypeScript (`z.infer<typeof ...>`).
- Walidatory i parsery wejścia.
