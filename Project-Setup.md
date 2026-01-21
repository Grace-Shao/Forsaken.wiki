**_Credits to Drew Busch from Blood Favor and Ryan Abusada from Back to Bassics for allowing me to continue using this guide_**
# Unity Installation
This project is being made in Unity so pretty much everyone will need to download Unity. You start by installing the Unity Hub, and from there you can install different versions of Unity. For this project (and many others in VGDev this semester) we are using Unity Version **6000.0.63f1**

Start by downloading Unity Hub here: [https://unity3d.com/get-unity/download](https://unity3d.com/get-unity/download)
If you are using Windows just hit "Download for Windows," if you are using Linux or Mac then hit "Download other versions"
<img width="1404" height="830" alt="Unity Hub Installation" src="https://github.com/user-attachments/assets/4d1d1abf-af65-42af-8ece-479f46c70dd4" />

When you first open Unity Hub it will most likely prompt you to download a Unity Version. Please select **6000.0.63f1**
If it doesn't do this, you can go to the installs tab and install it like this: 

<img width="1023" height="601" alt="unity hub installs" src="https://github.com/user-attachments/assets/b1f9c3e6-c36e-49ee-8985-6a13961bb29c" />

<img width="1025" height="595" alt="unity hub install prompt" src="https://github.com/user-attachments/assets/7603ec8a-da62-4cad-9e27-7cc76538933f" />

<img width="1853" height="862" alt="unity download archive LTS" src="https://github.com/user-attachments/assets/84ccd424-416e-42fa-9de0-f1e268a2d496" />

Depending on your system you may get a prompt in your browser like this one:

<img width="660" height="339" alt="open unity hub prompt" src="https://github.com/user-attachments/assets/b4c2900d-4680-4175-ab6b-2415e647783c" />

Just hit "Open Unity Hub" and Unity should start downloading in Unity Hub
It will also probably ask you to sign in. If you don't have a Unity account you can make one. I'm pretty sure you can also just sign in with a Google account.

It then might ask you about a Unity license, in which case you should choose the **personal** one, and it should give it to you no problem. _Don't bother with the student one, while you do qualify for it it makes you jump through a lot of hoops (and doesn't really work?) and frankly doesn't give you anything extra that matters._

# GIT + Github
In this project (and every other one) we are using GIT with GitHub for version control. This allows us to work on the same project simultaneously from multiple computers and keep our versions and changes in order. If you haven't used GIT before it can be a little confusing - but trust me its worth learning at least the basics, cause they sure as heck will make you use GIT a lot at Georgia Tech if you are a CS or CM student.

Start by going to GitHub at [https://github.com/](https://github.com/) and logging in or signing up for an account if you don't have one. **Don't use your Georgia Tech Enterprise account, use a personal account.**

Then access the [ForSaken repo](https://github.com/Grace-Shao/Protectors-Vow). Here you will need to Fork the repo. This is a one-time thing. You create your fork by pressing the button at the top right here:

<img width="1266" height="476" alt="github fork" src="https://github.com/user-attachments/assets/94591cf9-12ca-4ecf-9bd3-c593ced3c185" />

This fork is basically a version of the For/Saken project that is owned by you specifically. Because of this, changes that you make will not automatically happen to the actual project, owned by me. In addition your fork will become out of date with the actual project as the actual project gets added to. I will share how do these things in a moment, but first we need to get your fork from the online storage on GitHub (the **origin**), and downloaded onto your actual computer. You'll need to actual GIT software on your computer for this.

I recommend downloading GitHub Desktop: [https://desktop.github.com/](https://desktop.github.com/) because it has a really nice visual GUI. I know some people are used to the command line/bash version of GIT and you're welcome to use that, I'm just not too experienced with it _I will not be able to help you if you have issues with GIT_. 
_P.S GitHub Desktop is technically separate from GIT (more like something that runs on top of GIT) and you will also need to install general GIT for it to work. I do believe while installing GitHub Desktop it will check if you have GIT installed or not and install it for you if you don't though_

Now that you have GIT and GitHub Desktop installed you can clone your forked repo so that you will have it locally on your computer and can work on it. The easiest way I've found to do this is to go back to the repo on the github website and hit "Open with GitHub Desktop": 

<img width="912" height="413" alt="github-cloning" src="https://github.com/user-attachments/assets/94070956-1432-4f73-8612-1caaf3fe7c62" />

<img width="551" height="214" alt="open-github-prompt" src="https://github.com/user-attachments/assets/432aa7ea-e9d2-4272-87ba-76b16f237fe2" />

A window should pop up on your GitHub Desktop application asking where you'd like to clone the repo. This is where the working copy of the game will go on your computer so choose somewhere you want to store that, cause it can be hard to move later. Once you officially hit that "clone" button it will start installing the project files onto your computer - this might take a little while, depending on your internet speed.

Now that the project files are installed on your computer you can open it in Unity. Add the project to Unity Hub by opening it in the projects section:

<img width="1278" height="719" alt="image" src="https://github.com/user-attachments/assets/5ffc241d-a1dc-409d-87d1-a5b1e611ae00" />

Navigate to where you installed it from that GIT cloning step. You want to just select the parent folder called "Forsaken"

You can then open the project from unity hub by clicking on "Forsaken" in the project list. It may take a while the first time you open it.

# Creating Your Own Scene
Now with the unity project open, locate the Dev folder and open it up.

<img width="1118" height="334" alt="project directory" src="https://github.com/user-attachments/assets/e39c75ac-ca0a-4470-8142-da8d6a0a24c8" />

Then in the folder you create your own folder with your name

<img width="738" height="644" alt="folder" src="https://github.com/user-attachments/assets/b7ff66ce-e18f-46a2-b8ac-9e0a24e19f61" />

Then find the COPY_THIS scene and open it up. And then find the file button and save as with your name into your newly created folder.

<img width="327" height="344" alt="save as" src="https://github.com/user-attachments/assets/9e44b8ee-4f06-4ec7-b1fa-18ef074623e9" />

<img width="948" height="536" alt="image" src="https://github.com/user-attachments/assets/0958e0d7-c592-4255-b5dd-61fa94c6051e" />

Verify that any work you are doing in a scene is being done on your scene so that merge conflicts can be avoided with changes to other scenes.

<img width="1916" height="966" alt="image" src="https://github.com/user-attachments/assets/d3739649-eb50-459b-932c-e054c1f2963a" />

This folder will hold the location of all your work (such as scripts, unity assets, animations, etc.).

# Pulling from the Repo

Every time you want to work on the project you will need to make sure that you have pulled from the repository to make sure that you are up to date. To do this you are going to want to go into GitHub Desktop and at the top of the screen you want to hit Branch which will open a dropdown menu. From the dropdown menu, you will want to select update from main

<img width="1920" height="1083" alt="image" src="https://github.com/user-attachments/assets/0e17f6f3-8a19-4c80-b49c-2b046a2d5616" />

<img width="560" height="498" alt="image" src="https://github.com/user-attachments/assets/0721975e-0da1-46c7-adfe-beac2c1f1b4b" />

After that, you will want to push to origin to make sure that any changes to the main repo (mine) makes it onto your machine. (It would be where the red box is)

<img width="1920" height="1083" alt="image" src="https://github.com/user-attachments/assets/6fb4c41a-c07e-4975-b7f9-51fa7cf55d27" />

After you do this you are good to start working on stuff in unity. **Make sure you do this EVERY TIME you want to work on the game!**
_would be even better if you also made your own branch..._

# Creating Pull Requests

After you have added something to the game it's now time to create a pull request! This will send your changes to me where I can then review them and then add them into the main repository branch. To do this you are going to go to the bottom of the screen and you will title your commit and if you want a brief description. You then click commit to main.

<img width="249" height="265" alt="image" src="https://github.com/user-attachments/assets/2f66b9ab-8b5d-4e6b-ad8a-8da94712c550" />

After this you are going to once again hit the push origin button that appears. You then are going to want to go to the branch button again and this time select create pull request from the menu. This will then take you to github where you will finish making your pull request. From there it will send it to me to review before I merge it into my branch.
And that should be everything, if you have any further questions please feel free to dm us through discord!
Thank you for taking your time to read through the setup!

~ Arshiya