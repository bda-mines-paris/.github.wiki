# Quickstart

Pour commencer, cloner les repos `website-backend` et `website-frontend`, puis suivre les instructions des 2 READMEs pour pouvoir développer en local.

La documentation spécifique au code se fait sur les READMEs respectifs. Cette page ne sert qu'à expliquer le fonctionnement de l'hébergement.

# Organisation du code

## Logique
## BDD

# Hébergement du site

Le site est hébergé grâce à divers services AWS. 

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

- On paie ~12€ / an pour le nom de domaine: [bda-minesparis.fr](bda-minesparis.fr)