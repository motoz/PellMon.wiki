# Custom system image

The system picture is an svg file (vector image) that can be edited with any svg capable vector drawing program, for instance the excellent and free inkscape.

To make your own image it's easiest to start by copying one of the provided default images and modify it, then set the`system_image` setting in the configuration file to the absolute path to the modified image. 

The data readings in the image are normal text objects that that have been tagged with an id in the form `paramname:parameter`, where 'parameter' is the name of the data to insert into the picture. The web application scans the image for these tags and creates a websocket connection to your pellmon webserver that keeps them updated in realtime. This means that any available data can be inserted into the picture with any font, size, color and orientation desired. Tagging a text with a parameter name is as simple as right clicking it in inkscape, selecting 'object properties', and filling out the 'Id' field in the dialog box:
[[images/tagging.png]]

