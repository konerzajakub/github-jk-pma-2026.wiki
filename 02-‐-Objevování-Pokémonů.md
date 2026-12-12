Kostra stála, tak přišla hra samotná: při toulání se po chvíli objeví Pokémon nebo Pokébally a hráč má omezený čas kliknout. Pokémon je v tomto kroku jen číslo 1–151. Jména a obrázky přidá [kapitola 4](/konerzajakub/github-jk-pma-2026/wiki/04-‐-PokéAPI).

Všechna čísla, se kterými hra počítá, jsem dal na jedno místo, ať je můžu ladit bez hledání v kódu:

```kotlin
object GameRules {
    const val TOTAL_POKEMON = 151
    const val START_POKEBALLS = 10
    const val POKEBALLS_PER_DROP = 3
    const val INVENTORY_CAPACITY = 30

    const val EVENT_MIN_DELAY_MS = 10_000L
    const val EVENT_MAX_DELAY_MS = 30_000L
    const val POKEMON_EVENT_CHANCE = 0.7
    const val EVENT_DURATION_MS = 10_000L

    const val CATCH_BASE_CHANCE = 0.40
    const val CATCH_CHANCE_STEP = 0.05
}
```

## 2.1 Smyčka Toulání

<img src="/konerzajakub/github-jk-pma-2026/wiki/images/toulani.png" width="180"> <img src="/konerzajakub/github-jk-pma-2026/wiki/images/toulani-pokemon.png" width="180">

Chtěl jsem, aby se každých 10–30 sekund něco stalo. V jiném jazyce bych napsal nekonečnou smyčku se `sleep`, jenže na Androidu by `sleep` na hlavním vlákně zamrazil celou obrazovku. Použil jsem **korutinu**: `lifecycleScope.launch { }` spustí kód, který se na `delay(...)` jen pozastaví a hlavní vlákno mezitím dál kreslí. Je to stejné jako házení kostkou na cvičení, jen se smyčka nikdy nezastaví sama.

```kotlin
private suspend fun wanderLoop() {
    while (true) {
        showWandering()
        walk(Random.nextLong(GameRules.EVENT_MIN_DELAY_MS, GameRules.EVENT_MAX_DELAY_MS + 1))

        if (Random.nextDouble() < GameRules.POKEMON_EVENT_CHANCE) {
            val id = Random.nextInt(1, GameRules.TOTAL_POKEMON + 1)
            ...
```

S pravděpodobností 70 % se objeví Pokémon, jinak Pokébally.

```mermaid
%%{init: {"flowchart": {"useMaxWidth": false}, "themeVariables": {"fontSize": "12px"}}}%%
flowchart LR
    W["Touláš se…<br>10–30 s"] -- "70 %" --> P["Karta s Pokémonem<br>10 s"]
    W -- "30 %" --> B["Karta s Pokéballem<br>10 s"]
    P -- "Chytit" --> C[Obrazovka chytání]
    P -- "čas vypršel" --> U["… utekl."]
    B -- "Sebrat" --> S["+3 Pokébally"]
    B -- "čas vypršel" --> O["Pokébally se odkutálely."]
    C --> W
    U --> W
    S --> W
    O --> W
```

### Čekání na klik s odpočtem

Karta je vidět 10 sekund a pod ní ubývá proužek. Nevěděl jsem, jak v korutině „počkat na klik, ale nejdéle 10 s“. Udělal jsem to nejjednodušeji: tlačítko na kartě jen nastaví proměnnou `clicked` na `true` a smyčka 200 × `delay(50)` se v každém kroku podívá, jestli už je kliknuto, a posune proužek (`LinearProgressIndicator`).

```kotlin
// 10 s in steps of 50 ms
val steps = GameRules.EVENT_DURATION_MS / 50
for (i in 0 until steps) {
    if (clicked) {
        return true
    }
    binding.progressTime.progress = (100 - i * 100 / steps).toInt()
    delay(50)
}
return clicked
```

Stejná proměnná řeší i dvojklik: druhé kliknutí vidí, že `clicked` už je `true`, a obrazovku chytání neotevře podruhé.

### Životní cyklus

Smyčka nesmí běžet, když hráč na Toulání nekouká, jinak by mu Pokémoni utíkali, zatímco je na jiné záložce nebo má zhasnutý displej. Fragment dostává od Androidu volání při změnách stavu: `onStart`, když je vidět, a `onStop`, když přestane. `launch` vrací `Job`, přes který jde korutina zrušit:

```kotlin
override fun onStart() {
    super.onStart()
    wanderJob = viewLifecycleOwner.lifecycleScope.launch {
        wanderLoop()
    }
}

override fun onStop() {
    super.onStop()
    wanderJob?.cancel()
}
```

## 2.2 Chytání

<img src="/konerzajakub/github-jk-pma-2026/wiki/images/hazeni.png" width="180"> <img src="/konerzajakub/github-jk-pma-2026/wiki/images/chytani.png" width="180"> <img src="/konerzajakub/github-jk-pma-2026/wiki/images/chyceno.png" width="180">

Po kliknutí na Chytit se otevře `CatchActivity` s číslem Pokémona v Intentu. Každý hod stojí jeden Pokéball, 1,5 s se Pokéball kývá a pak padne náhoda. Šance začíná na 40 % a po každém nezdaru stoupne o 5 %. Logika je přímo v aktivitě v `lifecycleScope.launch`, šance je obyčejná proměnná:

```kotlin
if (Random.nextDouble() < chance) {
    repository.catch(current)
    showSuccess(current.name)
    return@launch
}

chance += GameRules.CATCH_CHANCE_STEP
```

Při otočení displeje Android aktivitu zničí a vytvoří znovu, takže by se šance vynulovala a hráč by si ji mohl otáčením „resetovat“. Aplikace je proto v manifestu jen na výšku (`android:screenOrientation="portrait"`).

Tlačítko Hodit se hned po kliknutí vypne (`isEnabled = false`), aby dvojklik nehodil dva Pokébally. Kývání je zase smyčka s `delay`, která mění `rotation` obrázku:

```kotlin
private suspend fun wobble() {
    for (i in 1..5) {
        if (i % 2 == 1) {
            binding.imagePokemon.rotation = -15f
        } else {
            binding.imagePokemon.rotation = 15f
        }
        delay(250)
    }
    binding.imagePokemon.rotation = 0f
    delay(250)
}
```

```mermaid
%%{init: {"sequence": {"useMaxWidth": false}, "themeVariables": {"fontSize": "12px"}}}%%
sequenceDiagram
    actor H as Hráč
    participant C as CatchActivity
    participant R as Repository
    H->>C: Hodit Pokéball
    C->>R: usePokeball()
    R-->>C: true (Pokéball ubyl)
    C->>C: wobble() 1,5 s
    alt náhoda < šance
        C->>R: catch(species)
        C->>H: Gratuluju!
    else vysmekl se
        C->>C: šance + 5 %
        C->>H: A jéje! … se vysmekl!
    end
```

### Šance na chycení

Kolik Pokéballů v průměru padne na jednoho Pokémona:

| Hod | Šance v tomto hodu | Chycen nejpozději v tomto hodu |
| --- | ------------------ | ------------------------------ |
| 1 | 40 % | 40 % |
| 2 | 45 % | 67 % |
| 3 | 50 % | 83,5 % |
| 4 | 55 % | 92,6 % |
| 5 | 60 % | 97,0 % |

V průměru to vychází na ≈ 2,2 Pokéballu. Hráč začíná s 10 a každá karta s Pokébally dá 3.

## 2.3 Animace

Knihovnu na animace jsem nepotřeboval, všechno jsou smyčky s `delay`, které mění vlastnosti obrázku (`translationX`, `rotation`, `scaleX`, `alpha`):

- Mraky a tráva jsou dva obrázky (vektorové drawable) širší než displej, složené ze 4 stejných dílů. Smyčka s `delay(30)` je posouvá doleva, tráva rychleji než mraky. Po posunu o jeden díl skočí zpátky, a protože jsou díly stejné, skok není vidět.
- Postavička se ve stejné smyčce naklání o kousek doleva a doprava, maximálně o 6°.
- Karta s Pokémonem „vyskočí“: smyčka nastaví postupně velikosti 0,6 → 1,08 → 1.
- Bublina „+3 Pokébally“ je v layoutu skrytá, po sebrání se ukáže a smyčkou stoupá a mizí.

```kotlin
private fun moveBackground() {
    val density = resources.displayMetrics.density

    val grass = binding.imageGrass
    grass.translationX -= 2 * density
    if (grass.translationX < -grass.width / 4f) {
        grass.translationX += grass.width / 4f
    }
    ...
```

---

[← 1 Uživatelské rozhraní](/konerzajakub/github-jk-pma-2026/wiki/01-‐-Uživatelské-rozhraní) · [Další: 3 Databáze →](/konerzajakub/github-jk-pma-2026/wiki/03-‐-Databáze)
