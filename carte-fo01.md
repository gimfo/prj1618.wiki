# 10/2/2017 
[source](https://nodered.org/docs/hardware/raspberrypi)

Pour mettre à jour nodejs et node-red : 

```
bash <(curl -sL https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/update-nodejs-and-nodered
```
```
sudo wget https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/nodered.service -O /lib/systemd/system/nodered.service
sudo wget https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/node-red-start -O /usr/bin/node-red-start
sudo wget https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/node-red-stop -O /usr/bin/node-red-stop
sudo chmod +x /usr/bin/node-red-st*
sudo systemctl daemon-reload

```
Accéder au GPIO : 

``` 
sudo apt-get update && sudo apt-get install python-rpi.gpio
```


Pour lancer node-red au démarrage : `sudoc systemctl enable nodered.service`

[Installation de Firefox ESR]( sudo apt-get install firefox-esr )


# Source
[Source - Intallation node-js](http://thisdavej.com/beginners-guide-to-installing-node-js-on-a-raspberry-pi/) utilisée pour les étapes ci-dessous
## Pour Samba
sudo apt install -y samba

### Pour nodejs
uname -m
curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
sudo apt install nodejs

sudo npm install 