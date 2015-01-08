## Het bord

Het bord bestaat uit 9x9 vlakken, namelijk:

- 9 hoofd vlakken
- 9 x 9 = 81 kleine vlakken

| **1** | **4** | **7** |
|:-----:|:-----:|:-----:|
| **2** | **5** | **8** |
| **3** | **6** | **9** |

Waarbij elk klein bord exact hetzelfde is.

## Game State

De game state is een string van 81 karakters, waarbij elk karakter een eigen plekje heeft op het bord.
Een karakter kan 3 verschillende waardes hebben:

- 0 = vakje is nog niet bezet
- 1 = vakje is bezet door server
- 2 = vakje is bezet door speler

Een voorbeeld game state is:
`100222000102002002122002002111000000100000000111200000000000000000000000101200000`

De game state is op te delen in 9 vlakken, namelijk voor elk hoofdvlak 9 verschillende posities:

`100222000|102002002|122002002|111000000|100000000|111200000|000000000|000000000|101200000`

Deze vlakken worden in de bovenstaande volgorde geplaatst op het speelveld:

- Linksboven = 1
- Linksmidden = 2
- Linksonder = 3
- Middenboven = 4
- etc

Per hoofdvlak geld hetzelfde systeem. Hiermee kunnen de kleine vlakjes ingevuld worden.
Als we het eerste vlak (1) invullen met bovenstaande game state krijgen we:

| **1** | **2** | **0** |
|:-----:|:-----:|:-----:|
| **0** | **2** | **0** |
| **0** | **2** | **0** |

Hier is dus duidelijk dat speler 2 gewonnen heeft.

## Game Moves

## Game Result