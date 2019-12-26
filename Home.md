# vue-minesweeper

If you ever played the classic [Microsoft Minesweeper](https://en.wikipedia.org/wiki/Microsoft_Minesweeper) before it was removed in Windows 8, then you may already be aware of the rules of the game. But if not, here is the basic idea...

A game of minesweeper involves a 2-dimensional grid containing covered square tiles. Under each tile could be a mine or an empty square. The number of mines and tiles depends on the game mode and can be customised if desired. The aim of the game is to identify ever tile that contains a mine, while uncovering every tile that is not a mine. So that mines can be identified, the player can leave a flag on a tile that they suspect to be a mine.

To allow the player to identify which tiles contain a mine, each empty tile will show a number when it is uncovered. This digit represents the total number of mines surrounding the tile, including diagonal directions, to a maximum of 8. If the player clicks on a tile that is surrounded by no mines at all, then every other connecting cell with no surrounding mines will be revealed, along with their surrounding number cells.

The simplistic nature of the game makes it easy to learn, but hard to master. Players who are able to complete an expert grid can then challenge themselves to doing it in as quick a time as possible.

This wiki page will eventually contain more information such as tips for playing, a user guide for the app, and possibly even an explanation of some of the code.