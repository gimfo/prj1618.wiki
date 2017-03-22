# Etudier le rapport entre l'iOT et la Maintenance industrielle.
A partir des mots-clés suivants : 
* capteurs (source d'information)
* transmetteurs (transmission de l'information)
* persistance de l'information (stockage local ou déporté sur un serveur)
* traitement et analyse des données (publication et accès des données)

# Cibler des technologies
Evaluer la possibilité de les mettre en oeuvre avec des contraintes matérielles liées à notre environnement (limitation des coûts, réutilisation possible du matériel - cycle de vie)

# Questions concrètes à se poser
Lorsque l'on choisit une distribution linux à installer sur une carte raspberry, une librairie liée à un capteur, une technologie ou un protocole réseau, un langage de programmation, un logiciel, il faut prendre en compte ce que la solution, l'outil peut vous apporter à titre personnel, professionnel : c'est ce que j'appelle **capitaliser ou rentabiliser l'investissement temps** que l'on va consommer pour l'appliquer, le mettre en oeuvre, le maintenir, le faire évoluer. De manière générale, il faut donc faire un bilan de tout ce qui va nous aider à chaque étape de notre projet : caractéristiques ou fiches techniques, support constructeur ou apport d'une communauté sur le web, ouvrages (bibliothèque)

De manière générale, on doit motiver ses choix : 
Je fait le choix de travailler avec Raspbian sur Raspberry. Raspbian est basé sur DEBIAN, et pourra me servir si j'installe un PC avec un linux et une distribution DEBIAN. Une communauté  Française est bien présente avec DEBIAN. Ubuntu aussi basé sur DEBIAN serait tout aussi envisageable si l'ordinateur de bureau est privilégié car le déploiement d'Ubuntu n'est qu'à ses débuts.

# Faire des prototypes --> Démarche

## Choisir un dispositif à mettre en oeuvre : 

* capteur (détecteur de présence, photorésistance, mesure de luminosité, capteur de température, capteur d'humidité, etc), 

* un objet lié à une entrée extérieure (cellule infra-rouge, clavier, bouton poussoir, etc),

* un objet à commander (led 5V, led 12V, ampoule 220V, moteur, afficheur, etc),

## Etudier le fonctionnement du dispositif vis à vis de votre contrôleur (arduino, raspberry, module WIFI), sa mise en oeuvre concrète au niveau câblage et logiciel : 

* Phase théorique ou de compréhension : principe physique, capteur passif ou actif, protocole de communication, sécurité du dispositif, sécurité de l'utilisateur, test (comment provoquer un phénomène détectable par un capteur, action à mettre en oeuvre). Lister toutes les sources utiles

* Partie pratique ou hard : montage avec un schéma de câblage réalisé avec fritzing, nomenclature des composants avec la GMAO (ou le tableur de manière temporaire). Si vous modifiez un schéma issu d'une source, faites référence à votre base et les modifications apportées.

* Partie soft : programme test de départ (selon sources), liste des librairies ou composants logiciels nécessaires.

* Réflexion : réfléchissez à une ou plusieurs petites applications simples avec plusieurs dispositifs qui va vous donner l'occasion de traiter des problèmes d'analyse, de traitement, d'affichage et de stockage de données.

* Propager si possible votre réflexion en qualifiant votre prototype comme solution potentielle à intégrer ou non à votre projet final.



