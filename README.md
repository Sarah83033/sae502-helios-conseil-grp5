# SAÉ 5.02 : Réseau Helios Conseil as code (groupe 5)

Réseau de l'entreprise fictive Helios Conseil (siège, agence, DMZ, opérateur) émulé sous GNS3,
généré et déployé entièrement par le code : YAML + Jinja2 + Ansible, piloté par un outil Python.

## Équipe

| Membre | Pseudo GitHub | Rôle principal |
|---|---|---|
| Sarah | @pseudo1 | à compléter |
| Prénom 2 | @pseudo2 | à compléter |
| Prénom 3 | @pseudo3 | à compléter |

Enseignant invité : Moraddev.

## Arborescence

| Dossier | Contenu |
|---|---|
| `gns3/` | Projet / topologie GNS3 |
| `inventory/` | Inventaire Ansible et variables (YAML) |
| `templates/` | Templates Jinja2 des configurations |
| `playbooks/` | Playbooks Ansible (déployer, valider, sauvegarder) |
| `src/` | Outil Python |
| `tests/` | Tests pytest |
| `docs/` | Schéma d'architecture, guides |

## Installation

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
cp inventory/group_vars/all/vault.example.yml inventory/group_vars/all/vault.yml
ansible-vault encrypt inventory/group_vars/all/vault.yml
```

## Architecture et plan d'adressage

À compléter (schéma dans `docs/`, tableau VLAN / IP).

## Commandes de l'outil

À compléter : générer, déployer, valider, sauvegarder.

## Redéploiement depuis zéro

À compléter.

## Images utilisées

| Image | Version | Source | Licence |
|---|---|---|---|
| à compléter | | | |

## Répartition du travail

À compléter (lien avec les cartes Trello).
