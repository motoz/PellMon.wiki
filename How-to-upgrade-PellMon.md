### The safe way to upgrade a system installation of PellMon goes like this:

**1.** Make a backup copy of the configuration files in /etc/pellmon/

    mkdir -p pellmon_conf_backup
    cp -r /etc/pellmon/ pellmon_conf_backup/

**2.** Stop the daemons `sudo service pellmonweb stop` `sudo service pellmonsrv stop`

**3.** Remove the old installation by executing `sudo make uninstall` from the old source directory. 

**4.** Download and unzip the new version (or `git pull origin master` if you have cloned the repository)

**5.** Check that you have all dependencies listed in the [README](https://github.com/motoz/PellMon/blob/master/README.md) file installed, there might be additions. 

**6.** Follow the **System Installation** section in the [README](https://github.com/motoz/PellMon/blob/master/README.md) file

**7.** Open the new configuration files in /etc/pellmon/ and compare them to the saved copy of your configuration. Sometimes quite a lot happens in the configuration file, then it's best to use the new one and transfer your configurations from the backup copy, but when there are no new additions you can just move your copy back in place. In general PellMon should work with your old configuration file without changing it, but there might be new features described in the new configuration file. 

You can move back the old configuration (overwriting the new default configuration) from your backup made in step 1 with:

    sudo cp -r pellmon_conf_backup/pellmon/ /etc/

Step **3** can most often safely be skipped, it's just to make sure that when an installed file has been renamed/moved/deleted the old one won't be left on the system. 

**Step 1 is really important**, because the new installation will overwrite the old configuration and you don't want to lose that. 

The database and event log file won't be touched by a new installation (or removed by uninstall)