# Contributing to PellMon

## Getting set up
Start out by cloning the project. It's most convenient to run the code directly from the source directory without installing it, this requires some manual work first:

* `cd src`
* `cp pellmon.conf.in pellmon.conf`

Now edit the file pellmon.conf in your editor of choice

* Replace all '@…@' with the full path PellMon was cloned to eg.:
 	 `/home/pellmon/PellMon/src'`

PellMonSrv and PellMonWeb uses these entries to find the database and the logfile

## Starting and stopping
Both PellMonSrv and PellMonWeb can be run directly or in daemon mode, the config file either is in the current direcory or the -C parameter is used to point to it:

Starting the PellMon server as daemon, the config file in the current directory:

`./pellmonsrv.py start`

Stop with

`./pellmonsrv.py stop`

Starting PellMon server without running it as a daemon, config file somewhere else:

`./pellmonsrv.py -C /full/path/to/some/existing/configfile debug`

Starting the PellMon web server, config file in the current directory:

`./pellmonweb.py`

Stop with:

`kill $(cat /tmp/pellmonweb.pid)`

Starting the PellMon web server as a daemon:

`./pellmonweb -C /full/path/to/some/existing/configfile -D`

Pellmonweb can also run without the server running, but then the parameter view is missing.

## Faking the serial device

If the serial port does not exist or if it is commented away in pellmon.conf the server will just return 1234 on every read. 

## DBus stuff
Pellmoncli and pellmonweb uses dbus to communicate with the server. By default they use the dbus session bus. It is a private bus created when the user signs in to a graphical session, which allows use without setting up any permissions. When running as a system daemon the init script starts the server with -D SYSTEM to make it use the system wide bus instead. The system bus needs to have permissions set up for the pellmonsrv system user by copying initscripts/pellmon_dbus.conf to /etc/dbus-1/system.d. 

### Granting you user permission to the system dbus
* Copy `data/pellmon_dbus.conf.in` to `/etc/dbus-1/system.d/pellmon_dbus.conf` 
* Edit `/etc/dbus-1/system.d/pellmon_dbus.conf` and add your username
* Reload the dbus: `service dbus reload`

## Running PellMon headless
If you log in with ssh, then the dbus session bus won't be started automatically so you will have to use the system bus, or start the session bus yourself: in a terminal type (including the backticks):

``eval `dbus-launch --sh-syntax` ``

This will start a dbus session bus and export the environment variable that the clients uses to find it. 



