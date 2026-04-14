
# Workshop IPsec sous VirtualBox (StrongSwan + Wireshark)

## 1. Configuration du réseau VirtualBox
Dans VirtualBox, nous avons ajouté une nouvelle carte réseau interne pour permettre la communication directe entre les deux machines virtuelles.
🔹 Paramètres :
- Mode : Internal Network
- Nom du réseau : internet
- Deux machines :
  - VM Right
  - VM Left
👉 Ce réseau permet une communication isolée (LAN virtuel) entre les VMs.


## 2. Installation de Wireshark
🔹 Sur les deux VMs
➜ Commandes :
```
sudo apt update
sudo apt install wireshark -y
```

🔹 Autoriser l’utilisateur
```
sudo usermod -aG wireshark $USER
sudo reboot
```

🔹 Objectif
- Capturer le trafic réseau
- Observer ICMP avant et après IPsec

## 3. Configuration des adresses IP
Nous attribuons des adresses IP statiques sur l’interface enp0s8.

🔹 VM Right (192.168.1.1)
➜ Commandes :
```
sudo ip addr add 192.168.1.1/24 dev enp0s8
sudo ip link set enp0s8 up
```
➜ Explication :
- Affecte une IP à l’interface réseau
- Active l’interface pour permettre la communication

🔹 VM Left (192.168.1.2)
➜ Commandes :
```
sudo ip addr add 192.168.1.2/24 dev enp0s8
sudo ip link set enp0s8 up
```

🔹 Test de connectivité
Depuis VM Right :
```
ping 192.168.1.2
```
👉 Vérifie que les deux machines communiquent correctement avant IPsec.

## 4. Installation de StrongSwan (IPsec)
🔹 Sur les deux VMs
➜ Commande :
```
sudo apt update
sudo apt install strongswan -y
```

## 5. Configuration IPsec

🔹 VM RIGHT (192.168.1.1)
➜ Fichier :
```
sudo nano /etc/ipsec.conf
```
➜ Contenu :
```
config setup
    charondebug="ike 2, knl 2, cfg 2"
    uniqueids=yes

conn myvpn
    keyexchange=ikev2
    authby=psk
    type=tunnel

    left=192.168.1.1
    right=192.168.1.2

    leftsubnet=192.168.1.1/32
    rightsubnet=192.168.1.2/32

    ike=aes128-sha256-modp2048
    esp=aes128-sha256

    ikelifetime=1h
    lifetime=30m

    dpddelay=30s
    dpdtimeout=120s
    dpdaction=restart

    keyingtries=%forever

    auto=add
```

🔹 VM LEFT (192.168.1.2)
➜ Fichier :
```
sudo nano /etc/ipsec.conf
```
➜ Contenu :
```
config setup
    charondebug="ike 2, knl 2, cfg 2"
    uniqueids=yes

conn myvpn
    keyexchange=ikev2
    authby=psk
    type=tunnel

    left=192.168.1.2
    right=192.168.1.1

    leftsubnet=192.168.1.2/32
    rightsubnet=192.168.1.1/32

    ike=aes128-sha256-modp2048
    esp=aes128-sha256

    ikelifetime=1h
    lifetime=30m

    dpddelay=30s
    dpdtimeout=120s
    dpdaction=restart

    keyingtries=%forever

    auto=add
```

🔹 Explication :
- left/right → identités des machines
- subnet → trafic à protéger
- ikev2 → protocole de négociation
- psk → clé partagée

## 6. Configuration de la clé partagée (PSK)
🔹 Sur les deux VMs
➜ Fichier :
```
sudo nano /etc/ipsec.secrets
```
➜ Contenu :
```
192.168.1.1 192.168.1.2 : PSK "123456"
```

🔹 Explication :
- Définit une clé secrète commune
- Utilisée pour authentifier les deux machines

## 7. Démarrage du service IPsec
🔹 Commandes :
```
sudo ipsec restart
```

## 8. Activation du tunnel VPN
🔹 Commande :
```
sudo ipsec up myvpn
```

🔹 Explication :
- Lance la négociation IKEv2
- Crée les SA (Security Associations)
- Active le tunnel ESP

## 9. Test du VPN
🔹 Commande :
```
ping 192.168.1.2
```