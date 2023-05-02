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
    - Si vous avez du mal, c'est normal. Posez des questions à Google ou aux anciens respos (moi en premier: theo.takla@etu.minesparis.psl.eu). Bon courage !

Disclaimers: 
  - Si vous trouvez que j'ai ultra-simplifié/dit des choses fausses, c'est normal j'ai la flemme. C'est par contre normalement suffisant comme info pour débuter, quand on a déjà des connaissances générales en webdev
  - Quand je parle parfois de sécurité, évidemment dans notre cas c'est un "overkill", on a pas besoin d'avoir un truc aussi complexe que ça pour un simple site BDA (surtout quand on sait que ya 1 an les mdp étaient en clair sur Github...). C'est juste pour apprendre et avoir des bons réflexes, et être plus proche de comment ça se fait « en vrai ».

## Architecture générale

- **Frontend**: Angular + SCSS
- **Backend**: NodeJS
- **BDD**: MySQL

On utilise pour chaque composant un service AWS différent.
Le schéma et les étapes principales sont expliquées ici: https://codeburst.io/deploy-angular-2-node-js-website-using-aws-1ac169d6bbf, mais j'ai tout retranscrit pour notre cas particulier.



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
   - Utiliser l'interface en ligne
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


2. **Post-création:** rien à faire

3. **Comment se connecter ?**
   a. Dans le dossier où `<nom_de_la_clé>.pem` est stocké, on peut exécuter `ssh -i <nom_de_la_clé>.pem ec2-user@XX.XXX.XX.X`, en replaçant XX.XXX.XX.X par la *Public IPv4 address* qu'on trouve dans *Instance Summary*.
   b. On se retrouve alors sur une ligne de command Linux: on est sur le serveur ! 


---

</details>


## Base de données: RDS

Un service proposé par AWS pour héberger des bases de données, en particulier on peut mettre une BDD MySQL. Ce qui est cool, c'est qu'ils font aussi des backups réguliers, les mises à jour, etc. 

<details>
<summary><b>Configurer la RDS</b></summary>

---

1. **Création:** tout par défaut, sauf:

   a. Choisir *Standard Create*

   b. Sélectionner *MySQL* (et pas Aurora, enfin ça devrait marcher aussi mais je n'ai pas essayé)

   c. Dans la section *Availability and durability*, choisir *Single DB instance* (l'option par défaut n'est pas gratuite)

   d. Choisir un nom logique

   e. Choisir un *Master Password*, et s'en rappeler !

   f. Dans *Connectivity*, choisir *Connect to an EC2 compute resource*. Ensuite, dans *EC2 instance*, utiliser le menu déroulant pour choisir l'EC2 qu'on a créé tout à l'heure. _Cela veut dire qu'on ne pourra accéder à la BDD que depuis l'EC2, ce qui est le plus sécurisé._

   g. A l'endroit où ils proposent de choisir le type de machine, sélectionner `db.t3.micro`, ce qui nous suffira amplement


2. **Post-création:** rien à faire

3. **Comment se connecter ?**
   a. Dans le dossier où `<nom_de_la_clé>.pem` est stocké, on peut exécuter `ssh -i <nom_de_la_clé>.pem ec2-user@XX.XXX.XX.X`, en replaçant XX.XXX.XX.X par la *Public IPv4 address* qu'on trouve dans *Instance Summary*.
   b. On se retrouve alors sur une ligne de command Linux: on est sur le serveur ! 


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

### Cloudfront
### Route 53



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