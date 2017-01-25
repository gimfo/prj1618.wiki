# Système d'exploitation
Je dispose d'une carte SD modèle qui dispose déjà du système raspbian 8 jessie. Vous débuterez avec un clone de cette carte. Son _hostname_ est **binmod** et vous devrez le changer par Bx avec x à remplacer par n° de binôme. La procédure avec une carte SD vierge n'est donc pas urgente.
Pour modifier le hostname de votre carte, suivez les étapes ci-dessous
* Ouvrir un terminal de commande (icône avec une petite fenêtre sur fond noir avec le symbole >_)  

> pi@binmod est votre invite de commande.  

* Vous allez saisir la commande suivante  

`sudo raspi-config`





## Raspbian - Installation Raspberry avec une carte SD vierge
### Ressources logicielles nécessaires : 
* Formater une carte SD -> [SD Card Formatter](https://www.sdcard.org/downloads/formatter_4/) 
* Graver une image système sur la carte SD -> [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/) 

### Téléchargement de l'image Raspbian
* Lien -> [Site Raspbian France](http://sourceforge.net/projects/win32diskimager/files/latest/download)

### Liens avec opérations détaillées
* Créez une carte SD Raspbian pour votre Raspberry Pi depuis Windows --> [Lien Site Raspbian-France](http://raspbian-france.fr/creez-carte-sd-raspbian-raspberry-pi-windows/)
* Installer Raspbian, premier démarrage et configuration --> [Lien](http://raspbian-france.fr/installer-raspbian-premier-demarrage-configuration/)

Rendre le démarrage automatique de VNC server : `sudo systemctl enable vncserver-x11-serviced.service`

## Linux Debian
Lien : [Installer Debian pas à pas](https://wiki.debian-fr.xyz/Installer_Debian_pas-%C3%A0-pas)

[[Outils informatique de gestion|Outils informatique de gestion]]