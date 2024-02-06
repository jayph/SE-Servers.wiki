Quantum Hangar is a plugin that runs on the Torch server. It provides storage for grids (ships and stations) that aren't currently being used. These grids can be restored from the hangar at the player's convenience.

The primary purpose for the Quantum Hangar is to reduce load on the server by removing grids that aren't currently needed.

All hangar commands are entered in the in-game chat dialog. They start with '!hangar' or '!h' (no quotes).

## Storing a grid
Look at the grid you want to store. Open the chat dialog. Type '!hangar save'. The grid is removed from the server and stored in the Quantum Hangar.

## Listing Grids in the hangar
Open the chat dialog and type '!hangar list'. A list of you grids in the hangar will be displayed next to a number. This number is used when you want to restore a grid. Note that adding and removing grids can change the numbering in this list, so check the lst before restoring a grid.

## Restoring Grids
First, determine the number of the grid you want to restore using the '!h list' command. Then open the chat dialog and type '!h load #', where '#' is the number you received from the 'list' command. The grid will be loaded in the server at a location near you.