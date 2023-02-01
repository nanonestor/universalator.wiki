
***

***

# Quick Summary

* 1- Create a server folder 

* 2- Place the `Universalator.bat` script file and server folders/files in this folder and run script file.  Answer prompts to enter version settings.

***

* 3- **Required files (minimum)** (above) - a 'mods' folder (with mod files inside) and a copy of the _Universalator_ BAT script file.

<p align="left">
  <img src="https://github.com/nanonestor/universalator/raw/images/basicserver1.JPG" />
</p>



    If not including any 'configs' files (as below) all mods will generate their default configs files on first launch.

* 3- **Required files (plus extra files for more customization)**

<p align="center">
  <img src="https://github.com/nanonestor/universalator/raw/images/fancyserver1.JPG" />
</p>


***

* 4- Run the **Universalator.bat** file.  Follow the questions / prompts the script asks for setup.

![Welcome screen](https://github.com/nanonestor/universalator/raw/images/welcome.JPG)

***

* After the first launch a file named `settings-universalator.txt` will be created which is where settings are stored and may be changed.

<p align="center">
  <img src="https://github.com/nanonestor/universalator/raw/images/fullserver3.JPG" />
</p>

Example server files after first launch (above).  Note settings file `settings-universalator.txt` now exists!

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