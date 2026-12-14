# FPS_Online (nom provisoire)

Jeu de tir à la première personne en équipes, à jouer seul contre des IA ou à plusieurs en réseau.
Prototype gratuit, en cours de développement.

## [Télécharger la dernière version (Windows, 250 Mo)](https://github.com/Wyyllys/fps-online-telechargement/releases/latest/download/FPS_Online.exe)

![Le mode conquête](images/conquete.jpg)

## Ce qu'on y trouve
- **Conquête** : prendre et tenir les drapeaux, jusqu'à 12 contre 12 ; ou **combat par équipes**.
- Deux cartes : **Granges** (hameau, petites équipes) et **Méandre** (ville dans une boucle de rivière), avec des jeeps à l'essai sur Méandre.
- Quatre classes : Voltigeur, Mitrailleur, Secouriste, Guetteur, chacune avec son arme et son équipement (bazooka, munitions, soins, fumigènes) ; toutes ont un pistolet et des grenades.
- Le Secouriste relève les équipiers à terre ; la vie remonte seule quand on n'est plus touché.
- Mini-carte et grande carte : équipiers, adversaires signalés, tirs entendus.
- Des IA complètent les équipes et laissent leur place aux joueurs qui arrivent.
- Touches modifiables, au clavier comme à la souris ; axe vertical de la souris inversable.

## Lancer le jeu
Il n'y a rien à installer : un seul fichier, pour Windows 10 ou 11 en 64 bits.

Au premier lancement, Windows affiche un avertissement, car le jeu n'est pas signé : cliquer sur
« Informations complémentaires », puis « Exécuter quand même ». Pour vérifier que le fichier est bien celui
publié ici, son empreinte SHA-256 est donnée avec chaque version.

## Jouer à plusieurs
Tous les joueurs doivent avoir **la même version**.
- **Même réseau** : un joueur choisit « Héberger sur le réseau local », les autres tapent son adresse puis « Rejoindre ».
- **Par internet** : « Héberger sur internet » ouvre le port sur la box et affiche l'adresse à donner. Si la box
  refuse, ouvrir le port **47400 en UDP** vers le PC qui héberge. Le jeu par internet n'a pas encore été essayé.
- L'hôte doit autoriser le jeu dans le pare-feu de Windows.

## Licences
Fait avec [Godot Engine](https://godotengine.org) (licence MIT) ; les licences du moteur et de ses composants sont
dans `LICENCES.txt`. Images et textures générées avec Z-Image Turbo, modèles 3D avec Pixal3D, bruitages avec
Stable Audio 3 (Stability AI).
