# Welcome to the gettorbrowser wiki!

### ## How To Install Tor Browser In Kali Linux Using Apt
Open a terminal window
Run :+1: 
***
apt-get update
***
than:
Run 
***
apt-get install tor torbrowser-launcher
***
and create user for TOR
***
$ uname –a
$ lsb_release –a
$ useradd -m toruser
$ passwd toor
$ usermod -a -G sudo toruser
$ chsh -s /bin/bash toruser
$ groups
$ sudo su –
$ ls /home
$ su toruser
***

Now you’ll have a new Tor Browser application in the Applications menu under Usual Applications and Internet. 
This shortcut will only work if you’re not running as the root user. See the instructions below if you’re running Kali as root.

### How To Install Tor Browser In Kali Linux Manually

Download the Tor Bundle from here: [Tor Bundle Download](https://www.torproject.org/download/download.html.en)
Download a package called torbrowser-launcher which can be found here: [tor browser launcher](https://github.com/micahflee/torbrowser-launcher.git)

Download the architecture-appropriate file above, save it somewhere, then run the tar command to extract the package from the download directory: "tar -xvf tor*" (do it without quotea)

This command assumes this is the only file in the directory that starts with “tor”.

To run the Tor Browser Bundle, execute the start-tor-browser script from the directory you j
ust extracted: ./start-tor-browser.desktop

This will launch Vidalia and once that connects to Tor, it will launch Firefox.

### # How To Run Tor While Logged In As Root

If you’re running Kali Linux as root, you might get an error saying you can’t run Tor as root. Some website will tell you to edit the launcher script, but that is not the recommended method. Instead, follow the instructions below to add a new non-root user.

You can create a new user and configure Tor to run as that user even though you’re logged in as root. To do so, run these commands from Terminal:

***

adduser --home /home/oneplus oneplus (or whatever username you want to use)

***

You’ll be prompted to create a password, but you don’t really need to save it unless you want to actually login as this user. Fill in the other prompts as needed.
You’ll need to run : 

***
$ xhost si:localuser:toruser

***
from Terminal to get the new user listed in xhost.

To run Tor as the new user, use this command from Terminal: 

***
$ sudo -u oneplus -H torbrowser-launcher

***

You can also edit the Applications menu shortcut, but it’ll require another app to get installed:

***
$ sudo apt-get install alacarte from Terminal
***
Run alacarte from Terminal after the app is installed

Browse through your Applications menu under Usual Applications > Internet and find Tor Browser and click Properties
Edit the command box and change it to > sudo -u oneplus -H torbrowser-launcher %u> 
**Click OK and Close**

