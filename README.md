# 🏢 TP A — Réseau d'entreprise Siège + Succursale

![Cisco](https://img.shields.io/badge/Cisco-CCNA%20200--301-blue?style=for-the-badge&logo=cisco&logoColor=white)
![PacketTracer](https://img.shields.io/badge/Packet%20Tracer-8.x-orange?style=for-the-badge)
![Level](https://img.shields.io/badge/Niveau-Avancé-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-✅%20Completed-brightgreen?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-VLAN%20%2F%20OSPF%20%2F%20NAT%20%2F%20ACL-purple?style=for-the-badge)

> Un seul réseau, une douzaine de notions CCNA combinées : VLAN, EtherChannel, STP,
> inter-VLAN, DHCP, OSPF, NAT, ACL et SSH.

---

## 📋 Description

TP de grande taille réalisé sous Cisco Packet Tracer pour préparer le **CCNA 200-301**.
Il simule le réseau d'une entreprise avec un **siège** et une **succursale** reliés par
OSPF, avec un accès Internet via un routeur edge (NAT/PAT) et un fournisseur d'accès.

Le TP combine **12 notions** dans un seul réseau de **16 équipements** :
VLAN et trunks 802.1Q, EtherChannel (LACP et PAgP), Rapid-PVST+, router-on-a-stick,
DHCPv4 avec relais, OSPFv2 zone unique, NAT/PAT, route par défaut, ACL étendues,
ACL sur les lignes vty, SSH v2 et port-security.

---

## 🗺️ Topologie

<p align="center">
  <img width="900" alt="Topologie du TP A" src="https://github.com/user-attachments/assets/eda64f62-10c3-493f-a95e-3adb7664f049" />
</p>

<p align="center"><em>Schéma de la topologie du TP A (Siège + Succursale + ISP)</em></p>

### 🧩 Zones du réseau

| Zone | Équipements | Rôle |
|---|---|---|
| 🌍 Internet / ISP | R4, Server-Internet | Fournisseur d'accès et serveur public simulé |
| 🛡️ Edge | R3 | NAT/PAT, route par défaut, ACL OUTSIDE-IN |
| 🏢 Siège (routage) | R1 | Router-on-a-stick, DHCP, ACL VENTES-IN |
| 🔁 Siège (commutation) | SW1, SW2, SW4 | Distribution et accès, VLAN 10, 20, 30, 99 |
| 🏬 Succursale | R2, SW3 | DHCP et accès des postes de la succursale |

### 🔌 Plan de câblage

| De | Port | Vers | Port | Type de lien | Réseau |
|---|---|---|---|---|---|
| R1 | Gi0/0 | SW1 | Gi0/1 | Trunk 802.1Q | VLAN 10, 20, 30, 99 |
| R1 | Gi0/1 | R2 | Gi0/1 | Routé (OSPF) | 10.0.12.0/30 |
| R1 | Gi0/2 | R3 | Gi0/0 | Routé (OSPF) | 10.0.13.0/30 |
| R2 | Gi0/2 | R3 | Gi0/1 | Routé (OSPF) | 10.0.23.0/30 |
| R3 | Gi0/2 | R4 | Gi0/0 | Routé (vers l'ISP) | 203.0.113.0/30 |
| R4 | Gi0/1 | Server-Internet | NIC | Accès | 198.51.100.0/24 |
| R2 | Gi0/0 | SW3 | Gi0/1 | Accès | 192.168.50.0/24 |
| SW1 | Fa0/23-24 | SW2 | Fa0/23-24 | EtherChannel Po1 (LACP) | Trunk |
| SW1 | Fa0/21-22 | SW4 | Fa0/21-22 | EtherChannel Po2 (PAgP) | Trunk |
| SW2 | Fa0/20 | SW4 | Fa0/20 | Trunk (boucle STP) | VLAN 10, 20, 30, 99 |
| SW2 | Fa0/1 – Fa0/2 | PC3, PC4 | NIC | Accès | VLAN 10, 20 |
| SW4 | Fa0/1 – Fa0/3 | PC6, PC7, PC8 (Server-Interne) | NIC | Accès | VLAN 10, 20, 30 |
| SW3 | Fa0/1 – Fa0/2 | PC0, PC1 | NIC | Accès | Succursale |

### 🏷️ Légende

| Symbole | Signification |
|---|---|
| Trait plein | Lien simple (câble droit ou croisé) |
| Double trait en pointillés | EtherChannel (deux liens agrégés) |
| Po1 / Po2 | Port-channel (Po1 en LACP, Po2 en PAgP) |
| DHCP | Adresse IP obtenue automatiquement |

### 🔁 Boucle volontaire (Spanning Tree)

Le triangle **SW1 – SW2 – SW4** crée une boucle de couche 2 sur laquelle **Rapid-PVST+**
doit bloquer un lien. SW1 est le root bridge : on vérifie avec `show spanning-tree`
quel port passe en *alternate* (bloqué).

---

## 📖 Scénario

Une entreprise possède un **siège** et une **succursale** reliés par OSPF.
Le siège est organisé en 3 VLAN (Ventes, Administration, Serveurs) plus un VLAN de gestion.
L'accès à Internet passe par un routeur edge (**R3**) qui fait du NAT/PAT vers l'ISP (**R4**).
Le VLAN Ventes doit être isolé des autres VLAN, sauf l'accès web au serveur interne.

### 🎯 Objectifs
- ✅ Segmenter le siège en VLAN avec trunks 802.1Q (VLAN natif 99)
- ✅ Agréger les liens avec **EtherChannel** (LACP et PAgP)
- ✅ Sécuriser la couche 2 : **Rapid-PVST+**, PortFast, BPDU Guard, port-security
- ✅ Router entre VLAN avec **router-on-a-stick**
- ✅ Distribuer les IP avec **DHCPv4** (relais pour le siège, serveur DHCP sur R2 pour la succursale)
- ✅ Router avec **OSPFv2 zone unique**
- ✅ Donner l'accès Internet avec **NAT/PAT** et route par défaut
- ✅ Filtrer avec des **ACL** et sécuriser l'administration en **SSH**

---

## 🖥️ Équipements

| Équipement | Nom | Rôle |
|---|---|---|
| 🔀 Routeur | R1 | Siège : router-on-a-stick, DHCP VLAN 10/20, ACL VENTES-IN, OSPF |
| 🔀 Routeur | R2 | Succursale : DHCP, OSPF |
| 🔀 Routeur | R3 | Edge : NAT/PAT, route par défaut, ACL OUTSIDE-IN |
| 🔀 Routeur | R4 | ISP |
| 🔁 Switch | SW1 | Distribution, root bridge STP |
| 🔁 Switch | SW2, SW4 | Accès siège |
| 🔁 Switch | SW3 | Accès succursale |
| 💻 PC / Serveurs | PC0, PC1, PC3, PC4, PC6, PC7, PC8, PC9 | Postes et serveurs (voir câblage) |

---

## 📊 Plan d'adressage

| Réseau | Adresse | Usage |
|---|---|---|
| VLAN 10 | 192.168.10.0/24 | Ventes (DHCP) |
| VLAN 20 | 192.168.20.0/24 | Administration (DHCP) |
| VLAN 30 | 192.168.30.0/24 | Serveurs (statique) |
| VLAN 99 | 192.168.99.0/24 | Gestion |
| Succursale | 192.168.50.0/24 | DHCP sur R2 |
| R1 – R2 | 10.0.12.0/30 | Lien OSPF |
| R1 – R3 | 10.0.13.0/30 | Lien OSPF |
| R2 – R3 | 10.0.23.0/30 | Lien OSPF |
| R3 – R4 | 203.0.113.0/30 | Lien vers l'ISP |
| R4 – Server-Internet | 198.51.100.0/24 | Internet simulé |

| Équipement | Adresse de gestion / statique |
|---|---|
| SW1 / SW2 / SW4 (VLAN 99) | 192.168.99.11 / .12 / .14 |
| SW3 (VLAN 1) | 192.168.50.2 |
| Server-Interne | 192.168.30.10 |
| Server-Internet | 198.51.100.10 |
| R3 Gi0/2 | 203.0.113.2/30 |
| R4 Gi0/0 / Gi0/1 | 203.0.113.1/30 / 198.51.100.1/24 |

---

## ⚙️ Configurations

Les fichiers complets sont dans le dossier [`configs/`](configs/) :
`R1.txt`, `R2.txt`, `R3.txt`, `R4.txt`, `SW1.txt`, `SW2.txt`, `SW3.txt`, `SW4.txt`.

<details>
<summary>🔧 Exemple : R1 (router-on-a-stick + ACL)</summary>

```cisco
interface gigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 ip access-group VENTES-IN in

ip access-list extended VENTES-IN
 permit udp any eq 68 any eq 67
 permit icmp 192.168.20.0 0.0.0.255 any echo-reply
 permit tcp 192.168.20.0 0.0.0.255 any established
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 80
 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
 permit ip any any
```
</details>

> 🔐 Identifiants du TP : console `cisco`, enable secret `class`, SSH `admin` / `cisco123`
> (usage pédagogique uniquement).

---

## 🧪 Tests

| Test | Commande | Résultat attendu |
|---|---|---|
| VLAN actifs | `SW1# show vlan brief` | VLAN 10, 20, 30, 99 |
| EtherChannel | `SW1# show etherchannel summary` | Po1 (SU, LACP), Po2 (SU, PAgP) |
| Root STP | `SW1# show spanning-tree` | SW1 est root |
| DHCP | `R1# show ip dhcp binding` | Baux VLAN 10 et 20 |
| OSPF | `R1# show ip ospf neighbor` | Voisins R2 et R3 en FULL |
| Routes | `R1# show ip route` | Routes OSPF et route par défaut |
| NAT | `R3# show ip nat translations` | Traductions PAT actives |
| Internet | `ping 198.51.100.10` depuis un PC | Réponse OK |
| ACL | Ping VLAN 10 → VLAN 20 | Bloqué |
| SSH | `ssh -l admin 192.168.99.11` | Connexion acceptée depuis le VLAN 99 |

---

## 🔧 Défis de dépannage

Casse un élément à la fois, puis retrouve la panne avec les commandes `show` :
1. Change le mode d'un côté de l'EtherChannel (`on` à la place de `active`).
2. Retire le VLAN 20 de la liste du trunk SW1 – SW2.
3. Retire un `network` dans OSPF sur R2.
4. Supprime `ip nat inside` sur une interface de R1.
5. Retire la ligne `established` de l'ACL VENTES-IN.

---

## 💡 Points clés

| 🔑 Concept | 📖 Explication |
|---|---|
| EtherChannel | Agrège plusieurs liens physiques en un lien logique (LACP ou PAgP) |
| Rapid-PVST+ | Convergence rapide du STP, root fixé sur SW1 |
| Router-on-a-stick | Une interface physique découpée en sous-interfaces 802.1Q |
| ACL étendue | Sans état : il faut autoriser explicitement les retours (`established`, `echo-reply`) |
| OSPF passive-interface | Évite d'envoyer des Hello vers les LAN d'utilisateurs |
| NAT/PAT | Plusieurs adresses privées partagent une seule adresse publique |

---



---

## 👨‍💻 Auteur

**Urbain Sedami Landjidé**
🎓 Étudiant — Réseau Informatique et cybersécurité, Pigier Bénin
📡 Préparation CCNA 200-301
📍 Cotonou, Bénin 🇧🇯

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connecter-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/urbain-sedami-landjide-9b49043a8/)

---

## 📄 Licence

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
