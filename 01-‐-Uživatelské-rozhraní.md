Mobilní aplikaci jsem dělal poprvé. Programovat umím, ale Android jsem neznal, tak jsem začal kostrou: obrazovky, přepínání mezi nimi a jednotný vzhled, zatím bez hry.

## 1.1 Projekt a záložky

Projekt jsem založil stejně jako na cvičení: šablona **Empty Views Activity**, jazyk Kotlin a vzhled v XML layoutech. Minimální verze Androidu je 7.0 (API 24).

Chtěl jsem čtyři záložky se spodní lištou: Toulání, Chycení, Pokédex a Info.

<img src="/konerzajakub/github-jk-pma-2026/wiki/images/toulani.png" width="180"> <img src="/konerzajakub/github-jk-pma-2026/wiki/images/chyceni.png" width="180"> <img src="/konerzajakub/github-jk-pma-2026/wiki/images/pokedex.png" width="180"> <img src="/konerzajakub/github-jk-pma-2026/wiki/images/info.png" width="180">

Na Androidu je každá celá obrazovka **aktivita**. Kdyby každá záložka byla aktivita, lišta by se při přepnutí překreslila s celou obrazovkou. Proto jsem použil **fragmenty**: kusy obrazovky, které se dají vyměnit uvnitř jedné aktivity. Aplikace má jednu hlavní aktivitu, dole lištu (`BottomNavigationView`) a nad ní místo, do kterého se po kliknutí vloží fragment dané záložky.

Obrazovka chytání a detail Pokémona zabírají celý displej a lištu nepotřebují, ty jsou jako samostatné aktivity.

Texty, které uživatel vidí, jsou česky v `strings.xml`, kód je anglicky.

## 1.2 Vzhled

### Hlavička

Záložky i obrazovka chytání mají nahoře stejnou červenou hlavičku: vlevo název, vpravo štítek s číslem. Na Toulání ukazuje počet Pokéballů, na Chycení obsazené místo v inventáři, v Pokédexu počet objevených Pokémonů.

<img src="/konerzajakub/github-jk-pma-2026/wiki/images/hlavicky.png" width="480">

Nechtěl jsem ji kopírovat do každého layoutu. XML layouty umí vložit jiný layout přes `<include>`, tak je hlavička jednou ve `view_header.xml` a text se jí nastavuje přes malou třídu `Header`.

### Edge-to-edge

Nové verze Androidu kreslí aplikaci i pod stavový řádek s hodinami. Chtěl jsem, aby tam pokračovala červená hlavička, ale text nesmí být pod hodinami. Android aplikaci pošle **insets**, tedy kolik místa zabírá stavový řádek a spodní lišta systému, a o tolik obsah odsadím.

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
