You can install PellMon in two ways, the easy and recommended way is to install the debian package (.deb file), but you can also install using the source code.

# Install the deb package
The `gdebi` program can install all dependencies automatically so it is the recommended way to install the package. If the `gdebi` command is missing you can install it with:

    sudo apt-get install gdebi-core

You can download the .deb file from the releases page https://github.com/motoz/PellMon/releases/latest with your browser, or in the terminal using this command (check that the link matches the release you want to download, the example is for release 0.6.1):

    wget https://github.com/motoz/PellMon/releases/download/v0.6.1/pellmon_0.6.1-1_all.deb

Install the .deb file, for instance the 0.6.1 release:

    sudo gdebi pellmon_0.6.1-1_all.deb

The optional dependency `ws4py` is not automatically installed, use the same method as described below in the *Install from source* section to install it. The same goes for `pyownet` if you are going to use the *owfs* plugin.

PellMon is now installed, don't forget to check out the *Configuration* section below

# Install from source

## 1. Get the dependencies
Install the all dependencies listed in the README file:
    
    sudo apt-get install rrdtool python-serial python-cherrypy3 python-dbus python-mako python-gobject python-simplejson python-dateutil autoconf

### Optional dependency ws4py:
Ws4py (web sockets for python) enables live updating of the system image, event log and parameter view in the PellMon webinterface. Ws4py is a relatively new library so it is not directly available in every distribution, for instance the older debian-wheezy based raspbian does not have include it (the current debian-jessie based raspbian has it). If that is the case it can be installed from the python package index instead, by using the 'pip' utility.
#### Alternative 1: Install ws4py from the distribution package python-ws4py:

    sudo apt-get install python-ws4py

#### Alternative 2: Install pip, and use pip to install ws4py from the python package index:

    sudo apt-get install python-pip
    sudo pip install ws4py

#### Alternative 3: Don't install ws4py
PellMon will still work (but you have to do a browser refresh to see updated values in the parameter view and in the event log)

### Plugin dependencies
If you will be using the OWFS plugin you need the `pyownet` python module. It is not yet packaged in debian so  you will have to get it from the python package index with pip:

    sudo apt-get install python-pip
    sudo pip install pyownet

## 2. Get PellMon
Get the master version in a zip file, and unpack it:

    wget https://github.com/motoz/PellMon/archive/master.zip
    unzip master.zip
    cd PellMon-master

Note that the wget command will not overwrite any file that you already have preset. If you already have a file called 'master.zip' and try to download it again (as when you upgrade for instance) the new version will be called master.zip.1, or if that also exists master.zip.2 and so on. Make sure you unzip the correct file.

Then follow the **System Installation** section in the [README](https://github.com/motoz/PellMon/blob/master/README.md) file

# Configuration
The configuration consists of several files:

    /etc/pellmon/pellmon.conf
    /etc/pellmon/conf.d/enabled_plugins
    /etc/pellmon/conf.d/database.conf
    /etc/pellmon/conf.d/webinterface.conf
    /etc/pellmon/conf.d/email.conf
    /etc/pellmon/conf.d/plugins/<plugin_name>.conf

Open the configuration files with any text editor, for instance nano, to configure PellMon:

    sudo nano /etc/pellmon/pellmon.conf/database.conf
    sudo nano /etc/pellmon/pellmon.conf/enabled_plugins.conf
    sudo nano /etc/pellmon/pellmon.conf/plugins/scottecom.conf

or use the included configuration tool pellmonconf to edit the files in a webbrowser:

    sudo pellmonconf 
Open http://yourip:8083 with your web browser to view the configuration tool, quit with CTRL-C.

The configuration files contains lots of comments and examples. The default configuration works as is for NBE pellet burners with a USB to serial adapter, so you might not have to change anything. 

# 4. Restart
Restart pellmonsrv `sudo service pellmonsrv restart` and pellmonweb `sudo service pellmonweb restart` to activate the new configuration, or simply reboot.

# 5. Finished
Open the PellMon webinterface by visiting http://localhost:8081 or http://yourip:8081 in your browser. The port number can be changed in the configuration file `webinterface.conf` if 8081 is unsuitable.

# Then what?
Check out the PellMon [wiki](https://github.com/motoz/PellMon/wiki) for tips and tricks. If you for instance run PellMon on a raspberry pi it's a good idea to setup a [ramdisk](https://github.com/motoz/PellMon/wiki/How-to-set-up-ramdisk-for-the-rrd-database-on-a-Rasperry-Pi) for the database do avoid wearing out the memory card. 