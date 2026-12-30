# FPS_Online (nom provisoire)

Jeu de tir à la première personne en équipes, à jouer seul contre des IA ou à plusieurs en réseau.
Prototype gratuit, en cours de développement.

## Télécharger la dernière version
- [**Windows** (648 Mo)](https://github.com/Wyyllys/fps-online-telechargement/releases/latest/download/FPS_Online.exe)
- [**Linux** (451 Mo)](https://github.com/Wyyllys/fps-online-telechargement/releases/latest/download/FPS_Online_linux.tar.gz)

![Le mode conquête](images/conquete.jpg)

## Ce qu'on y trouve
- **Conquête** : prendre et tenir les drapeaux, jusqu'à 24 contre 24 ; ou **combat par équipes**.
- **Défense du fort** : tous ensemble contre des vagues de créatures qui surgissent de partout, sur la carte **Bastion** ; défenses à monter, brèches à relever, extraction à la fin.
- Sept autres cartes : **Granges** (hameau, petites équipes), **Méandre** (ville dans une boucle de rivière), **Quartier** (bourg et champs d'après
  un lieu réel, maisons où l'on entre), **Libercourt** (ville minière en pente, drapeaux à prendre dans l'ordre), **Grise-Lame** (assaut d'une plage par étapes, canons à détruire), et deux cartes d'infanterie
  d'après des lieux réels : **Usine** (bâtiments, cour et maison) et **Le Moulin** (maison entourée par la rivière et vieux moulin).
- **Véhicules** sur Méandre, Quartier et Libercourt : jeep, VBT à tourelle et char, conduits depuis leur poste de pilotage ; zones de ravitaillement pour
  les réparer et refaire leurs munitions ; les IA s'en servent aussi.
- **Décor destructible** : végétation, objets, murets et bâtiments ; murs, vitres, planchers et toits se cassent par pans, et tous les joueurs voient la même ruine.
- Cinq classes : Voltigeur, Mitrailleur, Secouriste, Guetteur, Forces spéciales, chacune avec son arme et son équipement (bazooka, munitions, soins, fumigènes, C4) ; toutes ont un pistolet et des grenades.
- **Escouades** de quatre : réapparaître sur un membre, changer d'escouade ou créer la sienne ; les IA jouent aussi en escouade.
- On rampe, on glisse ou on plonge en pleine course, on saute par les fenêtres, on nage et on escalade les berges.
- Annonces de duels, de séries et d'exploits : tir à la tête, très loin, dernier debout…
- Le Secouriste relève les équipiers à terre ; la vie remonte seule quand on n'est plus touché.
- Mini-carte et grande carte : équipiers, adversaires signalés, tirs entendus.
- Des IA complètent les équipes, attaquent en groupe et laissent leur place aux joueurs qui arrivent ; on peut changer de camp en cours de partie.
- À la fin d'une manche, l'hôte choisit la partie suivante (carte, mode, IA, tickets) et tout le monde suit.
- Touches modifiables, au clavier comme à la souris ; sensibilité de la souris réglable, axe vertical inversable.

## Lancer le jeu
Il n'y a rien à installer.

**Windows** 10 ou 11 en 64 bits : un seul fichier. Au premier lancement, Windows affiche un avertissement, car le jeu n'est pas signé : cliquer sur
« Informations complémentaires », puis « Exécuter quand même ». Pour vérifier que le fichier est bien celui
publié ici, son empreinte SHA-256 est donnée avec chaque version.

**Linux** en 64 bits, avec une carte graphique compatible Vulkan : extraire l'archive (`tar xzf FPS_Online_linux.tar.gz`), puis lancer
`FPS_Online/FPS_Online.x86_64`. Encore peu essayée.

## Jouer à plusieurs
Tous les joueurs doivent avoir **la même version** ; Windows et Linux jouent ensemble.
- **Même réseau** : un joueur choisit « Héberger sur le réseau local », les autres tapent son adresse puis « Rejoindre ».
- **Par internet** : « Héberger sur internet » ouvre le port sur la box et affiche l'adresse à donner. Si la box
  refuse, ouvrir le port **47400 en UDP** vers le PC qui héberge. Le jeu par internet n'a pas encore été essayé.
- L'hôte doit autoriser le jeu dans son pare-feu.

## Licences
Fait avec [Godot Engine](https://godotengine.org) (licence MIT) ; les licences du moteur et de ses composants sont
dans `LICENCES.txt`. Images et textures générées avec Z-Image Turbo, modèles 3D avec Pixal3D, bruitages avec
Stable Audio 3 (Stability AI). Cartes Quartier (données reçues le 14/12/2026), Usine (21/12/2026) et Le Moulin d'après les données de l'IGN (BD TOPO, RGE ALTI, BD ORTHO),
licence ouverte Etalab 2.0.
