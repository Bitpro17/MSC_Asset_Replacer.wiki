First of all you of course need to download [version 1.4 of developer toolset 2](https://www.nexusmods.com/mysummercar/mods/345?tab=files) since newer ones don't work.

Best way to figure out how to use it is to just read the mod page, but here's one way you can try finding out the name of the mesh you want:

you can just try searching for the object directly by opening the menu (ctrl + z) or you can press ctrl + g (to try) to inspect the object that you are currently looking at. What you are looking for is MeshFilter component.

As one example, here you can see that gt wheels have a specific mesh name:

![image](https://github.com/user-attachments/assets/0aa64998-cb42-4b83-adfc-f102545a833c)

So we can just set `rim_gt_chrome` as target (you can ignore the `Instance` crap)
 

As another example, here you can see that for the gt grille, the name of the mesh is empty...

![image](https://github.com/user-attachments/assets/80c35fb7-2c0c-4b67-a4d4-07c5c7784279)

in this case we can just set mode to target object name instead.

Note that:
- Currently this mod only replaces meshes on MeshFilter components, so no teimo huge boobies meshlaps (since that doesn't use meshfilter afaik)
- This mod is only intended for making changes to "small" things, i dont even want to imagine what would happen if you tried to change satsuma body for example with this:D (ig atleast the colliders would be all wrong and all)