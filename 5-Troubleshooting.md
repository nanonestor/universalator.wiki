***

Still having trouble even after reading the below troubleshooting and trying solutions?
Join the Discord home for the project here for support:

[![Download Latest Version](https://github.com/nanonestor/universalator/raw/images/discord-logo.jpg)](https://discord.gg/SZqE9qxh3E)

***

# Troubleshooting

***

## CMD / Command Prompt not working correctly

You see the message in the image below:

![CMD broken](https://github.com/nanonestor/universalator/raw/images/warning.JPG)

This message means the script detected that basic command functions for your Windows CMD are not functioning correctly.  Either Windows is not configured correctly or some program has broken it's function.  

**Two repair solutions are recommended:**

* Use Windows System File Checker tool (SFC) <ins>[as described here by Microsoft.](https://support.microsoft.com/en-us/topic/use-the-system-file-checker-tool-to-repair-missing-or-corrupted-system-files-79aa86cb-ca52-166a-92a3-966e85d4094e)</ins>  

    - Open a Windows **command prompt** (press the Windows key or click Windows search, and then search '**cmd**'.  
    - Click the option to '**run as administrator**' _OR_ right click the option and click 'run as administrator'.  
    - First **enter** the command:  
`DISM.exe /Online /Cleanup-image /Restorehealth`  
**Wait** for the tool to finish.  
    - Next **enter** the command:  
`SFC /scannow`  
**Wait** for the tool to finish.
    - It's recommended to **restart your computer** to let any system updates / changes take effect.
    - Try running the `Universalator.bat` file again.

* Manually add the Windows commands location to your system PATH environmental variable.  
    [As described here](https://www.minitool.com/data-recovery/fix-command-prompt-not-working.html#:~:text=Free%20Download-,Fix%203.%20Modify%20PATH%20Environment%20Variables%20Settings,-Some%20people%20have)

    - Windows search the word 'environ' and click on '**Edit the system environment variables**'.
    - In this window click  the '**Envornment variables**' button.
    - Click/select the variable named **Path** (or PATH) and then click the **Edit** button below.
    - Click the **new** button and enter the location:
`C:\Windows\SysWow64\`  
    - Click 'OK' on the windows for this 'edit' window, 'OK' for the 'Environment Variables' window, and 'OK' for the 'System Properties' window.  You must click OK on all 3 of these windows or else changes will not apply!
    - Restart your computer.
    - Try running the `Universalator.bat` file again.

***

## No Window opens when trying to run the Universalator.bat script file.

First - Check to see if command windows will open at all for you by searching windows for CMD and clicking to open item 'Command Prompt'.

* Try the same repair procedures as troubleshooting for **CMD / Command Prompt not working correctly** except:

    * If attempting the **System File Checker tool (SFC)** repair procedure:  
**Instead** of opening a CMD / Command window,  try and open a **powershell** window to enter the same commannds.  
Windows search the word 'powershell', right click the Powershell item, and select 'run as adminstrator'.

* If the repair procedures mentioned above fail - it's possible you have a CMD hook keeping your command prompt from working correctly.  Options:
    - Visit the Universalator home discord for support. **(link above)**  
    - Seek additional tools to remedy it.  
    - Reinstall Windows.  