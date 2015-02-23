#### admin pwd

`passwd`

#### Add contrib non-free to apt sources

`nano /etc/apt/sources.list`

#### update & tools

`apt-get update && apt-get -V upgrade && updatedb && apt-get install -y ntp ntpdate nano openssl sudo wget telnet build-essential htop curl`

#### default shell, needed for ISPConfig

Say no to that:

`dpkg-reconfigure dash`

#### MariaDB

`apt-get install -y python-software-properties && apt-key adv --recv-keys --keyserver keyserver.ubuntu.com 0xcbcb082a1bb943db && add-apt-repository 'deb http://mirror6.layerjet.com/mariadb/repo/10.0/debian wheezy main' && apt-get update && apt-get install -y mariadb-server`

`mysql_secure_installation`

`service mysql restart`

#### Apache2 & suPHP

`apt-get install -y apache2 apache2.2-common apache2-doc apache2-mpm-prefork apache2-utils libexpat1 ssl-cert libapache2-mod-php5 php5 php5-common php5-gd php5-mysql php5-imap php5-cli php5-cgi libapache2-mod-fcgid apache2-suexec php-pear php-auth php5-mcrypt mcrypt php5-imagick imagemagick libapache2-mod-suphp libruby libapache2-mod-ruby libapache2-mod-python php5-curl php5-intl php5-memcache php5-memcached php5-ming php5-ps php5-pspell php5-recode php5-snmp php5-sqlite php5-tidy php5-xmlrpc php5-xsl memcached libapache2-mod-proxy-html libxml2-dev`

`a2enmod suexec rewrite ssl actions include deflate dav_fs dav auth_digest proxy proxy_http`

`nano /etc/apache2/mods-available/suphp.conf`

`mkdir /var/log/php && chown www-data /var/log/php && nano /etc/php5/apache2/php.ini`

> ```
> date.timezone="Europe/Paris"
> error_log = /var/log/php/php_errors.log
> ```

`nano /etc/logrotate.d/php`

> ```
> /var/log/php/php_errors.log {
>   weekly
>   missingok
>   rotate 4
>   notifempty
>   create
> }
> ```

`nano /etc/php5/conf.d/mbstring.ini`

> ```
> [mbstring]
> mbstring.language = English
> mbstring.internal_encoding = UTF-8
> mbstring.encoding_translation = On
> mbstring.http_input = UTF-8,SJIS,EUC-JP
> mbstring.http_output = UTF-8
> mbstring.detect_order = UTF-8,ASCII,JIS,SJIS,EUC-JP
> mbstring.substitute_character = none
> mbstring.func_overload = 0
> ```

`nano /etc/apache2/conf.d/security`

> ```
> ServerSignature Off
> ServerTokens Prod
> ```

`nano /etc/apache2/conf.d/disable-dir-browsing`

> ```
> Options Includes FollowSymLinks MultiViews
> ```

`apt-get install -y php-apc && nano /etc/php5/conf.d/20-apc.ini`

> ```
> extension=apc.so
> apc.enabled=1
> apc.shm_size=128M
> apc.ttl=3600
> apc.user_ttl=7200
> apc.gc_ttl=3600
> apc.max_file_size=1M
> ```

`apt-get install -y libapache2-mod-fastcgi php5-fpm && a2enmod actions fastcgi alias`

`nano /etc/php5/fpm/php.ini`

> ```
> cgi.fix_pathinfo=0
> date.timezone="Europe/Paris"
> error_log = /var/log/php/php_errors.log
> ```

`service apache2 restart && service php5-fpm reload`

#### PureFTP

`apt-get install -y pure-ftpd-common pure-ftpd-mysql quota quotatool && nano /etc/default/pure-ftpd-common`

> ```
> STANDALONE_OR_INETD=standalone
> VIRTUALCHROOT=true
> ```

`echo 1 > /etc/pure-ftpd/conf/TLS`

`mkdir -p /etc/ssl/private/ && openssl req -x509 -nodes -days 7300 -newkey rsa:2048 -keyout /etc/ssl/private/pure-ftpd.pem -out /etc/ssl/private/pure-ftpd.pem`

`chmod 600 /etc/ssl/private/pure-ftpd.pem && service pure-ftpd-mysql restart`

`nano /etc/fstab`

> ```
> errors=remount-ro,relatime,usrjquota=quota.user,grpjquota=quota.group,jqfmt=vfsv0
> ```

`mount -o remount / && quotacheck -avugm && quotaon -avug`

`service pure-ftpd-mysql restart`

#### Bind

`apt-get install -y bind9 dnsutils && service bind9 start`

#### Postfix

`apt-get --purge remove -y exim4 exim4-base exim4-config exim4-daemon-light && apt-get install -y postfix postfix-mysql postfix-doc procmail`

> ```
> Internet site
> marvinlabs.com
> ```

`nano /etc/postfix/master.cf`

> ```
> [...]
> submission inet n - - - - smtpd
>  -o syslog_name=postfix/submission
>  -o smtpd_tls_security_level=encrypt
>  -o smtpd_sasl_auth_enable=yes
>  -o smtpd_client_restrictions=permit_sasl_authenticated,reject
> # -o milter_macro_daemon_name=ORIGINATING
> smtps inet n - - - - smtpd
>  -o syslog_name=postfix/smtps
>  -o smtpd_tls_wrappermode=yes
>  -o smtpd_sasl_auth_enable=yes
>  -o smtpd_client_restrictions=permit_sasl_authenticated,reject
> # -o milter_macro_daemon_name=ORIGINATING
> [...]
> ```

`service postfix restart`

#### Dovecot

`apt-get install -y dovecot-common dovecot-pop3d dovecot-sieve postfix-mysql dovecot-imapd dovecot-pop3d libsasl2-modules sasl2-bin && nano /etc/default/saslauthd`

> ```
> START=yes
> ```

`service dovecot restart`

#### Jailkit

`apt-get install -y build-essential autoconf automake1.9 libtool flex bison debhelper binutils-gold`

`cd /tmp && wget http://olivier.sessink.nl/jailkit/jailkit-2.17.tar.gz && tar xvfz jailkit-2.17.tar.gz && cd jailkit-2.17 && ./debian/rules binary && cd .. && dpkg -i jailkit_2.17-1_*.deb && rm -rf jailkit-2.17*`

`nano /etc/jailkit/jk_init.ini`

> ```
> [logbasics]
> comment = timezone information
> regularfiles = /etc/localtime, /usr/share/zoneinfo
> need_logsocket = 1
> 
> [git]
> comment = Fast Version Control System
> paths = /usr/bin/git*, /usr/lib/git-core, /usr/share/git-core, /usr/bin/basename, /bin/uname
> includesections = editors,perl
> 
> [php]
> comment = the php interpreter
> paths = /usr/bin/php, /usr/bin/php5, /usr/share/php, /etc/php5/, /etc/snmp, /usr/share/mibs, /usr/share/snmp, /usr/lib/php5/, > /usr/bin/env
> includesections = extendedshell
> 
> [mysql-client]
> comment = mysql client
> paths = /usr/bin/mysql
> 
> [composer]
> comment = Dependency Manager for PHP
> paths = /usr/local/bin/composer, /usr/share/composer
> includesections = php 
> 
> [wp-cli]
> comment = WordPress CLI tool
> paths = /usr/local/bin/wp, /usr/share/wp
> includesections = php
> ```

#### rkhunter

`apt-get install -y rkhunter && nano /etc/default/rkhunter`

> ```
> […]
> REPORT_EMAIL="admin@mail.com" 
> CRON_DAILY_RUN="yes"
> CRON_DB_UPDATE="yes"
> APT_AUTOGEN="yes"
> ```

`nano /etc/rkhunter.conf`

> ```
> PKGMGR=DPKG
> ALLOWHIDDENDIR="/dev/.udev"
> ALLOWHIDDENDIR="/dev/.static"
> ALLOWDEVFILE="/dev/.udev/rules.d/root.rules"
> ```

#### ClamAV

`apt-get install -y clamav clamav-daemon zoo unzip bzip2 arj nomarch lzop cabextract apt-listchanges libnet-ldap-perl libauthen-sasl-perl clamav-docs daemon libio-string-perl libio-socket-ssl-perl libnet-ident-perl zip libnet-dns-perl && freshclam &&  service clamav-daemon start`

#### SpamAssasin, Amavis

`apt-get install -y amavisd-new clamav clamav-daemon spamassassin gzip bzip2 unzip unrar cpio rpm nomarch cabextract arj arc zoo lzop pax && addgroup clamav amavis && nano /etc/amavis/conf.d/01-debian`

> ```
> $unfreeze = [‘unfreeze’, ‘freeze -d’, ‘melt’, ‘fcat’]; #disabled (non-free, no security support)
> #$unfreeze = undef;
> $unrar     = [‘rar’, ‘unrar’]; #disabled (non-free, no security support)
> #$unrar = undef;
> $lha = ‘lha'; #disabled (non-free, no security support)
> #$lha = undef;
> ```

`nano /etc/amavis/conf.d/15-content_filter_mode`

> ```
> @bypass_virus_checks_maps = (
>  \%bypass_virus_checks, \@bypass_virus_checks_acl, \$bypass_virus_checks_re);
> @bypass_spam_checks_maps = (
>  \%bypass_spam_checks, \@bypass_spam_checks_acl, \$bypass_spam_checks_re);
> ```

`nano /etc/postfix/main.cf`

Add

> ```
> content_filter = smtp-amavis:[127.0.0.1]:10024
> ```

`nano /etc/postfix/master.cf`

> ```
> smtp-amavis unix - - y - 2 smtp
>   -o smtp_data_done_timeout=1200
>   -o disable_dns_lookups=yes
> 127.0.0.1:10025 inet n - y - - smtpd
>   -o content_filter=
>   -o local_recipient_maps=
>   -o relay_recipient_maps=
>   -o smtpd_restriction_classes=
>   -o smtpd_client_restrictions=
>   -o smtpd_helo_restrictions=
>   -o smtpd_sender_restrictions=
>   -o smtpd_recipient_restrictions=permit_mynetworks,reject
>   -o mynetworks=127.0.0.0/8
>   -o strict_rfc821_envelopes=yes
> ```

`nano /etc/amavis/conf.d/05-domain_id`

> ```
> @local_domains_maps = ( [ '.domain1.com', '.domain2.com', '.domain3.com' ] );
> ```

`nano /etc/default/spamassassin`

> ```
> ENABLED = 1
> ```

`service postfix restart && service spamassassin restart && service clamav-daemon restart && service amavis restart`

#### fail2ban

`apt-get install -y fail2ban`

```
cat >> /etc/fail2ban/jail.local << EOF
[DEFAULT]
ignoreip  = 127.0.0.1 85.170.28.73 92.88.80.33 77.132.5.146
bantime   = 86400
destemail = admin@marvinlabs.com
banaction = iptables-multiport
action    = %(action_mwl)s

# JAILS
[ssh]
enabled   = true
maxretry  = 3

[pam-generic]
enabled   = true
banaction = iptables-allports

[ssh-ddos]
enabled   = true

[dovecot-pop3imap]
enabled = true
filter = dovecot-pop3imap
action = iptables-multiport[name=dovecot-pop3imap, port="pop3,pop3s,imap,imaps", protocol=tcp]
logpath = /var/log/mail.log
maxretry = 5

[sasl]
enabled  = true
port     = smtp
filter   = sasl
logpath  = /var/log/mail.log
maxretry = 3

[apache]
enabled = true

[apache-noscript]
enabled = true

[apache-overflows]
enabled = true

[apache-w00tw00t]
enabled = true
filter  = apache-w00tw00t
port = all
banaction = iptables-allports
port     = anyport
logpath  = /var/log/apache*/access.log
maxretry = 1
bantime = 86400

[apache-postflood]
enabled = true
action = iptables[name=httpd, port=80, protocol=tcp]
filter = apache-postflood
logpath = /var/log/httpd/access_log
findtime = 10
maxretry = 10
bantime = 183600

[apache-phpmyadmin]
enabled  = true
port     = http,https
filter   = apache-phpmyadmin
logpath  = /var/log/apache*/*error.log
EOF
```

```
cat >> /etc/fail2ban/filter.d/pureftpd.conf << EOF
[Definition]
failregex = .*pure-ftpd: \(.*@<HOST>\) \[WARNING\] Authentication failed for user.*
ignoreregex =
EOF
```

```
cat >> /etc/fail2ban/filter.d/dovecot-pop3imap.conf << EOF
[Definition]
failregex = (?: pop3-login|imap-login): .*(?:Authentication failure|Aborted login \(auth failed|Aborted login \(tried to use disabled|Disconnected \(auth failed|Aborted login \(\d+ authentication attempts).*rip=(?P<host>\S*),.*
ignoreregex =
EOF
```

```
cat >> /etc/fail2ban/filter.d/apache-postflood.conf << EOF
[Definition]
# Option: failregex
# Notes.: Regexp to catch known spambots and software alike. Please verify
# that it is your intent to block IPs which were driven by
# abovementioned bots.
failregex = ^<HOST> -.*"POST.*
ignoreregex =
EOF
```

```
cat >> /etc/fail2ban/filter.d/apache-phpmyadmin.conf << EOF
# Bans bots scanning for non-existing phpMyAdmin installations on your webhost. 
[Definition]
docroot = /var/www
badadmin = PMA|myadmin|mysql|mysqladmin|sqladmin|mypma|xampp|mysqldb|mydb|db|pmadb|phpmyadmin1|phpmyadmin2
failregex = [[]client []] File does not exist: %(docroot)s/(?:%(badadmin)s)
ignoreregex =
EOF
```

```
cat >> /etc/fail2ban/filter.d/apache-w00tw00t.conf << EOF
[Definition]
failregex = ^<HOST> -.*"GET \/w00tw00t\.at\.ISC\.SANS\.DFind\:\).*".*
ignoreregex =
EOF
```

#### Munin

`apt-get install -y munin munin-node munin-plugins-extra`

```
cd /etc/munin/plugins
ln -s /usr/share/munin/plugins/mysql_ mysql_
ln -s /usr/share/munin/plugins/mysql_bytes mysql_bytes
ln -s /usr/share/munin/plugins/mysql_innodb mysql_innodb
ln -s /usr/share/munin/plugins/mysql_isam_space_ mysql_isam_space_
ln -s /usr/share/munin/plugins/mysql_queries mysql_queries
ln -s /usr/share/munin/plugins/mysql_slowqueries mysql_slowqueries
ln -s /usr/share/munin/plugins/mysql_threads mysql_threads
```

`nano /etc/munin/munin.conf`

> ```
> dbdir   /var/lib/munin
> htmldir /var/cache/munin/www
> logdir  /var/log/munin
> rundir  /var/run/munin
> ```

`nano /etc/munin/munin-node.conf`

> ```
> # host *
> host 127.0.0.1
> ```


`htpasswd -c /etc/munin/munin-htpasswd muninuser`

```
cat >> /etc/apache2/sites-available/munin.marvinlabs.com.vhost << EOF
<VirtualHost *:80>
        ServerName munin.marvinlabs.com
		DocumentRoot /var/cache/munin/www

        # HTTPS redirect
        RewriteEngine   on
        RewriteCond     %{HTTPS} !=on
        RewriteRule     ^(.*)$ https://%{SERVER_NAME}$1 [L,R=301]
</VirtualHost>

<VirtualHost *:443>
        ServerName munin.marvinlabs.com
		DocumentRoot /var/cache/munin/www
    
		<Location />
			Order deny,allow
			Allow from all
			Options None
    
			AuthUserFile /etc/munin/munin-htpasswd
			AuthName "Munin"
			AuthType Basic
			require valid-user
		</Location>
		
		<IfModule mod_expires.c>
			ExpiresActive On
			ExpiresDefault M310
		</IfModule>
		
        #   SSL Engine Switch:
        #   Enable/Disable SSL for this virtual host.
        SSLEngine on

        #   A self-signed (snakeoil) certificate can be created by installing
        #   the ssl-cert package. See
        #   /usr/share/doc/apache2.2-common/README.Debian.gz for more info.
        #   If both key and certificate are stored in the same file, only the
        #   SSLCertificateFile directive is needed.
        SSLCertificateFile    /etc/ssl/certs/ssl-cert-snakeoil.pem
        SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key
</VirtualHost>
EOF
```

`ln -s /etc/apache2/sites-available/munin.marvinlabs.com.vhost /etc/apache2/sites-enabled/munin.marvinlabs.com.vhost`

`service munin-node restart && service apache2 restart`


#### Monit

`apt-get install -y monit && nano /etc/monit/monitrc`

> ```
> include /etc/monit/plugins-enabled/*
> set mailserver localhost
> set mail-format { from: monit@marvinlabs.com }
> set alert admin@marvinlabs.com
> 
> set httpd port 2812 and
> use address localhost
> allow localhost
> allow monituser:AStrongPasswordHere
> ```

```
cat >> /etc/monit/conf.d/amavis.conf << EOF
check process Amavisd-new with pidfile /var/run/amavis/amavisd.pid
   group mail
   start program = "/etc/init.d/amavis start"
   stop  program = "/etc/init.d/amavis stop"
   if failed port 10024 protocol smtp then restart
   if 5 restarts within 5 cycles then timeout
   depends on amavisd_bin

 check file amavisd_bin with path /usr/sbin/amavisd-new
   group mail
   if failed checksum then unmonitor
   if failed permission 755 then unmonitor
   if failed uid root then unmonitor
   if failed gid root then unmonitor
EOF
```

```
cat >> /etc/monit/conf.d/cron.conf << EOF
check process cron with pidfile /run/crond.pid
  group system
  start program = "/etc/init.d/cron start"
  stop program = "/etc/init.d/cron stop"
EOF
```

```
cat >> /etc/monit/conf.d/fail2ban.conf << EOF
check process fail2ban with pidfile /run/fail2ban/fail2ban.pid
  group system
  start program = "/etc/init.d/fail2ban start"
  stop program = "/etc/init.d/fail2ban stop"
  if failed unixsocket /run/fail2ban/fail2ban.sock then restart
EOF
```

```
cat >> /etc/monit/conf.d/munin-node.conf << EOF
check process munin-node with pidfile /run/munin/munin-node.pid
  group system
  start program = "/etc/init.d/munin-node start"
  stop program = "/etc/init.d/munin-node stop"
EOF
```

```
cat >> /etc/monit/conf.d/mysqld.conf << EOF
check process mysqld with pidfile /run/mysqld/mysqld.pid
  group web
  start program = "/etc/init.d/mysql start"
  stop program = "/etc/init.d/mysql stop"
  if failed host 127.0.0.1 port 3306 then restart
EOF
```

```
cat >> /etc/monit/conf.d/php5-fpm.conf << EOF
check process php5-fpm with pidfile /run/php5-fpm.pid
  group web
  start program = "/etc/init.d/php5-fpm start"
  stop program = "/etc/init.d/php5-fpm stop"
  if failed unixsocket /run/php5-fpm.sock then restart
EOF
```

```
cat >> /etc/monit/conf.d/sshd.conf << EOF
check process sshd with pidfile /run/sshd.pid
  group system
  start program = "/etc/init.d/ssh start"
  stop program = "/etc/init.d/ssh stop"
  if failed host 127.0.0.1 port 22 then restart
EOF
```

```
cat >> /etc/monit/conf.d/bind9.conf << EOF
check process Bind9 with pidfile /var/run/named/named.pid
  group web
  start program = "/etc/init.d/bind9 start"
  stop program  = "/etc/init.d/bind9 stop"
  if failed port 53 use type udp protocol dns then restart
  if 3 restarts within 5 cycles then timeout
EOF
```

```
cat >> /etc/monit/conf.d/clamav.conf << EOF
check process ClamAV with pidfile /var/run/clamav/clamd.pid
  group virus
  start program = "/etc/init.d/clamav-daemon start"
  stop  program = "/etc/init.d/clamav-daemon stop"
  if 5 restarts within 5 cycles then timeout
  depends on clamavd_bin

check file clamavd_bin with path /usr/sbin/clamd
  group virus
  if failed checksum then unmonitor
  if failed permission 755 then unmonitor
  if failed uid root then unmonitor
  if failed gid root then unmonitor
EOF
```

```
cat >> /etc/monit/conf.d/dovecot.conf << EOF
check process Dovecot with pidfile /var/run/dovecot/master.pid
  start program = "/etc/init.d/dovecot start"
  stop program = "/etc/init.d/dovecot stop"
  group mail
  if failed host localhost port 993 type tcpssl sslauto protocol pop for 5 cycles then restart
  if 3 restarts within 5 cycles then timeout
  depends dovecot_init
  depends dovecot_bin
check file dovecot_init with path /etc/init.d/dovecot
  group mail
check file dovecot_bin with path /usr/sbin/dovecot
  group mail
EOF
```

```
cat >> /etc/monit/conf.d/postfix.conf << EOF
check process Postfix with pidfile /var/spool/postfix/pid/master.pid
  group mail
  start program = "/etc/init.d/postfix start"
  stop  program = "/etc/init.d/postfix stop"
  if failed host localhost port 25 protocol smtp then restart
  if 5 restarts within 5 cycles then timeout
  depends on postfix_rc

check file postfix_rc with path /etc/init.d/postfix
  group mail
  if failed checksum then unmonitor
  if failed permission 755 then unmonitor
  if failed uid root then unmonitor
  if failed gid root then unmonitor
EOF
```

```
cat >> /etc/monit/conf.d/spamassassin.conf << EOF
check process Spamassassin with pidfile /var/run/spamd.pid
  group mail
  start program = "/etc/init.d/spamassassin start"
  stop  program = "/etc/init.d/spamassassin stop"
  if 5 restarts within 5 cycles then timeout
  if cpu usage > 99% for 5 cycles then alert
  if mem usage > 99% for 5 cycles then alert
  depends on spamd_bin
  depends on spamd_rc 

check file spamd_bin with path /usr/bin/spamassassin
  group mail
  if failed checksum then unmonitor
  if failed permission 755 then unmonitor
  if failed uid root then unmonitor
  if failed gid root then unmonitor

check file spamd_rc with path /etc/init.d/spamassassin
  group mail
  if failed checksum then unmonitor
  if failed permission 755 then unmonitor
  if failed uid root then unmonitor
  if failed gid root then unmonitor   
EOF
```

```
cat >> /etc/monit/conf.d/apache2.conf << EOF
check process apache with pidfile /var/run/apache2.pid
   group www
   start program = "/etc/init.d/apache2 start"
   stop program  = "/etc/init.d/apache2 stop"
   if failed port 80 protocol http then restart
   if cpu is greater than 60% for 2 cycles then alert
   if cpu > 80% for 5 cycles then restart
   if totalmem > 500 MB for 5 cycles then restart
   if children > 250 then restart
   if loadavg(5min) greater than 10 for 8 cycles then stop
   if 3 restarts within 5 cycles then timeout
EOF
```

```
cat >> /etc/monit/conf.d/pureftpd.conf << EOF
check process vsftpd with pidfile /var/run/pure-ftpd/pure-ftpd.pid
  start program = "/etc/init.d/pure-ftpd-mysql start"
  stop program  = "/etc/init.d/pure-ftpd-mysql stop"
  if failed port 21 protocol ftp then restart
  if 5 restarts within 5 cycles then timeout
EOF
```

```
cat >> /etc/apache2/sites-available/monit.marvinlabs.com.vhost << EOF
<VirtualHost *:80>
        ServerName monit.marvinlabs.com

        # HTTPS redirect
        RewriteEngine   on
        RewriteCond     %{HTTPS} !=on
        RewriteRule     ^(.*)$ https://%{SERVER_NAME}$1 [L,R=301]
</VirtualHost>

<VirtualHost *:443>
        ServerName monit.marvinlabs.com

        ProxyPreserveHost On
        ProxyPass / http://localhost:2812/
        ProxyPassReverse / http://localhost:2812/

        #   SSL Engine Switch:
        #   Enable/Disable SSL for this virtual host.
        SSLEngine on

        #   A self-signed (snakeoil) certificate can be created by installing
        #   the ssl-cert package. See
        #   /usr/share/doc/apache2.2-common/README.Debian.gz for more info.
        #   If both key and certificate are stored in the same file, only the
        #   SSLCertificateFile directive is needed.
        SSLCertificateFile    /etc/ssl/certs/ssl-cert-snakeoil.pem
        SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key
</VirtualHost>
EOF
```

`ln -s /etc/apache2/sites-available/monit.marvinlabs.com.vhost /etc/apache2/sites-enabled/monit.marvinlabs.com.vhost`

`service monit restart && service apache2 restart`

#### ISP Config

Can deactivate SpamAssassin as it gets loaded by amavisd

`service spamassassin stop && insserv -rf spamassassin`

Make sure you install Jailkit first. Then:

`cd /tmp && wget http://www.ispconfig.org/downloads/ISPConfig-3-stable.tar.gz && tar xfz ISPConfig-3-stable.tar.gz && cd ispconfig3_install/install/ && php -q install.php`

expert -> do not reconfigure anything already installed except apache 

`cd /tmp && rm -r ispconfig3_install && rm ISPConfig-3-stable.tar.gz`

#### PHPMyAdmin 

`apt-get install -y phpmyadmin`

```
cat >> /etc/apache2/sites-available/phpmyadmin.marvinlabs.com.vhost << EOF
<VirtualHost *:80>
        ServerName phpmyadmin.marvinlabs.com
        DocumentRoot /usr/share/phpmyadmin/

        # HTTPS redirect
        RewriteEngine   on
        RewriteCond     %{HTTPS} !=on
        RewriteRule     ^(.*)$ https://%{SERVER_NAME}$1 [L,R=301]
</VirtualHost>

<VirtualHost *:443>
        ServerName phpmyadmin.marvinlabs.com
        DocumentRoot /usr/share/phpmyadmin

        <Directory /usr/share/phpmyadmin>
                Options FollowSymLinks
                DirectoryIndex index.php

                <IfModule mod_php5.c>
                        AddType application/x-httpd-php .php

                        php_flag magic_quotes_gpc Off
                        php_flag track_vars On
                        php_flag register_globals Off
                        php_value include_path .
                </IfModule>
        </Directory>

        # Disallow web access to directories that don't need it
        <Directory /usr/share/phpmyadmin/libraries>
            Order Deny,Allow
            Deny from All
        </Directory>
        <Directory /usr/share/phpmyadmin/setup/lib>
            Order Deny,Allow
            Deny from All
        </Directory>

        #   SSL Engine Switch:
        #   Enable/Disable SSL for this virtual host.
        SSLEngine on

        #   A self-signed (snakeoil) certificate can be created by installing
        #   the ssl-cert package. See
        #   /usr/share/doc/apache2.2-common/README.Debian.gz for more info.
        #   If both key and certificate are stored in the same file, only the
        #   SSLCertificateFile directive is needed.
        SSLCertificateFile    /etc/ssl/certs/ssl-cert-snakeoil.pem
        SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key
</VirtualHost>
EOF
```

`ln -s /etc/apache2/sites-available/phpmyadmin.marvinlabs.com.vhost /etc/apache2/sites-enabled/phpmyadmin.marvinlabs.com.vhost`

`service apache2 restart`

#### RoundCube 

Create a remote user on ISPConfig

> System > User Management > Remote Users > the Add new user

- Server functions
- Client functions
- Mail user functions
- Mail alias functions
- Mail spamfilter user functions
- Mail spamfilter policy functions
- Mail fetchmail functions
- Mail spamfilter whitelist functions
- Mail spamfilter blacklist functions
- Mail user filter functions

`apt-get install -y roundcube roundcube-plugins roundcube-plugins-extra`

Configure db? --> yes : this will create a MySQL database called roundcube with the MySQL user roundcube and the password you have chosen.

`nano /etc/roundcube/main.inc.php`

> ```
> $rcmail_config['default_host'] = 'localhost';
> ```

`cd /tmp && git clone https://github.com/w2c/ispconfig3_roundcube.git && cd /tmp/ispconfig3_roundcube/ && mv ispconfig3_* /var/lib/roundcube/plugins && cd /var/lib/roundcube/plugins && mv ispconfig3_account/config/config.inc.php.dist ispconfig3_account/config/config.inc.php && nano /var/lib/roundcube/plugins/ispconfig3_account/config/config.inc.php`

Set the user/password as the remote user/password created in ISPConfig. And also the ISPconfig URL.

`nano /etc/roundcube/main.inc.php`

> ```
> # enable the jquerui plugin plus the ISPConfig 3 plugins
> $rcmail_config['plugins'] = array("jqueryui", "ispconfig3_account", "ispconfig3_autoreply", "ispconfig3_pass", "ispconfig3_spam", "ispconfig3_fetchmail", "ispconfig3_filter");
> $rcmail_config['skin'] = 'classic';
> ```

```
cat >> /etc/apache2/sites-available/webmail.marvinlabs.com.vhost << EOF
<VirtualHost *:80>
        ServerName webmail.marvinlabs.com
        DocumentRoot /var/lib/roundcube/

        # HTTPS redirect
        RewriteEngine   on
        RewriteCond     %{HTTPS} !=on
        RewriteRule     ^(.*)$ https://%{SERVER_NAME}$1 [L,R=301]
</VirtualHost>

<VirtualHost *:443>
        ServerName webmail.marvinlabs.com
        DocumentRoot /var/lib/roundcube/

        <Directory /var/lib/roundcube/>
                Options FollowSymLinks
                DirectoryIndex index.php

                <IfModule mod_php5.c>
                        AddType application/x-httpd-php .php

                        php_flag magic_quotes_gpc Off
                        php_flag track_vars On
                        php_flag register_globals Off
                        php_value include_path .
                </IfModule>
        </Directory>

        #   SSL Engine Switch:
        #   Enable/Disable SSL for this virtual host.
        SSLEngine on

        #   A self-signed (snakeoil) certificate can be created by installing
        #   the ssl-cert package. See
        #   /usr/share/doc/apache2.2-common/README.Debian.gz for more info.
        #   If both key and certificate are stored in the same file, only the
        #   SSLCertificateFile directive is needed.
        SSLCertificateFile    /etc/ssl/certs/ssl-cert-snakeoil.pem
        SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key
</VirtualHost>
EOF
```

`ln -s /etc/apache2/sites-available/webmail.marvinlabs.com.vhost /etc/apache2/sites-enabled/webmail.marvinlabs.com.vhost`

`service apache2 restart`

#### Composer

`cd /tmp && curl -sS https://getcomposer.org/installer | php && mv composer.phar /usr/local/bin/composer && composer --info`

#### WP-CLI 

`cd /tmp && curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar && mv wp-cli.phar /usr/local/bin/wp && chmod +x /usr/local/bin/wp && wp --info`

#### Add user with ssh keys

```
adduser theuser
usermod -a -G sudo theuser
su theuser
mkdir .ssh
nano .ssh/authorized_keys
chmod 700 .ssh
chmod 600 .ssh/authorized_keys
exit
```

#### Remove root access from SSH

`sudo nano /etc/ssh/sshd_config`

> ```
> PermitRootLogin no
> ```

`sudo service ssh restart`