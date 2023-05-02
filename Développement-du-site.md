# Quickstart

1. Cloner les repos `website-backend` et `website-frontend`, puis suivre les instructions des 2 READMEs pour pouvoir développer en local. La documentation du code se fait sur les READMEs respectifs. Cette page ne sert qu'à expliquer le fonctionnement de l'hébergement.

2. S'assurer que tout marche bien en local

3. Continuer la lecture, pour mettre en place l'hébergement

# Hébergement du site

Le site est hébergé grâce à Amazon Web Services. A chaque passace BDA, le respo RSI doit créer son propre compte AWS, et "re-mettre" en place son site.


<details>
<summary>Pourquoi est-ce qu'on doit refaire à chaque passace ?</summary>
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
 

- Les étapes principales est détaillée ici: https://codeburst.io/deploy-angular-2-node-js-website-using-aws-1ac169d6bbf
- Il faut ajouter à cela la mise en place d'un RDS

## Architecture générale
## S3 Bucket
## EC2 Instance
## Cloudfront
## RDS

- Backend: MySQL
- Les tables intéressantes sont celles qui ont le préfixe `new*`, le reste ne sert à rien

### Accès à la BDD à distance
- Pour des mesures de sécurité, la connection MySQL ne peut se faire directement que depuis l'EC2.
  - Cependant, vous pouvez passer par un "tunnel SSH" pour pouvoir visualiser, avec MySQL Workbench, la BDD: https://aws.amazon.com/premiumsupport/knowledge-center/rds-mysql-ssh-workbench-connect-ec2/
  - Pour pouvoir développer en local, un article similaire: https://aws.amazon.com/premiumsupport/knowledge-center/rds-connect-using-bastion-host-linux/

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