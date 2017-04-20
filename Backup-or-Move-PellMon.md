To keep all history and settings after reinstalling from a backup or otherwise moving to another computer these files have to be copied from the original installation.

## PellMon 0.6.1 and newer installed from the debian package

RRD database:
    
    /var/lib/pellmon/rrd.db

or if you are using a ramdisk:

    /var/lib/pellmon/nvrrd.db

Plugin settings:

    /var/lib/pellmon/pellmon_settings.db

Event log:

    /var/log/pellmonsrv/pellmon.log

Configuration files:

    /etc/pellmon/pellmon.conf
    + all *.conf files in all subdirectories of /etc/pellmon

In a default installation these are:

    /etc/pellmon/pellmon.conf
    /etc/pellmon/conf.d/email.conf
    /etc/pellmon/conf.d/enabled_plugins.conf
    /etc/pellmon/conf.d/database.conf
    /etc/pellmon/conf.d/webinterface.conf
    /etc/pellmon/conf.d/plugins/customalarms.conf
    /etc/pellmon/conf.d/plugins/pelletcalc.conf
    /etc/pellmon/conf.d/plugins/raspberrygpio.conf
    /etc/pellmon/conf.d/plugins/calculate.conf
    /etc/pellmon/conf.d/plugins/scottecom.conf
    /etc/pellmon/conf.d/plugins/testplugin.conf
    /etc/pellmon/conf.d/plugins/onewire.conf
    /etc/pellmon/conf.d/plugins/owfs.conf

## Older version installed from source

RRD database:

    /usr/local/var/lib/pellmon/rrd.db

or if you are using a ramdisk:

    /usr/local/var/lib/pellmon/nvrrd.db

Plugin settings, one file for each plugin:

    /usr/local/lib/Pellmonsrv/plugins/<plugin-name>/values.conf

Event log:

    /usr/local/var/log/pellmonsrv/pellmon.log

Configuration files (in default install, your config files could be different)

    /etc/pellmon/pellmon.conf 
    + all .conf files in all subdirectories of /etc/pellmon if they exist
