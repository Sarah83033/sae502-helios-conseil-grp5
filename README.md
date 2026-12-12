### SAE 5.02 - Helios Conseil - Groupe 5

Projet de BUT R&T 3e année. On doit monter le réseau de l'entreprise Helios Conseil
(un siège, une agence, une DMZ et un accès Internet) dans GNS3, et tout configurer
automatiquement avec Ansible et un outil en Python. Aucune config n'est faite à la main.

### Groupe

- Philippe Nuansawad (pseudo GitHub : Dam934)
- Ilyes Ait Mebarek (pseudo GitHub : mentaGF)
- Sarah Mouhoub (pseudo GitHub : Sarah83033)

### Contenu du dépôt

- gns3 : la topologie
- inventory : les équipements et les variables
- templates : les modèles de config
- playbooks : les playbooks Ansible
- src : l'outil Python
- tests : les tests
- docs : schéma et documentation

### Installation

    python3 -m venv venv
    source venv/bin/activate
    pip install -r requirements.txt

Les mots de passe ne sont pas dans le dépôt. Il faut copier
inventory/group_vars/all/vault.example.yml en vault.yml, mettre les vrais
mots de passe, puis le chiffrer avec ansible-vault.

### À venir

On complétera au fur et à mesure : plan d'adressage, utilisation de l'outil,
redéploiement, images utilisées et répartition du travail.

### Plan d'adressage 

Schéma réseau : voir docs/schema-reseau.jpg
Les paramètres sont dans inventory/group_vars/all/adressage.yml.
Routage statique entre les sites (2 sites, un seul lien : simple et facile à valider).

| Zone | VLAN | Réseau | Passerelle | Adresses |
|---|---|---|---|---|
| Direction | 10 | 192.168.10.0/24 | 192.168.10.1 | DHCP .100 à .199 |
| Compta | 20 | 192.168.20.0/24 | 192.168.20.1 | DHCP .100 à .199 |
| Technique | 30 | 192.168.30.0/24 | 192.168.30.1 | DHCP .100 à .199 |
| Serveurs | 40 | 192.168.40.0/24 | 192.168.40.1 | SRV-FICHIERS .10 |
| Admin | 50 | 192.168.50.0/24 | 192.168.50.1 | PC-ADMIN .10, hôte Ansible .100, SW-SIEGE .2 |
| DMZ | aucun | 192.168.70.0/24 | 192.168.70.1 | SRV-WEB .10 |
| Agence | 60 | 192.168.60.0/24 | 192.168.60.1 | DHCP .100 à .199, SW-AGENCE .2 |
| Lien siège-opérateur | aucun | 10.0.0.0/30 | aucune | R-OPERATEUR .1, R-SIEGE .2 |
| Lien siège-agence | aucun | 10.0.0.4/30 | aucune | R-SIEGE .5, R-AGENCE .6 |
