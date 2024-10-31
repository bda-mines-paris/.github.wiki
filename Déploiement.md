# Hébergement sur Rézal (octobre 2024)

## Historique et raisonnement (pour l'historique)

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

## Architecture

![Schéma de l'architecture de déploiement sur Rézal](https://raw.githubusercontent.com/bda-mines-paris/.github/refs/heads/main/architecture_bda_rezal.png)

## Tutoriel de déploiement