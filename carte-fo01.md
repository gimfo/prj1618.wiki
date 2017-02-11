# 11/2/2017 
[source](https://nodered.org/docs/hardware/raspberrypi)

Pour mettre à jour nodejs et node-red : 

```
sudo bash <(curl -sL https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/update-nodejs-and-nodered
```

Installation de node-red-admin : `sudo npm install -g node-red-admin`

Accéder au GPIO : `sudo apt-get update && sudo apt-get install python-rpi.gpio`

Installer MQTT : `sudo apt-get install mosquitto mosquitto-clients python-mosquitto`

désintaller node-red-ui : 
```
cd ~/.node-red
sudo npm uninstall node-red-contrib-ui
```
Installation de dashboard : `sudo npm i node-red-dashboard`

## Compatibilité WIFI avec l'ESP8266 : mettre à jour les paquets

```
sudo /etc/init.d/mosquitto stop 
sudo apt-get --purge remove mosquitto mosquitto-clients python-mosquitto
wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key
sudo apt-key add mosquitto-repo.gpg.key
cd /etc/apt/sources.list.d/
# ancienne version de RASPBIAN : sudo wget http://repo.mosquitto.org/debian/mosquitto-wheezy.list
sudo wget http://repo.mosquitto.org/debian/mosquitto-jessie.list
apt-get update
apt-cache search mosquitto
apt-get install mosquitto
```

## Vérifications

status de mosquitto : `sudo /etc/init.d/mosquitto status`

lister les ports ouverts : `netstat -uta`



# non sûr
```
sudo wget https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/nodered.service -O /lib/systemd/system/nodered.service
sudo wget https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/node-red-start -O /usr/bin/node-red-start
sudo wget https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/node-red-stop -O /usr/bin/node-red-stop
sudo chmod +x /usr/bin/node-red-st*
sudo systemctl daemon-reload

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