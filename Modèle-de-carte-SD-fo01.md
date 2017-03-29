# 11/2/2017
 
[source](https://nodered.org/docs/hardware/raspberrypi)

## Pour mettre à jour le Pi3 avec nodejs et node-red avec les dernières versions : 

```
bash <(curl -sL https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/update-nodejs-and-nodered)

```

Activation de node-red au démarrage : `sudo systemctl enable nodered.service`

Installation de node-red-admin : `sudo npm install -g node-red-admin`

Accéder au GPIO : `sudo apt-get update && sudo apt-get install python-rpi.gpio`

Installer MQTT : `sudo apt-get install mosquitto mosquitto-clients python-mosquitto`

désintaller node-red-ui (afin de disposer de l'ui dashboard à installer après avoir désinstallé node-red-ui : 
```
cd ~/.node-red
sudo npm uninstall node-red-contrib-ui
```
Installation de dashboard : `sudo npm i node-red-dashboard`

Installation de bigtimer (on est supposé être encore dans le dossier node-red : `sudo npm install node-red-contrib-bigtimer`

## Communication Arduino - Pi3 et Node-rd

sudo apt-get install arduino

Connectez l'arduino, lancez l'ide à partir du menu programmation. Faire un test avec un exemple

Pour la communication entre arduino et node-red : `sudo npm install node-red-node-arduino`

Pour communiquer avec la liaison série : `sudo npm install node-red-contrib-gpio`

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

## Vérifications à faire pour vérifier que tout se passe bien

status de mosquitto : `sudo /etc/init.d/mosquitto status`

lister les ports ouverts : `netstat -uta`

### Pour lancer node-red au démarrage : 

```sudoc systemctl enable nodered.service```
