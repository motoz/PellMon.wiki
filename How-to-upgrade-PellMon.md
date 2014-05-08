### The safe way to upgrade a system installation of PellMon goes like this:

**1.** Take a copy of the settings file /etc/pellmon/pellmon.conf

**2.** Remove the old installation by executing `sudo make uninstall` from the old source checkout. 

**3.** Download and unzip the new version (or `git pull origin master` if you have cloned the repository)

**4.** Check that you have all listed dependencies installed, there might be additions. 

**5.** Follow the **System Installation** section in the [README](https://github.com/motoz/PellMon
/blob/master/README.md) file

**6.** Open the new configuration file  /etc/pellmon/pellmon.conf and compare it to the saved copy of your configuration. Sometimes quite a lot happens in the configuration file, so it's best to use the new one and transfer your configurations to the new one from the copy, but when there are no new additions you can just move your copy back in place.

Step **2** can most often safely be skipped, it's just to make sure that when an installed file has been renamed/moved/deleted the old one won't be left on the system. 

**Step 1 is really important**, because the new installation will overwrite the old configuration and you don't want to lose that. 

The database and log file won't be touched by a new installation (or removed by uninstall)