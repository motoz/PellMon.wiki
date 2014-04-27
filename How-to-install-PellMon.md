Install the all dependencies listed in the README file:
`sudo apt-get install rrdtool python-serial python-cherrypy3 python-dbus python-mako python-gobject python-simplejson python-dateutil autoconf`

The optional dependency `python-ws4py` enables live view of data in pellmonweb. Install with `sudo apt-get install python-ws4py`, or install from the python package index if it's not packaged by your distribution. For instance the current debian-wheezy based raspbian does not have it yet. 

Install pip, and use pip to install ws4py: 
<pre>sudo apt-get install python-pip
sudo pip install ws4py</pre>

Get the master version in a zip file, and unpack it:
<pre>wget https://github.com/motoz/PellMon/archive/master.zip
unzip master.zip
cd PellMon-master
</pre>
Then follow the **System Installation** section in the [README](https://github.com/motoz/PellMon/blob/master/README.md) file

And lastly, open the configuration file **/etc/pellmon/pellmon.conf** with any text editor, for instance nano, to configure PellMon:
`sudo nano /etc/pellmon/pellmon.conf`

Restart pellmonsrv `sudo service pellmonsrv restart` and/or pellmonweb `sudo service pellmonweb restart` to activate the new configuration, or simply reboot.