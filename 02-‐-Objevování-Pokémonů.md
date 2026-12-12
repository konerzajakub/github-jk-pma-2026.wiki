Pokémon je v tomto kroku jen číslo 1–151. Jména a obrázky přidá krok 04.

- Tabulka konstant z `GameRules.kt`.

## 2.1 Smyčka Toulání

- `delay` 10–30 s, pak Pokémon 70 % / Pokébally 30 %.
- Diagram: stavy Toulání.

### Čekání na klik s odpočtem

- `CompletableDeferred` + `withTimeoutOrNull`, limit 10 s, progress bar.
- Dvojklik otevře chytání jen jednou.

### Životní cyklus

- `repeatOnLifecycle(STARTED)`: smyčka běží jen při otevřené záložce.

## 2.2 Chytání

- Hod, 1,5 s čekání, šance 40 % a +5 % po nezdaru.
- `CatchViewModel`: šance přežije otočení displeje.
- Diagram: sekvence chytání.

### Šance na chycení

- Tabulka: pravděpodobnost chycení do *n*-tého hodu, průměr ≈ 2,2 Pokéballu.

## 2.3 Animace

- `FieldView` (mraky a tráva, paralaxa), náklon postavičky.

---

[← 01 ‐ Uživatelské rozhraní](/konerzajakub/github-jk-pma-2026/wiki/01-‐-Uživatelské-rozhraní) · [Další: 03 ‐ Databáze →](/konerzajakub/github-jk-pma-2026/wiki/03-‐-Databáze)
