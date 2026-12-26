# Déploiement et Validation d'un VPN IPsec Site-à-Site sous EVE-NG

![EVE-NG](https://shields.io)
![Cisco IOS](https://shields.io)
![Security](https://shields.io)
![Wireshark](https://shields.io)


## Contexte et Objectifs du Projet

En entreprise (interconnexion entre un siège social et une agence distante, ou liaison vers un datacenter externe), les échanges transitent par des réseaux opérateurs ou Internet considérés comme non fiables. 

L'objectif de ce laboratoire est de concevoir, déployer et auditer un **tunnel VPN IPsec Site-à-Site** en **mode Tunnel** afin de garantir :
* **La confidentialité** des données en transit via le chiffrement symétrique (**AES-128**).
* **L'intégrité et l'authenticité** des paquets grâce au protocole **ESP** (*Encapsulating Security Payload*) couplé à **HMAC-SHA1**.
* **L'isolation des réseaux internes** : le routeur intermédiaire (`R3`, simulant l'opérateur ISP) achemine le trafic chiffré sans jamais avoir connaissance des plans d'adressage privés des deux sites.

---

## Architecture et Plan d'Adressage

La topologie repose sur trois routeurs **Cisco 3725 (Dynamips)** et deux postes clients **VPCS** émulés sous **EVE-NG**.

![Topologie EVE-NG](captures/01-topologie-eveng.png)

### Table d'adressage IP

| Équipement | Rôle | Interface | Adresse IP | Masque | Passerelle |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC1** | Client Site A (LAN 1) | `eth0` | `192.168.1.10` | `255.255.255.0` (`/24`) | `192.168.1.1` |
| **R1** | Passerelle VPN Site A | `fa0/0` (LAN) | `192.168.1.1` | `255.255.255.0` (`/24`) | — |
| **R1** | Passerelle VPN Site A | `fa0/1` (WAN) | `192.168.3.1` | `255.255.255.252` (`/30`) | `192.168.3.2` |
| **R3** | Routeur Opérateur (ISP) | `fa0/0` (WAN 1) | `192.168.3.2` | `255.255.255.252` (`/30`) | — |
| **R3** | Routeur Opérateur (ISP) | `fa0/1` (WAN 2) | `192.168.4.1` | `255.255.255.252` (`/30`) | — |
| **R2** | Passerelle VPN Site B | `fa0/1` (WAN) | `192.168.4.2` | `255.255.255.252` (`/30`) | `192.168.4.1` |
| **R2** | Passerelle VPN Site B | `fa0/0` (LAN) | `192.168.2.1` | `255.255.255.0` (`/24`) | — |
| **PC2** | Client Site B (LAN 2) | `eth0` | `192.168.2.20` | `255.255.255.0` (`/24`) | `192.168.2.1` |

---

## Méthodologie et Configuration Cisco IOS

Le déploiement suit une approche structurée en 6 étapes :

1. **Connectivité IP de base** : Configuration des interfaces LAN/WAN et ajout d'une route par défaut vers `R3` sur `R1` et `R2`. (`R3` ne possède aucune route vers les LAN privés).
2. **Phase 1 — Politique ISAKMP (IKEv1)** : Définition des paramètres de négociation sécurisée (Chiffrement `AES`, Hachage `SHA`, Authentification `Pre-Share`, Groupe Diffie-Hellman `2`, Durée de vie `86400s`).
3. **Authentification des pairs** : Configuration de la clé pré-partagée associée à l'adresse WAN du pair distant.
4. **Phase 2 — Transform-Set IPsec** : Sélection du protocole **ESP** (`esp-aes esp-sha-hmac`) en **`mode tunnel`**.
5. **Sélection du trafic intéressant (Crypto ACL)** : Filtrage du trafic autorisé à emprunter le tunnel (`192.168.1.0/24 <-> 192.168.2.0/24`).
6. **Crypto-Map** : Association du pair, du transform-set et de l'ACL, puis application sur l'interface de sortie WAN (`fa0/1`).

### Extrait de configuration (R1)

```ios
hostname R1
!
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface FastEthernet0/1
 ip address 192.168.3.1 255.255.255.252
 crypto map CMAP-VPN
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 192.168.3.2
!
crypto isakmp policy 10
 encr aes
 hash sha
 authentication pre-share
 group 2
 lifetime 86400
crypto isakmp key Passer123 address 192.168.4.2
!
crypto ipsec transform-set TS-VPN esp-aes esp-sha-hmac
 mode tunnel
!
access-list 100 permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255
!
crypto map CMAP-VPN 10 ipsec-isakmp
 set peer 192.168.4.2
 set transform-set TS-VPN
 match address 100
```

*(Les configurations complètes des trois équipements sont disponibles dans le répertoire [`configs/`](configs/)).*

---

## Tests, Audit et Preuves de Fonctionnement

### 1. Vérification de la politique ISAKMP (Phase 1)
La commande `show crypto isakmp policy` confirme l'activation de la suite de protection de priorité 10 avec chiffrement AES-128 et groupe Diffie-Hellman #2.

![Politique ISAKMP](captures/02-isakmp-policy.png)

### 2. Déclenchement du tunnel et Connectivité de bout en bout
Lors du premier `ping` depuis **PC1 (`192.168.1.10`)** vers **PC2 (`192.168.2.20`)**, les deux premiers paquets expirent (`timeout`) le temps de finaliser la négociation dynamique des clés IKE/IPsec, puis le trafic passe nominalement.

![Test Ping PC1 vers PC2](captures/03-ping-pc1-pc2.png)

### 3. État des associations de sécurité (ISAKMP SA & IPsec SA)
* **`show crypto isakmp sa`** : L'état **`QM_IDLE`** (*Quick Mode Idle*) et le statut **`ACTIVE`** attestent que la Phase 1 est établie.
* **`show crypto ipsec sa`** : Les compteurs `#pkts encaps/encrypt` et `#pkts decaps/decrypt` s'incrémentent dynamiquement à chaque échange ICMP, validant l'encapsulation en mode Tunnel (`SPI: 0x0ce0de79` / `0x3017badf`).

![Vérification ISAKMP SA](captures/04a-show-crypto-isakmp-sa.png)
![Vérification IPsec SA](captures/04b-show-crypto-ipsec-sa.png)


### 4. Analyse de trames sous Wireshark (Preuve du chiffrement ESP)
Une capture effectuée sur le lien opérateur (`R3 <-> R2`) démontre que :
1. **Aucun trafic ICMP n'est visible en clair** : toutes les trames sont encapsulées sous le protocole **`ESP`**.
2. **Les adresses privées sont masquées** : seuls les en-têtes IP publics des passerelles VPN (`192.168.3.1` et `192.168.4.2`) apparaissent sur le réseau public, accompagnés des identifiants **SPI** correspondants.

![Capture Wireshark ESP](captures/05-wireshark-esp.png)

---

## Compétences Acquises & Retour d'Expérience

* **Diagnostic méthodique** : Distinction claire entre les pannes de routage sous-jacent (*underlay*), les erreurs de négociation Phase 1 (`MM_NO_STATE`) et les erreurs de filtrage Phase 2 (ACL asymétriques).
* **Validation par analyse réseau** : Capacité à corréler les identifiants **SPI** relevés en CLI Cisco avec les trames capturées sous Wireshark pour prouver la conformité du chiffrement.
* **Adaptabilité matérielle** : Gestion des contraintes d'images IOS (prise en charge des algorithmes sous IOS 12.4 et mappage des interfaces FastEthernet sur châssis Cisco 3725).

---

## Structure du Dépôt

```text
├── README.md
├── configs/
│   ├── R1-running-config.txt
│   ├── R2-running-config.txt
│   └── R3-running-config.txt
└── captures/
    ├── 01-topologie-eveng.png
    ├── 02-isakmp-policy.png
    ├── 03-ping-pc1-pc2.png
    ├── 04a-show-crypto-isakmp-sa.png
    ├──04b-show-crypto-ipsec-sa.png
    └── 05-wireshark-esp.png
```
