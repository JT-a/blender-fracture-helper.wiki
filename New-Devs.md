# Getting Started With Blender Python For New Devs Interested in the Fracture Modifier

Below are some resources and HowTos on blender in general and on a Fracture Modifier project new devs are invited to help with. Since this tutorial is from a brand new user's perspective it will give you a quick start assuming you know nothing about blender.  It does assume you know about Git and Python scripting. First will be some general information on blender and Python.  Second will be some actionable information focused more on working with Python in blender and the Fracture Modifier branch.

**Blender in General**<br />
Blender is an all-in-one DCC app, digital content creation, used in animation, visual effects, film, TV and game design. The Fracture Modifier branch is a popular tool for VFX artists.

More info links on blender:<br />
<https://www.blender.org/features/releases/2-79/><br />
<https://www.youtube.com/watch?v=mIiY6aGefvI>  --Cycles render engine 2016 demo reel<br />
<https://www.youtube.com/user/BlenderFoundation/playlists><br />
<https://docs.blender.org/manual/en/dev/interface/window_system/introduction.html><br />
<https://en.wikibooks.org/wiki/Blender_3D:_Noob_to_Pro>

More info on the Fracture Modifier branch:<br />
<https://wiki.blender.org/index.php/User:Scorpion81/Fracture_Documentation>  --FM wiki docs<br />
<https://www.youtube.com/results?search_query=fracture+modifier>  --Youtube search for FM vids

**Working with Python in blender**<br />
Python is blender's internal scripting language and its UI management language.  So if you want to take a peek you can download my team's branch, the Fracture Modifier branch, and there is a small project for you to overview that I will be working on.  Once you get your bearings there is lots of other resources and work you can look into.

Python is also the most prominent scripting language for DCC pipelines also.  There is also some web/cloud related pipeline work being done with it.  A pipeline is just a tool chain for a specific project in media production.  It controls the flow of the data, which is typically the media at different stages. So learning blender and Python can be a pathway to skills usable in working for production studios.  

Here is how to add an addon in blender and how to do some simple scripting.  You can download the Fracture Modifier team's branch from http://df-vfx.de/fracturemodifier and there is an addon and pie menu that can be activated.  Look for a fracture_extra folder in the main folder.  See if you can add those to user preferences from the included instructions. If not, check the web for some blender tutorials on adding an addon.  They should be short and sweet.

Next, how to do some simple scripting is easier than it seems once you find out a little bit about the blender UI.  When you launch blender there is a drop down menu on the top left side in the Info Bar that says default.  Drop that down and select scripting.  That will take you to the scripting screen layout.  You will see the Info Bar still across the very top, a Text Editor on the upper left, the 3D View on the upper right, the Outliner on the upper far right and the Properties panel on the right side.  In the lower left is the interactive Python Console. 

There are also two other Python areas, the external System Console and the Info Area barely noticeable in the bottom of the Info Bar.  The external System Console toggle in ms windoze can be found under the Window menu in the Info Bar. In Linux and OS X launch blender from the CLI.  On the bottom of the Info Bar there is a one or two line area that can be expanded that will sometimes have Python output. The Info Area and System Console are for troubleshooting mostly.  Most of the work will be done in the Py Console and the Text Editor.

In the Text Editor you will see a Templates menu.  If you select something out of that it will populate the Text Editor with a script.  You then Right Click with your mouse and select Run Script.  You can poke around there but you will probably need some blender experience to know what is happening.  Still feel free to experiment. If you need to reset blender just exit out of the program and launch it again to start fresh.

Here is a list of some getting started tutorials next that can help you get more up to speed:<br />
<http://wiki.theprovingground.org/blender-python><br />
<https://en.wikibooks.org/wiki/Blender_3D:_Noob_to_Pro/Advanced_Tutorials/Python_Scripting/Introduction><br />
<https://wiki.blender.org/><br />
<https://wiki.blender.org/index.php/Dev:Py/Scripts><br />
<https://docs.blender.org/api/blender_python_api_current/info_tutorial_addon.html><br />
<https://docs.blender.org/manual/en/dev/advanced/scripting/index.html><br />
<https://docs.blender.org/manual/en/dev/advanced/scripting/introduction.html><br />

After you get some bearings you can search for video and written tutorials.  Most are done by enthusiasts in the community so the quality and usefulness varies widely. It is suggested to preview them by scanning ahead in the video and reading the notes to make best use of your time.

**Working with the Fracture Modifier Branch**<br />
Here is the Fracture Modifier team's project you might be interested in helping out with.
We will be adding an automatic update feature to our helper addon.  Here are the two repos you can fork:<br />
<https://github.com/JT-a/blender-fracture-helper><br />
<https://github.com/JT-a/blender-addon-updater><br />

The team will be integrating this addon updater into our Fracture Helper addon and it is a good project for new devs to help out with.  We can provide some mentoring and guidance that will help you with blender Python in general.  Just fork these two repos and when you think you have something working make a pull request and we will talk a look.  

This update addon has some calls to git to download and install new versions of the addon that hosts it.  So some of this may be familiar and interesting to Py devs who have network experience. Thus making it a good project to start with.

**Contacting us**<br />
New devs can contact the Fracture Modifier development team in a couple ways. We have a forum thread at:<br />
<https://blenderartists.org/forum/showthread.php?343637-Custom-Build-Blender-Fracture-Modifier>

Or if you IRC chat you can reach us at freenode.net #blenderfracture.  If you don't have an IRC client app installed you can use Freenode's web app at:  http://webchat.freenode and just use the room #blenderfracture.  There is also #blendercoders and #blenderpython for help with coding and #blender for general help using blender.



