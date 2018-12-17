# The Foundry's *Mari*

By default, Mari points your project cache to your user directory on the server.

Working from here is very slow. In order to work locally (and faster) you need to create a folder in the **/tmp directory.**

Archive all your Mari projects, and close Mari. Then ceate the directory.
for example:
 - Shaders (mantra / principled / PBR / PBR skin
 - Import maps from mari
 - Rats / tiff

How to render
 - mkdir /tmp/Richard_MariCache

Next, using gedit, edit the file **/users/<your user>/.config/TheFoundry/CacheLocations.ini** to point to the temp directory you just created.

Open your Mari file and re-link to your archived projects.

As you work, you should archive your Mari projects to the the appropriate location within the job’s folder structure. Periodically, your **tmp** will flush files older than one month. Remember, this directory is on your machine, so if you move seats, you will need create a new folder and link the .ini to it.

