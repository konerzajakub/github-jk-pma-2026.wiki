Do teď byl Pokémon jen číslo. Jména, typy, statistiky a obrázky všech Pokémonů má veřejné REST API [PokéAPI](https://pokeapi.co), bez registrace a bez klíče. Například `https://pokeapi.co/api/v2/pokemon/25` vrátí JSON o Pikachuovi.

## 4.1 Stažení dat

### Retrofit

Chtěl jsem z JSON rovnou dostat Kotlin objekty, bez ručního skládání URL a parsování. Použil jsem **Retrofit** jako na cvičení s REST API: popíšu rozhraní s anotací `@GET` a Retrofit k němu vyrobí kód, který dotaz pošle. Převod JSON na objekty dělá **Gson** (`GsonConverterFactory`). Metody jsou `suspend`, takže síť běží mimo hlavní vlákno stejně jako dotazy do databáze.

```kotlin
interface PokeApi {

    @GET("pokemon/{id}")
    suspend fun getPokemon(@Path("id") id: Int): PokemonResponse

    @GET("pokemon-species/{id}")
    suspend fun getPokemonSpecies(@Path("id") id: Int): SpeciesResponse
}

// One Retrofit client for the whole app
object PokeApiClient {
    val api: PokeApi = Retrofit.Builder()
        .baseUrl("https://pokeapi.co/api/v2/")
        .addConverterFactory(GsonConverterFactory.create())
        .build()
        .create(PokeApi::class.java)
}
```

Klient je `object`, tedy jeden pro celou aplikaci, stejný nápad jako jedna instance databáze. Aplikace potřebuje v manifestu oprávnění `android.permission.INTERNET`.

### Z JSON do databáze

Odpověď popisují datové třídy se stejnými názvy polí jako v JSON. Kde se název v JSON liší (podtržítka, pomlčky), pomůže `@SerializedName`:

```kotlin
data class StatSlot(
    @SerializedName("base_stat") val baseStat: Int,
    val stat: NamedResource
)
```

JSON je hodně vnořený (typy, statistiky a obrázky jsou v seznamech a podobjektech). Do tabulky `species` jsem ho převedl na ploché sloupce obyčejnými smyčkami v `PokemonRepository`, například typy na text `"grass, poison"`:

```kotlin
// "grass, poison"
var types = ""
for (slot in response.types) {
    if (types != "") {
        types += ", "
    }
    types += slot.type.name
}
```

## 4.2 Mezipaměť

Stahovat stejného Pokémona při každém setkání je zbytečné a bez internetu by hra stála. Obrazovky proto nevolají API přímo, ale třídu `PokemonRepository`, která se nejdřív podívá do databáze a na internet jde, jen když tam Pokémon ještě není. Stažený záznam hned uloží.

```kotlin
// Species from the database, or downloaded from PokéAPI and saved
suspend fun getSpecies(id: Int): Species {
    val saved = dao.getSpecies(id)
    if (saved != null) {
        return saved
    }

    val response = api.getPokemon(id)
    ...
    dao.insertSpecies(species)
    return species
}
```

```mermaid
%%{init: {"flowchart": {"useMaxWidth": false}, "themeVariables": {"fontSize": "12px"}}}%%
flowchart LR
    O[Obrazovka] -- "getSpecies(id)" --> R[PokemonRepository]
    R -- "1. hledá" --> D[(Room)]
    R -- "2. když tam není" --> A[PokéAPI]
    A -- JSON --> R
    R -- "3. uloží" --> D
```

Obrazovka chytání si Pokémona načítá jen podle čísla z Intentu. Toulání ho v tu chvíli už uložilo, takže ho najde v databázi.

### Bez internetu

Když API nejde zavolat, Retrofit vyhodí výjimku. Toulání ji chytí, ukáže hlášku „Nepodařilo se spojit s PokéAPI.“ a toulá se dál:

```kotlin
try {
    species = repository.getSpecies(id)
} catch (e: Exception) {
    showMessage(getString(R.string.no_connection))
}
```

Pokémoni, kteří už v databázi jsou, se ale objeví i bez internetu. Obrázky stažené dřív si pamatuje knihovna Coil (níž).

## 4.3 Obrázky a typy

### Obrázky

PokéAPI vrací jen adresy obrázků. Stahovat je ručně a převádět na bitmapu se mi nechtělo, použil jsem knihovnu **Coil**: `imageView.load(url)` obrázek stáhne na pozadí, uloží do mezipaměti a zobrazí.

Pokémoni mají dva druhy obrázků. V seznamech jsou malé **sprity** 96 × 96 px z původních her, na kartě, při chytání a v detailu velký kreslený **artwork**. Sprity po zvětšení vypadaly rozmazaně, protože Android zvětšený obrázek vyhlazuje. Udělal jsem proto vlastní `PixelImageView`, potomka `ImageView`, který u spritů vyhlazování vypne a artwork nechá hladký:

```kotlin
// Coil calls this when the downloaded image is ready
override fun setImageDrawable(drawable: Drawable?) {
    if (drawable != null) {
        drawable.isFilterBitmap = !pixelated
    }
    super.setImageDrawable(drawable)
}
```

V layoutu se pak používá jako obyčejný prvek: `<com.example.pokewander.PixelImageView ... />`.

### Typy

<img src="/konerzajakub/github-jk-pma-2026/wiki/images/toulani-pokemon.png" width="180"> <img src="/konerzajakub/github-jk-pma-2026/wiki/images/chyceni.png" width="180">

Typ Pokémona (vodní, jedovatý…) je barevný štítek. Barvy a české názvy typů jsou v objektu `TypeChips`. Pokémon má nejvýš dva typy, proto jsou v každém layoutu dva `TextView` (`textType1`, `textType2`) a kód jim nastaví text a barvu, druhý případně skryje:

```kotlin
fun show(chip1: TextView, chip2: TextView, types: String, onColor: Boolean) {
    val names = types.split(", ")
    showChip(chip1, names[0], onColor)
    if (names.size > 1) {
        showChip(chip2, names[1], onColor)
    } else {
        chip2.visibility = View.GONE
    }
}
```

---

[← 3 Databáze](/konerzajakub/github-jk-pma-2026/wiki/03-‐-Databáze) · [Další: 5 Pokédex a inventář →](/konerzajakub/github-jk-pma-2026/wiki/05-‐-Pokédex-a-inventář)
