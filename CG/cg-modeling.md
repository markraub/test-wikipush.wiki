# **Modeling in _Autodesk Maya_**


When you first open a maya model scene, few elements are already present and can be found in the “shot” group:

- A human size sihouette of 175units ( 1,75meters / 5' 9" )
- A camera
- A backdrop
- An asset1 object 

The default 1 meter cube can be found in asset1 &rarr; render &rarr; geo &rarr; geo_root which is where you will place your model.

![outliners](uploads/78bc6a3c18f9b7c48c936d446cc1727b/outliners.JPG)

#### **Groups**

The asset is already organised for delivering 3 streams of geometry: 
- Render: HQ geos used for final display rendering.
- Layout: Non animated proxy for display during layout. (Low resolution version of a high detailed model). 
- Animate :  Proxy version of a rigged model as well as the rig system and controllers.

By default the asset1 is unselectable, to change this and the visibility of each render &rarr; layout &rarr; animate, select asset1 and change the settings from the channelbox.

![asset1](uploads/a3c1c38d39a9570cc6bbb7e308b0f19f/asset1.jpg)

#### **Naming convention & hierarchy**

All objects must be renamed cleverly based on their type / hierarchy / material. 

Any group should have the suffix _grp and any mesh should have the suffix _geo

Examples:

- _Car_Wheel_tire_Rubber_001_Geo_

- _Car_Wheel_tireFL_Rubber_001_Geo_


#### **How do I export my model?**

When your model is ready, double check one last time the size, position and object names. Please refer to the delivery checklist.

If everything is correct, go to _ETLibary_ &rarr; _Publish Model_. It will create an alembic and publish your model in ftrack, ready to be loaded into the Houdini LookDev scene or in the Maya rig scene.

Publish model will also save a new version of your file.

![exportingtoftrackmaya](uploads/253367874a496e9bb0c7cebe2df09d86/exportingtoftrackmaya.png)

#### **What’s the difference between ETwork and ETlibrary?**

_EtWork / Export model:_ Should be used if the asset is still in development, to test a it and transfer it to mari or houdini. Only you can access it.

_EtLibrary / Publish model:_ To publish a model to ftrack and make it accessible to everyone.

#### **Delivery checklist**

- Each mesh name should contain a descriptive name of the object and it's appearance, examples:
    * bottle_glass_001_geo
    * bottle_metal_001_geo
 - Geometry must not have:
    * faces with zero area
    * faces with zero uv area
    * overlapping uvs
    * non manifold geometry
 - normals must be consistently pointing outwards and hardness should be set to 60 degrees
 
- geometry should not have  triangular faces, prefer quads

___

# **Modeling in _Pixologic Zbrush_**

##### **Maya to Zbrush**

- Check normals  
- Check if the uvs are BLUE and do not outstrip 1 pixel of the UV's space  
- Export the obj: File &rarr; Export selection &rarr; Turn OFF all the options  

##### **Inside ZBrush**

- In the “Tool Palette” click Import (the load tool option is only for Zbrush files)    
- Check if the UVs are still okay (Tool &rarr; Uvs map &rarr; Morph Uvs)    
- Have fun sculpting! :squid: :octopus:  

#### **Displacement Map Export** (for a 16 bits map with 1 channel)

**_If only 1 Udim_**: In the Tool palette use the “Displacement map” option
 - Adaptative: On    
 - Smooth Uvs: On	          
 - Flip v: On   _(all maps, imported and exported are always flip inside ZB)_
 - DpSubPix: 2 or 5                 
 - Mid: 0.5

**You’ll need to go back to your sculpt's first level of subdivisions** (Tool &rarr; Geometry &rarr; SDiv slider: 1)

> :speech\_balloon: _Tip: For a better displacement, delete the very first subdivision (slide to SDiv 2 and click “delete lower”)_

>[Pixologic's Zbrush Displacement Documentation here](http://docs.pixologic.com/reference-guide/tool/polymesh/displacement-map/)
    
**_If Multi Udim_**: Zplugin &rarr; Multimap exporter  
 - Select the map you want
 - The size
 - The map border (pixel around the UVs boder)
 - Go to “Export option“
 - Choose the level you want for the displace (usually the last level)
 - Adaptative: On
 - Smooth uvs: On
 - DpSubPix: 2 or 5                 
 - Mid: 0.5
 - Touch the scale and the intensity only if you need it
 - Click ”Create all map”

>[Pixologic's Zbrush Multi Map Exporter Guide](http://docs.pixologic.com/user-guide/zbrush-plugins/multi-map-exporter/)

**Zbrush To Nuke**  
 - Check if the displacement is okay
 - Check if there is only one channel (R)
 - Check if the base grey is 0.5
 - If not, add a Color Correct node with a gamma correct (2.2)

**Zbrush to Maya**
 - Export the first subdivision level of your sculpt as an .obj
In Maya:
 - Check if the UVs haven't been flipped and are NOT red
 - Make sure single sided lighting in Maya does not show errors in normals

**Bugs and Problems solutions**

Maya:  
 - Displacement globale explosion = Plug the displace only in the R channel
 - Multi Udim connection :
    1. Plug the first map in the “default color”of the color balance
    2. In the “place2dTexture turn off all the mirror and wrap
    3. Put in the “Translateframe”the  number of your map


### [Return to Top :arrow\_up:](#modeling-in-autodesk-maya)