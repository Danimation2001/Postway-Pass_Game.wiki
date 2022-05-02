Here's a step-by-step process for exporting a character animation from Maya into Unity for our project.

## Step 1. Create a copy of your scene
Create a copy of your animation scene. We want to do this in a copy so we can still work on the animation later if we want. The steps we do in the copy aren't undoable so we need the original safe just in case.

![step 1](https://user-images.githubusercontent.com/69413458/166197804-86fdcc2b-ae10-4436-9f1d-efa592d5199b.PNG)

## Step 2 (Recommended). Delete the referenced namespace.
Unity likes everything to have a consistent name and including the namespace of the referenced rig might cause problems. To delete the namespace, go to **_Windows_**, **_General Editors_**, and then **_Namespace Editor_**.

![optional](https://user-images.githubusercontent.com/69413458/166199881-ae05ad50-4a39-493c-8523-3006fb82b7c9.PNG)

In this editor we want to select the **"Player_Rig"** namespace, click **_Delete_**, and then click **_Merge with Root_**. This will get rid of the namespace before everything in the outliner.

![optional 2](https://user-images.githubusercontent.com/69413458/166200233-8f537bc7-037f-43fd-a77f-3c73bf5a9546.PNG)


## Step 3. Select the Deformer Joints
In the **_Outliner_** there is a selection set called **"Joints"** it may be called **"Player_Rig:Joints"** in some animation scenes due to inheriting the namespace of the referenced rig file. Check out Step 2 to get rid of this. Right-click this set and click **"Select Set Members"**. This will select all of the deformer joints in the scene.

![step 2](https://user-images.githubusercontent.com/69413458/166198664-808f1bc0-629f-48df-950f-5d88ccc6d764.PNG)

## Step 4. Bake the Animation into the Joints
With the joints selected, go to **_Edit_** at the top of the screen, **_Keys_**, and finally **_Bake Simulation_**. This will bake the animation into the joints themselves and create a keyframe on every frame on the timeline. We are doing this to make sure that the animation is played properly in Unity and let us easily export the animation without the controller objects we used to animate the character cluttering the project.

![step 3](https://user-images.githubusercontent.com/69413458/166200564-e3df43cd-fd71-49ef-9550-9b3fe9dd69d0.PNG)

## Step 5. Export the Animation as an FBX
Now that the animation is baked, we can export it. Make sure the joints are still selected, if not then repeat Step 3. Go to **_File_** and **_Game Exporter_**.

![step 4](https://user-images.githubusercontent.com/69413458/166200763-33090281-b2b9-4fbb-b4ef-0774380ef39c.PNG)

In this window we want to click the **"Animation Clips"** tab because we are exporting an animation and we don't really want the mesh to be exported as well. In the drop down near the top we want to choose **"Export Selection"**. The **"Animation Clips"** section is where you choose the animation name and frame range. We are doing one animation per scene so we should only have one animation clip. Click the **+**, name the animation and declare the frame range the animation uses. The file type should be **"Binary"** and the FBX version should be **2018** or newer, I use **2020** so I recommend we all do. The rest of the settings are dependant on the animation. Keep **"Bake Animation"** ticked and the file should be saved in the **"Player"** folder inside the **"Models > FBX"** directory on the art repository.

![step 5](https://user-images.githubusercontent.com/69413458/166201888-bad2fa99-f00e-4bd4-b03e-90294a363c42.PNG)
