# Model Swapping for Panicore
### Author: [draxfm](https://discord.com/users/654343206275907585)
### Thanks to [Irastris](https://github.com/Irastris) for making this possible.  

This extensive guide will lead you through the process of swapping a model in Panicore. Even though Panicore is the main focus as game, this guide will also apply to many other Unreal Engine 5 based games.  
Remember to read this guide thoroughly!

**Note**: Some images may seem bad quality, this is due to GitHub downscaling the resolution of image embeds. If you have problems with some images, simply click them. This will load them in a new tab in their full resolution!

# Content
1. [Installing Software](#software)
2. [Setting FModel up](#fmodel_setup)
3. [Setting Unreal Up](#unreal_setup)
4. [Finishing Unreal Project](#unreal_finish)
5. [Importing Paks](#finish)
6. [Unreal Engine Model Basics](#unreal_modelbasics)
7. [Credits](#credits)

# <a id="software"> </a> Software
The programs listed below are required.  
- Authentic version of [Panicore](https://store.steampowered.com/app/2695940/PANICORE/), preferably full version
- [FModel](https://fmodel.app/)
- [Visual Studio 2022](https://visualstudio.microsoft.com/): Make sure to add "Game Development with C++" in the configuration to install the necessary SDK for UE.
- Unreal Engine 5.3.2  
  To install Unreal Engine:  
  1. First install the [Epic Games Launcher](https://store.epicgames.com/en-US/download).
  2. Start it, log in/create an Account and click on Unreal Engine. Head over to "Library".
  3. Next to "Engine Versions" click on the plus. A new box with the Engine info should appear.
  4. Click the arrow to the right of the version number of the box and select 5.3.2 optionally.
  5. Install the Engine.

# <a id="fmodel_setup"> </a> Setting FModel up
We will start using FModel. FModel is used to access the Models and Textures of Unreal Engine Games.  
Start by launching FModel. Following Window should appear:  
![image](https://gist.github.com/user-attachments/assets/40ae895f-c1bf-404a-88e5-2dcb8bf94ff6)  
A random game installed on your system might get detected, unfortunately FModel does not autodetect Panicore, meaning we will have to find it manually.  
- Click on the 3 dots located next to the Directory row and a folder selection window should appear.  
- Be sure to know where you installed Steam, if you did not set a custom path it should be within the Drive you installed Windows on.  
- Head over to this path if you installed Steam on the default path: **C:\Program Files (x86)\Steam\steamapps\common**  
  Note: **C:** is in this case the drive that Windows was installed on
- Select the "**PANICORE**" folder and press "**Select Folder**".
- Now click on the arrow in the row of "**UE Versions**"  
![image](https://gist.github.com/user-attachments/assets/805ccbf7-2ba7-4d3a-ae7d-a6db2e1ceff6)
- Select "**GAME_UE5_3**"  
![image](https://gist.github.com/user-attachments/assets/3f2d0898-8527-4d11-92ab-efd430eaf42c)  
- Press "**OK**"  
![image](https://gist.github.com/user-attachments/assets/2673f285-03b6-47c4-9795-c8a59b1209aa)

Now FModel might take some time loading but after waiting, 2 new archives should appear:  
![image](https://gist.github.com/user-attachments/assets/964910a2-8aa1-4e99-bcd7-eb50d9bc0403)  
Before diving in and exploring the depths of Panicores internal files we will have to set up FModel.  

Install the Mapping file [here](https://github.com/DraxFM/PanicoreModdingFiles/raw/main/FModel/Mappings.usmap) or create your own, guide on this here (not available yet).  

Click on Settings in FModel  
![image](https://gist.github.com/user-attachments/assets/c28e57f7-b886-4fda-8e0c-6c110d20530d)  
A new window should appear. Head over to General.  
Set your Output Directory to something comfortable and enable the "**Local Mapping File**" Option  
![image](https://gist.github.com/user-attachments/assets/22d3cb88-87f9-473c-8d7e-9ccc738a4b38)  

Select the according mapping file  
![image](https://gist.github.com/user-attachments/assets/9374cf21-0df1-4e2e-9f52-1af40ec09e20)  
Now head over to the "**Models**" Tab  
Make sure to set your Model Export Directory to something sensible, check that the options that are in red squares in the picture below are the same for you and press "**OK**".  
![image](https://gist.github.com/user-attachments/assets/f545480b-3180-467f-b125-7f1dc1d9cea9)  
Fully close FModel and reopen it again.  
We mainly care about the "**Panicore-Windows_0_P.utoc**" file that takes about 10gb. Double click it to open its contents.  
Again, double click the "**Panicore**" folder and then double click the "**Content**" folder.  
![image](https://gist.github.com/user-attachments/assets/7672811f-f44a-4d39-986d-d14b238a85c8)  
This is mainly where all the models and textures are stored. You can begin yourself by browsing around in the files now.  
If you are done tinkering around, continue reading below.

# <a id="unreal_setup"> </a> Setting up an Unreal Project
1. Launch Unreal Engine
2. In the Unreal Project Browser, click on the "**Architecture**" Tab
3. Select the "**Blank**" template
4. Set the right Path for your Unreal Project
5. Give it a sensible name
6. Press on "**Create**"

![image](https://gist.github.com/user-attachments/assets/5f8c2f72-5a30-4b30-bc8a-2fb4bd317a0c)

Click on "**Edit**" in your opened Project  
![image](https://gist.github.com/user-attachments/assets/f7c759fd-6896-413e-b3a8-4745863e401b)  
Click on "**Project Settings**"  
![image](https://gist.github.com/user-attachments/assets/76e6109c-c9e4-46a1-97cd-bb63862a1c9b)  
Search for "**chunk**" in the search bar and tick the box next to "**Generate Chunks**"  
![image](https://gist.github.com/user-attachments/assets/de9b4d30-81d5-46be-9df9-224997ae9f87)  
Close the Project Settings

# <a id="unreal_finish"> </a> Finish Unreal Project

Now from here you will have to do things individually dependending on what model in the game you want to replace.  
I will continue on and replace some shotgun shells in the lobby map with Plankton. Every Game needs Plankton.  
We need a Plankton model. A tutorial on how to model using software like Blender not only exceeds my skills but also would make this guide way too complex, so I just took a model from the internet.  

Let's find the shotgun shells. We have to find the asset file through FModel, there's no actual way to locate specific meshes automatically, we just have to search around until we find it.  
The location of the half empty shotgun shell box is located at:
<pre>
Panicore/Content/Safe_House/Meshes/SM_weapon_props_shotgun_shell_04.uasset
</pre>

Now head back to your Unreal Project. In the bottom left of the window, click on "**Content Browser**" to open the Content Browser.  
Here you should see all the game files of your project, which might be looking kind of lacking currently. To change that, we have to set up the correct directory structure. Remember the Directory of the shotgun shell box we just found? You might already see that our Unreal Project has a "**Content**" folder. Now just create new folders that have the same name as in the path we found:  
**Panicore/Content/Safe_House/Meshes/SM_weapon_props_shotgun_shell_04.uasset** was our path. This mean we will now be creating a folder called "**Safe House**". After this, we will create another folder inside of "**Safe_House**" that will be called "**Meshes**" etc. You can create folders by right clicking on the content Browser and clicking "**New Folder**".  
This is the directory structure I need:  
![image](https://gist.github.com/user-attachments/assets/3e860071-0753-4938-8f70-80378b90de54)  
Now drag your own model into the last folder you created.  
Head back to FModel, right click on the mesh you want to replace. Hover over "**Copy**" until a box extends. Next, click on "**Package Name w/o Extension**".  
Again, head back to your Unreal Project. This time, right click on the mesh you imported and click on "**Rename**". Press Ctrl+V and then Enter.  Make sure your mesh and the mesh you want to replace have the same name!  

Now under all your folder you should see "**Collections**". Click on the little plus:  
![image](https://gist.github.com/user-attachments/assets/181eec14-2ece-4706-a971-0498a333f2b7)  
Click "**Local Collection**":  
![image](https://gist.github.com/user-attachments/assets/20836885-692c-41cb-b1b5-b8a3f78dfb2f)  
Call the Collection "**ModelSwap**".  
Go back to your Meshes and drag every ASSET that you are looking to implement into Panicore into your Collection "**ModelSwap**". Do not try to drag any folders! Only the assets, meaning Meshes, Textures, Materials etc.  
![image](https://gist.github.com/user-attachments/assets/dc688557-3fe2-4b30-8af4-f007e9d828b8)  
Open your Collection by double clicking it to ensure that all your desired items are contained in that collection.  
Head back to the "**Content**" folder in your Unreal Project. There do following:  
Right click on empty space:  
![image](https://gist.github.com/user-attachments/assets/64537d3e-2a44-47e6-b2be-845b299e6293)  
Hover over the "**Miscellaneous**" Category:  
![image](https://gist.github.com/user-attachments/assets/3d0b0aed-ec56-4296-a9c5-7b848b169804)  
Click on "**Data Asset**":  
![image](https://gist.github.com/user-attachments/assets/4d68f265-4292-4519-a93a-61ddcb18a0f1)  
A new Window should appear, search "**primary**" in the search bar:  
![image](https://gist.github.com/user-attachments/assets/7429576d-94da-4ae1-ae89-c24dddec066e)  
Click on "**Primary Asset Label**":  
![image](https://gist.github.com/user-attachments/assets/0783375d-3cdc-4476-ab57-a2d1effec2d7)  
Rename the Object to "**ModelSwap**".  
Double click the Primary Asset Label, this window should appear:  
![image](https://gist.github.com/user-attachments/assets/326b65d7-38f0-42f1-991e-fbdde0afc317)  
Adjust the settings like I do:  
![image](https://gist.github.com/user-attachments/assets/cbaa33a0-72a9-4010-bd38-73d5ceb3a3fb)  
Click on the three dots and select "**ModelSwap**":  
![image](https://gist.github.com/user-attachments/assets/a1abb57c-00cb-4933-a657-ccf2edf6627e)  
Close the Window.  
Press Ctrl+Shift+S, a loading bar might appear for a short second.  

You are nearly done! Let's package our Project.  
Click "**Platforms**":  
![image](https://gist.github.com/user-attachments/assets/13dfb8f4-8eb9-40ce-a93b-5a49172b2c97)  
Hover over "**Windows**" and click on "**Package Project**" on the new appearing window:  
![image](https://gist.github.com/user-attachments/assets/2d109b1e-2678-4edd-8f7b-989089fb0da1)  
A folder selection should appear. Make a new folder or select one, you will need this folder later, so remember it! Click "**Select folder**".  
You might hear a techy sound and this little box in the bottom left corner of Unreal Engine should appear:  
![image](https://gist.github.com/user-attachments/assets/4588693e-c07b-42d3-aac2-78c97914854a)  
This will take some time depending on how powerful your PC is, but sit back and relax until the little box disappears.  
If the process is finished, you can simply close Unreal Engine.  

# <a id="finish"> </a> Importing Paks

Last 9 Steps ahead!

1. Head over to the folder you just selected as location of your packaged Project and open it.
2. Open the "**Windows**" folder.
3. Open the folder that is called like your Unreal Project.
4. Open the "**Content**" folder.
5. Open the "**Paks**" folder.
6. You should see these 3 files:
![image](https://gist.github.com/user-attachments/assets/a7e3aa3f-715e-4150-9b71-f2c94afe7e19)  

7. Now, this step is very important! Rename **ALL** 3 files to:  
<pre>
Panicore-Windows_9_P
</pre>
![image](https://gist.github.com/user-attachments/assets/e1910f44-bc0a-4daa-8d13-641983c47933)  
8. Now, remember when we set up FModel? We need the path to the Panicore Game again. Head over to this Path:  
<pre>
C:\Program Files (x86)\Steam\steamapps\common\PANICORE\Panicore\Content\Paks
</pre>
9. In here paste all the 3 file you just renamed into this Path.  

Phew, finally done.  
Yes, this was it. Simply launch Panicore through Steam. No launch parameters, no external app. Simply launch the game and your model should be swapped!

![Screenshot (20)](https://gist.github.com/user-attachments/assets/aae29377-6986-4028-b644-a864fd49a788)

Let's say I forgot to scale Plankton down. I intended him to be the size of an action figure, well...

This was all, if you need further help, check out the Contact tab under [Credits](#credits).

# <a id="unreal_modelbasics"> </a> Unreal Engine Model Basics
This is additional knowledge for interested people and is not a necessity to read.  
So what do these letters in front of every asset stand for?  
![image](https://gist.github.com/user-attachments/assets/33aa900b-25fd-4946-a963-2dfe0ba76606)  
This is the abbreviation for different assets in Unreal Engine.  
These are the most important types when talking about models:  
- **Static Mesh** (SM)  
    A static mesh is an object or mesh that can not be deformed in real time, this is often used for props, for example the ladder in Panicore, as it does not need to be deformed.
- **Skeletal Mesh** (SK/SKM)  
    A skeletal mesh is an object that can be deformed using a skeleton. This is used mostly for living entities, as they need to deform their legs to move for example.
- **Skeleton** (SK)  
    A skeleton consists of bones. These bones will tell a skeletal mesh how to deform the mesh accordingly.
- **Physics Asset** (PA)  
    A Physics Asset is generally used for physics definition and real time collision calculation.
- **Material** (M)  
    A material is used to define the type of surface a mesh has by telling the light that hits it, how to interact with the affected mesh.
- **Texture** (T)  
    A Texture is an image used and mapped to a material to asisst that material with additional information.
    
These defintions are **NOT** complete and only serve to understand their function with models. Besides from models, some components listed above might also be of different use.  
This list should help you to identify the asset that you want to replace faster.

# <a id="credits"> </a> Credits
+ [ZTEK STudio](https://ztekstudio.com/)  - *Making Panicore*  
+ [draxfm](https://github.com/DraxFM)     - *Initial Work*  
+ [Irastris](https://github.com/Irastris) - *Significant Contribution*  
+ [Oksamies](https://github.com/Oksamies) - *Maintaining Wiki*

## Contact
+ ZTEK Studio Website: [Web](https://ztekstudio.com)
+ ZTEK Studio Discord: [Discord](https://discord.gg/v3Jb7Y3c8j)
+ Panicore Modding Official Discord: [Discord](https://discord.gg/pEEEjk3pfc)