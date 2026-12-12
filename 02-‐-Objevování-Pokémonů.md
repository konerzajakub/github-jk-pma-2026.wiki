Pokémon je v tomto kroku jen číslo 1–151. Jména a obrázky přidá krok 04.

- Tabulka konstant z `GameRules.kt`.

## 2.1 Smyčka Toulání

- `delay` 10–30 s, pak Pokémon 70 % / Pokébally 30 %, stejně jako kostka na cvičení: `lifecycleScope.launch` a smyčka s `delay`.
- Diagram: stavy Toulání.

### Čekání na klik s odpočtem

- Proměnná `clicked`, kterou nastaví tlačítko na kartě.
- Smyčka 200 × `delay(50)` = 10 s: v každém kroku zkontroluje `clicked` a posune progress bar.
- Dvojklik otevře chytání jen jednou: druhé kliknutí vidí, že `clicked` už je `true`.

### Životní cyklus

- Smyčka se spouští v `onStart` (záložka je vidět) a v `onStop` se zruší přes `Job.cancel()` (jiná záložka, plocha, zhasnutý displej).

## 2.2 Chytání

- Hod, 1,5 s čekání, šance 40 % a +5 % po nezdaru.
- Logika hodu je přímo v `CatchActivity` v `lifecycleScope.launch`, šance je obyčejná proměnná.
- Otočení displeje by aktivitu vytvořilo znovu a šanci by vynulovalo, proto je aplikace v manifestu jen na výšku (`android:screenOrientation="portrait"`).
- Kývání Pokéballu: `rotation` střídavě −15° a 15°, mezi tím `delay(250)`.
- Diagram: sekvence chytání.

### Šance na chycení

- Tabulka: pravděpodobnost chycení do *n*-tého hodu, průměr ≈ 2,2 Pokéballu.

## 2.3 Animace

- Mraky a tráva jsou dva obrázky (vektorové drawable) širší než displej, složené ze 4 stejných dílů. Smyčka s `delay(30)` je posouvá doleva (`translationX`), tráva rychleji než mraky. Po posunu o jeden díl skočí zpátky, a protože jsou díly stejné, skok není vidět.
- Postavička se ve stejné smyčce naklání o kousek doleva a doprava (`rotation`), maximálně o 6°.
- Karta s Pokémonem „vyskočí“: smyčka nastaví postupně velikosti 0,6 → 1,08 → 1 (`scaleX`, `scaleY`).
- Bublina „+3 Pokébally“ je v layoutu skrytá, po sebrání se ukáže a smyčkou stoupá a mizí (`translationY`, `alpha`).

---

[← 01 ‐ Uživatelské rozhraní](/konerzajakub/github-jk-pma-2026/wiki/01-‐-Uživatelské-rozhraní) · [Další: 03 ‐ Databáze →](/konerzajakub/github-jk-pma-2026/wiki/03-‐-Databáze)
