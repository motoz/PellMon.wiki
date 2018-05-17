# Getting set up
Start out by cloning the project, and switch to the `develop` branch

    git clone https://github.com/motoz/PellMon.git
    cd PellMon
    git checkout develop

Pull requests are accepted only against the develop branch!

Install the dependencies listed in [Readme](https://github.com/motoz/PellMon/blob/develop/README.md)
Don't forget *Additional dependencies for building*

To be able to rapidly test modifications it's most convenient to run the code directly from the source directory without installing it. The autotools based build system creates some files from their corresponding template files (files with a .in extension) when building the project, mostly to set up path info in the configuration files. This means that some files are missing without first running the ./configure and make steps. The normal ./configure step creates the configuration files in a way that they will need some manual modification to be able to run the code without installing it.

Starting from version 0.7.0~beta1 the configure script has an option to set up everything to run directly from source with no further manual modification needed:

    ./autogen.sh
    ./configure --enable-debug
    make

This creates a `src/pellmon.conf` configuration file, and a copy of the rest of the configuration files `src/conf.d/` in `src/conf.d.dev/`. The `conf.d.dev/` directory is ignored by git and can be freely modified to suit the development workflow with no risk of accidentally committing the development configuration. `src/dev_var/` is also created to hold the database and logfile normally placed in `/var/` or `/usr.local/var/`

# Run the code
If you have a system installation of pellmon running, now is the time to shut it down. You can't have two copies running at the same time. `sudo service pellmonweb stop` and `sudo service pellmonsrv stop`

Both `pellmonsrv` and `pellmonweb` can be run directly or in daemon mode:

Start the server as daemon:

    cd src
    ./pellmonsrv start

Stop with

    ./pellmonsrv stop

Start the server in foreground to see debug prints, stop with CTRL-C:

    ./pellmonsrv debug

Start the web server-client in foreground to see debug prints, stop with CTRL-C:

    ./pellmonweb


Start the web server-client as a daemon:

    ./pellmonweb -D

Stop with:

    kill $(cat /tmp/pellmonweb.pid)

Start the command line client in interactive mode (use tab completion to find out what to do, eg. get, set, list...):
    
    ./pellmoncli -i

# DBUS stuff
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

#### Alternative way to start a session bus

In Raspbian 9.4 (stretch), the command `dbus-launch` is not included.
To replace your shell with a new shell with an active DBUS session bus:

    exec dbus-run-session -- bash

Now you can run pellmonsrv/pellmonweb as usual and they will automatically use the session bus.

# Create a debian package
It's quite easy to make a debian package from your own modifications to easy installing and uninstalling. The setup is that the required additional files for creating the package is in a separate branch named `debian` to keep the master branch "distribution-agnostic". To easily create the package the program `debmake` is utilized. The debmake tool is a bit picky about the naming of the project, it has to be all lowercase letters. This means that the default directory name you get when cloning PellMon won't work. Debmake also creates files in the parent directory of the pellmon directory, so it's best to have the pellmon source code in eg. pellmon-debian/pellmon/... to avoid cluttering the parent directory. You can create a separate clone of your pellmon repository to avoid mixing things up when creating the debian package, for instance like this:

    #Pellmon project in ./PellMon
    mkdir pellmon-debian
    cd pellmon-debian
    git clone ../PellMon pellmon
    cd pellmon
    git fetch
    git checkout your-feature-branch
    git checkout debian
    git merge your-feature-branch
    src/makedeb.sh
    cd ..

Now you should have a brand new .deb file in the current directory. The version number in the name is defined in the first row of the configure.ac file, you can start by editing it to make it easier to keep track of whats installed. Eg. add ~alpha1 to the version you start with:

    AC_INIT([PellMon], [0.7.0~alpha1])
