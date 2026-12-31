# Journal des décisions - LogiNord recette

## D1 - Debian 12 pour toutes les VM (LN-01)
- Choix : bento/debian-12 pour lb01, webXX, db01, mon01.
- Pourquoi : un seul OS = un seul gestionnaire de paquets (apt) et des rôles
  Ansible plus simples. Box déjà sauvegardée en local (catalogue fermé le 31/12/2026).

## D2 - Réseau privé 192.168.56.0/24 (LN-01)
- Choix : réseau host-only VirtualBox, IP fixes.
- Pourquoi : labo isolé du réseau de l'entreprise, adresses stables pour la
  configuration (load balancer, pare-feu, supervision).

## D3 - Plan d'adressage (LN-01)
| Plage | Usage |
|---|---|
| .10 | lb01 (point d'entrée) |
| .11 à .19 | serveurs web (9 maximum, garde-fou dans le Vagrantfile) |
| .20 | db01 |
| .30 | mon01 |

## D4 - Budget RAM : environ 4,5 Go (LN-01)
- Contrainte : PC de l'équipe avec 16 Go.
- Valeurs réglables dans la variable RAM du Vagrantfile.

## D5 - Erreur de casse dans le nom du provider (LN-01)
- Constat : 2 CPU au lieu de 1, et disques "Normal" (pas de clone lié).
- Cause : config.vm.provider "virtualBox" (B majuscule). Le nom du provider est
  sensible à la casse : le bloc commun était ignoré sans erreur.