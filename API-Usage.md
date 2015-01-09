## Game
Na het starten van de service zijn alle API methodes bereikbaar onder: http://lucratictactoe.cloudapp.net/game/

De Game API kent de volgende methodes:

- register
   * Parameter: name (string)
   * Stuurt je unieke PlayerId terug
- startGame
   * Parameter: playerId (string)
   * Stuurt de state van de game terug (zie [game state](https://github.com/Lucrasoft/TicTacToe/wiki/API-Results#game-state)). Als de server de eerste move heeft zal die hem gelijk doen.
- getAvailableMoves
   * Parameter: playerId (string)
   * Stuurt alle mogelijke moves terug op basis van de huidige state van de game (zie [game moves](https://github.com/Lucrasoft/TicTacToe/wiki/API-Results#game-moves))
- makeMove
   * Parameter: playerId (string)
   * Parameter: boardColumn (int)
   * Parameter: boardRow (int)
   * Parameter: cellColumn (int)
   * Parameter: cellRow (int)
   * Voert jouw move uit (wanneer legaal). De server zal daarna direct de volgende move uitvoeren. Als het spel nog niet afgelopen is wordt de nieuwe game state terug gestuurd. Anders wordt het resultaat teruggestuurd (zie [game result](https://github.com/Lucrasoft/TicTacToe/wiki/API-Results#game-result))

De methodes zijn aan te roepen als gewone HTTP request. Een voorbeeld van een aanroep van de 'register' methode is

    http://lucratictactoe.cloudapp.net/game/register?name=testengine


## Stats

Tijdens de game kunnen de resultaten van de statistieken ingezien worden onder: http://lucratictactoe.cloudapp.net/stats/

## Zelf de server draaien

Je kan tijdens het ontwikkelen ook zelf de server draaien. Hierdoor publiceer je niet direct de resultaten van je awesome engine ;) Voor het draaien van de server heb je minimaal .NET 4.5 nodig.

1. Download de server [hier](http://lucratictactoe.cloudapp.net/quine/)
2. Unzip alles uit de map naar de gewenste locatie
3. Run TicTacToeServer.exe als administrator

De server url is dan: http://localhost:9091/

Met de eigen server kun je ook een eigen server implementatie maken. Clone hiervoor het project en maak een eigen IPlayerEngine. Bouw daar een DLL van en zet die naast de server exe. In de config file (TicTacToeServer.exe.config) kun je de gebruikte server engine aanpassen.