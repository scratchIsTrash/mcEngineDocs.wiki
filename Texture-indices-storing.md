Texture indices are stored in a list named **texture indice**, and contain information about the #'s of where the texture raw information is stored in another list named **texture instructions**.

Each block ID is linked to multiple textures, and the engine chooses witch one to use depending on the ID, on-screen size of that block, face normal and block direction. In the future, it will also consider block states (like on/off for redstone).

## Texture indice formatting
Each line of the list is linked to a block ID with it's position (#)

The first letter of the line indicates the texture type (u, t, ...)

* **e** for blocks that have the same texture on all faces
* **t** for blocks that have the same texture on the sides, and another one for top/bottom
* **y** same as **t**, but the top/bottom textures are different

![Types](https://raw.githubusercontent.com/scratchIsTrash/mcEngineDocs/refs/heads/main/types.svg)

_(more types will be added)_

Then, the primary normals are declared, each one with its textures (u type goes straight to texture amount):

* **u** for up

* **d** for down

* **s** for side (can be x+- or z+-)

Inside each 'normal', multiple textures are stored, so the engine can choose witch one to use based on the screen size of that face.

First, the amount of textures is stated with a number, followed by x. Then, the texture #'s are stated with a coma before the number. For example:
* 3x,1,13,46

In the example, the "3" indicates that there are three available textures, and then the #'s of each textures are indicated (starting with a ,).

### Full example:
* yu2x,1,23d1x,34s3x,56,67,89

Breakdown:
* Texture has same texture for all horizontal sides, but different ones for upper and bottom face.
* Top face has 2 different textures, the first one will be used for distant blocks and the second one, for closer blocks.
* Bottom face has one texture, that will be used no matter the distance to the block.
* Side faces have 3 textures. The engine will choose the best texture depending on the on-screen size of that face.

> Note that faces are independent and each one has a different on-screen size, so different textures could be used for different sides even if the faces have the same textures declared.