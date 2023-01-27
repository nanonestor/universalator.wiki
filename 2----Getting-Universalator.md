
***

[![Download Latest Version](https://github.com/nanonestor/universalator/blob/images/download-button3.png?raw=true)](https://github.com/nanonestor/universalator/archive/refs/heads/latest.zip)

Button downloads latest version inside a ZIP file.  
[(Go to Latest version code on Github)](https://github.com/nanonestor/universalator/tree/latest)

***

## System requirements

* **Windows versions 10 and newer is required** (currently).

## Setup

> Basically there is no setup required!  
>  
> The only thing _actually_ required (described below) will - if not detected - trigger the script to ask to automatically download and launch the installer for 7-zip. (Or you may go download install it yourself manually.)

***

`7-zip`

* The **ZIP program 7-zip** is used and **required** to be installed.  
It MUST be installed to the default location of -  **C:\Program Files\7-zip\\**


If you don't currently have 7-zip installed there are two options for getting it:

1. Allow the Universalator script to download and launch for you a copy of the Windows MSI installer for **7-zip**.  
_OR_
2. Install the Windows 64-bit version of 7-zip yourself by getting and using an installer from <https://www.7-zip.org/>.

![7zip screen](https://github.com/nanonestor/universalator/blob/images/7zip.JPG)

> (7-Zip is utilized instead of Windows installed unzip tools because it is significantly faster when doing multiple operations quickly - as this script does when scanning mod files.)

***

`Java`

* Java is handled automatically by the script file - it downloads and utilizes it's own copy.  It doesn't 'install' these obtained java files to your OS or change any settings - it simply unzips them to a folder inside the server folder, and then uses them to launch the server files!

***

## Getting the Universalator script file

Click the download button to get the latest version

[![Download Latest Version](https://github.com/nanonestor/universalator/blob/images/download-button3.png?raw=true)](https://github.com/nanonestor/universalator/archive/refs/heads/latest.zip)

_OR_

* **Navigate** to the Github code tab for the Universalator project - <https://github.com/nanonestor/universalator>

* Select the **branch** of files for the version you'd like to download (drop-down menu which by default is 'main'). Newest is always recommended.

* Click the green button labeled **(<> Code)**, then click **'Download ZIP'**.

* Unzip the contents and inside is the Universalator BAT file!  There is no installation of this file - it is a standalone script file which can be copied and pasted into any server files folder you would like to use.