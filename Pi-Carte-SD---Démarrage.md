# Système d'exploitation
Je dispose d'une carte SD modèle qui dispose déjà du système raspbian 8 jessie. Vous débuterez avec un clone de cette carte. Son _hostname_ (nom donné à la machine) est **binmod** et vous devrez le changer par Bx avec x à remplacer par n° de binôme. La procédure avec une carte SD vierge n'est donc pas urgente.
Pour modifier le hostname de votre carte, suivez les étapes ci-dessous
* Ouvrir un terminal de commande (icône avec une petite fenêtre sur fond noir avec le symbole >_)  

> pi@binmod est votre invite de commande.  

* Vous allez saisir la commande suivante  

```
sudo raspi-config
```

> Un écran permet de définir les paramètres de configuration de la carte. Par défaut, j'ai activé tout ce qui est nécessaire pour que l'on puisse travailler dans de bonnes conditions. Il faudra bien sûr que vous approfondissiez un peu ces paramétrages pour avoir une base de recherche sur SSH, I2C, SPI, etc.
> Dans l'immédiat, il faut changer le nom de machine _hostname_

* Sélectionner le point 7. Advanced options, puis le point A2. hostname. Saisir B2 si votre numéro de binôme est le 2

Une fois validé, vous pouvez sortir de l'écran de configuration
# Suite première installation (vous disposez de votre carte sd pour chaque binôme (on l'appellera binmod)
## Installation des modules senseHAT et des utilitaires python
```
sudo apt-get install sense-hat python-psutil
```
## Problèmes d'affichage
Selon que le raspberry soit connecté à un écran ou non, de type HDMI, DVI, VGA, il peut être nécessaire d'ajuster des paramètres dans le fichier [config.txt](https://www.raspberrypi.org/documentation/configuration/config-txt.md)

## Continuer l'installation avec des éléments ciblés et testés (voir carte SD fo01)

## Raspbian - Installation Raspberry en partant d'une carte SD vierge
### Ressources logicielles nécessaires : 
* Formater une carte SD -> [SD Card Formatter](https://www.sdcard.org/downloads/formatter_4/) 
* Graver une image système sur la carte SD -> [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/) 

### Téléchargement de l'image Raspbian
* Lien -> [Site Raspbian France](http://sourceforge.net/projects/win32diskimager/files/latest/download)

### Liens avec opérations détaillées
* Créez une carte SD Raspbian pour votre Raspberry Pi depuis Windows --> [Lien Site Raspbian-France](http://raspbian-france.fr/creez-carte-sd-raspbian-raspberry-pi-windows/)
* Installer Raspbian, premier démarrage et configuration --> [Lien](http://raspbian-france.fr/installer-raspbian-premier-demarrage-configuration/)

Rendre le démarrage automatique de VNC server : 
```
sudo systemctl enable vncserver-x11-serviced.service
```

## Linux Debian - Prio 4 (sauf si vous voulez un linux sur un PC)

Lien : [Installer Debian pas à pas](https://wiki.debian-fr.xyz/Installer_Debian_pas-%C3%A0-pas)
