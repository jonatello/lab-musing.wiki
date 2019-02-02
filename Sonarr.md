https://github.com/Sonarr/Sonarr/wiki/Installation-FreeBSD

### Configuration

Install the Sonarr pkg

`pkg install sonarr`

Enable Sonarr to start automatically

`sysrc 'sonarr_enable=YES'`

Start the service

`service sonarr start`

By default Sonarr listens on port 8989