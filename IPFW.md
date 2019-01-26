https://www.freebsd.org/doc/handbook/firewalls-ipfw.html

Enable IPFW

`sysrc firewall_enable=yes`

Create custom firewall rules, in this case we'll use "famp.ipfw.rules" which allows ports 22, 80, and 443 TCP traffic for SSH, HTTP, and HTTPS

`vi /etc/ipfw.rules`

Use custom firewall script rules within "/etc/ipfw.rules"

`sysrc firewall_script="/etc/ipfw.rules"`

Enable firewall logging

`sysrc firewall_logging="YES"`

Start IPFW

`service ipfw start`