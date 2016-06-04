# "Sun24Y" DeskWorld  
![](https://docs.google.com/uc?export=download&id=0B5YtQ2Ka-H8XYmNncnpvZGFwSHc)  
  
<iframe src="https://www.facebook.com/plugins/post.php?href=https%3A%2F%2Fwww.facebook.com%2FLoopshape%2Fposts%2F908304355963919&width=500" width="500" height="784" style="border:none;overflow:hidden" scrolling="no" frameborder="0" allowTransparency="true"></iframe>
  
**A summary for how-to install a customized desktop environment.**  
**Check your Sources.List file for the correct repositories.**  
**In my configuration, I'm using these lines:**  
#  
------------------------------------------------------------------------------------------------
#  
`deb-src http://ftp.de.debian.org/debian/ jessie main contrib non-free `  
`deb http://security.debian.org/ jessie/updates main contrib non-free `  
`deb-src http://security.debian.org/ jessie/updates main contrib non-free `  
`deb http://ftp.de.debian.org/debian/ jessie-backports main contrib non-free `  
`deb-src http://ftp.de.debian.org/debian/ jessie-backports main contrib non-free `  
`deb http://ftp.de.debian.org/debian/ sid main contrib non-free `  
`deb-src http://ftp.de.debian.org/debian/ sid main contrib non-free `  
`deb http://packages.dotdeb.org jessie all  `  
`deb-src http://packages.dotdeb.org jessie all`    
  
**...add these lines to the /etc/apt/sources.list file, then you can update with an advanced repository-range to get more software for installations:**  
#  
------------------------------------------------------------------------------------------------  
#  
**Fetch GPG key for dotdeb.org repos:**  
```sh
> wget https://www.dotdeb.org/dotdeb.gpg  
> sudo apt-key add dotdeb.gpg
```
#  
------------------------------------------------------------------------------------------------  
#  
  
**Make an update with APT !!!:**  
```sh
> sudo apt-get update  
```
#  
**Ensure you have the standard CLI utilities installed:**  
```sh
> sudo apt-get install --reinstall -f -y sudo nano wget curl htop git-core aptitude  
```
#  
**Check your operation-system to be ready for compile some files when needed:**  
```sh
> sudo apt-get install -f -y linux-image-$(uname -r) linux-header-$(uname -r) build-essentials php5-dev
```
#  
------------------------------------------------------------------------------------------------  
#  
**Install following packages to get the desktop controller files for the basic setup:**  
```sh
> sudo apt-get install -f -y gnome-core gnome-shell lightdm xorg x11-common lightdm-gtk-greeter
```
#  
------------------------------------------------------------------------------------------------  
#  
**Install the Gnome ColorChooser configuration tool. You'll need that for setup the theme-colors by entering RGBA values:**  
```sh
> sudo apt-get install -f -y gnome-color-chooser  
```
#  
**Now you can load the GTK-theme-colors.file by starting the gnome-tool:**  
```sh
> gksudo gnome-color-chooser  
```
#  
**Change the settings conform your desired appearance of the theme-colors and export it with another filename to your new file destination.**  
#  
------------------------------------------------------------------------------------------------  
#  
**The theme contains the settings for a 3D desktop-cube, which could be rotated 360°degrees around the viewport with enhanced light-effects in different colors and a wide range of rich contrasts and color settings. This was a dedicated task to prevent a boring "theme-color-feeling" over the time with these fresh and deep-minded RGBA-gradients.**  
#  
**Install Compiz (with the needed repository within your sources.list-files). It controls the mainframe(s) and GPU-tasks:**  
```sh
> sudo apt-get install -f -y compiz emerald fusion-icon    
```
#  
**Visit Compiz website, when apt-get did not resolve last command:**  
http://compiz-debian.tuxfamily.org/  
#  
**Please follow the instructions on their website. After that, you can open a panel with advanced settings for the desktop, realized by different small script-packages to extend the possibilities of GPU-tasks.**  
#  
------------------------------------------------------------------------------------------------   
#  
**After a successful installation of all components, you're now a proud owner of a running Compiz+Emerald instance for more fun while working with the desktop as usual.**  
#  
------------------------------------------------------------------------------------------------   
#  
\#linux \#debian \#desktop \#environment \#custom \#settings \#configuration \#prepared \#file