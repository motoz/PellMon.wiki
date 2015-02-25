### Automatically set silo level plugin parameters
This plugin ```silo_level``` calculates the remaining amount of pellet by itself and doesn't use the ```magazine_content``` parameter in the scotte burner. If you want both to show the correct amount you have to change them both when filling up pellet, which can be annoying. 

This script monitors the ```magazine_content``` parameter. If it's value has increased, the script writes the new value to the parameter ```silo_reset_level```, which keeps the two in sync automatically. 

    [enabled_plugins]
    p04 = Calculate

    [plugin_Calculate]
    calc1_prog = 50000 oldlevel gdef if magazine_content get oldlevel grcl > then magazine_content get silo_reset_level set end magazine_content get oldlevel gsto
    calc1_taskcycle = 10