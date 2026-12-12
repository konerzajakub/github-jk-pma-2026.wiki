## 4.1 Stažení dat

### Retrofit

- Retrofit + Gson, endpoint `pokemon/{id}`.
- Klient je jeden pro celou aplikaci: `object PokeApiClient` (stejný nápad jako `object` u databáze).

### Z JSON do databáze

- Tabulka: pole v JSON → sloupec v databázi.

## 4.2 Mezipaměť

- Nejdřív databáze, když nic, API a uložit.
- Diagram: cache-aside.

### Bez internetu

- Co se stane, když API nejde zavolat.

## 4.3 Obrázky a typy

### Obrázky

- Coil: Toulání, inventář, Pokédex; sprity ostře (`PixelImageView`), artwork hladce.

### Typy

- `TypeChips`: barevné štítky, české názvy.
- Pokémon má nejvýš dva typy, proto jsou v layoutu dva `TextView` (`textType1`, `textType2`), kód jim nastaví text, barvu a druhý případně skryje.

---

[← 03 ‐ Databáze](/konerzajakub/github-jk-pma-2026/wiki/03-‐-Databáze) · [Další: 05 ‐ Pokédex a inventář →](/konerzajakub/github-jk-pma-2026/wiki/05-‐-Pokédex-a-inventář)
