# Quickstart

1. Cloner les repos `website-backend` et `website-frontend`, puis suivre les instructions des 2 READMEs pour pouvoir développer en local. La documentation du code se fait sur les READMEs respectifs. Cette page ne sert qu'à expliquer le fonctionnement de l'hébergement.

2. S'assurer que tout marche bien en local

3. Lire et exécuter la partie "Hébergement du site"

4. Lire et exécuter la partie "Onboarding - nouveau mandat"


# Hébergement du site

Le site est hébergé grâce à Amazon Web Services. A chaque passace BDA, le respo RSI doit créer son propre compte AWS, et "re-mettre" en place son site.


<details>
<summary><b>Pourquoi est-ce qu'on doit refaire à chaque passace ?</b></summary>

---

C'est un choix que j'ai effectué cette année. Voici les options disponibles:

*(attention, le prix ne prend pas en compte le nom de domaine [bda-minesparis.fr](bda-minesparis.fr) (12€/an))*
1. Tout mettre sur AWS (le frontend, le backend, la BDD (base de données)). C'est l'option que j'ai mis en place pendant le mandat P21.
  - **Prix:** en gros, <10€/an la preimère année. Par contre, il faut refaire un compte et la configuration chaque année.
  - **Avantages**:
    - Avec les services disponibles, en les utilisant bien, la performance du site est inégalable
    - Permet d'apprendre beaucoup, si on est intéressé par le dev web: outils plus complexes (comme CloudFront), sensibilisation a des bonnes pratiques qu'on a pas avec les méthodes artisanales, intéressant pour un CV (beaucoup de monde utilise AWS !), etc..
  - **Désavantages**: 
    - Il faut remettre en place le système chaque année, donc un peu (mais pas trop) d'investissement de votre part
    - Pas compatible avec un boycott Amazon (AWS c'est leur source principale de revenus :cry:)

2. Mettre le backend sur **AWS**, et le frontend + BDD sur **alwaysdata**
  - **Prix:** 0€/an
  - **Avantages**:
    - Gratos
  - **Désavantages**:
    - Plus de latence
    - On doit quand même reconfigurer l'hébergement du backend chaque année, mais 

3. Trouver un autre service qui nous permettrait de ne pas avoir à refaire des trucs chaque année. J'ai pas essayé, mais il faudrait !
  - **Prix:** ??/an
  - **Avantages**:
    - Une passace plus sereine pour le respo
  - **Désavantages**
    - Dur de trouver qqchose à moins de 50€/an. Quelques exemples:
      a. Utiliser entièrement **alwaysdata**, il est possible de tout mettre dessus (front + back + bdd) mais si ça prend plus de 100MB  il faut payer 7€/mois
      b. Utiliser DigitalOcean, l'offre la moins chère c'est 4€/mois

---

</details>

Prérequis:
  - Un compte AWS (oui, il faut mettre une carte bancaire)
    - Mettez la langue en anglais si ce n'est pas le cas pour pouvoir mieux suivre (de toute façon en info c'est toujours mieux d'avoir les messages en anglais pour pouvoir faire des recherches google)
  - Des connaissances en dev web (je n'explique pas grand chose, c'est plus une liste de tâches qu'un tuto ou guide)
    - Si vous avez du mal, c'est normal. Posez des questions à Google ou aux anciens respos. Bon courage !

Disclaimers: 
  - Si vous trouvez que j'ai ultra-simplifié/dit des choses fausses, c'est normal j'ai la flemme. C'est par contre normalement suffisant comme info pour débuter, quand on a déjà des connaissances générales en webdev
  - Quand je parle parfois de sécurité, évidemment dans notre cas c'est un "overkill", on a pas besoin d'avoir un truc aussi complexe que ça pour un simple site BDA (surtout quand on sait que ya 1 an les mdp étaient en clair sur Github...). C'est juste pour apprendre et avoir des bons réflexes, et être plus proche de comment ça se fait « en vrai ».

## Architecture générale

- **Frontend**: Angular + SCSS
- **Backend**: NodeJS
- **BDD**: MySQL

On utilise pour chaque composant un service AWS différent.
Le schéma et les étapes principales sont expliquées ici: https://codeburst.io/deploy-angular-2-node-js-website-using-aws-1ac169d6bbf, mais j'ai tout retranscrit pour notre cas particulier.

## Note importante
Il me semble que le HTTPS n'est pas prit en charge par défaut, il faut donc être très prudent.  
Le site ne devrait pas être accessible au public tant que le HTTPS n'est pas mit en place  
Les mots de passe ne circulent pas en clair mais ils seront quand même interceptable.  
Utiliser uniquement des faux mdp du genre azerty pour tester le fonctionnement du site.  
Voir la section sur Cloudfront ci-dessous pour configurer le https.

## Frontend: S3 Bucket

Les "bucket" AWS permettent de servir des fichiers "statiques" (HTML/CSS/JS pour le frontend). C'est donc là-bas que l'on va mettre les fichiers générés par Angular, les photos du site, etc.

<details>
<summary><b>Configurer le S3 Bucket</b></summary>

---

1. **Création:** tout par défaut, sauf:

   a. Choisir comme nom `bda-frontend-p22`

   b. Choisir eu-west-3 (Paris) pour l'*AWS Region*

   c. S'assurer que *Block all public access* n'est **pas** sélectionné (on veut qu'il soit public, c'est normal que AWS te mette en garde)


2. **Post-création:** une fois que vous avez créé le bucket
   a. Aller dans *Properties*, puis éditer vers la fin *Static website hosting*:
      - Vérifier que c'est activé
      - Le type d'hébergement c'est *Host a static website*
      - Mettre `index.html` comme *Index document*
      - Mettre `index.html` comme *document d'erreur* (pour que les routes d'angular fonctionnent)

  b. Aller dans *Permissions*, puis modifier la *Bucket policy* pour qu'elle soit égale à:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::bda-frontend-p22/*"
        }
    ]
}
```

3. **Comment y ajouter des objets ?**
   - Utiliser l'interface en ligne (beaucoup plus simple)
   - Utiliser le AWS CLI pour le faire depuis la ligne de commande
     - Moi j'utilise `aws s3 cp ./build/ s3://bda-frontend-p21/ --recursive` pour envoyer les fichiers générés par Angular dans `build/`. Il faut avant cela se login sur le AWS CLI.

---

</details>


## Backend: EC2 Instance

Les "EC2" sont (pour simplifier) des petits serveurs sur lesquels on va pouvoir exécuter notre module avec `node`.


<details>
<summary><b>Configurer l'EC2</b></summary>

---

1. **Création:** tout par défaut, sauf:

   a. Choisir un nom logique

   b. Dans *Key pair (login)*, il faut *Create a new key pair*. Cette clé te permettra de te login sur ton serveur, pour y avoir accès (remplace le mot de passe) ! Il ne faut donc pas perdre le fichier `blabla.pem` qui te sera donné, et il ne faudra *jamais la partager*. 

   c. Dans la section *Network settings*, il faut activer *Allow HTTPS traffic from the internet* et *Allow HTTP traffic from the internet*, pour que l'on puisse recevoir des requêtes (en plus de *Allow SSH traffic from Anywhere*)
      - Noter le nom du *Security group* créé

2. **Comment se connecter ?**
   a. Dans le dossier où `<nom_de_la_clé>.pem` est stocké, on peut exécuter `ssh -i <nom_de_la_clé>.pem ec2-user@XX.XXX.XX.X`, en replaçant XX.XXX.XX.X par la *Public IPv4 address* qu'on trouve dans *Instance Summary*. (sur Windows, utiliser Putty peut simplifier les choses si on a des erreurs sur les droits d'accès de la clé)
   b. On se retrouve alors sur une ligne de command Linux: on est sur le serveur ! 
   c. Alternative: on peut accéder à la ligne de commande directement depuis l'interface AWS avec un shell en ligne.


3. **Post-création:** 
   a. En se connectant en SSH ou avec le shell en ligne, on peut lancer le serveur temporairement avec `node index.js` mais ce n'est pas la solution pour créer un serveur permanent (juste pour débugger vite fais)
   b. Pour créer un serveur permanent: https://levelup.gitconnected.com/deploying-a-node-app-on-amazon-ec2-d2fb9a6757eb (voir section 4):
      - Installer pm2: `npm install -g pm2`
      - `pm2 start app.js
      - `pm2 save`
      - `pm2 startup` et recopier la commande qui s'affiche pour que le serveur se relance automatiquement à chaque redémarrage de l'instance
      - Utiliser `pm2 logs` pour continuer de voir les console.log dans la console

---

</details>


## Base de données: RDS

Un service proposé par AWS pour héberger des bases de données, en particulier on peut mettre une BDD MySQL. Ce qui est cool, c'est qu'ils font aussi des backups réguliers, les mises à jour, etc. 

<details>
<summary><b>Configurer la RDS</b></summary>

---
0. **Prérequis important**: Créer un groupe de paramètres (https://stackoverflow.com/questions/34203399/lower-case-table-names-setting-in-amazon-rds): 

   a. Accéder au menu de création sur le coté gauche

   b. Cliquer sur créer un groupe de paramètres, lui donner un nom et une description, valider

   c. Trouver le champ `lower_case_table_names` et lui mettre la valeur 1, sauvegarder.

   d. Il sera important de spécifier ce groupe de paramètres *à la création* de la base (on ne peut pas le modifier après coup)

1. **Création:** tout par défaut, sauf:

   a. Choisir *Standard Create*

   b. Sélectionner *MySQL* (et pas Aurora, enfin ça devrait marcher aussi mais je n'ai pas essayé)

   c. Dans la section *Availability and durability*, choisir *Single DB instance* (l'option par défaut n'est pas gratuite)

   d. Choisir un nom logique

   e. Choisir un *Master Password*, et s'en rappeler !

   f. Dans *Connectivity*, choisir *Connect to an EC2 compute resource*. Ensuite, dans *EC2 instance*, utiliser le menu déroulant pour choisir l'EC2 qu'on a créé tout à l'heure. _Cela veut dire qu'on ne pourra accéder à la BDD que depuis l'EC2, ce qui est le plus sécurisé._

   g. A l'endroit où ils proposent de choisir le type de machine, sélectionner `db.t3.micro`, ce qui nous suffira amplement

   h. Accéder a la section *Configuration supplémentaire* tout en bas de la page de création (juste au dessus du bouton valider et des sections sur le pricing

   i. Donner le nom de la base de données (j'ai choisi `bda` simplement)

   j. Sélectionner le groupe de paramètre créé précédemment, et enfin valider la création

2. **Comment se connecter ?**

   a. Sur Windows, j'utilise MySQLWorkbench, il suffit de créer une connexion par un tunnel ssh:
      - A la création d'une nouvelle connexion, sélectionner "standard TCP/IP over SSH
      - Remplir la partie SSH avec les informations du ec2 (donner l'adresse IP pas l'url) 
      - Le MySQL Hostname est l'URL donnée a l'instance RDS ("point de terminaison" quand on clique dessus sur l'interface AWS)
   b. Sur d'autres OS, ou si on veut pas utiliser MySQLWorkench, on peut tenter en ligne de commande: Il faut passer par un tunnel ssh car l'instance RDS est accessible uniquement depuis ec2, je vous laisse trouver comment faire, je suis faible je choisi la GUI.

      - Dans le dossier où `<nom_de_la_clé>.pem` est stocké, on peut exécuter `ssh -i <nom_de_la_clé>.pem ec2-user@XX.XXX.XX.X`, en replaçant XX.XXX.XX.X par la *Public IPv4 address* qu'on trouve dans *Instance Summary*.
      - On se retrouve alors sur une ligne de command Linux: on est sur le serveur ! 

3. **Post-création:**  Avec MySQLWorkbench: se connecter et copier le contenu du fichier dbTables.sql pour créer les tables (vides) ou bien utiliser le fichier dump.sql (fourni par le mandat précédent) pour restaurer les tables et leur contenu.

---

</details>

### Utilisation
- Les tables intéressantes sont celles qui ont le préfixe `new*`, le reste ne sert à rien (elles sont documentées dans le README de `website-backend`)

### Accès à la BDD à distance
- Pour des mesures de sécurité, la connection MySQL ne peut se faire directement que depuis l'EC2, comme vous avez vu dans la configuration
  - Cependant, vous pouvez passer par un « tunnel SSH » pour pouvoir visualiser, avec **MySQL Workbench**, la BDD: https://aws.amazon.com/premiumsupport/knowledge-center/rds-mysql-ssh-workbench-connect-ec2/
  - Pour pouvoir développer en local, un article similaire: https://aws.amazon.com/premiumsupport/knowledge-center/rds-connect-using-bastion-host-linux/



## Autres services

C'est les services qui vont permettre de tout lier ensemble. Lie le nom de domaine, redirige les requêtes vers l'EC2 ou le bucket en fonction de leur nature, etc. En bonus, cloudfront a un système de cache très performant, même si c'est tout un peu overkill.

### Cloudfront / DNS
Il est possible d'accéder au site web via l'url bda-minesparis.fr si le bucket s3 est nommé identiquement, cette façon de faire ne permet pas l'accès en https, il faut donc passer par Cloudfront.  

Il faut grosso modo suivre le guide de l'article qui présente assez bien comment définir l'accès à l'api (en https, les navigateurs bloquent les requêtes non sécurisées vers des url différentes, il faut donc que l'api soit accessible via l'url bda-minesparis.fr/api/*)

Il est probable que vous ayez des erreurs "CNAME déjà utilisé par une autre ressource", bah bonne chance  

Commencez par créer une distribution cloudfront normale reliée au bucket s3, vous devriez être capable d'accèder au site via une url "*****.cloudfront.net" 

Une fois que vous avez accès au DNS sur namecheap: 
![image](https://github.com/bda-mines-paris/.github/assets/12273196/fe069149-8bf3-4e2c-95df-be4394d017cf)
Configurez le comme ceci, en remplaçant l'url cloudfront avec la votre.

Editez ensuite votre distribution pour ajouter le CNAME "bda-minesparis.fr", il faut également demander un certificat 
![image](https://github.com/bda-mines-paris/.github/assets/12273196/67cc4f3a-c13d-4d37-9417-10d35a73756b)

Une fois le certificat demandé, pour que aws le certifie, ils doivent confirmer que vous êtes le réel possesseur de cette url, vous avez deux choix, j'ai utilisé le mécanisme qui passe par le dns (j"ai oublié le nom déso)
![image](https://github.com/bda-mines-paris/.github/assets/12273196/5e58aeb1-d968-4ed6-9a5e-33f4f33f6b65)
 il suffit de rajouter un champ avec ces valeurs sur namecheap, puis il faut actualiser un peu les pages pendant quelques minutes.

Vous pouvez enfin confirmer les paramètres de la distrib cloudfront en espérant ne pas avoir d'erreur lié au CNAME (pensez a bien contacter les rsi précédents pour qu'ils suppriment leur distrib cloudfront car ça peut interférer. (la procédure demande du temps(10 minutes ?) pour que aws s'en rende compte)  

Une fois ceci fait vous devriez pouvoir accéder au site en https via l'url bda-minesparis.fr 
Il faut bien rajouter la route /api/* en suivant l'article sinon le site n'aura pas accès au backend.
Cloudfront bloque les paramètres d'URL par défaut, il faut donc spécifier cette configuration pour autoriser les query strings (et désactiver le cache)
![image](https://github.com/bda-mines-paris/.github/assets/12273196/7a0447c6-29ae-4350-ab6e-edb6768b1eb0)
 

Au niveau du bucket s3, il y'a la possibilité de setup une policy pour que seule la distrib cloudfront puisse accèder au contenu mais je n'ai pas réussi a la setup, à la place j'ai laissé la config que l'on trouve dans l'article

### Route 53 (truc de dns, j'y ai pas touché )



## Nom de domaine

- Pas un service d'AWS, on utilise namecheap [bda-minesparis.fr](bda-minesparis.fr)

# Prix
## AWS
- Pour l'instant, on était sur la version gratuite qui dure 1an. Comment faire pour ne pas avoir à refaire une config chaque année ?
  - Payer XX$/mois. Si on garde ce qu'on a maintenant, ça va être trop: autour de 20$/mois. 
  - Si on arrive à intégrer RDS dans l'EC2, on peut diviser par 2 les coûts
  - Est-ce que le BDA accepte de payer quand même 100€/an ?
- Autre solution: host on Rézal

## Nom de domaine

- On paie ~12€ / an pour le nom de domaine: [bda-minesparis.fr](bda-minesparis.fr)


# Onboarding - nouveau mandat

1. Changer le logo en bas à droite
2. Remplir dans la BDD la table `newMembers`, qui contient les membres du BDA et leur poste
3. **Cotisants**:
  - Lors des cotisations, demander **l'ID du portail**, ou leur ID du site s'ils en ont pas sur le portail.