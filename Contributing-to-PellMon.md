# Contributing to PellMon

## Getting set up
Start out by cloning the project, and switch to the `develop` branch

    git clone https://github.com/motoz/PellMon.git
    cd PellMon
    git checkout develop

Pull requests are accepted only against the develop branch!

To be able to rapidly test modifications it's most convenient to run the code directly from the source directory without installing it. The autotools based build system creates some files from their corresponding template files (files with a .in extension) when building the project, mostly to set up path info in the configuration files. This means that some files are missing without first running the ./configure and make steps. The normal ./configure step creates the configuration files in a way that they will need some manual modification to be able to run the code without installing it.

Starting from version 0.7.0~beta1 the configure script has an option to set up everything to run directly from source with no further manual modification needed:

    ./autogen.sh
    ./configure --enable-debug
    make

This creates a `src/pellmon.conf` configuration file, and a copy of the rest of the configuration files `src/conf.d/` in `src/conf.d.dev/`. The `conf.d.dev/` directory is ignored by git and can be freely modified to suit the development workflow with no risk of accidentally committing the development configuration. `src/dev_var/` is also created to hold the database and logfile normally placed in `/var/` or `/usr.local/var/`

## Running the code
Both `pellmonsrv` and `pellmonweb` can be run directly or in daemon mode:

Start the server as daemon:

    cd src
    ./pellmonsrv start

Stop with

    ./pellmonsrv stop

Start the server in foreground to see debug prints:

    ./pellmonsrv debug

Start the web server-client in foreground to see debug prints:

    ./pellmonweb


Start the web server-client as a daemon:

    ./pellmonweb -D

Stop with:

    kill $(cat /tmp/pellmonweb.pid)

Start the command line client in interactive mode (use tab completion to find out what to do, eg. get, set, list...):
    
    ./pellmoncli -i

## DBUS stuff
Pellmoncli and pellmonweb uses DBUS to communicate with the server. By default they use the dbus session bus. It is a private bus created when the user signs in to a graphical session, which allows use without setting up any permissions. If you log in to a graphical desktop of any modern linux, you already have a DBUS session bus running so it just works.

When running as a system daemon the init script starts the server with -D SYSTEM to make it use the system wide bus instead. The system bus needs to have permissions set up for the pellmonsrv system user by copying initscripts/pellmon_dbus.conf to /etc/dbus-1/system.d. 

If you develop on another computer using ssh, you won't have a dbus session bus already set up when you log in. To fix this you can either start a session bus, or use the system bus instead.

### Granting your user name permission to use the system dbus
* Copy `data/pellmon_dbus.conf.in` to `/etc/dbus-1/system.d/pellmon_dbus.conf` 
* Edit `/etc/dbus-1/system.d/pellmon_dbus.conf` and add your username
* Reload the dbus: `service dbus reload`

### Start a session bus
    eval `dbus-launch --sh-syntax`

This will start a dbus session bus and export the environment variable that the clients uses to find it. Now you can start pellmonsrv in daemon mode and then run pellmonweb and it will talk to pellmonsrv using the session bus just created. If you however want to run both pellmonsrv and pellmonweb in the foreground, you need two terminals sharing the same session bus. If you just start another ssh session and do the same thing you will have two different session buses running which obviously won't work. One way to handle this is to use a terminal multiplexer, eg. screen or tmux, to run the two programs in the same ssh session where the session bus is created. This is quite a convenient solution, but requires installing (and learning) a terminal multiplexer.

Another way is to export the environment variables created by `dbus-launch` to the second terminal so it can find the session bus already started.

### Start a session bus and connect to it in another ssh session
Start a session and save the output in the file `sessionid`

    dbus-launch --sh-syntax > sessionid
    source sessionid

Connect to the bus in another terminal

    source sessionid

