# Historique et raisonnement (pour l'historique)

Depuis la refonte du site en P21, il était hébergé sur AWS (Amazon Web Services). 
Chaque année, le.a respo RSI se créait un compte AWS et utilisait son année d'hébergement gratuit pour faire tourner le site. Plusieurs microservices AWS différents étaient utilisés pour mettre en communication les différents éléments constitutifs du site (frontend, backend, BDD | principalement des instances ECS et des buckets ?). 

Le choix d'AWS avait été fait pour trois raisons principales :

* Hébergement gratuit du site tant qu'on pouvait rester dans le free tier chaque année
* Volonté du respo de l'époque de monter en compétences sur l'infrastructure cloud, et possibilité pour les futur.e.s respos de faire de même
* Puisque le.a respo devait redéployer l'entièreté du site à la passation du fait de la durée du free tier limitée à 1 an, iel devait monter très vite et efficacement en compétence sur l'architecture générale du site, et pouvait ensuite plus facilement le modifier ou ajouter de nouvelles fonctionnalités.

Néanmoins, cette solution entraînait plusieurs contraintes :

* Nécessité de créer un nouveau compte AWS free tier chaque année, ce qui n'est pas forcément possible (si tous les membres du pôle ont déjà utilisé leur année gratuite d'AWS, par exemple)
* Redéploiement entier du site, des certificats associés etc. chaque année, ce qui demande un investissement significatif après la passation (de mai à août en particulier) et dont la faisabilité par des personnes sans compétence préalable en déploiement n'avait pas été vérifiée, ce qui pouvait être source de pression.
* Conséquence du dernier point : volonté moins importante des pôles RSI de travailler à l'implémentation de nouvelles fonctionnalités dans le site après s'être pris la tête sur le déploiement de ce dernier (aka claquage, compréhensible vu la galère que pouvait être le déploiement).

Après une passation P22 -> P23 chaotique du point de vue RSI, qui allait aboutir à un hébergement par la DSI des Mines, la décision a été prise de migrer l'hébergement du site sur Rézal. Pourquoi ?

* Plus de contrôle sur l'hébergement, qui permet d'effectuer des modifications sur le site beaucoup plus rapidement que si le pôle RSI devait attendre les autorisations de la DSI (et ce à chaque modification, ou alors cela demandait que la DSI accorde des permissions fortes au pôle RSI, ce qui n'a pas été jugé probable).
* La possibilité avait déjà été évoquée par les pôles RSI P21 et P22.
* Une intersection Rézal/Pôle RSI existait en P22, et donc les compétences étaient à peu près là.

La présentation de l'architecture et de la procédure de déploiement qui suit est le résultat de cette migration.

# Architecture

![Schéma de l'architecture de déploiement sur Rézal](https://raw.githubusercontent.com/bda-mines-paris/.github/refs/heads/main/architecture_bda_rezal.png)

# Tutoriel de déploiement

Dans cette section, je détaille plus ou moins tout ce que j'ai fait pour déployer le site sur Rézal.

## Création des VMs et installation des packages

* Aller sur proxmox (`10.20.1.56:8006`) et se connecter (demander aux Rézaleu.x.ses pour les ids)
* Pour créer une VM : Create VM en haut à droite, j'ai choisi Debian 11, tout laisser par défaut ensuite sauf les caractéristiques techniques (coeurs CPU, mémoire RAM, mémoire disque), ajuster les paramètres en fonction d'à quel point vous voulez une machine puissante (j'ai mis 4 coeurs, 8 Go de RAM et 100 Go de disque dur si je dis pas de bêtise, augmenter si le site est régulièrement surchargé ou si le DD est régulièrement plein)

Une fois les VM crées, je recommande de suivre le tutoriel dans la documentation Rézal sur l'hyperviseur (aka proxmox), mais en gros :

### Ajout d'une IP statique

La VM est créée et elle est sur le réseau, mais actuellement elle n'a pas d'IP fixe, c'est le principe du DHCP. Or nous on a besoin d'une IP qui ne bouge pas pour pouvoir mettre en place des routes qui seront toujours valides (i.e. "quand tu reçois une requête vers bda.rezal-mdm.com, envoie-là sur **cette machine**).
Pour configurer une IP statique :
* Sur pfsense (donc sur Hadès), aller dans l'onglet Services -> DHCP Leases et repérer l'adresse MAC de la machine considérée grâce à son `hostname`. La copier.
* Aller ensuite dans Services -> DHCP Server et ajouter une IP statique en bas (bouton "Add"), mettre l'IP que vous voulez parmi celles non déjà utilisées, et la lier à l'adresse MAC que vous avez copiée.
* Sur la machine considérée, modifier ensuite le fichier `/etc/network/interfaces` en adaptant celui de la machine Cerbère (c'est celle qui héberge le site du Rézal) avec l'IP que vous avez entrée dans pfsense.
* Reboot

_NB : je sais pas pourquoi mais sur les VMs que j'ai créées, le services "network interfaces" n'arrive pas à se lancer, mais c'est pas grave parce que la machine est quand même bien connectée au Rézal._

### Configuration d'apt et installation des packages

Pour installer des packages, Debian utilise `apt`, et il faut le configurer. Pour ça, il faut modifier la liste des sources `apt` (c'est un fichier texte avec des liens et des options de config pour savoir où chercher les packages)
* voir [cet exemple](https://wiki.debian.org/fr/SourcesList#Exemple_de_sources.list) et remplacer `bookworm` par le nom de la version de Debian que vous avez installé (pour Debian 11 par exemple, c'est `bullseye`)
* Exécuter la commande `apt update`

Une fois que vous avez `apt` configuré, vous pouvez installer tous les packages que vous voulez, en particulier :
* `ssh` pour pouvoir utiliser `scp` pour transférer un backup de la BDD par exemple
* `nodejs` ou `angular` 
* git

Je ne détaillerai pas la configuration de ssh ici mais c'est très facilement trouvable sur Internet.

_NB : si vous voulez transférer des fichiers depuis un ordi hors Rézal, le plus simple c'est de `scp` le fichier sur Hades, puis `scp` depuis Hades vers la machine considérée._

## Instructions par machine

### Backend

Le backend c'est assez simple. Il va falloir :

* Cloner le repo du backend sur la machine (`git clone https://github.com/bda-mines-paris/website-backend` après avoir installé git)
* Installer `node.js` : [suivre les instructions officielles](https://nodejs.org/en/download/package-manager/current). Je recommande d'utiliser `fnm` comme indiqué, c'est beaucoup plus simple. Attention au numéro de version, si jamais certains packages refusent de s'installer ensuite à cause d'une version trop récente de Node.js, installer une version plus vieille (pareil suivre les instructions).
* Suivre les instructions sur [le wiki du backend](https://github.com/bda-mines-paris/website-backend/blob/main/doc/startup.md) pour installer les packages nécessaires.

Ensuite, il faut mettre en place la base de données. On utilise `mariadb`. C'est comme `mysql` mais open-source je crois, en tout cas ça se base sur le même code.
* Installer `mariadb` : suivre [ce tutoriel bien fait](https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-debian-11). Au cas où il est down : `apt install mariadb-server` puis `mysql_secure_configuration`
* Créer une `database` : `mariadb -u root` puis exécuter `CREATE DATABASE [nom de la BDD]`
* [Créer un utilisateur](https://mariadb.com/kb/en/create-user/) et lui donner les privilèges `SELECT, INSERT, UPDATE, DELETE` sur toutes les tables de cette `database` : 
```{sql}
CREATE USER [username]@'localhost' IDENTIFIED BY '[password]'

GRANT SELECT, INSERT, UPDATE, DELETE ON [nom de la database].* TO [username]@'localhost'

FLUSH PRIVILEGES
```

Ensuite, transférer un backup de la BDD (un `.sql`) sur la machine et exécuter la commande :
```
mysql -u root -p [nom de la BDD] > [nom du backup].sql
```
Celle-ci va ajouter toutes les données (tables, entrées...) à la database créée à partir du backup. Eventuellement redémarrer mariadb : `systemctl restart mariadb` pour vérifier que tout fonctionne bien.

Enfin, il faut configurer le fichier .env avec tous les paramètres du backend. Adapter une version précédente. Le `hostname` est `localhost`. Pour le modifier (ou le créer), utiliser `nano .env` à la racine du backend. (`nano` est un éditeur de texte sur Linux facile d'utilisation).

Utiliser `node index.js` à la racine du backend pour vérifier que tout se passe bien. Normalement, les messages 'Successfully connected to ...' devraient s'afficher pour la BDD du BDA et la BDD du portail.

_NB : Si vous avez des erreurs `ERR_CONNECTION_REFUSED` ou équivalent, il faut peut-être ajouter `http://` devant les hostnames._

Ensuite, optionnel mais très pratique : créer un service pour que le backend se lance automatiquement au démarrage de la VM en arrière-plan. Voir `systemd`, il faut trouver le dossier d'installation de `node.js` puis faire un service qui lance la commande `[chemin vers Node] [chemin vers index.js]` avec comme working directory le dossier de `index.js` (pour pouvoir lire le `.env`)