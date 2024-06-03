# Quick Summary - Linux / MacOS

- If server folder does not yet exist, create a new one and place within it files from server pack or desired files / folder ('mods', 'configs', etc.).
- Download the Universalator zip file, then extract the *.sh extension script file from it.
- Place a copy of the *.sh script file into the server folder.
- From terminal set to the server folder as working directory > Run the script file **using bash**  
    - Use the chmod command to give the .sh script file permissions first (+x for execute, others as wanted)  

`user@name:~/stuff/my-mcserver$ **chmod +x Universalator-linux-<version>.sh**`  
`user@name:~/stuff/my-mcserver$ **bash Universalator-linux-<version>.sh**`  

***
 
- Install any missing dependency programs if prompted for.
- On first running, enter information prompted for server settings (they can be changed later).
- Use main menu to manage settings and then launch server!  Modloader and Java files will be downloaded and installed automatically.

***

![Example Settings](https://github.com/nanonestor/universalator/raw/images/univ-linux2.png)

***

## Notes

- The script does not require a graphical desktop environment and can be run from CLI environments - it prints text to terminal, not graphics!
- User must still:
    - Set OS firewall to allow the port to be used (default 25565) through.
    - Set port forwarding rule to allow traffic through network router - ( TCP protocol / port number / host computer or VM local IPv4 )