# Suite première installation (carte sd binmod)
## Installation des modules senseHAT et des utilitaires python
```
sudo apt-get install sense-hat python-psutil
```


# Désinstaller les fichier _superflus_
## paquets superflus
`apt-get remove -y --purge desktop-base x11-common midori omxplayer scratch dillo xpdf galculator netsurf-common netsurf-gtk lxde-common lxde-icon-theme hicolor-icon-theme libpoppler19 ed lxsession lxappearance lxpolkit lxrandr lxsession-edit lxshortcut lxtask lxterminal xauth debian-reference-common fontconfig fontconfig-config fonts-freefont-ttf wolfram-engine dbus-x11 desktop-file-utils libxmuu1 libraspberrypi-doc`
## Dépendances inutlisées
`apt-get autoremove -y`
## Suppression du cache
`apt-get clean`
