[Strona główna](../README.md) > [tests](README.md)

---

# `tests/` (Globalne Testy Workspace'u)

* **Status:** 🟡 `[ZALECANY]`

Katalog przeznaczony na globalne testy end-to-end, testy kontraktowe i testy integracyjne obejmujące więcej niż jedną aplikację z `apps/`.

---

## Podział Testów (Poziom 2)

| Podkatalog | Ścieżka | Status | Przeznaczenie |
| :--- | :--- | :--- | :--- |
| [Testy E2E Workspace'u](e2e/README.md) | [tests/e2e/](e2e/README.md) | 🟡 `[ZALECANY]` | Testy Playwright / Cypress łączące frontendy z backendami |

> [!NOTE]
> **Zasada Kolokacji:** Testy jednostkowe poszczególnych aplikacji i pakietów powinny znajdować się bezpośrednio wewnątrz ich własnych katalogów (np. `apps/web/src/login.test.ts` czy `packages/schemas/user.test.ts`).
