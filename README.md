# SAÉ 5.02 : Réseau Helios Conseil as code (groupe 5)



# SAE 5.02 - Helios Conseil - Groupe 5

Projet de BUT R&T 3e année. On doit monter le réseau de l'entreprise Helios Conseil
(un siège, une agence, une DMZ et un accès Internet) dans GNS3, et tout configurer
automatiquement avec Ansible et un outil en Python. Aucune config n'est faite à la main.

## Groupe

- Philippe Nuansawad (pseudo GitHub : Dam934)
- Ilyes Ait Mebarek (pseudo GitHub : mentaGF)
- Sarah Mouhoub (pseudo GitHub : Sarah83033)

## Contenu du dépôt

- gns3 : la topologie
- inventory : les équipements et les variables
- templates : les modèles de config
- playbooks : les playbooks Ansible
- src : l'outil Python
- tests : les tests
- docs : schéma et documentation

## Installation

    python3 -m venv venv
    source venv/bin/activate
    pip install -r requirements.txt

Les mots de passe ne sont pas dans le dépôt. Il faut copier
inventory/group_vars/all/vault.example.yml en vault.yml, mettre les vrais
mots de passe, puis le chiffrer avec ansible-vault.

## À venir

On complétera au fur et à mesure : plan d'adressage, utilisation de l'outil,
redéploiement, images utilisées et répartition du travail.
