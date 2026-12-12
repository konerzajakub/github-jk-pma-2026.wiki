## 5.1 Inventář a detail

### Inventář

- Záložka Chycení: seznam z `Flow`, kapacita 30.

### Detail Pokémona

- Endpoint `pokemon-species/{id}`: popis, stanoviště, generace.
- Statistiky, zvuk (`MediaPlayer`).
- Všechny řádky údajů a statistik jsou napevno v `activity_detail.xml`, kód jen nastaví texty. Řádky, které bez internetu nejdou vyplnit, jsou skryté (`visibility`).

## 5.2 Přejmenování a propuštění

- Update a Delete nad `caught_pokemon`.
- Přejmenování: `AlertDialog` s vlastním layoutem `dialog_rename.xml` (`setView`), propuštění: `AlertDialog` s potvrzením jako mazání na cvičení.

## 5.3 Pokédex

- Mřížka 151 Pokémonů, neobjevení jako černá silueta.

### Záložka Info

- Autor, technologie, tabulka CRUD v aplikaci, všechno v XML (`TableLayout`), kód jen nastaví hlavičku.

---

[← 04 ‐ PokéAPI](/konerzajakub/github-jk-pma-2026/wiki/04-‐-PokéAPI) · [Další: 06 ‐ Sestavení a spuštění →](/konerzajakub/github-jk-pma-2026/wiki/06-‐-Sestavení-a-spuštění)
