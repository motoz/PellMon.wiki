# Contributing to PellMon

## Getting set up
Start out by cloning the project and then:

* `cd src`
* `cp pellmon.conf.in pellmon.conf`

Now edit pellmon.conf file in your editor of choice

* Replace all '@…@' with the path PellMon was cloned to eg.:
 	 `/home/pellmon/PellMon/src'`
* Edit the _database_ and _logfile_ properties to point to a location that is writable by the current user. eg:

	`database = rrd.db`
	
	`logfile=pellmon.log`

	to put them in the current directory

## Starting and stopping
Both PellMonSrv and PellMonWeb needs to be started.

Starting the PellMon server as daemon:

`./pellmonsrv start|debug`

Starting PellMon without running it as a daemon:

`./pellmonsrv -C /path/to/some/existing/configfile`

Starting the PellMon web server:

`./pellmonweb`

Starting the PellMon web server as a daemon:

`./pellmonweb -D`

Pellmonweb can also run without the server running but then the parameter view is missing.

## Faking the serial device

If the serial port does not exist or if it is commented away in pellmon.conf the server will just return 1234 on every read. By default it uses the dbus session bus (a private bus for the logged in user) so there is no need to copy anything to /etc/dbus. When running as a system daemon the init script starts the server with -D SYSTEM to make it use the system bus instead, which needs to have privileges setup in /etc/dbus-1/system.d

Note that this makes it possible to testrun on the same hardware that a real system installation is running, by changing the port number used by the web server.

### Granting you user permission to the system dbus
* Copy `data/pellmon_dbus.conf.in` to `/etc/dbus-1/system.d/pellmon_dbus.conf` 
* Edit `/etc/dbus-1/system.d/pellmon_dbus.conf` and add your username
* Reload the dbus: `service dbus reload`

## Running PellMon headless
Starting PellMon on a headless box (via SSH) requires one more step before starting any of the servers. In a terminal type (including the backticks):

``eval `dbus-launch --sh-syntax` ``



