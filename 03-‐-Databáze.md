Chtěl jsem, aby chycení Pokémoni a Pokébally zůstali i po zavření aplikace. Každý Android má v sobě databázi SQLite. Psát k ní SQL a převádět řádky na objekty ručně je zdlouhavé, tak jsem použil **Room**, knihovnu od Googlu nad SQLite. Tabulky v ní jsou obyčejné Kotlin třídy a dotazy kontroluje už při překladu.

## 3.1 Tabulky

```mermaid
%%{init: {"er": {"useMaxWidth": false}, "themeVariables": {"fontSize": "12px"}}}%%
erDiagram
    species ||--o{ caught_pokemon : "chycen jako"
    species ||--o| species_info : "detail"
    species {
        int id PK
        string name
        string types
        bool discovered
    }
    species_info {
        int speciesId PK
        string description
    }
    caught_pokemon {
        long id PK
        int speciesId FK
        string nickname
        long caughtAt
    }
    player {
        int id PK
        int pokeballs
    }
```

Stejného Pokémona můžu chytit víckrát, proto je chycený kus (`caught_pokemon`) oddělený od údajů o druhu (`species`).

## 3.2 Použití

Databázi otevírám stejně jako na cvičení přes objekt `PokeWanderDatabaseInstance` s funkcí `getDatabase(context)`, aby v aplikaci byla jen jedna. Room je ve verzi 3 (`androidx.room3`), stejné jako na cvičení.

Všechny dotazy jsou v jednom rozhraní, tzv. **DAO** (Data Access Object), takže zbytek aplikace SQL vůbec nevidí a jen volá metody. Nad metodu napíšu SQL (nebo jen `@Insert` / `@Delete`) a Room k ní při překladu vygeneruje kód. Na čtyřech metodách je celé CRUD:

```kotlin
@Dao
interface PokemonDao {

    @Insert
    suspend fun insertCaught(caught: CaughtPokemon)

    @Transaction
    @Query("SELECT * FROM caught_pokemon ORDER BY caughtAt DESC")
    fun getAllCaught(): Flow<List<CaughtWithSpecies>>

    @Query("UPDATE caught_pokemon SET nickname = :nickname WHERE id = :id")
    suspend fun rename(id: Long, nickname: String?)

    @Delete
    suspend fun deleteCaught(caught: CaughtPokemon)
}
```

`CaughtWithSpecies` je chycený Pokémon a k němu jeho řádek ze `species` (`@Relation`), `@Transaction` zajistí, že Room obě tabulky přečte najednou.

`suspend` znamená, že metoda je asynchronní, podobně jako `async`/`await` jinde. Room spustí dotaz na vlákně na pozadí, volající kód na výsledek počká a mezitím neblokuje hlavní vlákno, které kreslí obrazovku. Takovou metodu jde zavolat jen z **korutiny**: kusu kódu spuštěného přes `launch { }`, který se na volání `suspend` metody pozastaví a po výsledku pokračuje dalším řádkem. Takhle se volá přejmenování v detailu Pokémona:

```kotlin
val nickname = dialogBinding.editNickname.text.toString()
lifecycleScope.launch {
    repository.rename(item.caught, nickname)
}
```

`lifecycleScope` znamená, že se korutina sama zruší, když se obrazovka zavře.

Chtěl jsem, aby se seznam chycených Pokémonů sám upravil, když nějakého v detailu propustím (tlačítko Propustit smaže jeho řádek z `caught_pokemon`). Dotaz `getAllCaught` proto nevrací seznam, ale **Flow**: proud, který pošle nový seznam pokaždé, když se tabulka změní. Obrazovka ho jen poslouchá:

```kotlin
repository.caught.collect { list -> adapter.submitList(list) }
```

---

[← 2 Objevování Pokémonů](/konerzajakub/github-jk-pma-2026/wiki/02-‐-Objevování-Pokémonů) · [Další: 4 PokéAPI →](/konerzajakub/github-jk-pma-2026/wiki/04-‐-PokéAPI)
