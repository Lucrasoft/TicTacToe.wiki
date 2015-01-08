## Game
Na het starten van de service zijn alle API methodes bereikbaar onder: http://localhost:9091/game/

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

## Stats

Tijdens de game kunnen de resultaten van de statistieken ingezien worden onder: http://localhost:9091/stats/