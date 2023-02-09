> To allow clients from outside your current home router network to connect to your server -  you must set up port forwarding.  
>
> As the name sounds - port forwarding means setting up your network router to forward the port connection a server is set to use   
>   (from your computer through the network router).
>
* Below are options to set up port forwarding.

***

1. **Use the UPnP port forwarding feature that the Universalator script can enable.**

    Using the in-program menu, you can check your network to see if you have a router with UPnP functions.

***

2. **Access your network router's configuration settings and enter a port forwarding entry/rule.**

    `Because different routers have different setup windows or use proprietary apps to configure - there is no specific guide with pictures that can be given how to log in or navigate the settings screen.`

- The **default** Minecraft **port** is **25565**.  Enter this unless you are setting up a custom port in the server.properties file.

- The IP to be entered as forwarded in the router settings is the host computer's **local IPv4 address**.  To find it open a Command prompt (CMD) and enter `ipconfig`.  

- Select forwarding for `TCP`.

-If you believe you've entered everything correctly go to the website [http://www.canyouseeme.org](https://www.canyouseeme.org/), enter the port you have just forwarded in the port box on the website, and click 'check port'.  

-If it fails too see the port then try restarting your router and computer and try checking again.

***

<ins>**[Note - The IP which users _outside_ the network will use to connect to the server will depend on their location as described here.](https://github.com/nanonestor/universalator/wiki/3-Running-Server-Files#:~:text=The%20IP%20address%20to%20be%20used%20does%20depend%20on%20the%20location%20of%20the%20client%20wanting%20to%20connect%3A)**</ins>

***