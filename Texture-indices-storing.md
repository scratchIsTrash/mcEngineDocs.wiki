Texture indices are stored in a list named **texture indice**, and contain information about the #'s of where the texture raw information is stored in another list named **texture instructions**.

Each block ID is linked to multiple textures, and the engine chooses witch one to use depending on the ID, on-screen size of that block, face normal and block direction. In the future, it will also consider block states (like on/off for redstone).

## Texture indice formatting
Each line of the list is linked to a block ID with it's position (#)

The first letter of the line indicates the texture type (u, t, ...)

* **e** for blocks that have the same texture on all faces
* **t** for blocks that have the same texture on the sides, and another one for top/bottom
* **y** same as **t**, but the top/bottom textures are different

_(more types will be added)_

Then, the primary normals are declared, each one with its textures (u type goes straight to texture amount):

* **u** for up

* **d** for down

* **s** for side (can be x+- or z+-)

Inside each 'normal', multiple textures are stored, so the engine can choose witch one to use based on the screen size of that face.

First, the amount of textures is stated with a number, followed by x. Then, the texture #'s are stated with a coma before the number. For example:
* 3x,1,13,46

In the example, the "3" indicates that there are three available textures, and then the #'s of each textures are indicated (starting with a ,).