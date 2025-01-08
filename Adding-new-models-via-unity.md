Firstly, you will need to have unity 5.0.0f4 installed and functional, follow [this guide](https://github.com/piotrulos/MSCModLoader/wiki/How-to-create-and-use-Asset-Bundles) if you don't have it setup.

Once you have managed to set it up and create a msc assetbundle project, follow these steps:

- [Download the minibuild version from the releases tab](https://github.com/Bitpro17/https://github.com/Bitpro17/MSC_Asset_Replacer/releases/download/MiniBuild/AssetReplacer.dll)
- Drag it into your unity project assets
- Drag in your model (as .fbx for example) and textures etc.
- Drag the model into the game hierarchy and from there back into the assets folder, it should become a prefab (and look blue)
- Click on the prefab in the assets, from the inspector add a MeshReplacement component and set it up as you wish
- Create and add any materials etc. to your prefab and set it up as you wish
    - You can use [Developer Toolset II](https://www.nexusmods.com/mysummercar/mods/345) to find and search for mesh / object names
- Put the prefab into an assetbundle named _whatever_.unity3d
- Build the bundle as instructed by [the guide previously mentioned](https://github.com/piotrulos/MSCModLoader/wiki/How-to-create-and-use-Asset-Bundles) and copy it into the assets folder of the asset replacer mod. Now it should load into the game.

![image](https://github.com/user-attachments/assets/e4ac34bd-5f9f-4166-ae4a-433c9f6ed470)

Note that one assetbundle can have as many prefabs as you want and they will all be loaded

If you have trouble finding correct target name, you can look at [this page](https://github.com/Bitpro17/MSC_Asset_Replacer/wiki/Finding-mesh-object-name-with-developer-toolset-2)