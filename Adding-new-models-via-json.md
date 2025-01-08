**Experimental!**

Create a new file into the assets folder  of this mod or any subfolder inside it, and call it _whatever_.json

Into this file you can copy the following as a bare minimum:
```
{
   "meshes":[
      {
         "objFile":"example.obj",
         "targetName":"furdice",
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

**Example of using more fields:**

note that this of course doesn't work copy pasted because of the comments

```
{
   "meshes":[
      {
         "objFile":"bumper.obj",
         "mode":1,                           The mesh name of grille gt is empty, so we need to target the name of the object itself like this.
         "targetName":"grille gt(Clone)",    Now this is the name of the object itself
         "hexColor":"#FF00FF7A",             Make it color purple and half transparent
         "metallic":0.85,                    This determines how much it reflects light of the environment, set it to 85%
         "glossiness":0.7,                   This determines how smooth the surface looks like
      },
      {                                      You can just put as many of these into single files as you want.
         "objFile":"bumper.obj",
         "targetName":"grille gt(Clone)",
         ...
      },
      ...
   ]
}
```