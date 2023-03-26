## On this page, I will teach you how you should migrate BaerCraft to another launcher. 

### **It is VERY important you follow EVERY STEP of this guide or things are extremely likely to break or not work as intended.**

I feel like the knowledge that the CurseForge application can affect your game's performance regardless of the modpack is growing. No need to worry though! You always have the option of choosing another launcher to play modpacks on, such as my favorite, [MultiMC](https://multimc.org/).

---

### Small FAQ:

***"How do I update BaerCraft when I switch to MultiMC?"-*** Well... it's quite simple. I suggest updating BaerCraft on the CurseForge application, then copying and pasting all of the below listed folders and files you need into your MultiMC BaerCraft profile you've created after following this guide!

***"But what about my custom settings and waypoints?"-*** If you've changed any configs or whatever else, you can delete them from the updated BaerCraft profile on CF before transferring everything in order to avoid your settings from being overwritten. As for the waypoints + minimap/worldmap, that is as simple as transferring 2 folders named `XaeroWaypoints` and `XaeroWorldMap` to your new profile you've made on MultiMC! You will not lose any pre-existing waypoints or maps if you trasnfer these folders.

---
---

### First Step:

After installing MultiMC, right-click anywhere in the instances area, then select "Create Instance".

![3](https://user-images.githubusercontent.com/79492924/218105520-01994ab8-5602-4431-8a9e-9b1ca245716e.png)

---
### Second Step:

From that menu, you can select your Minecraft version you'd like to run. For BaerCraft, you need 1.16.5. Then, press "OK".

![4](https://user-images.githubusercontent.com/79492924/218105701-5def870b-7047-4b38-a559-5fbd42674d96.png)

---
### Third Step:

Right-click on that new profile and click on the tab that says "Edit Instance".

![5](https://user-images.githubusercontent.com/79492924/218105777-a1cba1b6-8364-4aa6-8095-74f73e92d917.png)

---
### Fourth Step:

From that menu, on the right side, select the tab that says "Install Forge". You need need Forge 36.2.39 for BaerCraft. Then press "OK".

![6](https://user-images.githubusercontent.com/79492924/218105785-4e04a126-cc36-40f2-9a42-705a06e9a6aa.png)

![7](https://user-images.githubusercontent.com/79492924/218105800-217d6b7c-8be0-4b82-96a9-2653e53884f4.png)

---
### Fifth Step:

**An extremely important step** is to make sure you locate the button called "Download All" at the bottom of the right-hand side, below where you pressed "Install Forge". This will install Forge. Without it, it will not work. Once done, you may close that menu. I suggest running the instance at least once before moving onto the next step.

![8](https://user-images.githubusercontent.com/79492924/218105875-28f75b64-f7c9-4b44-8f6b-968c45746de6.png)

---
### Sixth Step:

Click on the newly created profile and on the right-hand side select "Minecraft Folder". Keep that folder up because that's where you need to transfer all of the files to.

![9](https://user-images.githubusercontent.com/79492924/218105906-776b3a2c-4da1-477f-b66c-4697bf3f8838.png)

---
### Seventh Step:

Open the CurseForge application (or download it if you do not have it installed), then right-click on the BaerCraft profile. Click on the tab that says "Open Folder".

![1](https://user-images.githubusercontent.com/79492924/218105921-a4a03c61-a0ff-47a0-9d0f-a6cd76b6a9c8.png)

---
### Eighth Step (most important):

**DO NOT COPY EVERY SINGLE FILE FROM THE CURSEFORGE PROFILE.**

**YOU MUST COPY AND PASTE (or just drag over) ALL OF THE LISTED FILES OR ELSE THE MODPACK WILL NOT WORK AS INTENDED AND IS LIKELY TO COMPLETELY STOP WORKING.**

You **NEED** the following folders:

- `config`
- `defaultconfigs`
- `global_data_packs`
- `global_resource_packs`
- `kubejs`
- `mods`
- `patchouli_books`
- `resourcepacks`
- `scripts`
- `trees`

![2](https://user-images.githubusercontent.com/79492924/218106762-8edcfc00-0b6a-4d13-a3e0-00e7dbbc1418.png)

---

After you've completed all of those steps, simply double-click the profile and play! **However,** I do suggesting allocating more RAM before playing, unless you did this upon installing MultiMC. If not, you can go [here to find my quick guide on how to allocate RAM per-instance on MultiMC.](https://github.com/antibang/BaerCraft/wiki/How-to-Allocate-More-RAM-Per-Instance)