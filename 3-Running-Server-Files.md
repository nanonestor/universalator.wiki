
***

# First - Set up port forwarding

This is needed for connecting Minecraft servers (vanilla or modded) to the outside of home router networks in one way or another.

***

It is required that you set up port forwarding on your network router.  Because different routers have different setup windows or use proprietary apps to configure - there is no specific guide with pictures that can be given.

- The **default** Minecraft **port** is **25565**.  Enter this unless you are setting up a custom port in the server.properties file.

- The IP to be entered as forwarded in the router settings is the host computer's **local IPv4 address**.  To find it open a Command prompt (CMD) and enter `ipconfig`.  

- Select forwarding for `TCP`.

-If you believe you've entered everything correctly go to the website [http://www.canyouseeme.org](https://www.canyouseeme.org/), enter the port you have just forwarded in the port box on the website, and click 'check port'.  

-If it fails too see the port then try restarting your router and computer and try checking again.

***

<ins>**[Note - The IP which users _outside_ the network will use to connect to the server will depend on their location as described here.](https://github.com/nanonestor/universalator/wiki/3-Running-Server-Files#:~:text=The%20IP%20address%20to%20be%20used%20does%20depend%20on%20the%20location%20of%20the%20client%20wanting%20to%20connect%3A)**</ins>

***

# Quick Summary - Running Server Files

* 1- Create a server folder 

***

* 2- Place the `Universalator.bat` script file and server folders/files in this folder.  

**Required files (minimum)** (above) - a 'mods' folder (with mod files inside) and a copy of the _Universalator_ BAT script file.

<p align="center">
  <img src="https://github.com/nanonestor/universalator/raw/images/basicserver1.JPG">
</p>

**Required files (plus extra files for more customization)**

<p align="center">
  <img src="https://github.com/nanonestor/universalator/raw/images/fancyserver1.JPG" />
</p>


***

* 3- Run the **Universalator.bat** file.  Follow the questions / prompts the script asks for setup.

**If error messages shown see the <ins>[Troubleshooting Section](https://github.com/nanonestor/universalator/wiki/4-Troubleshooting)</ins> of this wiki.**

![Welcome screen](https://github.com/nanonestor/universalator/raw/images/welcome.JPG)

**If error messages shown see the <ins>[Troubleshooting Section](https://github.com/nanonestor/universalator/wiki/4-Troubleshooting)</ins> of this wiki.**  
**If error messages shown see the <ins>[Troubleshooting Section](https://github.com/nanonestor/universalator/wiki/4-Troubleshooting)</ins> of this wiki.**    

***

* 4- Once required installation and setup has been completed, the script will launch the server files!  
You should see a lot of messages which eventually stop shortly after seeing messages about 'Preparing spawn area: %'.

`Note - often a few other processes happen after 'Preparing spawn area: %' reaches 100% / completes which may put the messages out of view in the console.  If you think the server may have either finished loading or frozen and aren't sure - scroll up in the console messages and see if you simply missed seeing the spawn area % messages.`

![Done](https://github.com/nanonestor/universalator/raw/images/worlddone.JPG)

After the server files finish loading - Players may join the server through the modded Minecraft client multiplayer screen - add the IP address being used as a server - and connect.  

The IP address to be used does depend on the location of the client wanting to connect:  

* Clients **outside** the current router network use the **PUBLIC IPv4 ADDRESS** (and port being used).  
`Example Public IP:port - 272.45.56.93:25565`
* Clients **inside** the current router network use the **INTERNAL IPv4 ADDRESS** (and port being used).  
`Example Internal IP:port - 10.0.0.145:25565`
* Clients on the **same computer** use the word '**localhost**' (or the above internal IP address and port)  
`localhost`
***
If the above was successful you should now be able to play and use your server!  

To close it - it is best to enter into the console window ` /stop `  
This will be sure to save world data correctly.  

Closing the server window with the window x or ending it with Windows task manager may result in lost data.  

***
<ins>Final notes</ins> -  

* Once closed the server can be restarted again by running the same `Universalator.bat` file!  If the file universalator-settings.txt is present (see below) then settings entry will be skipped and the server will go straight to launching!

* After the first launch a file named `settings-universalator.txt` will be created which is where settings are stored and may be changed.  
    This txt file can be edited to change settings as wanted - for example changing the Forge or Fabric version to be used, or Java version.
    `Note - from version 2.0 and newer, the script has moved to a menu based system inside the program and settings can be changed directly while running.`

<p align="center">
  <img src="https://github.com/nanonestor/universalator/raw/images/fullserver3.JPG" />
</p>

Example server files after first launch (above).  Note settings file `settings-universalator.txt` now exists!

***

***

***

# Detailed Instructions

## File browser

* It is absolutely essential that you understand the basics of using a file browser.  Windows comes with a file browser named 'File Explorer'.  

> [Wiki - Georgetown University - working with File Explorer](https://uis.georgetown.edu/file-explorer/)  
> [Wiki - GCFGlobal Windows basics](https://edu.gcfglobal.org/en/windowsbasics/working-with-files/1/)  
> [Wiki - Windows Central - Getting the most out of File Explorer](https://www.windowscentral.com/how-get-most-out-file-explorer-windows-10)  



* It is HIGHLY recommended to show file extensions in your file browser.  For example - instead of only seeing a file named `myfile` or `universalator` see the file with it's actual extension - `myfile.txt` or `universalator.bat`.

> [How to enable viewing file extensions - (Adobe help)](https://helpx.adobe.com/x-productkb/global/show-hidden-files-folders-extensions.html)  
> [How to enable viewing file extensions - (Windows Central)](https://www.windowscentral.com/how-get-most-out-file-explorer-windows-10#show_extensions_fileexplorer_windows10:~:text=and%20network%20shares.-,How%20to%20show%20file%20extensions%20in%20File%20Explorer,-To%20show%20extensions)  

## Starting from scratch - making your own server folder

***

1. Create a new folder which will be the main folder all of the server files will be placed in.  
Use File Explorer to make this folder.  

    * For example - `C:\myserver` or `C:\myservers\mycoolserver`  
    * **DO NOT** create/place this folder on your **desktop**, or in sub-folders of the windows '**documents**' or '**onedrive**' folders.  This is because those folder locations all can have issues with system permissions and also with being used as cloud storage.

***

2. Copy into this new server folder:


* (REQUIRED) A copy of the `universalator.bat` script file.

* (REQUIRED) A folder named (exactly) '`mods`' containing all of the mods you would like the server to run.  You can copy the 'mods' folder of existing modpacks who otherwise have not published server packs - the Universalator script can scan them later to weed out client-only mods!

* (OPTIONAL) Any other folders or files that you want to add as customizations.  

    * You can copy existing modpack folders named '`config`' if you know it contains non-default settings you want to be applied.  However if '`config`' is not included, or only some files included - the mod files will generate their own default configs files if they detect their corresponding config file is not present yet.

    * Some other possibly wanted folders from existing/client modpacks- `defaultconfigs` `scripts` `kubejs`  

***

3. Run the `universalator.bat` script file - by double clicking with mouse or right click file > open  
You should then see its' window open with a main welcome screen.  
Read the prompt messages and fill in the information it asks.

***

## Using Universalator to launch premade server packs

It's easy to use the Universalator.bat script to launch server packs published by modpack authors!

* Unzip the contents of a server pack ZIP file to a folder on a hard drive such as C:\myserver.

* Place a copy of the Universalator.bat file in the same folder and run it.

* Read the setup questions/prompts and enter the same values that the modpack uses:  
    Modloader type (Forge or Fabric), Modloader version number, Minecraft version.