The battleship game will be based off two screens per player. One screen will display the players hit and miss locations 
(indicated by red and white pins) and the other will keep track of where the player has put their ships at which x y location.

Players firstly click on which size ship they want to place first. there are 5 sizes of ships. they must click sequential positions horizontally or vertically to determine there placement. The ships positions are stored in arrays. Players are not allowed to overlap ships, however they can touch

The game will start by a player clicking "draw number" a random number between 0-10 will display on a ticket to determine who starts the game first. similarly, player 2 also draws a ticket.

Once the player order is determined. The first player takes a turn at click on a coordinate on their "hit screen", This coordinate is determined using a swingame pointinrect function to get the x y position. the position will cycle over the opponents "Ship arrays" and determine if a hit was detected or not.

Now the other players turn. In turn the process is repeated over and over until each index in the array of a players ship has registered a hit, and then the ship is destroyed.

The game ends when a player has no more ships to use.

The five ships to be used are:

Carrier, with five holes
Battleship, with four holes
Cruiser, with three holes
Submarine, with three holes
Destroyer, with two holes