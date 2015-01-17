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

De game state is een string welke bestaat uit 2 delen (gesplitst op komma):
- Deel 1: de state van de game (later benoemd als de **game state**)
- Deel 2: de laatste move van de server (later benoemd als de **server move**)

Een voorbeeld van een volledige game state is:
`100222000102002002122002002111000000100000000111200000000000000000000000101200000,0100`

#### Deel 1: **game state**
Deel 1 (**game state**) is een string van 81 karakters (of 82 karakters, zie [game result](https://github.com/Lucrasoft/TicTacToe/wiki/API-Results#game-result), waarbij elk karakter een eigen plekje heeft op het bord.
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

#### Deel 2: **server move**
Deel 2 (**server move**) is een string van 4 karakters, waarbij elk karakter de volgende betekenis heeft:

- Karakter 1: BoardColumn
- Karakter 2: BoardRow
- Karakter 3: CellColumn
- Karakter 4: CellRow

Met deze informatie kun je bepalen op welk vakje de server zijn laatste move heeft gedaan, en in welk hoofdvak jij de volgende zet kunt doen.

#### Van GameState Index naar column/row presentatie

Beschouw de Gamestate als array van 81 items, 0-based index. 
Het kan zijn dat je het makkelijker vind om het spel te zien als een multidimensionele array zoals : [col][row][col][row]
 
Met daarin de eerst [col][row] om een bepaald TicTacToe board te vinden , en de tweede [col][row] combi om daarin het vakje te vinden.

En bepaald hokje is dan te benaderen via
BoardColum  van 0..2
BoardRow    van 0..2
en daarbinnen dan 
CellColumn van 0..2
CellRow van 0..2

Nu had je dat vast zelf kunnen vinden, maar we maken het jullie graag makkelijk.
De vertaling van de index van de gamestate naar deze column row is in pseudocode :

    BoardColumn = (index div 9) div 3
    BoardRow    = (index div 9) mod 3
    CellColumn  = (index mod 9) div 3
    CellRow     = (index mod 9) mod 3



## Game Moves

Deze functie is optioneel. Je hoeft hem niet te gebruiken. 
Je kan zelf ook de valide moves uitzoeken.

De game moves is een string van 81 karakters, waarbij elk karakter een eigen plekje heeft op het bord.
Een karakter kan 2 verschillende waardes hebben:

- N = dit is voor jouw beurt **geen** geldige zet
- Y = dit is voor jouw beurt **wel** een geldige zet

Een voorbeeld game moves is:
`NYYYYYYYYNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNN`

De game moves is op te delen in 9 vlakken, namelijk voor elk hoofdvlak 9 verschillende posities:

`NYYYYYYYY|NNNNNNNNN|NNNNNNNNN|NNNNNNNNN|NNNNNNNNN|NNNNNNNNN|NNNNNNNNN|NNNNNNNNN|NNNNNNNNN`

Deze vlakken worden in de bovenstaande volgorde geplaatst op het speelveld:

- Linksboven = 1
- Linksmidden = 2
- Linksonder = 3
- Middenboven = 4
- etc

Per hoofdvlak geld hetzelfde systeem. Hiermee kunnen de kleine vlakjes ingevuld worden.
Als we het eerste vlak (1) invullen met bovenstaande game moves krijgen we:

| **N** | **Y** | **Y** |
|:-----:|:-----:|:-----:|
| **Y** | **Y** | **Y** |
| **Y** | **Y** | **Y** |

Uit deze game moves kunnen we opmaken dat we alleen vakjes mogen inkleuren in het linker boven vlak.

## Game Result

Aan het einde van een game wordt een resultaat teruggestuurd. Het einde van de game is te herkennen aan het feit dat het resultaat uit 82 karakters bestaat:

- De eerste 81 karakters is de game state zoals deze op de server bekend is.

Het laatste karakter geeft het resultaat van van de game weer:

- 1 = de server heeft de game gewonnen
- 2 = de player heeft dit potje gewonnen
- 3 = de game is geëindigd in een gelijkspel