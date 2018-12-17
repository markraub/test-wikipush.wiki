#FX Documentation

### Opening/Saving 
* Work and Library versions can be saved
* Work versions are specific to each user
* Library versions are major changes/progress to share
* Files are opened from right clicking a "Houdini Scene" in the ftrack web interface

![1](uploads/0902a5a100a0d45b644d9f45abe4dc99/1.jpg)

### Caching 
* et cache is the otl used for caching
* It uses the $GEO location
* et caches are unique paths to each user
* Use $OS for the name and set a unique node name for the geo file
* Chunk size controls frame divisions per box - set to a large number for sims
* Slots are the number of cores reserved on the machine
* "Make Fetch (in /out)" makes a fetch node for multiple submissions at once

![2](uploads/9116f9a9c630bd3adbd759272fb5a847/2.jpg)

### Farm submission
* The EQ Submit otl is used for submitting images and multiple geometry jobs to the farm with dependencies 
* Inside the otl the EQ Settings node configures all job variables
* Slot/chunk parms are simmilar to submitting directly with the etcache otl

> Example dependant graph, the geo in the fetch will execute then the image

![3](uploads/392c7b48153ca18ea0b2242e920107f3/3.jpg)

### Suggested workflow
* Use dopnets inside of a sop geo container, avoid object level dopnets
* Pick a color scheme and stick to it,  some nodes are automatically colored
* Leave notes for any obscure bits of  a networks
* Try to precache collision objects and sources flowing into a dopnet
* Store job specific otls in "/jobs/tvc/your_job/work/common/houdini/otls/"
* QL libs are installed  (github.com/qLab/qLib)

![4](uploads/bf9104507572153ab706eb2a427be6f1/4.jpg)

### Existing setups and otls
* The assets page contains some useful otls
* Need to add some hip files and documentation from past jobs
