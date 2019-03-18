The Elastic Stack is composed of Elasticsearch, Logstash, and Kibana. This is using version 6.4.2

I did not originally create these logstash filters, they actually came from the pfSense forums - https://forum.pfsense.org/index.php?topic=120937.30

In order to run them within a jail, I did have to compile them all into a single logstash.conf, because for some reason FreeNAS jails aren't set up out of the box to look for the conf.d directory due to the package or something? I'm not sure what it is exactly but this is what I've observed.

There also appears to be a bug with TLS, so beats can't use SSL = https://github.com/logstash-plugins/logstash-input-beats/issues/188

## Configuration:

Update the jail

`pkg update && pkg upgrade`

### Configure Elasticsearch

Install the Elasticsearch package

`pkg install elasticsearch6-6.4.2_1`

Configure fdescfs to be mounted

`echo "fdesc	/dev/fd		fdescfs		rw	0	0" >> /etc/fstab`

`echo "proc	/proc		procfs		rw	0	0" >> /etc/fstab`

Enable Elasticsearch via rc.conf

`sysrc elasticsearch_enable=yes`

Configure Elasticsearch to use network host address 0.0.0.0 and network port 9200 (this will be non-clustered)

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

### Configure Filebeat

Use curl to download the dashboard

`curl -L -O https://download.elastic.co/beats/dashboards/beats-dashboards-1.1.0.zip`

Unzip the archive

`unzip beats-dashboards-*.zip`

Change directories and run the load.sh script

`cd beats-dashboards-*`

`sh ./load.sh`

`cd ..`

Download the Filebeat Elasticsearch index template

`curl -O https://gist.githubusercontent.com/thisismitch/3429023e8438cc25b86c/raw/d8c479e2a1adcea8b1fe86570e42abab0f10f364/filebeat-index-template.json`

Upload the template to the filebeat index via curl

`curl -XPUT 'http://localhost:9200/_template/filebeat?pretty' -d@filebeat-index-template.json`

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

## Usage

All endpoint devices will need to be configured in order to send their logs to the Elastic Stack. Most network devices have a syslog feature built in. Some endpoints can take advantage of Filebeat. There's a lot of other methods to get this done as well, mostly using Logstash plugins - https://www.elastic.co/guide/en/logstash/6.2/input-plugins.html.

### Elasticsearch

Upload a template from a json file to be used with an index (filebeat)

`curl -XPUT 'http://localhost:9200/_template/filebeat?pretty' -d@filebeat-index-template.json`

### Kibana

Create index pattern

* Log into Kibana
* Configure an index pattern, "logstash-*" > Next
* Configure a timestamp, "@timestamp" > Create

### Configure pfSense to send logs (replace IP address appropriately)

*  Log into pfSense, Status > System Logs > Settings
* Enable 'Send log messages to remote syslog server'
* Remote log servers: '10.0.0.1:5140'

### Configure Filebeat on client (nginx jail)

Install Beats the package

`pkg install beats`

Configure with filebeat.yml, generally you will want to do the following

* uncomment and set the hosts with an appropriate IP address and port within the Logstash output section

`hosts: ["10.0.0.50:5044"]`

* specify the log files by commenting the "- /var/log/*.log" line and adding the following

`- /var/log/nginx/*.log`

* specify the document type by adding the following

`document_type: nginx-access`

Enable Filebeat via rc.conf

`sysrc filebeat_enable=yes`

Start Filebeat

`service filebeat start`

### Configure Filebeat on client (apache jail)

Install the Beats package

`pkg install beats`

Configure with filebeat.yml, generally you will want to do the following

* uncomment and set the hosts with an appropriate IP address and port within the Logstash output section

`hosts: ["10.0.0.50:5044"]`

* specify the log files by commenting the "- /var/log/*.log" line and adding the following

`- /var/log/httpd-access.log`

`- /var/log/httpd-error.log`

* specify the document type by adding the following

`document_type: apache-access`

Enable Filebeat via rc.conf

`sysrc filebeat_enable=yes`

Start Filebeat

`service filebeat start`

## Troubleshooting

### Networking

Verify all programs are listening: Elasticsearch (9200, 9300), Logstash (5140, 5044, 9600), Kibana (5601), and Nginx (80)

`sockstat -4 -l`

Use tcpdump to watch for traffic on port 5140 or IP, depending on what is being verified

`tcpdump port 5140`

`tcpdump host 10.0.0.50`

### Logstash

Run Logstash in debug mode to troubleshoot easier

`/usr/local/logstash/bin/logstash agent -f /usr/local/etc/logstash/logstash.conf --debug`

Validate the configuration file

`/usr/local/logstash/bin/logstash --configtest -f /usr/local/etc/logstash/logstash.conf`

### Elasticsearch

Verify Elasticsearch health with cURL

`curl -XGET "http://localhost:9200/_cat/indices"`

Get an index to verify details like activity and health (filebeat-*)

`curl -XGET 'http://localhost:9200/filebeat-*/_search?pretty'`
