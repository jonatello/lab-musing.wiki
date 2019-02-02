OpenVAS is an open source Vulnerability Assessment Scanner. I'm actually still running into this. For some reason I specified that an iocage jail using 11.1 and VNET networking was necessary.

## Configuration:

Update the jail

`pkg update && pkg upgrade`

Install the OpenVAS 9 packages

`pkg install openvas9`

### Configure Redis

Enable redis via rc.conf

`sysrc redis_enable=yes`

Configure redis to use a unixsocket /tmp/redis.sock with permissions 700

`sed -i '' 's/# unixsocket \/tmp\/redis.sock/unixsocket \/tmp\/redis.sock/' /usr/local/etc/redis.conf`

`sed -i '' 's/# unixsocketperm 700/unixsocketperm 700/' /usr/local/etc/redis.conf`

Start Redis

`service redis start`

### Configure OpenVAS GSAD

Run the OpenVAS Scanner daemon

`openvassd`

Sync the NVT, SCAP, and CERT databases

`greenbone-nvt-sync`

`greenbone-scapdata-sync`

`greenbone-certdata-sync`

Enable OpenVAS Scanner, OpenVAS Manager, and Greenbone Security Assistant Daemon via rc.conf

`sysrc openvassd_enable=yes`

`sysrc openvasmd_enable=yes`

`sysrc gsad_enable=yes`

Restart the OpenVAS Scanner

`service openvassd restart`

Restart the OpenVAS Manager

`service openvasmd restart`

`openvasmd --rebuild --progress`

Start the OpenVAS web interface

`service gsad start`

Install print/texlive-texmf package for exporting reports to PDF

`pkg install texlive-texmf`

This is where I'm at right now. Currently the openvassd and gsad daemons are running but openvasmd is not...

I noted this down for some reason, I don't remember why.

`pkg install texlive-texmf`

### Usage

Create a new user, in this case, jonatello

`openvasmd --create-user=jonatello`

`openvasmd --user=admin --new-password=%Password%`

## Troubleshooting

Rebuild the OpenVAS Manager

`openvasmd --rebuild --progress`

Restart the OpenVAS Scanner, OpenVAS Manager, and Greenbone Security Assistant Daemon

`service openvassd restart`

`service openvasmd restart`

`service gsad restart`