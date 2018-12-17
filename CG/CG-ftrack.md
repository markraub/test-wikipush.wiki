> update image quality plz :pray\_tone2: 

# Electric Theatre Guide to fTrack

Ftrack is an online assets and task manager that our current pipeline is based around. All projects have to go through Ftrack and all software packages are launched via fTrack. 

This is a very basic, need to know of fTrack. For more detailed usage, visit the [fTrack online Learning Guides](https://www.ftrack.com/en/help).

Give it a day and you’ll have it all figured out! :confetti\_ball: 

#### _Directory_

1. [fTrack Guide to Navigation](#1-ftrack-guide-to-navigation)

2. [Electric Theatre Kit (ETK) ](#2-electric-theatre-kit-etk)

3. [Tasks in fTrack](#3-tasks-in-ftrack)

4. [Opening and Saving Files](#4-opening-and-saving-files)

----

## 1. fTrack Guide to Navigation

### _Before You Begin_

First things first, http://ftrack.etc.com/#itemId=home

If you’ve never used fTrack, it can be a little overwhelming. The easiest way to think of it is in a 4 stage process, where each stage refines where you wish to end up. It’s just a fancy way of clicking through a folder hierarchy to end up at a specific file. 

The opening page probably won’t offer much. More than likely you will have no tasks associated with you as a user yet. If you did, this first default page is where they would appear. For more on this head to [User Tasks](#3-tasks-in-ftrack), below. 

Remember, start left and work your way to the right of screen.

Before you go on, you need to know: 
1. The job you’re working on
2. The Asset or Shot number
3. The Task. (Ex Modeling, Lighting, Compositing...)

#### :a: Basic Navigation

 - In the top left corner you’ll see a ‘Projects’ Tab. Clicking here will drop a panel where you can:
   - Begin typing the name of your job if you know it in the ‘Type To Filter’ bar
   - Scroll the list of projects listed under the banner ‘Active Projects’

![1](uploads/49c76961098e86bc2c24ce7b809eeebe/1.jpg)

 - Pictured & highlighted below under "Lists"
   1. **Asset Builds** list all of the assets created for the project.
      - Each asset contains different tasks
        - **Modeling** contains the maya file and models 
        - **Rigging** maya rigging file and rig exports
        - **Lookdev** houdini lookdev files / mari / maps
        - **Animation** contains the Maya animation scene
        - If another is needed, ask your lead to create it.
   2. **Global** contains all the documents and files related to the project (HDRi, docs, artwork, offline...)
   3. **Edit** contains all the shots of the edit

![2](uploads/041f58f74f6fc22db0b648ba80981464/2.png)

 - This will load the project page. It will be split into two sections. The left is the top hierarchies for each major element grouping. So that would typically be an assets grouping ‘Asset Builds’, and the commercial or film edit title, eg ‘lastdays60’, ‘lastdays30’. This is where all the shots would be housed. 
   - Currently we don’t utilise the Global folder, so please ignore. 
   - If the commercial had multiple edits, this is where they would be broken out.(ex lastdays60, lastdays30)

![3](uploads/d050968295dc227f387f661f0cca5882/3.jpg)

 - What you select will be reflected in the middle of the page. 
   - If you select the project title, the left bar is reflected in the middle
   - If you select ‘Asset Builds’, the subfolders of all the assets are displays
   - If you select the edit name, all the shot folders would display…. 

 - To simplify this, click the down arrow to the left of the grouping you wish to work in
   - That is left of Asset Build, if you are working on an asset. 
   - This will reveal all the created assets available. 

 - Select the asset name or shot number you want to work in
   - This will simplify the list displayed in the middle to only the tasks associated with this asset or shot

![4](uploads/8eabfea291e8e131365d639578dde3ae/4.jpg)

 - Click on the task you wish to perform
   - NB: to work on a task it needs to be setup first. If the status bar to the right of the task is GREY - Not Started, you will need to head to [fTrack Tasks and Setup](#3-tasks-in-ftrack). For now we’ll assume you’re good to go.
   - A new panel will open screen right, this is the Task panel.
   - Again, this will initially appear quite empty, even if scenes exist.

![5](uploads/c7dbfa53de431d58070d67b09150cd9c/5.jpg)

 - Click on the ‘Versions’ tab
   - This will display all scenes and publishes associated with this task.
   - If displaying as a grid, click the list button to the right of this tab. It’s an easier read.

![6](uploads/3bd7ec7fe7ef88cd6d173bf3452bb7b0/6.jpg)

 - From here you can:
   - [Open a scene file](#4-opening-and-saving-files)
   - Drag an asset into an existing scene to load it.
   - Set the status of existing scenes and published to denote the level of importance.
   - Click on the info tab to find out more information regarding this task.
   - Click the notes tab to see what people have to say about what’s been done so far.

#### :b: Job | Shot | Asset Information

There is a wealth of information hidden in these pages. When the rightmost panel is open, selecting the Info Tab will tell you:
 - Frame rate
 - Handles of a shot
 - Job start and finish dates
 - Etc... etc... etc... :small\_red\_triangle: 

To get the rightmost panel to open, Click any heading or title in the middle section of the page. With this open, 
 - Click the ‘Info tab’
   - On the Upper Left, click on the Project Title.
     - This will display all the project info.
   - In the leftmost panel, click on a shot number (if it exists.)
     - This will display the shot frame rate, start/end frames.

![7](uploads/e5345cbb4480826e13a420169630f486/7.jpg)

----

## 2. Electric Theatre Kit (ETK)

This is the first thing you should do every single day… once you’ve got your coffee! :coffee: 

ETK is the backbone and doorway to all applications. To be able to launch any software within our fTrack, you first need to launch ETK (Electric Theatre Kit) in a terminal.

This constantly runs in the background while you work. Any feedback your software may give that occurs while you work (ex. crashed scene log, saved file information) will be displayed within the terminal.

#### Launching ETK

To start the ETK you must do the following:
1. Open a terminal Applications > System Tools > Terminal  
2. Run the command: ‘etk’
   * You should see and info log build before a statement “Welcome <user>, navigate to ftrack to launch your apps http://ftrack.etc.com"
   * This means you’re ready to start!   
> :exclamation:  Leave this terminal running, **do NOT close it**, you only need one instance of this service running for access to all the artist tools, software, while you are logged in to your workstation.

![ETK](uploads/e7bf8ba8d03ddadf994ba484f8124d08/ETK.jpg)

You can now launch from fTrack!

----

## 3. Tasks in fTrack

This page is designed to explain the process of getting your tasks ready to begin work. If the task is already setup, head over to [Open and Save Files](#4-opening-and-saving-files)

#### What is a Task?

Tasks are the events that are performed/created within an asset or shot.

To be able to work on any task, the parent shot or asset needs to be created in the project (ex. sh010 or humanAsset.) This is done by the project lead within fTrack. Once that exists, you can then begin populating that structure with tasks. 

For an Asset, an example of this would be:
 - humanMan
   - Modeling
   - Lookdev
   - Rigging
   - Hair

For a Shot, an example of this would be:
 - sh010
   - Tracking
   - Animation
   - Lighting
   - FX
   - Compositing 

#### Task Creation | Task Setup

Task creation and task Setup are two different things.

 1. The creation of the shot/asset and subsequent task (creating the file structure in the background)
 2. The setup of the task itself, which generates a v01 file used to begin. 

The lead will take care of **1**. You more than likely won’t have the required permissions to do so yourself. If a shot/asset or the desired tasks within don’t exist, speak with your lead. For **2**, setting up a task, you can complete this yourself.

A task being setup or not is denoted by the status to the right of the task name. 
 - If the status box is **Grey ‘Not Started’**, then setup is required, and no files are currently associated with this task. 
 - If the task status is **Blue ‘In progress’**, at least the initial scene exists and it does not need to be setup, you can skip straight to Opening Scenes. 

![1](uploads/b11c5b90f86a80725bdd55cc1b1248be/1.jpg)

#### Setup a Task

To setup a task do the following.

Within ftrack:
 1. Navigate to the task
    - Using the above image as reference, that would be ‘landinggear | lookdev’

 2. Clicking on the task once should highlight it.

 3. Either:
    - Right click over the task name to open the drop box menu, or
    - If a task page has appeared to the right of screen

 4. Click the Action button (denoted by an ‘A’ with a cog icon)

![2](uploads/810660966c7b91721c11f17ac39aedd0/2.jpg)

 5. An **Actions** dialog should appear displaying a _**Setup**_ Action action. In the below ref, that is ‘Setup Lookdev’

![3](uploads/fe07437f86e765d799b4eb013224ce71/3.jpg)

 6. Click the blue circle. 
    - Typically after a grace period, approx 30 sec, a prompt to refresh the page will appear along the top. Hit reload on the browser page. 

 7. If not already open, click on the task name to open the task page. This will appear on the right. 
    - There will be a generic image square where you can drop a pic of the asset or shot, 6 tab headings

 8. Click the Versions Tab
    - This is much easier to view as a list, so if it's displayed as a grid, in the top right of the Versions tab, click the list view button. 
    - If this list is empty/blank then the task has not setup correctly.

![4](uploads/d9cdccd705e88c19f27078cfeeea4b20/4.jpg)

#### Understanding What Was Created

You should now see a (list of) file(s) that have been published by etbot. **etbot** stands for Electric Theatre Robot. This is a virtual user that will perform all the boring chores for you in many places in the pipeline. In this case etbot has created the first version of the scene. This first version contains everything you need to get started.

The task being set up dictates what files the etbot creates. For example:

**Tracking setup** creates:
 - PfTrack Project
 - Maya scene
 - Houdini scene

Pftrack won’t show up in any other task setup since it isn’t relevant outside of tracking. 

**Lighting setup** creates:
 - Houdini scene 
 - Nuke Script 

Since our lighting pipeline is limited to Houdini, the lighting task won’t give you access to maya.

When you open the first scene of any 3D task, it will contain one or both hierarchy groups, **‘shot’** and **‘asset1’**. These are used to help keep the artist within pipeline. fTrack will look for these groups when publishing and loading. 

##### :a: ‘shot’ group
This is the basic scene setup to get you started. It comes with:
 - Lighting env dome
 - Camera - Alexa film back with 50mm lens
 - Set cyc
 - Willy - a stand in cardboard cutout for scale
 - Measurements to see how big Willy is. 

While not essential to keep, it provideS reference for scale and in the case of **publishing assets**, the camera will be looked to for rendering a **turntable**. 

![5](uploads/9bc3d0b3d3f48a9e5653364f3b714007/5.jpg)

##### :b: ‘asset1’ group

This is the basic asset hierarchy. It comes with three organised groups:
 - Render
   - Render ready geo will live within the ‘geo’ grouping replacing the ‘placeholder_geo’
 - Layout
   - It contains a ‘layout_main_ctrl’ for global positioning
   - Proxy geo should be placed where the ‘placeholder_geo’ exists 
 - Animate
   - This is where the internal structure of the rig will live and contains a general grouping layout to help direct where to parent the appropriate nodes. 
   - Calamari geo :squid: can be stored within this ‘geo’ grouping where the ‘placeholder_geo’ exists. 

With the tasks setup, you are now ready to open a scene and get started. 

Head to the next section, [Opening and Saving Files](#4-opening-and-saving-files)

----

## 4. Opening and Saving Files

### _Before You Begin_

One of the features of the pipeline is that you never start a scene from scratch. Because of this you can not just launch an application. You must open a scene within any task of a shot or asset. If the [fTrack Task](#3-tasks-in-ftrack) has been completed correctly, your task should have at least one file available to open. If your task has no scenes to open yet, follow the fTrack Tasks steps first or talk with your lead.

The following ftrack asset types are currently supported by the application launcher:
 * Maya Scene
 * Mari Scene
 * Houdini Scene
 * Nuke Scene

### Opening a Scene 
 * ETK needs to be running in a terminal
 * Via fTrack, navigate to the asset or shot folder you wish to work in
 * Click the ‘task’ you wish to begin.
   * Eg. rigging, modeling, lookdev
   * A panel to the right will appear containing existing file versions. 
 * Right click the file you wish to open (ex. assetb_debris2_rig_main_v001)
 * Select ‘Actions’ from the drop down panel. 
 * A window will appear with the available software options for this particular file. If there you can’t see an icon of the software you wish to use, it may not work within our pipeline. Speak with your lead to be sure. 

![fstracksave1](uploads/f8aeee5647ff4f408491f41b3f67279b/fstracksave1.jpg)

![fstracksave2](uploads/4baf48134f65fa9ae88f3a2a1b792ee7/fstracksave2.jpg)

> editor note: image 1 is too small, need to find a replacement or original HD image

### Saving a Scene 

> :exclamation: _Firstly!_ Do not use the original “open / save” file actions. Always save your work with the ET Save commands.

Saving is a pretty straight forward process. It’s purely a matter of understanding the difference between an ET Save Work Version and a ET Save Library Version.

_In Maya_:
![ftracksavemaya](uploads/3df325b280b160e145e396574546a4a4/ftracksavemaya.jpg)
_In Houdini_:
![ftracksavehoudini](uploads/c27c495e234674d10e02ffa1dbdbfdd1/ftracksavehoudini.jpg)
_In Mari_:
![ftracksavemari](uploads/2d1f8158a370e41758a0f92e5cd732f5/ftracksavemari.jpg)

##### :a: ET Save Work Version

As it suggests, this is a working version or WIP of the scene you’re working on. The WIP version is something only you can see and is stored within your user folder within the shot or asset task hierarchy.

It’s important to note that currently work versions aren’t visible in fTrack if you are in LA. You will have to open a library version of the shot/asset you wish to work on, then manually open the working file you previously saved.

An example path would be: 
 - /jobs/tvc/jose_cuervo_e020148/work/sequences/lastdays/sh010/anim/steve/main/apps/maya/scenes/

This is true for each asset or shot. So if you wish you jump between folders, you could change ‘anim’ for ‘lighting’, or even ‘steve’ for ‘corinne’ to get to an adjacent location.  

###### _Saving A Work Version_ 

In any program opened via fTrack, the process should be the same. 
 - In the main menu bar, click ‘File’ 
 - Select ‘ET Save Work Version’

This will result in an additional set of numbers adding to the scene name. For example:
 - Lastdays_sh010_anim_main_v001 becomes 
 - Lastdays_sh010_anim_main_v001-001

The rear numbers will increment up with each successive ‘ET Save Work Version’ until a ‘Save Library Version’ has been performed.

##### :b: ET Save Library Version

While all files save to the server, Save Library Version will be made public via fTrack.

This save should be performed when major milestones are achieved within your scene, or you’re ready to move onto another task. You can manage the status of these scenes manually through fTrack, by updating the status bar next to the scene file. This will allow other artists to know if any scenes are more important than others or if any scenes are irrelevant. 

###### _Saving A Library Version_ 

In any program opened via fTrack, the process should be the same. 
 - In the main menu bar, click ‘File’ 
 - Select ‘ET Save Library Version’
 - A dialog box will present itself, please write something relevant to this scene. 
   - You HAVE to write something to save, so make it count. 

After this has completed, you should see the scene file has increased by one. If you’d previously saved a Work Version, you’ll see the additional version numbers have disappeared. 


### [Return to Top :arrow\_up:](#electric-theatre-guide-to-ftrack)