- The script does not require a graphical desktop environment and can be run from CLI environments - it prints text to terminal, not graphics!

# Quick Summary - Linux / MacOS

1. Make a folder and place your folder of `mods` and any others like `config`, `defaultconfigs`, `scripts`  inside.  
  **Or**, if using a server pack extract the `Zip` file for the server pack to the folder.  
2. Download the Universalator zip file, then extract the *.sh extension script file from it.  
  **Or use the direct download method as shown in specific Distro examples.**  
3. Open a terminal window with prompt in the same folder  
4. Run the script, first installing any required depedency packages (See Distro specific instructions below).

## OS Specific instructions below for installation:  

***

### Ubuntu Linux distro Example (Direct script download)

- From Terminal in `server folder`:

`curl -O https://raw.githubusercontent.com/nanonestor/universalator/latest-linux/Universalator-linux.sh`  
`sudo apt update`  
`sudo apt upgrade`  
`sudo apt install xmlstarlet jq dnsutils zip unzip`  
`chmod +rwx Universalator-linux.sh`  
`bash Universalator-linux.sh`   


***

### Arch Linux distro Example (Direct script download)

- From Terminal in `server folder`:

`curl -O https://raw.githubusercontent.com/nanonestor/universalator/latest-linux/Universalator-linux.sh`  
`sudo pacman -Sy`  
`sudo pacman -S xmlstarlet jq dnsutils zip unzip`  
`chmod +rwx Universalator-linux.sh`  
`bash Universalator-linux.sh`   


***

### Fedora Linux distro Example (Direct script download)

- From Terminal in `server folder`:

`curl -O https://raw.githubusercontent.com/nanonestor/universalator/latest-linux/Universalator-linux.sh`  
`sudo yum update`  
`sudo yum install xmlstarlet jq perl-Digest-SHA zip unzip`  
or this: `sudo dnf check-update`  
or this: `sudo dnf install xmlstarlet jq perl-Digest-SHA zip unzip`  
`chmod +rwx Universalator-linux.sh`  
`bash Universalator-linux.sh`  

***

### MacOS (OSX) - Example (Direct script download)

- From Terminal in `server folder`:

`curl -O https://raw.githubusercontent.com/nanonestor/universalator/latest-linux/Universalator-linux.sh`   
`brew install xmlstarlet jq dnsutils zip unzip`  
`chmod +rwx Universalator-linux.sh`  
`bash Universalator-linux.sh`  

***

- Use main menu to manage settings and then launch server!  
  Modloader (Forge/Neoforge/Fabric) and Java files will be downloaded and installed automatically when launching.
- From now on you may start the script again by doing simply:  
  `bash Universalator-linux.sh`  

***

![Example Settings](https://github.com/nanonestor/universalator/raw/images/univ-linux2.png)

***

## Note - you must still:  

1. **Set OS firewall** - to allow the port to be used (default 25565) through.  
    - The command below works using the `ufw` package ('Uncomplicated Firewall') to set the OS firewall to allow programs to send/recieve the 25565 port number.  
```
sudo ufw allow 25565
```  
2. **Set port forwarding rule** - to allow traffic through network router - ( TCP protocol / port number / host computer or VM local IPv4 )  
    - Log into your network router and set a port forwarding rule - entering your local ipv4 address, port number(s) to be used, and TCP.  If using a voicechat mod - add additional rules for whichever ports are used (usually 24454 UDP)