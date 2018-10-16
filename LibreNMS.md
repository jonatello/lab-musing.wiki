I am still running into some issues with PHP or RRD where I get errors within the WebGUI. Not quite sure why.

## Configuration

Update all packages

`pkg update`

`pkg upgrade`

Install the LibreNMS package

`pkg install librenms`

### Configure MySQL

Install the MySQL package

`pkg install mysql56-server-5.6.41`

Enable MySQL via rc.conf

`sysrc mysql_enable=yes`

Start MySQL

`service mysql-server start`

Run the Secure Installation (fill out prompts appropriately)

`mysql_secure_installation`

Log into MySQL via root

`mysql -u root -p`

Create the librenms database and configure the librenms user with privileges

`CREATE DATABASE librenms CHARACTER SET utf8 COLLATE utf8_unicode_ci;`

`CREATE USER 'librenms'@'localhost' IDENTIFIED BY '<password>';`

`GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';`

`FLUSH PRIVILEGES;`

`exit`

Create my.cnf using "librenms.my.cnf"

`vi /var/db/mysql/my.cnf`

Restart the MySQL service

`service mysql-server restart`

Edit crontab and append the following line

`vi /etc/crontab`

`PATH=/etc:/bin:/sbin:/usr/bin:/usr/sbin:/usr/local/bin:/usr/local/sbin`

### Configure PHP

Enable PHP via rc.conf

`sysrc php_fpm_enable=yes`

Start PHP

`service php-fpm start`

Copy the default production config to php.ini and set the timezone appropriately

`cp /usr/local/etc/php.ini-production /usr/local/etc/php.ini`

`sed -i '' 's/;date.timezone =/date.timezone = "%My%\/%Timezone%/usr/local/etc/php.ini`

`cp /usr/local/www/librenms/config.php.default /usr/local/www/librenms/config.php`
`vi /usr/local/www/librenms/config.php`
    `# Use librenms.config.php`
`# Configure Apache`
`vi /usr/local/etc/apache24/httpd.conf # Append the following`
    `# Use librenms.httpd.conf`
`sysrc apache24_enable=yes`
`service apache24 start`
`# Configure SNMP`
`cp /usr/local/share/examples/librenms/snmpd.conf.example /usr/local/share/snmp/snmpd.conf`
`vi /usr/local/share/snmp/snmpd.conf`
    `# Use librenms.snmpd.conf`
`curl -o /usr/local/bin/distro https://raw.githubusercontent.com/librenms/librenms-agent/master/snmp/distro`
`chmod +x /usr/local/bin/distro`
`sysrc snmpd_enable=yes`
`sysrc snmpd_flags="-r"`
`service snmpd start`
`# Configure Logrotate`
`cp /usr/local/www/librenms/misc/librenms.logrotate /usr/local/etc/logrotate.d/librenms`
`# Configure Cron job`
`cp /opt/librenms/librenms.nonroot.cron /etc/cron.d/librenms`
    `# Use librenms.cron`
`# Set permissions`
`adduser librenms`
`pw usermod librenms -G www`
`#not actually sure if it should be these perms within a jail, last changed back to root:wheel`
`#chown -R librenms:librenms /usr/local/www/librenms`
`#not sure why these don't work`
`setfacl -d -m g::rwx /usr/local/www/librenms/rrd /usr/local/www/librenms/logs /usr/local/www/librenms/bootstrap/cache/ /usr/local/www/librenms/storage/`
`setfacl -R -m g::rwx /usr/local/www/librenms/rrd /usr/local/www/librenms/logs /usr/local/www/librenms/bootstrap/cache/ /usr/local/www/librenms/storage/`
`# Update database schema`
`pkg install git`
`cd /usr/local/www/librenms/`
`#build database schemeix "Error Drawing Graph"`
`/usr/local/www/librenms/daily.sh`
`###Trying to fix graphs...`
`# Set RRD paths`
`mkdir -p /var/db/librenms/rrd`
`mkdir /var/log/librenms`
`vi /usr/local/www/librenms/config.php`
  `$config['installed_from_package'] = true;`
  `$config['log_dir'] = '/var/log/librenms';`
  `$config['rrd_dir'] = '/var/db/librenms/rrd';`