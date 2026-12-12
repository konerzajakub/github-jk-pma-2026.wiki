Mobilní aplikaci jsem dělal poprvé. Programovat umím, ale Android jsem neznal, tak jsem začal kostrou: obrazovky, přepínání mezi nimi a jednotný vzhled, zatím bez hry.

## 1.1 Projekt a záložky

Projekt jsem založil stejně jako na cvičení: šablona **Empty Views Activity**, jazyk Kotlin a vzhled v XML layoutech. Minimální verze Androidu je 7.0 (API 24).

Chtěl jsem čtyři záložky se spodní lištou: Toulání, Chycení, Pokédex a Info.

<img src="/konerzajakub/github-jk-pma-2026/wiki/images/toulani.png" width="180"> <img src="/konerzajakub/github-jk-pma-2026/wiki/images/chyceni.png" width="180"> <img src="/konerzajakub/github-jk-pma-2026/wiki/images/pokedex.png" width="180"> <img src="/konerzajakub/github-jk-pma-2026/wiki/images/info.png" width="180">

Na Androidu je každá celá obrazovka **aktivita**. Kdyby každá záložka byla aktivita, lišta by se při přepnutí překreslila s celou obrazovkou. Proto jsem použil **fragmenty**: kusy obrazovky, které se dají vyměnit uvnitř jedné aktivity. Aplikace má jednu hlavní aktivitu, dole lištu (`BottomNavigationView`) a nad ní místo, do kterého se po kliknutí vloží fragment dané záložky.

Obrazovka chytání a detail Pokémona zabírají celý displej a lištu nepotřebují, ty jsou jako samostatné aktivity.

Fragment do místa v aktivitě vkládám stejně jako na cvičení s fragmenty: `supportFragmentManager.beginTransaction().replace(...)`. Každé tlačítko lišty vymění obsah za nový fragment své záložky.

Texty, které uživatel vidí, jsou česky v `strings.xml`, kód je anglicky.

### Propojení XML s kódem

Ke každému prvku z layoutu se z kódu dostanu přes **ViewBinding**. Po zapnutí v `build.gradle.kts` (`buildFeatures { viewBinding = true }`) Android Studio vyrobí ke každému layoutu třídu, například `FragmentWanderBinding` k `fragment_wander.xml`, a v ní je každý prvek s `android:id` jako vlastnost: `binding.btnAction`, `binding.textStatus`. Nemusím hledat prvky přes `findViewById` a překladač pohlídá, že prvek existuje.

Ve fragmentu se binding vytváří v `onCreateView` a v `onDestroyView` se nastaví na `null`, protože fragment může žít déle než jeho obrazovka.

## 1.2 Vzhled

### Hlavička

Záložky i obrazovka chytání mají nahoře stejnou červenou hlavičku: vlevo název, vpravo štítek s číslem. Na Toulání ukazuje počet Pokéballů, na Chycení obsazené místo v inventáři, v Pokédexu počet objevených Pokémonů.

<img src="/konerzajakub/github-jk-pma-2026/wiki/images/hlavicky.png" width="480">

Nechtěl jsem ji kopírovat do každého layoutu. XML layouty umí vložit jiný layout přes `<include>`, tak je hlavička jednou ve `view_header.xml`. Když má `<include>` své `android:id`, ViewBinding ho zpřístupní jako vnořený binding, takže text nastavím jedním řádkem:

```kotlin
binding.header.textHeaderTitle.text = getString(R.string.tab_wander)
```

Ikona Pokéballu ve štítku je v XML přes `android:drawableStart`.

### Edge-to-edge

Nové verze Androidu kreslí aplikaci i pod stavový řádek s hodinami. Chtěl jsem, aby tam pokračovala červená hlavička, ale text nesmí být pod hodinami. Android aplikaci pošle **insets**, tedy kolik místa zabírá stavový řádek a spodní lišta systému, a o tolik obsah odsadím. Je to stejný kód, jaký má každá nová aktivita ze šablony. Navíc jsem jen v `enableEdgeToEdge` nastavil `SystemBarStyle.dark`, aby ikony ve stavovém řádku byly na červené hlavičce bílé.

## 1.3 Navigace

```mermaid
%%{init: {"flowchart": {"useMaxWidth": false}, "themeVariables": {"fontSize": "12px"}}}%%
flowchart LR
    M["Hlavní aktivita<br>spodní lišta"] --> T[Toulání]
    M --> C[Chycení]
    M --> P[Pokédex]
    M --> I[Info]
    T -- "číslo Pokémona" --> CA[Obrazovka chytání]
    C -- "id chyceného" --> D[Detail Pokémona]
```

Aktivita se otevírá přes **Intent**, do kterého se dají přibalit hodnoty. Posílám jen číslo: obrazovka chytání dostane číslo Pokémona (1–151), detail id chyceného Pokémona. Zbytek si obrazovka načte sama.

---

[Další: 2 Objevování Pokémonů →](/konerzajakub/github-jk-pma-2026/wiki/02-‐-Objevování-Pokémonů)
