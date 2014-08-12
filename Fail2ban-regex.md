How to use fail2ban to block repeated login attempts to PellMon.

###Install fail2ban
`sudo apt-get install fail2ban`

###Enable the PellMonWeb error log
/etc/pellmon/pellmon.conf:
<pre>
[weblog]
# optional pellmonweb logging
#accesslog = /usr/local/var/log/pellmonweb/access.log
errorlog = /usr/local/var/log/pellmonweb/error.log
</pre>

###Configure fail2ban
Create a new file /etc/fail2ban/filter.d/pellmon-auth.conf with the contents:
<pre>
[Definition]
failregex = ^.*Login failed from <HOST>,
ignoreregex = 
</pre>

Add this to /etc/fail2ban/jail.conf, make sure the port number and error log path matches with pellmon.conf:
<pre>
[Pellmon]
enabled  = true
port     = http,https,8081
filter   = pellmon-auth
logpath  = /usr/local/var/log/pellmonweb/error.log
</pre>


