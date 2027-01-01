# Installation d'un routeur VyOS

A faire une seule fois par routeur, ensuite Ansible s'occupe du reste.

1. Demarrer le routeur avec l'ISO VyOS, se connecter (vyos/vyos), taper "install image", puis eteindre et retirer l'ISO.
2. Dans la console (exemple pour R-SIEGE) :

    configure
    set interfaces ethernet eth1 vif 50 address 192.168.50.1/24
    set service ssh port 22
    set system login user NOM authentication plaintext-password 'MOT_DE_PASSE'
    commit
    save

3. Verifier depuis l'hote Ansible (192.168.50.100) :

    ansible R-SIEGE -i inventory/hosts.yml -m vyos.vyos.vyos_command -a "commands='show version'" --ask-vault-pass
