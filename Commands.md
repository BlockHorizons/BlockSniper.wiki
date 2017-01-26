# BlockSniper Commands

Every available command will be listed here. 

---

### Brush Command
The brush command allows you to change properties of the Brush, which is a Golden Carrot. The Brush command is the most important command of BlockSniper.

|Command|Usage|Description|Aliases|
|-------|-----|-----------|-------|
|/brush|/brush <parameter> <value>|Changes properties of the Brush|/b|

#### Parameters
|Parameter|Usage|Description|Default|
|---------|-----|-----------|-------|
|Size|size [number]|Changes the brush size|1|
|Shape|shape [shape]|Changes the brush shape|Sphere|
|Type|type [type]|Changes the brush type|Fill|
|Blocks|blocks [block[,block2]]|Changes the brush blocks|Stone|
|Height|height [number]|Changes the brush height for cylinders and cuboids|1|
|Obsolete|obsolete [block]|Changes the brush obsolete for replacing|Air|
|Perfect|perfect [0/1]|Changes spheres to (non-)perfect spheres|1(true)|

---

### Clone Command
The Clone command allows copying or making a template from the given selection. If you chose a template, it will be saved to a file and a name for the template needs to be given. If you chose a copy, no name is needed.

|Command|Usage|Description|Aliases|
|-------|-----|-----------|-------|
|/clone|/clone [parameter] [radiusXheight] [name]|Clones the area you are watching||

#### Parameters
|Parameter|Usage|Description|Default|
|---------|-----|-----------|-------|
|Template|template [radiusXheight] [name]|Clones the block selection to a sharable file in the templates folder|
|Copy|copy [radiusXheight]|Clones the block selection virtually to paste later|

---
