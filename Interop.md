**To use Interop effectively, you need to learn how the code works! [Read about it here](https://github.com/RepeatGitHub/VinkiMod/wiki/Code-Explanation).**

**Also, I'm not gonna explain how to use another mod's Interop here. You can use the [Everest Wiki](https://github.com/EverestAPI/Resources/wiki/Cross-Mod-Functionality#modinterop).**

## Graffiti compatibile characters
`AddGraffitiCharacter(string characterID)`:

Adds compatibility for a skin with the ID \<characterID\> to use graffiti.

## Custom Art Spots
`AddTextureNamespaces(string textureNamespace, string textureReplaceNamespace)`:

Adds a textureNamespace/textureReplaceNamespace, and returns the index. If it returns -1, then something in the code went wrong.

`AddArtSpotsLocation(string LevelIn)`:

Adds a new location for artSpots and hasArtSpots. (This will not break if two mods try to create the same level, but it will slightly affect performance!)

`AddArtSpots(string LevelIn, int[][] theArtSpots)`:

Adds art spots to the specified level.

`AddArtSpot(string LevelIn, int[] theArtSpot)`:

Adds a single art spot to the specified level. Slightly optimized over using AddArtSpots with only one art spot added.