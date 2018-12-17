# Animation

The current pipeline uses Maya for all animation. There is no scene builder, so starting to animate is a manual process. Thankfully it’s literally a matter of drag’ n’ dropping published assets. When finished, publishing the animated mesh will automatically create geocache that appears in [fTrack](http://gitlab.etc.com/et-production/support/wikis/CG/CG-ftrack), where the asset is then available for other software packages.
 
The initial animation scene will contain only the basic elements of the fTrack setup, that is the ‘shot’ folder structure. 

![1](uploads/430407bca9ce4dbbca9e589e55b0d3e6/1.jpg)

### Making the Scene Animation Ready

##### Loading a Rig in Maya

 - **Navigate** to the rig asset desired in fTrack
   - **Task ‘Rigging’**
 - Simply **click (left)**  & hold on the published rig, to **drag** to the Maya window.
   - Rig is denotable by Type ‘Rig’
   - A small square containing the name of the asset will follow the cursor.
   - If available to drop in a scene, a green ‘+’ sign will appear next to the cursor
   - Release.  
 - After a beat, a window will appear within maya, **‘Load’ & ‘Cancel’** options
 - Click **‘Load’**

##### Loading A Camera in Maya

 - Navigate to the desired shot in fTrack
   - Task ‘Tracking’
   - **NB**: if **NO camera** or tracking exists **check** the **‘Animation’** task for a potential publish
 - Simply click (left) on the published camera, to drag to the maya window.
   - Camera is denotable by Type ‘Camera’
   - A small square containing the name of the asset will follow the cursor.
   - If available to drop in a scene, a green ‘+’ sign will appear next to the cursor
   - Release.  
 - After a beat, a window will appear within maya, ‘Load’ & ‘Cancel’ options
 - Click **‘Load’** 

##### Checking/Updating Rig

There is no automated way of knowing there has been an update, hopefully your team mate told you. If they didn’t, it’s ok! You can still check. 

Within Maya:
 - In the Main Menu Bar at the top of the screen, click ‘fTrack’
 - Then click ‘AssetManager’

In the tabs right of screen, an ‘fTrack Asset Manager’ tab will appear. Select that, it lists all the assets currently loaded in your scene. The coloured square by each asset tells the status.
 - **Green** :green\_apple:  means up to date, or latest asset.
 - **Orange** :large\_orange\_diamond:  means there is a newer version.

Simply click the arrow of the version number for the asset you wish to update. Then select the most recent. 

> For more detail on using ‘fTrack Asset Manager’, check the [fTrack Documentation.](http://gitlab.etc.com/et-production/support/wikis/CG/CG-ftrack)

![2](uploads/571054df13d4eb1471e45380d0399cb3/2.jpg)
----

### Publishing an Animation

![3](uploads/5f77693b3bbb07a71d1330df4016cda4/3.jpg)

There are **TWO** steps to remember when publishing an animation:
1. Any rig asset you want to publish must be put into the “_layout_action” set.
   - To do this, simply select the rig asset (that’s the first group **UNDER** the top node of an asset)
   - Drag it to ‘_layout_action’

2. The rig asset(s) you wish to publish need to be selected at the time of publish. 
   - This means you can have several rigs under the “_layout_action” group, but not have to publish all rigs each time.

With the asset in the “_layout_action” group and selected:

 - In the Main Menu Bar at the top of the screen, click ‘ET Library’

 - In the Dropdown, select ‘Publish Animation’. One of two things will happen:  
   1. A dialog box will appear prompting you to write an intelligent piece of text relating to the state of the rig being published. You CANNOT publish without doing this. Keep it concise and relevant to that particular file
   2. If an ‘Error’ box appears saying ‘Not an asset’, you have selected the wrong node

 - Click **‘save’**, two things will happen
   1. The scene will automatically save as a ‘Library Version’
   2. The rig will be published as a ‘Rig’ asset

If you navigate to fTrack via your browser and refresh the panel for the asset you’ve been working on, you should see the new scene file, type ‘Maya Scene’, and two identically named asset, type ‘Animation’, type ‘Model’. This is your published Animation. 

The ‘Model’ is an .abc (published alembic)

The lighting artist can now drag and drop that into his animation scene and begin animating. 

----
### Publishing a Playblast

As part of the approval process you’ll most likely be required to publish a playblast. And here’s how you do it! **NB**: Playblasts will always publish with Viewpoint 2.0 and shaded.

Firstly:
 - The camera needs to be in the ‘_layout_camera’ set, which you should see in the outliner. 
   - If for some reason it isn’t there, click ET Work >> Create Layout Output Sets
   - If your camera isn’t in the set, drag and drop it in. 
 - In the Main Menu Bar at the top of the screen, click ‘ET Library’
 - Click ‘Publish Playblast’
   - A dialog box will appear asking for a comment. You HAVE to comment to publish!
   - If the publish is successful, you’ll see this:

![4](uploads/131b9ce7ce99daf82ddd567eb8f02602/4.jpg)

 - A Message box will appear telling of your successful publish, and the playblast itself will appear.

----

### Exporting/Importing with ATOM

While relatively straightforward, it takes a little to get the settings right, so here’s a start! 
 - When exporting, it’s easiest to grab the top most node of the rig.
 - NB: Remember layout control is in a different group than the character controls, if you step below the top most node for export, careful not to miss it. 

#### Saving Locations 

Exporting on behalf of the job, where other animators may use it, create a folder within the <job>/transfer/ structure. Create an ‘anim’ or ‘asset’ folder to keep the structure clean. 
 - For example:
   - /jobs/tvc/jose_cuervo_e020148/transfer/asset/anim/<shot>/


Exporting for personal use between scenes, use the <shot>/anim/<user>  folder structure. 
 - Create an ATOM folder within the  ‘cache’ folder
 - Version folders where possible to align with the shot version.  
 - For example:
   - /jobs/tvc/jose_cuervo_e020148/work/sequences/lastdays/sh640/anim/steve/main/apps/maya/cache/ATOM/v027/ ...


#### Naming Conventions

 - <shot>_<asset>_<assetVersion>_ATOM_<sceneVersion>.atom
   - Ex. sh640_sheetMetal_A_ATOM_v027.atom
 - Asset Version is only necessary if multiple exist. 

#### Settings

##### *Exporting*
 - **Atom File:** Example: 
   - /jobs/tvc/jose_cuervo_e020148/work/sequences/lastdays/sh640/anim/steve/main/apps/maya/cache/ATOM/v027/sh640_sheetMetal_A_ATOM_v027.atom
   - **Include:** You will be the best to judge what to “include”, check all if not sure
   - **Hierarchy:** Below
   - **Channels:** All Keyable 
   - **Time Range:** All
   - Hit Apply 

![5](uploads/1a0db54325ad742e0d7192d4b581eb0b/5.jpg)

##### Importing

 - **Atom File:** Example:
   - /jobs/tvc/jose_cuervo_e020148/work/sequences/lastdays/sh640/anim/steve/main/apps/maya/cache/ATOM/v027/sh640_sheetMetal_A_ATOM_v027.atom
 - **Import Method:** Hierarchy **Match Method:** String
 - **Replace:** Check on
 - **Time Range:** ‘From File’
 - Fill in search and replace as necessary. It should only require the namespace if different from the exported namespace. Take not of the namespace of the export asset. The ***colon is necessary*** for the search to work. 
   - For example:
     - **Search:** corrugatedmetal:
     - **Replace:** corrugatedmetal1:

![6](uploads/e589cb8ccc8ed9705e87b3cf5e9048f3/6.jpg)

## Manual “Publish”

“Publish” is in inverted commas because if it’s manual, it’s not really a publish. BUT the pipeline has been known to break occasionally, and we have to resort to our old ways.
ALSO because there is no way to publish with more steps or change the settings of the publish settings, you may need to have a higher sample rate.   

***IMPORTANT***

If you’ve followed all the steps and publishing is working or isn’t working correctly, submit a ticket via [HELP DESK](http://helpdesk.etc.com/) before proceeding to publish manually.

#### Settings

 - Select the lowest geometry group in the rig. Typically ‘Main” within the render hierarchy. 
   - That is asset1 > render > geo > geo_root > main
 - In the Main Menu Bar at the top of the screen, click ‘Pipeline Cache’
 - Click Alembic Cache
 - Click Export Selection To Alembic

Here you’re faced with a bunch of options. Recommended is: 
 - Time Slider
 - Step
   - 1.0 is generally fine. If you have something that flips a lot or has subframe anim you may want to drop that to between 0.1 + 0.5 
   - The lower the setting the more steps it will read. 0.1 is .1 of a frame. 
 - Down the bottom under ‘Advanced Options’ check on:
   - UV Write
   - Filter Euler Rotations

Now to name it correctly! :name\_badge: 

#### Naming Conventions

When you hit ‘apply’, the save window should automatically send you to the ‘cache/alembic/’ folder within your shot folder. 

For example:

/jobs/tvc/jose_cuervo_e020148/work/sequences/lastdays/**sh010/anim/steve/main/apps/maya/cache/alembic**

If the alembic folder doesn’t exist, we suggest you make it.
 - In that location, create a version folder matching the shot you’re working in:

![7](uploads/2dcbfcf85b64121531bad9118736660e/7.jpg)

 - The filename should include the shot_element_anim_versionNo.

![8](uploads/67271ddfcaac9c72c14b85800bf494ba/8.jpg)
  
   - Sh010_debris_anim_v018.abc

 - Hit ‘Export Selection’
 - Once it’s finished, send the path to the job email or the relevant people involved, with a note explaining what it is. 

----

# Rigging

The current pipeline uses  Maya for all rigging. For animation publishes to work successfully within the pipeline, it’s imperative each element of the rig is built using the [‘asset1’](http://gitlab.etc.com/et-production/support/wikis/CG/CG-ftrack#3-tasks-in-ftrack) hierarchy.  Starting from the file “assetb_<assetName>_rig_main_v001.mb“ file will ensure a clean hierarchy to begin with. For opening a scene using fTrack, [click here](http://gitlab.etc.com/et-production/support/wikis/CG/CG-ftrack)

The initial scene will contain only the basic elements of the task setup, that is the ‘shot’ and ‘asset1’ folder structure. 

![1](uploads/27ee0d8247ef3e291f7a478ea159d444/1.jpg)

**Things To Note**
 - Rigging is done on NON referenced geometry
 - ‘Asset1’ contains stand in cube geometry, ‘placeholder_geo’. This is a guide for where to parent the published model. The CAN be deleted.
 - A basic rig structure already exists, connecting the three tieres of the rig. These are not to be deleted as it may affect the publishing process. 
 - The ‘layout_main_ctrl’ links to each ‘main’ group within the tieres. Breaking or deleting the existing parent constraints may affect publishing and performance. 

## Rigging Within ‘asset1’

 - Render
   - Render ready geo will live within the ‘geo’ grouping replacing the ‘placeholder_geo’
   - NO internal rig elements should live here
 - Layout
   - It contains a ‘layout_main_ctrl’ for global positioning
   - Proxy geo should be placed where the ‘placeholder_geo’ exists 
 - Animate
   - This is where the internal structure of the rig will live and contains a general grouping layout to help direct where to parent the appropriate nodes. 
   - Calamari geo can be stored within this ‘geo’ grouping where the ‘placeholder_geo’ exists

## Making The Scene Rig Ready

#### Loading A Model

Loading a model for rigging is not to be confused with loading a published asset into a scene. A published model should NOT be loaded via drag and dropping. If this has occurred, remove the asset via the ‘fTrack asset manager’ in Maya. 

 - Click **‘ET Library’** in the main menu tab
 - Select **‘Load Model’**, from the drop down
   - The Library Model Source window will appear. It will only contain publish models relevant to this specific asset.
 - Clicking the **‘Version’ tab** will reorder the available assets most recent to oldest
 - Select the **‘src’**:exclamation: of the model version you wish to rig to highlight it. 
 - Click **‘Done’** 

> :exclamation: Each model will have multiple named assets within each version. Three represent the tiers of the model asset. ie Render, Layout and Animate. The fourth --src -- is the collective of those groups. Selecting src will ensure all elements to the model will be loaded. If you are sure only a specific tier of geometry was published, you can select the appropriate name to load.

![2](uploads/2d2e1b97062c961d9af98dacda08bf36/2.jpg) 

#### Organizing Loaded Geometry

There are now two groups in the outliner. The ‘asset1’ and now the Modeling Hierarchy and the name of the top group will reflect the asset you just loaded e.g. ‘assetb_debris2_model_main_v004_src_asset1’. 

 - This group is identical to ‘asset1’, if you haven’t begun rigging, you CAN use the model group hierarchy to rig in. 
 - DELETE the ‘asset1’ hierarchy **if** you choose to do this.
 - HOWEVER, once rigging has begun, you will need to swap out the geometry new for old manually, into the appropriate tiers.
 - Currently there is no automated way to update geometry... watch this space.
 - If you wish to use the ‘asset1’ hierarchy to start or rigging has already begun, you can manually transfer the geometry from the modelling asset group to the corresponding ‘asset1’ hierarchy. 

 - DELETE the empty asset group once the transfer has been completed.

![onlyonegif](uploads/6cf2fd9629ab3503de83f0d1d0cd34c7/onlyonegif.gif)

THERE CAN BE ONLY ONE...  **asset1** node! 

 - No more than one asset hierarchy should exist in a rig scene. You won’t be able to publish the rig if multiple exist. **Consolidate and remove.**

 - If your geometry is placed into the appropriate tiers, you can rename the top group transform to an appropriate short name that reflects the asset. 

We are now ready to rig! 

## The Rules of Rigging

The rules are simple. 
 1. Keep the rig within the ‘Animate’ tier of the ‘asset1’ hierarchy. 
 2. You are NOT restricted to the groups provided. 
 3. The control group can contain any kind of nodes Ie parented deformers.
 4. The basic layout rig is NOT setup to scale by default
 5. Within the ‘Render’ group, the parent constraint that binds the ‘geo_root’ and the ‘rig_passctrl’ can cause double transforms with skinned geo. This can be broken if necessary. 
 6. All controls must have a parent offset group with the same name as it’s child.  suffix ‘_offset’
    - This is so we can constrain the controls if necessary
 7. ... I’m sure this list will grow a little. :shrug\_tone1: 


#### Naming Conventions

Currently we **DO NOT** have a **specific naming** convention. Our pipeline isn’t dependent on controls being named in a specific manner. Clean and concise is the only obligation.

You **MUST NAME ALL** controls, joints, deformers etc. 

Listed below is a suggestion if you are unsure how to proceed with a naming convention. 

 - foot_grp | L_foot_offset | L_foot_ctrl

 - spine_01_jnt | spine_02_jnt | spine_03_jnt | spine_END_jnt

 - bigBall_offset | bigBall_trans_ctrl | bigBall_rotX_ctrl | bigBall_rotY_ctrl


#### Check List

- **All CONTROLS** are individually **NAMED**
- **TRANSLATION** and **ROTATION TESTED** away from origin
- All control transforms are **ZERO’D**
- There is **NO ANIMATION** on the keyable control channels
- All unnecessary channels are **LOCKED & HIDDEN**
- The top node, ‘asset1’, has been renamed to reflect the rigged asset. Eg ‘elephant_rig’
- The rig is **SCALABLE**
- All nodes have a home within the rig structure
- The rigging is **DONE**

#### Publishing The Rig

The publishing process is the same as publishing a model or animation.
 - **Select** the top rig node ie **‘asset1’**
 - Within the main menu bar, click **‘ET Library’**
 - From the dropdown, select **‘Publish Rig’**
   - A **dialog box** will appear prompting you to **write** something relevant relating to the state of the rig being published. 
   - You CANNOT publish without doing this. Keep it concise and relevant to that particular file
   - If an **‘Error’** box appears, you have selected the wrong node
 - Click ‘save’, two things will happen:
   - The scene will automatically save as a ‘Library Version’
   - The rig will be **published** as a ‘Rig’ asset

If you navigate to fTrack via your browser and refresh the panel for the asset you’ve been working on, you should see both the new scene file, type **‘Maya Scene’**, and an identically named asset, type **‘Rig'**. This is your published rig. 

The animator can now drag and drop that into his animation scene and begin animating. 

#### Errors & Approvals

If for any reason you realise something isn’t right with the rig, you can only republish a new version of the rig once you’ve fixed the problem. You can discourage the use of that particular publish by changing the **‘Status’** of that file to **‘Expired’**, **‘Incomplete’** or **‘Depreciated’**. People can still use that version.

If there is a preferred version of the rig available, changing its **‘Status’** to **‘Approved’**, **‘Best’** or **‘Released’**

#### Loose Ends

Now that the rigs are done, it’s time to email the job lead, animators and/or job mailing group and...

![Gif](https://thumbs.gfycat.com/UnevenAbsoluteIaerismetalmark-max-1mb.gif)

### [Return to Top :arrow\_up:](#animation)