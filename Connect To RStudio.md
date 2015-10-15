# Using RStudio on SDAL

## If you have set up your computer as specified here: [[CMP:MAC|Mac Setup]], just open a terminal and type
    rs

## If not, you can still connect by following these procedures

**Using RStudio involves two steps:** 
  - setting up an "ssh tunnel" to sdal (mapping a local port on your computer to a local port on the server), and
  - running a web-browser pointed at the local port you have just set up.

**Mac/Linux**
  - Set up tunnel: Open Terminal and enter the following command (enter password when prompted):

```
    ssh -L 8787:localhost:8787 <userpid>@sdal.fivehokies.com
```
  - Browse: Open a web browser and enter the following url:

```
    http://localhost:8787
```
  - You should now be presented with the RStudio login page (use the same credentials again).
  - You should now be presented with RStudio. Weee!

**Windows**
  - To set up the ssh tunnel on a PC you can use PuTTY. Download putty.exe for Windows from here:

```
    http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html
```
  - Once installed, open PuTTY.
  - Under "Host Name" you'll enter "yourUserName@sdal.fivehokies.com", port should already be 22.  
![putty_hostname.png](images/putty_hostname.png)
{{:data:putty_hostname.png?200|}}
  - Now, on the left PuTTY menu, go to Connection -> SSH -> Tunnels.
  - Once there you will enter "8787" into "Source port", and "localhost:8787" into "Destination".
  - Then click the Add button.  
{{:data:putty_ssh1.png?200|}} {{:data:putty_ssh2.png?200|}}
  - Now click the Open button at the bottom.
  - A window should open asking for the password for yourUserName@sdal.fivehokies.com.
  - Enter you password and hit return.
  - The prompt should now indicate that you are logged in to sdal.
    
  - Assuming success, go ahead and launch your web browser of choice and point it at http://localhost:8787
  - You should now be presented with the RStudio login page (use the same credentials again).
  - You should now be presented with RStudio. Weee!
