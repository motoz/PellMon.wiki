The plugin system makes it easy to extend PellMon with your own code. In this example we are adding pushover.net functionality to PellMon.

## Plugin location

By default PellMon looks for plugins in */usr/lib/python2.7/dist-packages/Pellmonsrv/plugins*, but more directories can be added with the `plugin_dirs` setting. We are going to put our new plugin in */usr/share/Pellmonsrv/myPlugins/* so we add this setting in 
*enabled_plugins.conf*

    [plugin_settings]
    plugin_dirs =
     /usr/share/Pellmonsrv/myPlugins/

## Plugin structure

A pellmon plugin is identified by a file named `xxx.pellmon-plugin` where xxx is the name of the plugin. So we create `pushover.pellmon-plugin` with this content:

    [Core]
    Name = Pushover
    Module = pushover

    [Documentation]
    Author = N.N
    Version = 0.1
    Description = A pushover plugin for PellMon

The important stuff here is `Name` and `Module`. Our plugin is enabled by adding the name `Pushover` to the [enabled_plugins] section, and the plugin code is located in the python module `pushover`, which means a subdirectory named *pushover*.


## Plugin code

Python modules are identified by a file with the name `__init__.py` Since this plugin is going to be short we can put all python code in that file, which we save in the *pushover* directory

Remember that Python uses whitespace (spaces or tabs) to group code into blocks. So make sure that you copy the whole row including the empty space in the beginning if you copy/paste the example code.

## Plugin imports
For now there is only one plugin category, called 'protocols', so that's the one we're going to use:

    from Pellmonsrv.plugin_categories import protocols

To interact with the database (or more exactly the collection of _items_) we import one of the available database item types. We're going to use Getsetitem, which let's us register functions to be called when the item is read or written.

    from Pellmonsrv.database import Getsetitem

## Plugin class

Then we create a class for the new plugin, inheriting from the _protocols_ plugin class we imported. We override the _activate_ method so we can do something when this plugin is activated, and then call the original _activate_ immediately. 

    class Myplugin(protocols):
        def activate(self, conf, glob, db, *args, **kwargs):
            protocols.activate(self, conf, glob, db, *args, **kwargs)

The *activate* method is called once on startup if the plugin is enabled, so here we put all initialization code for our plugin. We will create one item, which when written will push the value to pushover.net 

First we create the _item_ with id = _pushover_, initial value = -, and assign a lambda function (nameless function) to the _item_'s setter, which will call _self.push_ (ie. the _push_ method of the Myplugin class) when someone writes to the _pushover_ item

            i = Getsetitem('pushover', '-', setter = lambda item,value:self.push(item, value))

To make things more fancy we can add some attributes to the item:

            i.longname = 'pushover.net'
            i.type = 'R/W'
            i.description = 'Push to pushover.net'
            i.tags = ['Pushover', 'Basic']

Then we insert the item into the database, and add a reference to keep it around. The database automatically drops items that are not reachable from any reference other than the database itself.

            self.db.insert(i)
            self.pushoveritem = i

Now all we need is the push method called by the setter, we use the python sample code they provide: https://pushover.net/faq#library

        def push(self, item, value):
            conn = httplib.HTTPSConnection("api.pushover.net:443")
            conn.request("POST", "/1/messages.json",
                urllib.urlencode({
                    "token": "APP_TOKEN",
                    "user": "USER_KEY",
                    "message": value,
                }), { "Content-type": "application/x-www-form-urlencoded" })
            conn.getresponse()
            return 'ok'

This uses _httplib_ and _urllib_ which we need to add to the imports at the beginning of the file:

    import httplib, urllib

To be able to use the service we also need to register our own APP_TOKEN and USER_KEY which we copy into the code, replacing APP_TOKEN and USER_KEY.

Now all that is left is activating our new plugin, by adding it to the `[enabled_plugins]` :

    [enabled_plugins]
    p98 = Pushover

That should be it, but more often than not code does not work on the first try. PellMon when installed runs in the background so the only way to see if something goes wrong is to look in the event log. It is much easier to test a new plugin if PellMon is run in the foreground without installing as in this guide: https://github.com/motoz/PellMon/wiki/Contributing-to-PellMon

## How to use this plugin
This plugin does not do much by itself, it pushes the value written to the _pushover_ item to pushover.net... You could use it togeter with the Customalarms plugin or the Calculate plugin to actually do something useful, or you can extend it by adding a thread that monitors other items and pushes a message on some specific condition. 

##This example requires PellMon >= 0.7.0-beta7
