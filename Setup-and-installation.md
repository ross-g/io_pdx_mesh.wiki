#### Download
Click here to view the [latest relase](https://github.com/ross-g/io_pdx_mesh/releases/latest) and download the __*io_pdx_mesh.zip*__ file (this works with both Maya and Blender).

#### Maya Installation
* Go to your Maya user scripts path. (eg on Windows: `C:\Users\...\Documents\maya\scripts`)  
* Extract the contents of the zip file directly into this path.  
[[/images/maya/setup_01.PNG|Unzipped files]]
* Start Maya and change the `Command Line` to Python by clicking the label.  
[[/images/maya/setup_02.png|Command line]]
* Then use the command `import io_pdx_mesh;reload(io_pdx_mesh)` to launch the tool.  
From Maya 2022 onwards, instead use the command `import importlib,io_pdx_mesh;importlib.reload(io_pdx_mesh)`
[[/images/maya/setup_03.png|Command]]
* You can highlight this command and use the middle-mouse button to drag it into a shelf button to save it.  
* The tool window will now open.  
[[/images/maya/tool_ui_01.png|Tool window]]

#### Blender Installation
* Start Blender and open the `User Preferences` panel.  
[[/images/blender/setup_01.png|File menu]]
* Switch to the `Add-ons` tab and select `Install Add-on from file`. Pick the zip file you have downloaded.  
[[/images/blender/setup_02.png|User preferences]]
* Tick the checkbox to enable the add-on and you should see a new tab in the `Tool Shelf` of the `3D View`. (`View > Tool Shelf` if you have it closed)  
[[/images/blender/setup_03.png|Enabled add-on]]
* The `Tool Shelf` will now have a `PDX Blender Tools` tab.  
[[/images/blender/tool_ui_01.png|Tool panel]]

#### Bugfixes branch
You can also download the [work-in-progress version](https://github.com/ross-g/io_pdx_mesh/archive/bugfixes.zip) (bugfixes branch) if you want to, but caveats apply as obviously this contains ongoing changes and isn't always guaranteed to work!

The link above will download the latest bugfix version of the tool and can be installed into Maya or Blender as normal.