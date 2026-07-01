Texture indices are stored in a list named **texture indice**, and contain information about the #'s of where the texture raw information is stored in another list named **texture instructions**.

Each block ID is linked to multiple textures, and the engine chooses witch one to use depending on the ID, face normal and block direction. In the future, it will also consider block states (like on/off for redstone).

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

Inside each 'normal', one texture is defined. The engine gets to decide how much detail to draw the textue with, depending on the on-screen size of that face.

### Full example:
* yu1d2s3

Breakdown:
* Texture has same texture for all horizontal sides, but different ones for upper and bottom face.
* Top face will use texture 1
* Bottom face will use texture 2
* Side faces will use texture 3

> Note that faces are independent and each one has a different on-screen size, so the rendered texture may be different for each side even if the faces have the same textures declared.