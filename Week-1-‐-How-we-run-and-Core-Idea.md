AI Policy:

Can be used as support for coding but you have to understand your code.
AI should not be used for graphics or music.

Time:

Each week per person: 7h 30m

Core Game Idea:

The core idea is a 2D Topdown Roguelike Game, where the player builds his way through the dungeon with tiles. These Tiles can be dropped by enemies as well as can be crafted using self grown and collected crops. Crops can be attained by farming them yourself in your base. 

Time Tracking:

Jasmin: 13h 44m

Devrim: 13h 32m

Leonhard: 7h 50min


What does our Prototype include?:

For our first functional prototype we went for rapidly developing the core features of our game. For visuals we used placeholders, that will be replaced with our own assets when we decide about the design and aesthetics of the game. 

First when you load into the game you land in our main menu. Its visually bland until now but functional, but of course well make it pretty later:

![Menu-Week-1](https://github.com/Chikenscreed/roguelike-farming/raw/pictures-for-blog/pictures-for-blog/Menu-Week-1.png?raw=true)

Then after you click start you land in the home area. This is the area were the player starts dungeon runs from and where he comes back to after each run. Here the player also can plant the crops:

![Home-Base-Week-1](https://github.com/Chikenscreed/roguelike-farming/raw/pictures-for-blog/pictures-for-blog/Home-Base-Week-1.png?raw=true)

After that you can click on enter the dungeon to brought to this building screen. Here the player needs to build his way to the end room marked by the star at the moment. The current starting point is on the upper left corner. Tiles can be placed by dragging them in, they snap in place where let go. This way the player can build his way through the dungeon:

![Dungeon-Builder-Week-1](https://github.com/Chikenscreed/roguelike-farming/raw/pictures-for-blog/pictures-for-blog/Dungeon-Builder-Week-1.png?raw=true)

![Dungeon-Builder-Week-1-ver2](https://github.com/Chikenscreed/roguelike-farming/raw/pictures-for-blog/pictures-for-blog/Dungeon-Builder-Week-1-ver2.png?raw=true)

Then you can click submit dungeon and it spawns you into the dungeon and you can go explore!!! Though to admit it theres not much to discover yet but some grotesque static creature (future enemies) and maybe a room with a treasure ;). And of course our goal the star touching it brings you back into the homebase restarting the game loop. Here some more pictures:

![Dungeon-Spawn-Week-1](https://github.com/Chikenscreed/roguelike-farming/raw/pictures-for-blog/pictures-for-blog/Dungeon-Spawn-Week-1.png?raw=true)

![Dungeon-Treasure-Week-1](https://github.com/Chikenscreed/roguelike-farming/raw/pictures-for-blog/pictures-for-blog/Dungeon-Treasure-Week-1.png?raw=true)

![Dungeon-Goal-Week-1](https://github.com/Chikenscreed/roguelike-farming/raw/pictures-for-blog/pictures-for-blog/Dungeon-Goal-Week-1.png?raw=true)

## Changelog:

- TileSystem:
> - DungeonBuilder: A 3x3 grid where DungeonRoomTiles can be placed to your hearts content. The exit is pregenerated
> - Tiles placeable via drag and drop. With right click the tile can be removed
> - Tiles: have different entrances and may contain a chest, the exit or an enemy
> - Player traverses the dungeon they previously build. Meaning if the player wants to go through a door but there is no entrance in the next room corresponding, the player cannot go through there
> - Complementary, if the player walks through an entrance with no room behind it, they fall into the void and get teleported back to the middle of the previous room

- Farming Base:
> - Soil: The only place where you can plant seeds
> - Planting: when the player is on soil he can plant a seed (right now by pressing the E Key)
> - Growing: The crops can grow. Right now you can grow all crops by pressing a button. This will be changed in the future
> - Dungeon: You can enter the dungeon from the base. Right now only via a button. This will be changed in the future.

- Charakter Movement:
> - WASD for going up, down, left and right
> - e for interacting and planting crops
> - space bar for DASH
> - Dashing makes you not collide with enemies Yay!
> - changing direction of sprite determined by direction he walks in (left and right only rn)