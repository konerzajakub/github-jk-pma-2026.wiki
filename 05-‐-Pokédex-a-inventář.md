Pokémoni se chytají, ukládají a mají jména i obrázky. Zbývalo s nimi něco dělat: prohlížet je, přejmenovat, propustit a sledovat, kolik z 151 už mám.

## 5.1 Inventář a detail

### Inventář

<img src="/konerzajakub/github-jk-pma-2026/wiki/images/chyceni.png" width="180">

Záložka Chycení je seznam, který může být dlouhý. Vytvářet pro každého Pokémona vlastní prvek by bylo pomalé, tak jsem použil **RecyclerView** jako na cvičení se seznamy: vyrobí jen tolik řádků (`item_caught.xml`), kolik se vejde na displej, a při posouvání je znovu plní jinými daty. Co do řádku patří, říká **adaptér** (`CaughtAdapter`) v `onBindViewHolder`.

Seznam se plní z `Flow` z [kapitoly 3](/konerzajakub/github-jk-pma-2026/wiki/03-‐-Databáze#32-použití), takže se po chycení, přejmenování nebo propuštění obnoví sám. Ve stejném `collect` se nastaví i štítek v hlavičce a text „Zatím žádní Pokémoni“, když je seznam prázdný:

```kotlin
repository.caught.collect { list ->
    adapter.submitList(list)
    binding.header.textHeaderPill.text =
        getString(R.string.caught_count, list.size, GameRules.INVENTORY_CAPACITY)
    ...
```

Do inventáře se vejde 30 Pokémonů. Když je plný, tlačítko Chytit na kartě jen ukáže Toast, ať hráč nejdřív nějakého propustí.

### Detail Pokémona

<img src="/konerzajakub/github-jk-pma-2026/wiki/images/detail.png" width="180">

Kliknutí na řádek otevře `DetailActivity` a v Intentu jí pošle id chyceného Pokémona. Detail má barvu podle prvního typu, statistiky jako proužky a tlačítko na zvuk.

Popis, stanoviště a generace nejsou v `pokemon/{id}`, ale v druhém endpointu `pokemon-species/{id}`. Ten se stahuje až při otevření detailu a ukládá do tabulky `species_info`, stejně jako v [kapitole 4](/konerzajakub/github-jk-pma-2026/wiki/04-‐-PokéAPI#42-mezipaměť).

Všechny řádky údajů a statistik jsou napevno v `activity_detail.xml`, kód jim jen nastaví texty. Řádky, které bez internetu nejde vyplnit, jsou v layoutu skryté (`android:visibility="gone"`) a ukážou se až po načtení:

```kotlin
binding.rowHabitat.visibility = View.VISIBLE
binding.rowGeneration.visibility = View.VISIBLE
binding.rowCaptureRate.visibility = View.VISIBLE
if (info.isLegendary) {
    binding.rowLegendary.visibility = View.VISIBLE
}
```

Zvuk Pokémona je soubor na internetu. Přehrává ho `MediaPlayer`, který umí přehrávat rovnou z URL. `prepareAsync()` začne stahovat na pozadí a zvuk se pustí, až je připravený:

```kotlin
val newPlayer = MediaPlayer()
newPlayer.setDataSource(item.species.cryUrl)
newPlayer.setOnPreparedListener { newPlayer.start() }
...
newPlayer.prepareAsync()
```

## 5.2 Přejmenování a propuštění

<img src="/konerzajakub/github-jk-pma-2026/wiki/images/prejmenovani.png" width="180"> <img src="/konerzajakub/github-jk-pma-2026/wiki/images/propusteni.png" width="180">

Přejmenování je Update a propuštění Delete nad tabulkou `caught_pokemon`, obojí z DAO v kapitole 3.

Na přejmenování jsem chtěl okno s textovým polem. `AlertDialog` z cvičení umí jen text a tlačítka, ale přes `setView` do něj jde vložit vlastní layout. Pole je v `dialog_rename.xml` a přes ViewBinding se k němu dostanu stejně jako k obrazovce:

```kotlin
val dialogBinding = DialogRenameBinding.inflate(layoutInflater)
dialogBinding.editNickname.setText(item.caught.nickname ?: "")

AlertDialog.Builder(this)
    .setTitle(R.string.action_rename)
    .setView(dialogBinding.root)
    .setPositiveButton(R.string.save) { _, _ ->
        val nickname = dialogBinding.editNickname.text.toString()
        lifecycleScope.launch {
            repository.rename(item.caught, nickname)
        }
    }
    .setNegativeButton(R.string.cancel, null)
    .show()
```

Prázdná přezdívka vrátí původní jméno (do databáze se uloží `null`). Propuštění se nedá vrátit, proto se nejdřív ptá obyčejným `AlertDialog` s potvrzením, stejně jako mazání na cvičení.

Detail o změně nemusí nikoho informovat. Poslouchá `Flow` jednoho chyceného Pokémona, takže po přejmenování sám ukáže nové jméno a po propuštění dostane `null` a zavře se:

```kotlin
repository.getCaught(caughtId).collect { item ->
    if (item == null) {
        finish()
    } else {
        current = item
        showCaught(item)
        ...
```

## 5.3 Pokédex

<img src="/konerzajakub/github-jk-pma-2026/wiki/images/pokedex.png" width="180">

Pokédex ukazuje všech 151 Pokémonů ve mřížce po třech. Je to zase RecyclerView, jen místo `LinearLayoutManager` dostane `GridLayoutManager(requireContext(), 3)`.

Chycení jednou stačí: Pokémon se zapíše jako objevený (`discovered` v tabulce `species`) a v Pokédexu zůstane, i když ho pak propustím. Adaptér má vždy 151 položek a objevené si drží v mapě podle čísla. Neobjevené ukáže jako černou průhlednou siluetu: sprite se stáhne stejně, jen se přebarví na černou (`setColorFilter`):

```kotlin
if (species != null) {
    holder.binding.imageSprite.loadSprite(species.spriteUrl)
    holder.binding.imageSprite.clearColorFilter()
    holder.binding.imageSprite.alpha = 1f
    holder.binding.textName.text = species.name
} else {
    holder.binding.imageSprite.loadSprite(spriteUrl(id))
    holder.binding.imageSprite.setColorFilter(Color.BLACK)
    holder.binding.imageSprite.alpha = 0.25f
    holder.binding.textName.text = context.getString(R.string.pokedex_unknown)
}
```

`clearColorFilter()` je nutné, protože RecyclerView řádky recykluje a řádek po siluetě by jinak zůstal černý.

### Záložka Info

<img src="/konerzajakub/github-jk-pma-2026/wiki/images/info.png" width="180">

Poslední záložka ukazuje autora, použité technologie, tabulku, kde aplikace dělá které operace CRUD, a poděkování. Všechno je napevno v `fragment_info.xml` (tabulka CRUD jako `TableLayout`), kód jen nastaví nadpis hlavičky.

---

[← 4 PokéAPI](/konerzajakub/github-jk-pma-2026/wiki/04-‐-PokéAPI) · [Další: 6 Sestavení a spuštění →](/konerzajakub/github-jk-pma-2026/wiki/06-‐-Sestavení-a-spuštění)
