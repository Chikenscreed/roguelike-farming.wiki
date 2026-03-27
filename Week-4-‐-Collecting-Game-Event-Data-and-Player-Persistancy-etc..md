Jasmin: 10h 0m

Devrim: 10h 43m

Leo: 7h 23m

This week we focused on getting the core systems to actually talk to each other and stay saved. We moved away from temporary sessions and started implementing proper persistence so that your progress actually carries over when you close and reopen the game.

A big part of the work also went into the backend for data analysis. We're now exporting specific events like player deaths, hits, and tile placement to Excel. This should help us balance the difficulty once we see how people are actually playing. We also spent a lot of time on the player experience—adding actual animations for combat and farming, and making the enemies a bit more reactive so they actually chase you down and drop loot.

We did hit a bit of a wall with the Point of Interest (POI) tile placement. The logic for where special rooms should spawn is a lot more complicated than we initially thought, and our recent attempts didn't really work out, so that's still a work in progress.

## Changelog:

persistence:
- playerData now saved persistantly
- playerData loaded upon entering game

DungeonBuilder:
- placable Tiles have counte runderneath them showing how many the player has
- when 0 tiles remaining, the tile is grayed out and not usable anymore
- when tile gets placed over tile taht was placed by the player, the replaced tile gets put back into the inventory

Collectable Items:
- Items have resources to store their data
- pickableItems scene: Add the resource to collect the item. Item gets automatically added to player inventory

SkillTree:
- Skills can have required items to unlock them

Analysis:
- exel of the following events:
> - tilesPlaced
> - RoomsTraversed
> - playerGotHit
> - playerDeath

reworked POI Tile placement:
Algorithm is more complex then thought. Currently our attempts were not successfull so far 

Player:
- added Sword Attack with Animation
- added animation for placing soil with a hoe

Farming Base: 
- changed Soil to be placed by the player

Enemies:
- enemy now follow the player
- when near enough the enemies attack
- enemies now drop loot which you can pick up