This is one way to configure fail2ban to bann "failed login" to pellmon.
the regex:

code: pellmon-auth.conf:

# Fail2Ban configuration file
#
# Author: Cyril Jaquier
#
# $Revision$
#


[Definition]

# Option:  failregex
# Notes.:  regex to match the password failure messages in the logfile. The
#          host must be matched by a group named "host". The tag "<HOST>" can
#          be used for standard IP/hostname matching and is only an alias for
#          (?:::f{4,6}:)?(?P<host>[\w\-.^_]+)
# Values:  TEXT


failregex = ^.*Login failed from <HOST>,

# Option:  ignoreregex
# Notes.:  regex to ignore. If this regex matches, the line is ignored.
# Values:  TEXT
#
ignoreregex = 

input to the jail.conf:

[apache-Pellmon]

enabled  = true
port     = http,https,8081
filter   = pellmon-auth
logpath  = /usr/local/var/log/pellmonweb*/*error.log
maxretry = 3
bantime  = 84600

You may adjust the logpath so it suites your config.

