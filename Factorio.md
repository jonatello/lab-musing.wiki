Note that this does require Linux binary compatibility, so on your host set "enable_linux=yes" within "rc.conf". If you're using FreeNAS, you would go under System > Tunables > Add Tunable, and add an entry with variable set to "linux_enable", value set to "yes", and type set to "rc.conf".

### Configuration

Enable Linux ABI support via rc.conf (sometimes called Linux emulation)

`sysrc linux_enable=yes`

Install wget and then download the latest headless version of Factorio (I had to force wget to not check the certificate they are utilizing)

`pkg install wget`

`wget https://www.factorio.com/get-download/latest/headless/linux64 --no-check-certificate -O factorio.tar.gz`

Create the "opt" directory and uncompress the package to this location, remove the original compressed package

`mkdir /opt`

`tar -xvf factorio.tar.gz -C /opt`

`rm -rf factorio.tar.gz`

Add the factorio user

`adduser factorio`

Make a copy of the default server config file to be used

`cp /opt/factorio/data/server-settings.example.json /opt/factorio/data/server-settings.json`

Replace the token with your actual player token (replace "ReplaceMe")

`sed -i '' 's/"token": ""/"token": "ReplaceMe"/g' /opt/factorio/data/server-settings.json`

Set the factorio user to be the owner of the factorio directory

`chown -R factorio:factorio /opt/factorio`
