Install the all dependencies listed in the README file:
`sudo apt-get install rrdtool python-serial python-cherrypy3 python-dbus python-mako python-gobject python-simplejson python-dateutil autoconf`

Get the master version in a zip file, and unpack it:
<pre>wget https://github.com/motoz/PellMon/archive/master.zip
unzip master.zip
cd PellMon-master
</pre>
Then follow the **System Installation** section in the [README](https://github.com/motoz/PellMon/blob/master/README.md) file

And lastly, open the configuration file **/etc/pellmon/pellmon.conf** with any text editor, for instance nano, to configure PellMon:
`sudo nano /etc/pellmon/pellmon.conf`

Restart pellmonsrv `sudo service pellmonsrv restart` and/or pellmonweb `sudo service pellmonweb restart` to activate the new configuration, or simply reboot.