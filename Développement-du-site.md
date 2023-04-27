# Quickstart

Pour commencer, cloner les repos `website-backend` et `website-frontend`, puis suivre les instructions des 2 READMEs pour pouvoir développer en local.

La documentation spécifique au code se fait sur les READMEs respectifs. Cette page ne sert qu'à expliquer le fonctionnement de l'hébergement.

# Organisation du code

## Logique
## BDD

# Hébergement du site

Le site est hébergé grâce à divers services AWS. 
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