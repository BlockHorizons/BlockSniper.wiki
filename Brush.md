# BlockSniper Brush<a href="https://github.com/BlockHorizons/BlockSniper"><img src="https://github.com/BlockHorizons/BlockSniper/blob/master/resources/BlockSniperLogo.png" width="50" height="50" align="right"></a>
BlockSniper's main purpose is making editing your world very easy and fast. This is done using the Brush. The Brush is a Golden Carrot. It will activate everytime you hold it and tap the ground, or hold as if you were to destroy a block in the air. It will then create the given shape and type with the given radius on the target block, up to 100 blocks away from you. 

BlockSniper's Brush is very powerful, and giving permission for it should be done with care. BlockSniper is **not** responsible for any harm done using the plugin.

As of the big 2.0.0 update of BlockSniper, the plugin now opens up a GUI to adjust brush properties with a fancy interface, instead of having to memorise every one of the commands. By default, automatic GUI opening is set to true. This means that the GUI will automatically open when switching hotbar slot to the brush item. Brushing itself is still the same as the good old version.
You can always manually open the GUI with /b to open up the complete menu.

|Property|Usage|Description|Default|
|---------|-----|-----------|-------|
|Size|[size: number]|Changes the brush size|1|
|Shape|[shape: text]|Changes the brush shape|Sphere|
|Type|[type: text]|Changes the brush type|Fill|
|Blocks|[block[,block2]: text]|Changes the brush blocks|Stone|
|Height|[height: number]|Changes the brush height for cylinders and cuboids|1(true)|
|Obsolete|[block[,block2]: text]|Changes the brush obsolete for replacing|Air|
|Perfect|[perfect: bool]|Changes spheres to (non-)perfect spheres|1(true)|
|Decrement|[decrement: bool]|Changes brush to (non-)decrementing brush|0(false)|
|Hollow|[hollow: bool]|Changes brush to (non-)hollow brush|0(false)|
|Biome|[biome: text]|Changes the biome for biome brush|plains|
|Tree|[tree: text]|Changes the tree type for tree brush|oak|

For more information about the brush command, head over to the [Brush Command](https://github.com/BlockHorizons/BlockSniper/wiki/Commands#brush-command) page.
For more information about the brush shapes and types, head over to the [Types and Shapes](https://github.com/BlockHorizons/BlockSniper/wiki/Types-and-Shapes) page.