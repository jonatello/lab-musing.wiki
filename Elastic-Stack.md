The Elastic Stack is generally composted of Elasticsearch, Logstash, and Kibana. This will cover those components (all version 6.2.4) as well as Filebeat, a module for forwarding logs and files to Elasticsearch.

I did not originally create these logstash filters, they actually came from the pfSense forums - https://forum.pfsense.org/index.php?topic=120937.30

In order to run them within a jail, I did have to compile them all into a single logstash.conf, because for some reason FreeNAS jails aren't set up out of the box to look for the conf.d directory due to the package or something? I'm not sure what it is exactly but this is what I've observed.

There also appears to be a bug with TLS, so beats can't use SSL = https://github.com/logstash-plugins/logstash-input-beats/issues/188

## Configuration:

Update the jail

`pkg update && pkg upgrade`

### Configure Elasticsearch

Install the Elasticsearch package

`pkg install elasticsearch6-6.2.4`

Enable Elasticsearch via rc.conf

`sysrc elasticsearch_enable=yes

Configure Elasticsearch to use network host address 0.0.0.0 and network port 9200 (this will be non-clustered) an Cross-Origin Resource Sharing

`sed -i '' 's/#network.host: 192.168.0.1/network.host: 0.0.0.0/g' /usr/local/etc/elasticsearch/elasticsearch.yml`

`sed -i '' 's/#http.port: 9200/http.port: 9200/g' /usr/local/etc/elasticsearch/elasticsearch.yml`

`echo 'http.cors.allow-origin: "/.*/"' >> /usr/local/etc/elasticsearch/elasticsearch.yml`

`echo 'http.cors.enabled: true' >> /usr/local/etc/elasticsearch/elasticsearch.yml`

Start Elasticsearch

`service elasticsearch start`

### Configure Logstash

Install the Logstash package

`pkg install logstash6-6.2.4`

Enable Logstash and enable logging to /var/log/logstash.log via rc.conf

`sysrc logstash_enable=yes`

`sysrc logstash_log=yes`

`sysrc logstash_log_file="/var/log/logstash.log"`

Configure the Logstash filters within logstash.conf, at minimum we will want an input, filter, and output. In this case we will use "elastic.logstash.conf", one that I've put together (the pfSense specific filters came from https://forum.netgate.com/topic/107735/elk-pfsense-2-3-working).

`vi /usr/local/etc/logstash/logstash.conf`

Create a directory to hold custom pattern definitions and then add pfsense2-4_pattern.conf using "elastic.logstash.pfsense.conf" and nginx_patters.conf using "elastic.logstash.nginx.conf"

`mkdir -p /usr/local/etc/logstash/patterns.d`

`vi /usr/local/etc/logstash/patterns.d/pfsense2-4_pattern.conf`

`vi /usr/local/etc/logstash/patterns.d/nginx_pattern.conf`

Start Logstash

service logstash start

### Configure Kibana

Install the Kibana package

`pkg install kibana6-6.2.4`

We will stick to the defaults, but here's an explanation for /usr/local/etc/kibana/kibana.yml - https://www.elastic.co/guide/en/kibana/6.2/settings.html

Enable Kibana

`echo 'kibana_enable="YES"' >> /etc/rc.conf`

Start Kibana

`service kibana start`

### Configure Nginx

Install the Nginx package

`pkg install nginx`

Configure Nginx to proxy to Kibana on port 5601 with SSL termination as well as basic authentication

`vi /usr/local/etc/nginx/nginx.conf`

Or use "elastic.nginx.conf"

Create private key and certificate directories

`mkdir -p /usr/local/etc/pki/tls/certs /usr/local/etc/pki/tls/private`

Generate an RSA private key and certificate

`openssl req -config /etc/ssl/openssl.cnf -x509 -days 3650 -batch -nodes -newkey rsa:2048 -keyout /usr/local/etc/pki/tls/private/ssl.key -out /usr/local/etc/pki/tls/certs/ssl.crt`

Enable Nginx via rc.conf

`sysrc nginx_enable=yes`

Install the htpasswd Python package

`pkg install py27-htpasswd-2008.03.05_2`

Run htpasswd to create the file to store the hashed credentials and add our "jonatello" user (replace %Password% appropriately)

`python2.7 /usr/local/bin/htpasswd.py -c -b /usr/local/etc/nginx/kibana.example.com.htpasswd jonatello %Password%`

Start Nginx

`service nginx start`



`##still need to configure filebeat on elk`
`##assuming that raspberry pi nodes will utilize filebeat...`
`https://www.elastic.co/guide/en/beats/filebeat/current/filebeat-installation.html`

`##then configure Wazuh`

`### Configure pfSense for syslogs`
`# Log into pfSense, Status > System Logs > Settings`
         `# Enable 'Send log messages to remote syslog server`
         `# Remote log servers: '192.168.2.12:5140'`
`### Configure Filebeat on client (nginx jail)`
`pkg install beats`
`vi /usr/local/etc/filebeat.yml`
        `#uncomment out hosts line and update:`
        `hosts: ["192.168.2.12:5044"]`
        `#Comment the "- /var/log/*.log" line and add the following`
          `- /var/log/nginx/*.log`
        `document_type: nginx-access`
`echo 'filebeat_enable="YES"' >> /etc/rc.conf`
`service filebeat start`
`### Configure Filebeat on client (apache jail)`
`pkg install beats`
        `#or cd /usr/ports/sysutils/beats/ && make install clean`
`vi /usr/local/etc/filebeat.yml`
        `#uncomment out hosts line under Logstash output and update:`
        `hosts: ["192.168.2.12:5044"]`
        `#Comment the "- /var/log/*.log" line and add the following`
          `- /var/log/httpd-access.log`
          `- /var/log/httpd-error.log`
        `document_type: apache-access`
`echo 'filebeat_enable="YES"' >> /etc/rc.conf`
`service filebeat start`

## Usage

### Kibana

Create index pattern

* Log into Kibana (192.168.2.12)
* Configure an index pattern, "logstash-*" > Next
* Configure a timestamp, "@timestamp" > Create

## Troubleshooting
`# Verify all programs are listening`
`sockstat -4 -l`
`# Use tcpdump to watch for traffic on port 5140 or IP`
`tcpdump port 5140`
`tcpdump host 192.168.2.1`
`# Run Logstash in debug mode to troubleshoot easier`
`/usr/local/logstash/bin/logstash agent -f /usr/local/etc/logstash/logstash.conf --debug`
`# Check Logstash configuration file`
`/usr/local/logstash/bin/logstash --configtest -f /usr/local/etc/logstash/logstash.conf`
`# Verify Elasticsearch health`
`curl -XGET "http://localhost:9200/_cat/indices"`
`# Check an index (filebeat-) to verify activity`
`curl -XGET 'http://localhost:9200/filebeat-*/_search?pretty'`

`###########################ORIGINAL BUILD NOTES########################`
`#Download:`
        `#Dashboard - http://secretwafflelabs.com/files/Firewall_External_Dash.json`
        `#Visualizations Export - http://secretwafflelabs.com/files/Firewall_External_Visual.json`
                `#Edit this file, replace pfSense LAN interface with appropriate (replace all em11 and em7 with lagg0`
        `#Saved Searches Export - http://secretwafflelabs.com/files/export.json`
`#kibana dashboard, Settings > Objects > Import`
                `#Import previously 3 downloaded json files`

`#Configure Filebeat ??`
`curl -L -O https://download.elastic.co/beats/dashboards/beats-dashboards-1.1.0.zip`
`unzip beats-dashboards-*.zip`
`cd beats-dashboards-*`
`sh ./load.sh`
`cd /`
`curl -O https://gist.githubusercontent.com/thisismitch/3429023e8438cc25b86c/raw/d8c479e2a1adcea8b1fe86570e42abab0f10f364/filebeat-index-template.json`
`curl -XPUT 'http://localhost:9200/_template/filebeat?pretty' -d@filebeat-index-template.json`