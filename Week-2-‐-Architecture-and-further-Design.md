Time Tracking:

Jasmin: 6h 15m

Devrim: 5h 49m

Leonhard: 8h 23min


In week two we focused on cleaning up our architecture following the composition pattern.

Also we added the hp bar for player and enemy and that player and enemy can damage each other.
If the player is damaged he flashes up for a split second and is knocked back.


## Changes:

Tile Data reworked: 
- tiles now have Styles: used for the base visualisation. Intended to have specific enemies based on the Style
- entrances nor represented as Numbers: enables rotating due to bitshifts

Dungeonbuilder adjusted:
- grid is now generated instead of being hard coded: Enables us to have the player upgrade the builder for longer runs
- tiles in player inventory now generated as placable tiles

HP Bar added:
- player and Enemy have a HP bar now and can damage each other
- player flashes up for a split second when damaged

Architecture Cleanup:
- architecture was cleaned up to follow composition pattern which is best practice in Godot