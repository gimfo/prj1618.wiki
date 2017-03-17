[Site Officiel](http://nodered.org/)

Node-red est installé par défaut
``` shell
#Démarrer le service node-RED
node-red-start 
#Activer le démarrage de node-RED au boot
sudo systemctl enable nodered.service
```

Code pour communiquer entre 2 pi (chacun joue le rôle de client et de serveur)
```
[{"id":"3296c619.88c05a","type":"ui_text_input","z":"5bb51125.a55c5","name":"","label":"Message à diffuser sur PI 67","group":"5673280b.1db238","order":0,"width":0,"height":0,"passthru":true,"mode":"text","delay":300,"topic":"","x":193,"y":930,"wires":[["65cf5f44.7b21e"]]},{"id":"65cf5f44.7b21e","type":"mqtt out","z":"5bb51125.a55c5","name":"Message émis par Ordi 1","topic":"ordi1/mess","qos":"","retain":"","broker":"ca2a5f29.41455","x":478,"y":931,"wires":[]},{"id":"99774000.e68d6","type":"mqtt in","z":"5bb51125.a55c5","name":"Env de HAT ordi 2 (IP 67 ici)","topic":"ordi2/env","qos":"2","broker":"71e2c6b9.05c568","x":195.5,"y":986.1500244140625,"wires":[["ff24c927.eb23b8"]]},{"id":"ff24c927.eb23b8","type":"ui_text","z":"5bb51125.a55c5","group":"5673280b.1db238","order":0,"width":0,"height":0,"name":"","label":"T° de HAT Pi - IP 67","format":"{{msg.payload}}","layout":"col-center","x":467.5,"y":988.3499755859375,"wires":[]},{"id":"5673280b.1db238","type":"ui_group","z":"","name":"Env","tab":"1998a0ec.86478f","disp":true,"width":"6"},{"id":"ca2a5f29.41455","type":"mqtt-broker","z":"5bb51125.a55c5","broker":"localhost","port":"1883","clientid":"","usetls":false,"compatmode":true,"keepalive":"60","cleansession":true,"willTopic":"","willQos":"0","willPayload":"","birthTopic":"","birthQos":"0","birthPayload":""},{"id":"71e2c6b9.05c568","type":"mqtt-broker","z":"","broker":"100.64.4.67","port":"1883","clientid":"","usetls":false,"compatmode":true,"keepalive":"60","cleansession":true,"willTopic":"","willQos":"0","willRetain":"false","willPayload":"","birthTopic":"","birthQos":"0","birthRetain":"false","birthPayload":""},{"id":"1998a0ec.86478f","type":"ui_tab","z":"","name":"Réseau","icon":"dashboard"}]
```
