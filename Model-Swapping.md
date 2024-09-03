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
![image](https://github.com/user-attachments/assets/49a2bbc8-d7a6-48e7-8460-e50ab85bb288)  
A random game installed on your system might get detected, unfortunately FModel does not autodetect Panicore, meaning we will have to find it manually.  
- Click on the 3 dots located next to the Directory row and a folder selection window should appear.  
- Be sure to know where you installed Steam, if you did not set a custom path it should be within the Drive you installed Windows on.  
- Head over to this path if you installed Steam on the default path: **C:\Program Files (x86)\Steam\steamapps\common**  
  Note: **C:** is in this case the drive that Windows was installed on
- Select the "**PANICORE**" folder and press "**Select Folder**".
- Now click on the arrow in the row of "**UE Versions**"  
![image](https://github.com/user-attachments/assets/81e1c2c3-fb18-4099-9684-50a030f71f4a)  
- Select "**GAME_UE5_3**"  
![image](https://github.com/user-attachments/assets/832f8997-2a65-4574-b539-b811643dd977)  
- Press "**OK**"  
![image](https://github.com/user-attachments/assets/9e394109-9f7c-42c2-abe1-91b7a6a990bf)  

Now FModel might take some time loading but after waiting, 2 new archives should appear:  
![image](https://github.com/user-attachments/assets/7e24a72c-754a-47f8-8243-538a24c2aec3)  
Before diving in and exploring the depths of Panicores internal files we will have to set up FModel.  

Install the Mapping file [here](https://github.com/DraxFM/PanicoreModdingFiles/raw/main/FModel/Mappings.usmap) or create your own, guide on this here (not available yet).  

Click on Settings in FModel  
![image](https://github.com/user-attachments/assets/d7ba73b9-6c4a-4913-be22-be5d65a0b0d6)  
A new window should appear. Head over to General.  
Set your Output Directory to something comfortable and enable the "**Local Mapping File**" Option  
![image](https://github.com/user-attachments/assets/8db32a50-5027-482f-9bd2-5eef626115b0)  

Select the according mapping file  
![image](https://github.com/user-attachments/assets/71f004ae-f077-46eb-b002-b27a14c27ba6)  
Now head over to the "**Models**" Tab  
Make sure to set your Model Export Directory to something sensible, check that the options that are in red squares in the picture below are the same for you and press "**OK**".  
![image](https://github.com/user-attachments/assets/ccd3f2d0-b238-4519-b56f-1bc0658431c8)  
Fully close FModel and reopen it again.  
We mainly care about the "**Panicore-Windows_0_P.utoc**" file that takes about 10gb. Double click it to open its contents.  
Again, double click the "**Panicore**" folder and then double click the "**Content**" folder.  
![image](https://github.com/user-attachments/assets/1f057a17-8dcd-4cca-9341-4894cf8ddc1a)  
This is mainly where all the models and textures are stored. You can begin yourself by browsing around in the files now.  
If you are done tinkering around, continue reading below.

# <a id="unreal_setup"> </a> Setting up an Unreal Project
1. Launch Unreal Engine
2. In the Unreal Project Browser, click on the "**Architecture**" Tab
3. Select the "**Blank**" template
4. Set the right Path for your Unreal Project
5. Give it a sensible name
6. Press on "**Create**"

![image](https://github.com/user-attachments/assets/99ca0719-a12e-4883-8d1c-68ad659c643f)  

Click on "**Edit**" in your opened Project  
![image](https://github.com/user-attachments/assets/f0d6b67c-3784-41b9-a16d-cdc37d40d642)  
Click on "**Project Settings**"  
![image](https://github.com/user-attachments/assets/05fd0832-9e49-4cfe-a173-14e07e04f329)  
Search for "**chunk**" in the search bar and tick the box next to "**Generate Chunks**"  
![image](https://github.com/user-attachments/assets/a6c452a3-06ea-43de-b250-8321683103ef)  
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
![image](https://github.com/user-attachments/assets/9723c71d-b226-486b-a47d-39d9534770ac)  
Now drag your own model into the last folder you created.  
Head back to FModel, right click on the mesh you want to replace. Hover over "**Copy**" until a box extends. Next, click on "**Package Name w/o Extension**".  
Again, head back to your Unreal Project. This time, right click on the mesh you imported and click on "**Rename**". Press Ctrl+V and then Enter.  Make sure your mesh and the mesh you want to replace have the same name!  

Now under all your folder you should see "**Collections**". Click on the little plus:  
![image](https://github.com/user-attachments/assets/6433d57c-0967-4c17-931f-c8c07a79c576)  
Click "**Local Collection**":  
![image](https://github.com/user-attachments/assets/7dbe9576-b997-4885-9bab-ad910db8eecc)  
Call the Collection "**ModelSwap**".  
Go back to your Meshes and drag every ASSET that you are looking to implement into Panicore into your Collection "**ModelSwap**". Do not try to drag any folders! Only the assets, meaning Meshes, Textures, Materials etc.  
![image](https://github.com/user-attachments/assets/39554dd2-453b-4760-86b5-4ea96acde901)  
Open your Collection by double clicking it to ensure that all your desired items are contained in that collection.  
Head back to the "**Content**" folder in your Unreal Project. There do following:  
Right click on empty space:  
![image](https://github.com/user-attachments/assets/b79cdec4-d0d2-46a0-9d0d-25c35ff385c8)  
Hover over the "**Miscellaneous**" Category:  
![image](https://github.com/user-attachments/assets/8222b6e6-a9e0-4de9-a322-76c537a23163)  
Click on "**Data Asset**":  
![image](https://github.com/user-attachments/assets/86e79b8b-04f3-490d-a1d9-3aab206cae85)  
A new Window should appear, search "**primary**" in the search bar:  
![image](https://github.com/user-attachments/assets/9f639164-eeec-4d0a-9c4f-79e1b16d1560)  
Click on "**Primary Asset Label**":  
![image](https://github.com/user-attachments/assets/bac72a96-a158-4665-ba55-52b2154e24ba)  
Rename the Object to "**ModelSwap**".  
Double click the Primary Asset Label, this window should appear:  
![image](https://github.com/user-attachments/assets/5990626e-e78d-44a3-825f-f0e1ca739aff)  
Adjust the settings like I do:  
![image](https://github.com/user-attachments/assets/34955147-2d89-4da0-8bbc-f30f15ec15b9)  
Click on the three dots and select "**ModelSwap**":  
![image](https://github.com/user-attachments/assets/0e513125-5c3f-4712-b486-eecbeb934e20)  
Close the Window.  
Press Ctrl+Shift+S, a loading bar might appear for a short second.  

You are nearly done! Let's package our Project.  
Click "**Platforms**":  
![image](https://github.com/user-attachments/assets/a5e14ac6-11f2-427f-b03a-e964589051c4)  
Hover over "**Windows**" and click on "**Package Project**" on the new appearing window:  
![image](https://github.com/user-attachments/assets/4e4d5003-0f4d-4fe7-98d1-3cbe574e1f2f)  
A folder selection should appear. Make a new folder or select one, you will need this folder later, so remember it! Click "**Select folder**".  
You might hear a techy sound and this little box in the bottom left corner of Unreal Engine should appear:  
![image](https://github.com/user-attachments/assets/3864528b-db04-47bd-8f4d-51c9b5304c9f)  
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
![image](https://github.com/user-attachments/assets/b4bfe773-7721-4844-80fe-294787e68b71)  

7. Now, this step is very important! Rename **ALL** 3 files to:  
<pre>
Panicore-Windows_9_P
</pre>
![image](https://github.com/user-attachments/assets/fc034888-edaa-4aac-8bf9-719671d9b2db)  
8. Now, remember when we set up FModel? We need the path to the Panicore Game again. Head over to this Path:  
<pre>
C:\Program Files (x86)\Steam\steamapps\common\PANICORE\Panicore\Content\Paks
</pre>
9. In here paste all the 3 file you just renamed into this Path.  

Phew, finally done.  
Yes, this was it. Simply launch Panicore through Steam. No launch parameters, no external app. Simply launch the game and your model should be swapped!

![image](https://github.com/user-attachments/assets/fb4262fd-5d1e-4ff9-b096-fda327dbfea2)  

Let's say I forgot to scale Plankton down. I intended him to be the size of an action figure, well...

This was all, if you need further help, check out the Contact tab under [Credits](#credits).

# <a id="unreal_modelbasics"> </a> Unreal Engine Model Basics
This is additional knowledge for interested people and is not a necessity to read.  
So what do these letters in front of every asset stand for?  
![image](https://github.com/user-attachments/assets/a24a6f51-90bf-4669-9e54-d935ce127a02)  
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