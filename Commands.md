# BlockSniper Commands<a href="https://github.com/BlockHorizons/BlockSniper"><img src="https://github.com/BlockHorizons/BlockSniper/blob/master/resources/BlockSniperLogo.png" width="50" height="50" align="right"></a>

Every command available will be listed here. 

---

### Brush Command
The brush command allows you to change properties of the Brush, which is a Golden Carrot. The Brush command is the most important command of BlockSniper. For a full list of types and shapes, please refer to the [Types and Shapes Documentation](https://github.com/BlockHorizons/BlockSniper/wiki/Types-and-Shapes).

|Command|Usage|Description|Aliases|Permission|
|-------|-----|-----------|-------|----------|
|/brush|/brush [parameter] [value]|Changes properties of the Brush|/b|blocksniper.command.brush

#### Parameters
|Parameter|Usage|Description|Default|Alias|
|---------|-----|-----------|-------|-----|
|Preset|preset [new/delete/list]|Add, delete or list presets|-|pr|
|Reset|reset|Resets brush to default|-|re|
|Size|size [number]|Changes the brush size|1|si|
|Shape|shape [shape]|Changes the brush shape|Sphere|sh|
|Type|type [type]|Changes the brush type|Fill|ty|
|Blocks|blocks [block[,block2]]|Changes the brush blocks|Stone|bl|
|Height|height [number]|Changes the brush height for cylinders and cuboids|1(true)|he|
|Obsolete|obsolete [block[,block2]]|Changes the brush obsolete for replacing|Air|ob|
|Perfect|perfect [0/1]|Changes spheres to (non-)perfect spheres|1(true)|pe|
|Decrement|decrement [0/1]|Changes brush to (non-)decrementing brush|0(false)|de|
|Hollow|hollow [0/1]|Changes brush to (non-)hollow brush|0(false)|ho|
|Biome|biome [name]|Changes the biome for biome brush|plains|bi|
|Tree|tree [name/ID]|Changes the tree type for tree brush|oak|tr|
---

### Clone Command
The Clone command allows copying or making a template from the given selection. If you chose a template, it will be saved to a file and a name for the template needs to be given. If you chose a copy, no name is needed.

|Command|Usage|Description|Aliases|Permission|
|-------|-----|-----------|-------|----------|
|/clone|/clone [parameter] [radiusXheight] [name]|Clones the area you are watching||blocksniper.command.clone|

#### Parameters
|Parameter|Usage|Description|
|---------|-----|-----------|
|Template|template [radiusXheight] [name]|Clones the block selection to a sharable file in the templates folder|
|Copy|copy [radiusXheight]|Clones the block selection virtually to paste later|

---

### Paste Command
The Paste command allows pasting the latest copy or template from a file to your world. Templates can be downloaded from other sources to paste in your world.

|Command|Usage|Description|Aliases|Permission|
|-------|-----|-----------|-------|----------|
|/paste|/paste [parameter] [name]|Pastes the given copy or template on the location looked at||blocksniper.command.paste|

#### Parameters
|Parameter|Usage|Description|
|---------|-----|-----------|
|Template|template [name]|Imports the given template from the file and pastes it on the location looked at|
|Copy|copy|Pastes the latest copy on the location looked at|

---

### Undo Command
The Undo Command allows you to revert the last modification done, for when you make a mistake.

|Command|Usage|Description|Aliases|Permission|
|-------|-----|-----------|-------|----------|
|/undo|/undo [amount]|Undoes the last modification done||blocksniper.command.undo

---

### BlockSniper Command
The BlockSniper command allows you to list or change some plugin related stuff.

|Command|Usage|Description|Aliases|Permission|
|-------|-----|-----------|-------|----------|
|/blocksniper|/blocksniper [reload/language] [lang]|Get information or change things related to the plugin|/bs|blocksniper.command.blocksniper|

---