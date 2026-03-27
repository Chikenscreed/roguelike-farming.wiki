Jasmin: 10h 0m

Devrim: 10h 43m

Leo: 7h 30m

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