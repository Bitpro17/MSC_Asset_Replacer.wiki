**Experimental!**

Create a new file into the assets folder  of this mod or any subfolder inside it, and call it _whatever_.json

Into this file you can copy the following as an example:
```
{
   "meshes":[
      {
         "objFile":"example.obj",
         "hexColor":"#FF0000",
         "metallic":0.1,
         "glossiness":0.69,
         "targetName":"furdice"
      },
      {
         "objFile":"another_example.obj",
         "textureFile":"grille_material.png",
         "mode":1,
         "targetName":"grille gt(Clone)"
      },
   ]
}
```
So basically you can put as many of these json objects into the array as you want and you can add more fields to modify the meshes as you wish:)
If you have trouble finding correct target name, you can look at [this page](https://github.com/Bitpro17/MSC_Asset_Replacer/wiki/Finding-mesh-object-name-with-developer-toolset-2)

| **Name**       | **Type**   | **Description**                                                                                                                                       | **Default Value** |
|----------------|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|
|                |            |                                                                                                                                                       |                   |
| **objFile**    | **string** | **the name of the mesh file, must be in the same folder as the json file. (file must be .obj file)**                                                  | **REQUIRED**      |
| **targetName** | **string** | **the name of the in game mesh or GameObject to replace.**                                                                                            | **REQUIRED**      |
| textureFile    | string     | the name of the texture file, must be in the same folder as the json file. (supported formats: .dds, .jpg, .png, .tga)                                | ---               |
| hexColor       | string     | the color of the object in hex RRGGBB or RRGGBBAA format. Model will be transparent if alpha isn't at max                                             | full white        |
| metallic       | float      | defines the look of the material, range from 0.0 to 1.0.                                                                                              | 0.0               |
| glossiness     | float      | defines the look of the material, range from 0.0 to 1.0.                                                                                              | 0.5               |
| mode           | integer    | if set to 0, targetName defines the name of the mesh to replace. If set to 1, defines the name of the GameObject which should have its mesh replaced. | 0                 |