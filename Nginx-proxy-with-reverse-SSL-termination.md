### Resources:
https://www.tecmint.com/install-lets-encrypt-ssl-for-nginx-on-freebsd/

### Configuration:
Update the jail

`pkg update -f`

`pkg upgrade`

Install the Nginx package

`pkg install Nginx`

Enable Nginx via rc.conf

`sysrc nginx_enable=yes`

Generate RSA private key

`openssl genrsa -out server.key 4096`

Generate signing request (fill out with appropriate information when prompted)

`openssl req -new -key server.key -out server.csr`

Sign CSR with RSA key with 10 year expiration

`openssl x509 -req -days 3650 -in server.csr -signkey server.key -out ssl-bundle.crt`

Change directories to Nginx and make subdirectories

`cd /usr/local/etc/nginx`

`mkdir sites-enabled`

`mkdir sites-available`

Create site configuration and fill with the appropriate configuration

`touch sites-available/example.com`

Create symlink from sites-available to sites-enabled. This makes it very simple to manage many sites and enable/disable on the fly

`ln -s /usr/local/etc/nginx/sites-available/example.com /usr/local/etc/nginx/sites-enabled/example.com`

Install certbot for Let's Encrypt autorenewal

`pkg intall py27-certbot`

Request new certificate via webroot method (fill out with appropriate information when prompted)

`certbot certonly --webroot -w /usr/local/www/nginx -d example.com -d www.example.com`

Test renewal

`certbot renew --dry-run`

Set up cronjob for automatic renewal

`crontab -E`

`0 6 * * * certbot renew --quiet --post-hook "service nginx restart"`