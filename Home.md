# Universalator - A modded Minecraft Server installer/launcher script file

The **Universalator** is a script file which can be used to **install** and **launch** modded Minecraft server files on PCs.  

![Example Settings](https://github.com/nanonestor/universalator/raw/images/univ-menu3.png)

* Use it to create custom servers on your PC!

* Use it to launch existing published server packs on your PC!

* Include it in server packs to be published for others - as a server files install/launch solution!

***

_**- Modloaders now supported- Forge / Neoforge / Fabric / Quilt / Vanilla**_

## Downloading

**Windows - Latest version - 2.58**  

[![Download Latest Version](https://github.com/nanonestor/universalator/blob/images/dl-win.jpg?raw=true)](https://github.com/nanonestor/universalator/archive/refs/heads/latest.zip)  
[(**Direct download** - Right click and 'save link as' to direct download script to folder of your choosing)](https://raw.githubusercontent.com/nanonestor/universalator/latest/Universalator-2.58.bat)  

[(Go to Latest version code on Github)](https://github.com/nanonestor/universalator/blob/latest/Universalator-2.58.bat)  

**Linux & MacOS - Latest version**

[![Download Latest Version](https://github.com/nanonestor/universalator/blob/images/dl-linux.jpg?raw=true)](https://github.com/nanonestor/universalator/archive/refs/heads/latest-linux.zip)  [![Download Latest Version](https://github.com/nanonestor/universalator/blob/images/dl-macos.jpg?raw=true)](https://github.com/nanonestor/universalator/archive/refs/heads/latest-linux.zip)  
[(Go to Latest version code on Github)](https://github.com/nanonestor/universalator/tree/latest-linux)

***

Support can be found at the Discord home for the project:

[![Download Latest Version](https://github.com/nanonestor/universalator/raw/images/discord-logo.jpg)](https://discord.gg/Gm8Yr8T7tz)

***

## Using ( Windows )

   - ## [Windows Basics Walkthrough (link)](https://github.com/nanonestor/universalator/wiki/2-Using-%E2%80%90-Windows)

> [!TIP] 
> If you are new to manually handling files, read the Basics Wiki linked above 

*** 

## Overview (See example photo below)

- Extract the BAT file from the downloaded ZIP file.  
- Copy the BAT file to the location of your server folder - **see example photo below**.  
- Run the BAT file now occupying the server folder - **see example photo below**.
    - Enter your settings. 
    - Once at main menu enter `L for Launch`, or enter any other `listed command`

> [!WARNING]  
> DO NOT have your server folder on Windows desktop or inside a Windows system folder (Downloads / Documents).  
> The script WILL NOT let you use itself there because of possible file accesss permission issues, and/or potential use as cloud storage.  
 
<p align="left">
  <img src="https://github.com/nanonestor/universalator/raw/images/fancyserver1.JPG" />
</p>

***

## Using ( Linux / MacOS )

   - ### [Linux / MacOS instructions](https://github.com/nanonestor/universalator/wiki/3-Using-%E2%80%90-Linux-&-MacOS)

***

## Networking  

- **YOU DO NOT HAVE TO DO THIS NORMALLY - only if using special UDP port forwarding with the UPNP feature.  Usually for voice chat mods.**

- If you are using the option to **port forward using UDP** - you should set a firewall rule to your windows to allow that.  
One way to manage firewall rules with Windows is shown below: 

***

### Adding firewall rules:  

- **Open a windows 'powershell' window in admininstrator mode** (you can windows search to find)  
- Enter the following format of line to add a firewall rule to your OS  

You can change the Displayname and Port number to what you wish to use.  

``` 
New-NetFirewallRule -DisplayName "Myname" -Direction Inbound -Protocol UDP -LocalPort 24454 -Action Allow 
```  

You could also add new TCP firewall rules for the TCP Protocol.  

``` 
New-NetFirewallRule -DisplayName "Myname" -Direction Inbound -Protocol TCP -LocalPort 25565 -Action Allow 
```  

***

### Removing firewall rules:  
**Be careful doing this - do not enter `Remove-NetFirewallRule` with nothing after - that will remove all firewall rules!**  

This method removes all firewall rules with the name "Myname"  

If you have forgotten the exact name of your rule(s) - see getting '**Information**' below.  
```
Remove-NetFirewallRule -DisplayName "Myname"
```

***

### Information for firewall rules:

This method displays all information for all firewall rules using port 24454

```
(Get-NetFirewallPortFilter | Where-Object { $_.LocalPort -eq 24454 } | Get-NetFirewallRule)
```

This method displays only the DisplayNames of any firewall rules using port 24454

```
(Get-NetFirewallPortFilter | Where-Object { $_.LocalPort -eq 24454 } | Get-NetFirewallRule).DisplayName
```

***

# Functions the Universalator can perform:  

* <ins>**Installs** server files</ins> - for any published version of Forge / Neoforge / Fabric / Quilt / Vanilla!

* <ins>**Launches** server files.  Can be used to run any server pack!

* <ins>**Java automatically used**</ins> from [Adoptium](https://adoptium.net/) - a free and open source publisher of Java.  

* <ins>**Scans mod files** (optional) </ins> for mods which are **required client side only** - can then move these out which _might_ prevent server from launching successfully.  

* <ins>**Supports Port Forwarding using UPnP** (optional) </ins> - If network router being used has support for UPnP, port forwarding can be handled by this rather than manual setup in router settings!  

* <ins> **Detects problems** with:
    * Operating system setup
    * Folder location issues
    * Various server file settings - such as bad settings in server.properties
    * Other programs keeping desired port open
    * Scans crash logs for various possible crash reasons

***

 **For instructions of use and other items, please navigate to various Wiki pages on the right hand menu!**

***

# Support

Support can be found at the Discord home for the project:

[![Download Latest Version](https://github.com/nanonestor/universalator/raw/images/discord-logo.jpg)](https://discord.gg/Gm8Yr8T7tz)


***
