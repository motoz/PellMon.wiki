Use fail2ban to block repeated login attempts to PellMon.

### Install fail2ban

    sudo apt-get install fail2ban

### Enable the PellMonWeb error log
/etc/pellmon/conf.d/webinterface.conf:

    [weblog]
    # optional pellmonweb logging
    #accesslog = /var/log/pellmonweb/access.log
    errorlog = /var/log/pellmonweb/error.log

### Configure fail2ban
Create a new file /etc/fail2ban/filter.d/pellmon-auth.conf with the contents:

    [Definition]
    failregex = ^.*Login failed from <HOST>,
    ignoreregex = 

Add this to /etc/fail2ban/jail.conf, make sure the port number and error log path matches with your configuation in `/etc/pellmon/conf.d/webinterface.conf`:

    [Pellmon]
    enabled  = true
    port     = http,https,8081
    filter   = pellmon-auth
    logpath  = /var/log/pellmonweb/error.log

### Activate the new configuration by restarting pellmonweb and fail2ban:

    sudo service pellmonweb restart
    sudo service fail2ban restart

### Test the configuration
Try to login three times with wrong username and/or password then you should become blocked for 10 minutes.
Check the fail2ban log:

    tail /var/log/fail2ban.log
    2014-08-12 14:27:46,500 fail2ban.jail   : INFO   Jail 'Pellmon' started
    2014-08-12 14:28:52,063 fail2ban.actions: WARNING [Pellmon] Ban 192.168.1.101
