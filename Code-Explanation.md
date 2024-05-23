There are a few important variables in the mod's module that are quite important to understand if you plan on forking, contributing, or adding compatibility for this mod.

## Miscellaneous
### graffitiUsers
This one is a simple array with all of the graffiti-compatible characters. (This also includes the silhouette variants by including their SkinName from SkinModHelperConfig.yaml too.)
### alsoReplace
This array uses multiple of **int[a,b]** within. For each one, the code checks if the texture¹ of index a is replaced, and if it is, it also replaces the texture¹ of index b.

## Key
¹ - (The texture this refers to is the index in textureNamespaces and textureReplaceNamespaces.)