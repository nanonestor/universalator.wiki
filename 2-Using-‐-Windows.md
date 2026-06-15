
# Basics Walkthrough - Windows 10/11

## 1. Create or use a folder using File Explorer  
- Open File Explorer - you can Windows search for it if needed
<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/file-explorer.png" width="300"></p>

---

- Find `This PC` in the left-hand column
- Within `This PC` select an internal hard drive such as `C:\`
- Create a new folder and rename it by either:
    - <u>Clicking</u> `New +` at the top/left of the Window
    - <u>Right-Clicking</u> in blank space on the right hand column and selecting `new > folder` in the context menu



<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/new-folder.png" width="400"></p>

> [!CAUTION]  
> DO NOT Just use a folder located on Windows Desktop / Downloads / Documents.  
> The script won't let you use these as locations.  They can be set as cloud storage and have file access permission issues.

*** 

You should now have a folder such as `C:\Myserver`

***

## 2. Get a Universalator script copy
- Download a ZIP of the newest version of the Universalator script from this github
- Go to the `Downloads` folder in File Explorer
- `Right-Click` on the ZIP file and choose `Extract All...` (or use your own zip management program of choice)

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/extract-zip.png" width="500"></p>

---

- Find the script file inside the unzipped folder and `Right-Click` the file, then click `Copy`

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/copy-bat-file.png" width="500"></p>

---

- Navigate to the empty folder made for the server
- `Right-Click` on the right hand column blank space and click `Paste`

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/paste-bat-file.png" width="500"></p>

---

- Your folder should look like this

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/folder-basic.png" width="500"></p>

> [!NOTE]
> **If you will be importing a Curseforge app profile continue to [step 3.](https://github.com/nanonestor/universalator/wiki/2-Using-%E2%80%90-Windows/_edit#3-basic-settings)**

> [!NOTE]
> **If you will be importing a Curseforge app profile continue to [step 3.](https://github.com/nanonestor/universalator/wiki/2-Using-%E2%80%90-Windows/_edit#3-basic-settings)**

---

- If you have a folder of mods you wish to use copy it into this folder (see below)

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/folder-mods.png" width="500"></p>

---

- If you have both a folder of mods and additional customizations - copy **all of the contents** into this folder (see below)  
    **(Such as a server pack you downloaded)**  

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/folder-fancy.png" width="500"></p>

***

## 3. Basic Settings

- `Double-Click` or `Right-Click`>`Open` to begin running the script copy from this folder
- If Windows prompts a warning, click `Run / Run Anyway / Etc.`

> [!TIP]
> Some Windows versions make you click text labeled `more info` before showing you `Run / Run Anyway` buttons.

---

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/warning-message.png" width="500"></p>

---

- If you have the Curseforge App installed you will be asked if you would like to import a profile directly from the app storage locaton

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/import-or-manual.png" width="500"></p>

---

 - If you enter `I` for `import` next enter a number choice

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/import-select.png" width="500"></p>

--- 

- If the information looks correct enter Y

> [!NOTE]
> Modloader version can be changed later at the main menu.

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/import-accept.png" width="500"></p>

--- 

- If you are given Java version choices enter a choice.

> [!NOTE]
> Java version can be changed later at the main menu.

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/java-select.png" width="500"></p>

---

- Enter a value for how much RAM (Memory) to use maximum

> [!NOTE]
> Look at the top of the window at how much your computer has total and how much free / available

> [!WARNING]  
> ALWAYS Enter less maximum Ram for the server than free / available  
> Your operating system (Windows) and other programs need Ram to operate also!  

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/ram-enter.png" width="500"></p>

---

- If you want to scan the mod files for ones which only belong on client side (the game program / regular Minecraft program not the server) enter `Y` when prompted

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/client-scan.png" width="500"></p>

- If the scan finds mods that only belong client side and not on servers, confirm you want them removed with `Y`

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/client-remove.png" width="500"></p>

***

## 4. Launching

- At the main menu enter `L` for Launch

> [!TIP]
> If you want to see all possible main menu commands, enter `A` instead.

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/main-menu.png" width="500"></p>

---

- Files will download and install if needed for the Java version to be used and for the core Minecraft / Modloader server files.

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/installing.png" width="500"></p>

---

- If prompted, accept the Minecraft EULA agreement

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/eula.png" width="500"></p>

---

- At the **Ready to Launch** screen enter anything except M to begin the server program launch

> [!TIP]
> Note the public IP address displayed for reference - this public IP is for your computer, not for the server program.

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/launch-ready2.png" width="500"></p>

--- 

- If the server finishes loading successfully it will show a `Done` message.  

> [!NOTE]  
> The `Done` message is almost never the very last line displayed.  
> Sometimes it's buried in almost a screen's worth of post-done tasks!  

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/server-ready.png" width="500"></p>

---

## 5.  Joining the server

- Open a client game using the exact same mods (and file versions) as the server.

> [!NOTE]
> You can have additional **client-side** mods loaded with the game, as long as the server doesn't require them.

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/client-play.png" width="500"></p>

---

- At the main menu go to the `Multiplayer` screen

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/client-mainmenu.png" width="500"></p>

---

- Click `Add Server`

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/client-add-server.png" width="500"></p>

---

**For joining a server running on the same computer**

- Enter the literal word `localhost` in the address bar.  
    (You can also enter `127.0.0.1` which `localhost` is an alias of)  

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/client-localhost.png" width="500"></p>

> [!IMPORTANT]
> If you changed settings to use a non-default port number, you will need to enter `127.0.0.1:` with the port number following.  
> For example `127.0.0.1:25585`  (See photo below)

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/client-homeip.png" width="500"></p>

--- 

- If the server is seen by the game client you will see green signal bar rather than a red X.  
    Click the server entry and then click `Join Server`  

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/client-join.png" width="500"></p>

<p align="left"><img src="https://github.com/nanonestor/universalator/raw/images/wiki-windows/client-success.png" width="500"></p>

***

If the above was successful you should now be able to play and use your server!  

> [!TIP]  
> Helpful commands  
> - `/stop` safely saves world files and stops the server  
> - `/op <username>` grants admin permissions to a user  
> - `/deop <userename` revokes admint permissions to a user  
>    
> [More Useful Commands - Minecraft Wiki](https://minecraft.wiki/w/Commands)  

*** 

