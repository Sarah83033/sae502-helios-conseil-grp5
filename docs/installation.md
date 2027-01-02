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
# Relier la VM au reseau GNS3

A refaire a chaque demarrage de la VM (hote Ansible, VLAN 50) :

    sudo ip tuntap add dev tap0 mode tap user $USER
    sudo ip addr add 192.168.50.100/24 dev tap0
    sudo ip link set tap0 up

Dans GNS3 : ajouter un Cloud avec l'interface tap0 et le relier a SW-SIEGE eth6.

# Configurer SW-SIEGE (VLAN)

Coller generated/SW-SIEGE.conf dans la console du switch, puis verifier :

    ping -c 3 192.168.50.2
    ping -c 3 192.168.50.1
