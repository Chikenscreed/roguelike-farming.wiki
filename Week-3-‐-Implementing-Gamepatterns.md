Time Tracking:

Jasmin: 7h 30m

Devrim: 11h 8m

Leonhard: 7h 30m

This week was all about enhancing replayability of our game with the help of game patterns.

We added an skill tree facilitating a feeling of progression.

Furthermore we started including area variations in the dungeon to provide a more diverse and explore like game experience.

And we added an charakter editor based of an assetpack for more of a creative customizing feeling.

Then we also laid the foundation for item drops when enemmies are killed though this is not completely finished.

On the visual side of things we made the base doungeon tiles prettier as well as the base tiles (base tiles are not used yet) and added tiles for a forest dungeon area and a vulcano dungeon area.

Also we added in another charakter model and animations yayy!

 

## Changelog:

Dungeon Builder/ Dungeon Frame:
- POI tiiles are now generated. currently only chests. Number of POI Tiles dependened on size of Dungeon frame
- Bug fixed where rotation isn't transfered when Tile is placed on Dungeon Frame
- Different TileStyle Placeholder available. Needs finished sprites tho!


![pic](https://github.com/Chikenscreed/roguelike-farming/blob/pictures-for-blog/pictures-for-blog/POI_DifferentTileStyle_DungeonBuilder.png)


![pic](https://github.com/Chikenscreed/roguelike-farming/blob/pictures-for-blog/pictures-for-blog/DefaultRoom.png)
![pic](https://github.com/Chikenscreed/roguelike-farming/blob/pictures-for-blog/pictures-for-blog/differentTileStyle.png)

SkillTree
- Skills have resource structure to create new Skills via composition
- Skills in SkillTree connected via drawn lines
- not activated skills are grayed out, activation removes this
- lines emitted from activated Skills are colored blue
- Skills can only be activated if at least on previous connecting skill is activated. Exception: Starting Skill
- Skills get saved in player inventory -> Skill Tree remembers which skills are activated
- current skills only influence dungeon frame dimensions

![pic](https://github.com/Chikenscreed/roguelike-farming/blob/pictures-for-blog/pictures-for-blog/lockedSkillWithDesc.png)
![pic](https://github.com/Chikenscreed/roguelike-farming/blob/pictures-for-blog/pictures-for-blog/activatedSkill.png)

Character Creator
- Player can choose from a handful sprites
- Sprites are persistant to the player

Animations
- added movement animation
- added idle animation
- added dashing animation