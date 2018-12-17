# Lighting / Rendering Documentation

All projects must use Houdini and Mantra to produce images. No other solutions are actually supported by our pipeline.

#### Lighting scene

When you first open a lighting  scene, few elements are already present: 
 - a human size sihouette of 175units ( 1,75meters / 5' 9" )
 - a camera
 - A MacBeth chart

Use the Macbeth chart to check your colour and lighting and match the plate.

Don’t forget to turn off their visibilities before rendering a final frame.

All your assets / geos must be located in sequence_shot_et1/obj

#### How to load a camera?

Select the shot_camera_loader, camera source sets to Library and set path will list you all the camera versions exported for this shot.

#### Where can I find the correct backplate?
At the moment, there is no specific location to find the plates. Ask your lead or the nuke artist in charge of the tech grading.

#### How to load an asset from ftrack?

There are multiple ways to load an asset in Houdini.

On a big project, a layout will be published from maya and you’ll use it to load all your assets in houdini. 
If you select your **layout_loader_et1** and click on build , all the animated assets exported for the shot will be imported and placed in **sequence_shot_et1/obj/build/**

Your can also import an  asset individually.
 - From the **Python** panel, click on the cog and select new interface. 
 - Click on the second tab “Toolbar menu” and import Ftrack AssetManager to your toolbar menu entries. 
 - Accept.
 - This operation will only have to be done once.

Loading a asset will import a **houdini digital asset HDA** from the lookdev task into your lighting scene. 
You can only load assets that live in the asset builds  section of your ftrack job.  

To load your asset, go in ftrack, asset builds,  your asset, lookdev task and drag and drop the lookdev file to your ftrack asset manager in houdini.

![1](uploads/ebb2023879c5c4240d8e29a59b5ef3fd/1.png)

#### How to load an animation?

To load an animated asset, you first have to load the asset. (Refer to the previous section)

Dive into  your asset and select the **model_loader_et1 node**.  
*  Set the geometry source to Library and click on Set Path. 
*  It will open a list of all the animation related to your shot. You’ll just have to select the right one to load it.

Alembic files published from a Maya animation task live in the library folders.
*  /jobs/tvc/YOURJOB/library/model/sequences/YOURSEQUENCE/sh010/anim/YOURASSET/….

Sometimes, when the pipeline is broken, animators will export their animation by hand and they will end up here:
*  /jobs/tvc/YOURJOB/work/sequences/YOURSEQUENCE/sh010/anim/USERNAME/main/apps/maya/cache/

There’s currently no easy way to load a long list of assets, unfortunately.

#### Can I load an alembic by hand?

If something in the pipeline doesn’t work properly and you can’t wait for it to be fixed you can of course load an alembic directly from an alembic node. If it comes from maya, make sure to scale it down by 0.01.

#### Shaders / textures
For more informations regarding the shaders and textures please read the LookDev documentation

> :exclamation: This doesn't exist yet!! :exclamation: 

#### Mantra

All your mantra nodes should be located in **obj / sequence_shot_et1 / RENDER**

If you have other mantra nodes somewhere else, you can call them using a fetch node.

Your defaut mantra node should already be set up to save the EXR images to the right folder so do not change the output picture parameter. 

#### How to submit a job on a farm?
To submit a render on the farm, you need to use the **eq_submit** node located in **obj / sequence_shot_et1 / RENDER**

You can merge multiple mantras to one **eq_submit**. Make sure the Valid frame range is set to **“Render Frame range only Strict” **

![2](uploads/9d7d74c3f7f9639eae1e782d3cf88b32/2.png)

#### EqSubmit

General 
* Job priority : Priority on the farm goes from -50 (high priority) to -150 (low). The ifd will always have a higher priority than your img. Once submitted you can still manually change it using the command **qalter -p xxx** 
* Slots : CPUs allocated to this job
* Memory Free :  Memory allocated to this render
 
IFD 
* Chunk size : Frames per chunk
* Slots : CPUs allocated to this job
* Memory free : Memory allocated to this render

Image
* Slots : CPUs allocated to this job
* Memory free : Memory allocated to this render

Geometry
* Chunk size :  Frames per chunk
* Slots : CPUs allocated to this job
* Memory free :  Memory allocated to this render

Before submitting your job on the farm, click on “Show Render List” and to double check your mantra nodes and time ranges.

![3](uploads/09b9bc9933cdc173c3497007faec6df5/3.png)

#### How can I check my render on the farm?

Please read the Farm documentation.