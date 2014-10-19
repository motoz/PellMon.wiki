# Time schedule with cron and pellmoncli

Pellmon's command line interface pellmoncli.py can be used together with cron to automatically start and stop a scotte burner and change settings on a time schedule. 

In this example, the burner is running between 6 and 10 on weekdays and between 8 and 12 on weekends and additionally between 16 and 20 every day.

<pre>* 6 * * 2,3,4,5 /usr/local/bin/pellmoncli.py set burner_on 0
* 10 * * 2,3,4,5 /usr/local/bin/pellmoncli.py set burner_off 0
* 8 * * 0,6 /usr/local/bin/pellmoncli.py set burner_on 0
* 12 * * 0,6 /usr/local/bin/pellmoncli.py set burner_off 0
* 16 * * * /usr/local/bin/pellmoncli.py set burner_on 0
* 20 * * * /usr/local/bin/pellmoncli.py set burner_off 0</pre>

Crontab is a lot more flexible than this, so you could for instance use this scheme only in the summer (eg may-august), like this:

<pre>* 6 * 5,6,7,8 2,3,4,5 /usr/local/bin/pellmoncli.py set burner_on 0
* 10 * 5,6,7,8 2,3,4,5 /usr/local/bin/pellmoncli.py set burner_off 0
* 8 * 5,6,7,8 0,6 /usr/local/bin/pellmoncli.py set burner_on 0
* 12 * 5,6,7,8 0,6 /usr/local/bin/pellmoncli.py set burner_off 0
* 16 * 5,6,7,8 * /usr/local/bin/pellmoncli.py set burner_on 0
* 20 * 5,6,7,8 * /usr/local/bin/pellmoncli.py set burner_off 0</pre>

Or to lower the boiler temperature instead of shutting it off:

<pre>* 6 * * 2,3,4,5 /usr/local/bin/pellmoncli.py set boiler_temp_set 65
* 10 * * 2,3,4,5 /usr/local/bin/pellmoncli.py set boiler_temp_set 55
* 8 * * 0,6 /usr/local/bin/pellmoncli.py set boiler_temp_set 65
* 12 * * 0,6 /usr/local/bin/pellmoncli.py set boiler_temp_set 55
* 16 * * * /usr/local/bin/pellmoncli.py set boiler_temp_set 65
* 20 * * * /usr/local/bin/pellmoncli.py set boiler_temp_set 55</pre>

And you can specify the exact minute to run a command, eg Burner on every day at 16:30 and off at 20:15
<pre>30 16 * * * /usr/local/bin/pellmoncli.py set burner_on 0
15 20 * * * /usr/local/bin/pellmoncli.py set burner_off 0</pre>

To set a crontab run the command 'sudo crontab -e' and paste the rows at the end of the file and save it. 