# 10/2/2017 
[source](https://nodered.org/docs/hardware/raspberrypi)

`bash <(curl -sL https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/update-nodejs-and-nodered)`

# Source
[Source - Intallation node-js](http://thisdavej.com/beginners-guide-to-installing-node-js-on-a-raspberry-pi/) utilisée pour les étapes ci-dessous
## Pour Samba
sudo apt install -y samba

### Pour nodejs
uname -m
curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
sudo apt install nodejs

sudo npm install 