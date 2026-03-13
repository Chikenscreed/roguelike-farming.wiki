Time Tracking:

Jasmin: 6h 15m

Devrim: 5h 49m

Leonhard: 8h 23min


In week two we cleared up our architecture following the composition pattern of Godot.

Also we added the hp bar for player and enemy and that player and enemy can damage each other.

If the player is damaged he flashes up for a split second and is knocked back.


## Changes:

Tile Data reworked: 
- Tiles now have Styles: used for the base visualisation. Intended to have specific enemies based on the Style
- Entrances nor represented as Numbers: enables rotating due to bitshifts

Dungeonbuilder adjusted:
- grid is now generated instead of being hard coded: Enables us to have the player upgrade the builder for longer runs
- tiles in player inventory now generated as placable tiles