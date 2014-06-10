# 1. Get the dependencies
Install the all dependencies listed in the README file:
`sudo apt-get install rrdtool python-serial python-cherrypy3 python-dbus python-mako python-gobject python-simplejson python-dateutil autoconf`

## Optional dependency:
`python-ws4py` enables live view of data in pellmonweb. Install with `sudo apt-get install python-ws4py`, or install from the python package index if it's not packaged by your distribution. For instance the current debian-wheezy based raspbian does not have it yet. PellMon will still work if you skip this. 
### Install pip, and use pip to install ws4py:
<pre>sudo apt-get install python-pip
sudo pip install ws4py
</pre>

# 2. Get PellMon
Get the master version in a zip file, and unpack it:
<pre>wget https://github.com/motoz/PellMon/archive/master.zip
unzip master.zip
cd PellMon-master
</pre>
Then follow the **System Installation** section in the [README](https://github.com/motoz/PellMon/blob/master/README.md) file

# 3. Configuration
Open the configuration file **/etc/pellmon/pellmon.conf** with any text editor, for instance nano, to configure PellMon:
`sudo nano /etc/pellmon/pellmon.conf`
The configuration file contains lots of comments and examples. The default configuration works as is for NBE pellet burners with a USB to serial adapter, so you might not have to change anything. 

# 4. Restart
Restart pellmonsrv `sudo service pellmonsrv restart` and/or pellmonweb `sudo service pellmonweb restart` to activate the new configuration, or simply reboot.

# 5. Finished
Open the PellMon webinterface by visiting http://localhost:8081 in your browser. The port number can be changed in the configuration file if 8081 is unsuitable. 