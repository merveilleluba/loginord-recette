# loginord-recette

Environnement de recette **reproductible** pour le portail client de LogiNord
(PME de transport, 60 salariés).
Reconstruction complète : `vagrant destroy -f && vagrant up`

## Architecture
| VM | IP | RAM | Rôle |
|---|---|---|---|
| lb01 | 192.168.56.10 | 512 Mo | Répartiteur de charge |
| web01, web02 | 192.168.56.11-12 | 768 Mo | Serveurs web |
| db01 | 192.168.56.20 | 1 Go | MariaDB |
| mon01 | 192.168.56.30 | 1,5 Go | Supervision |

## Avancement
| Ticket | Sujet | Statut |
|---|---|---|
| LN-01 | Socle (VM, noms, IP, ressources) | Fait |
| LN-02 | Réseau (/etc/hosts, redirection de port) | À faire |
| LN-03 | Socle système (script commun) | À faire |
| LN-04 | Applicatif (Ansible) | À faire |
| LN-05 | Sécurité (pare-feu, SSH) | À faire |
| LN-06 | Haute disponibilité | À faire |
| LN-07 | Supervision | À faire |
| LN-08 | Sauvegarde | À faire |
| LN-09 | Recette (tests automatisés) | À faire |
| LN-10 | Documentation | À faire |

## Prérequis
VirtualBox, Vagrant 2.4.x, box `bento/debian-12` en local.

## Documentation
- [Journal des décisions](./docs/decisions.md)