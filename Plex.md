### Configuration

Update the jail

`pkg update`

`pkg upgrade`

Install the Plex package

`pkg install plexmediaserver`

Enable Plex via rc.conf

`sysrc plexmediaserver_enable=yes`

Start Plex

`service plexmediaserver start`

Browse to the IP of the jail and add libraries (%IPAddress%:32400/web)