# "Sun24Y" DeskWorld  
![](https://docs.google.com/uc?export=download&id=0B5YtQ2Ka-H8XYmNncnpvZGFwSHc)  

A summary for how-to install a customized desktop environment.

Check your Sources.List file for the correct repositories.  
In my configuration, I'm using these lines:  
  
[bof]  
deb-src http://ftp.de.debian.org/debian/ jessie main contrib non-free 
deb http://security.debian.org/ jessie/updates main contrib non-free 
deb-src http://security.debian.org/ jessie/updates main contrib non-free 
deb http://ftp.de.debian.org/debian/ jessie-backports main contrib non-free 
deb-src http://ftp.de.debian.org/debian/ jessie-backports main contrib non-free 
deb http://ftp.de.debian.org/debian/ sid main contrib non-free 
deb-src http://ftp.de.debian.org/debian/ sid main contrib non-free 
  
Fetch GPG key:  
> wget https://www.dotdeb.org/dotdeb.gpg  
> sudo apt-key add dotdeb.gpg  
  
...add these lines to the /etc/apt/sources.list file:  
deb http://packages.dotdeb.org jessie all  
deb-src http://packages.dotdeb.org jessie all  
[eof]  
  
Make an update with APT:  
> sudo apt-get update  

Check your operation-system to be ready for compile some files when needed:  
> sudo apt-get install -f -y build-essentials  
  
Install following packages to get the desktop controller files for the basic setup:  
> sudo apt-get install -f -y gnome-core gnome-shell lightdm xorg x11-common lightdm-gtk-greeter  
  
Install the Gnome ColorChooser configuration tool. You'll need that for setup the theme-colors by entering RGBA values:  
> sudo apt-get install -f -y gnome-color-chooser  

Now you can load the GTK-theme-colors.file by starting the gnome-tool:
> gksudo gnome-color-chooser

