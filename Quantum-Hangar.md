## What are the commands?
* `!h save` - while looking at the grid will store it in the hangar
* `!h list` - will display in the chat window a list of grids in the hangar and their id numbers
* `!h load #` - will load the grid specified by the number in the player's location
* `!h load # false` - will load the grid specified by the number at the grid's original position

## What is Quantum Hangar?
Quantum Hangar is a plugin that runs on the Torch server. It provides storage for grids (ships and stations) that aren't currently being used. These grids can be restored from the hangar at the player's convenience.

The primary purpose for the Quantum Hangar is to reduce load on the server by removing grids that aren't currently needed.

All hangar commands are entered in the in-game chat dialog. They start with '!hangar' or '!h' (no quotes).

## Storing a grid
Look at the grid you want to store. Open the chat dialog. Type `!hangar save` (or `!h save`). The grid is removed from the server and stored in the Quantum Hangar, including all materials on the grid.

## Listing Grids in the hangar
Open the chat dialog and type `!hangar list` (or `!h list`). A list of you grids in the hangar will be displayed next to a number. This number is used when you want to restore a grid. Note that adding and removing grids can change the numbering in this list, so check the lst before restoring a grid.

## Restoring Grids
First, determine the number of the grid you want to restore using the `!h list` command. Then open the chat dialog and type `!hangar load #` (or `!h load #`), where '#' is the number you received from the 'list' command. The grid will be loaded in the server at the location where it was when it was saved. To load it near the player, add 'true' to the end of the command, as in, `!h load # true`.
