# Projet 9 — Optimiser la performance et la sécurité d'un réseau d'entreprise et assurer sa documentation technique

> Projet réalisé dans le cadre de la formation **Technicien Informatique** (OpenClassrooms — RNCP niveau 5), février 2026.

## Contexte

Refonte V2 du réseau d'une entreprise de **logiciel comptable** (domaine `comptasoft.net`). Le réseau existant V1 fonctionne, mais souffre de **3 limites** identifiées en audit :

1. **Point unique de défaillance** côté passerelle inter-VLAN → si R1 tombe, **tout le SI** est isolé d'Internet
2. **Pas de protection contre les attaques de niveau 2** (rogue DHCP, MAC flooding, branchement d'un switch pirate)
3. **Documentation lacunaire** rendant la maintenance dépendante d'une seule personne

Mission : passer de V1 à **V2.0 — résiliente, durcie, documentée**.

## Objectifs techniques

1. Mettre en place une **redondance de passerelle** via **HSRP** (R1 actif, R2 standby)
2. Renforcer la **sécurité de niveau 2** : **DHCP Snooping**, **BPDU Guard**, **MAC sticky**
3. Sécuriser le **plan de management** (VLAN 10 dédié, SSH only restreint au VLAN IT)
4. **Documenter exhaustivement** en suivant le principe **« Pourquoi avant Comment »**
5. Industrialiser **l'export et la sauvegarde** des configurations
6. Fournir une **procédure opérationnelle** pour le dépannage et l'ajout d'équipements

## Architecture V2.0

```
        Internet (ISP)              Internet (ISP secondaire)
              │                             │
         ┌────┴────┐  HSRP (.254)      ┌────┴────┐
         │   R1    │ ◄─── virtuel ───► │   R2    │
         │ priorité│  partagé entre    │ priorité│
         │   110   │  les deux R       │   100   │
         │ (actif) │                   │(standby)│
         └────┬────┘                   └────┬────┘
              │      Trunk 802.1Q            │
              └──────────────┬───────────────┘
                             │
                ┌────────────┴────────────┐
                │                         │
           ┌────┴────┐               ┌────┴────┐
           │   S1    │ ◄── trunk ──► │   S2    │
           │ DHCP    │               │ DHCP    │
           │ Snooping│               │ Snooping│
           │ PVST    │               │ PVST    │
           └────┬────┘               └────┬────┘
                │                         │
        Postes utilisateurs       Serveurs + AP Wi-Fi
        + PC-IT-SECURE            (DNS/DHCP/Intranet/Mail)
        (Port-Sec + BPDU Guard)   + SRV-VIDEO
```

Si R1 tombe, **R2 prend la main en quelques secondes** sans intervention manuelle — les utilisateurs ne voient rien.

## Stack technique

| Domaine | Outils & technos |
|---|---|
| **Simulation** | **Cisco Packet Tracer** |
| **Routing & redondance** | Router-on-a-stick (802.1Q), **HSRP** (priorité + preempt), routes par défaut redondantes |
| **Switching avancé** | PVST + PortFast, **DHCP Snooping**, **BPDU Guard**, **Port-Security MAC sticky** |
| **Services L3** | DHCP central (`ip helper-address`), DNS, Syslog |
| **ACL** | Standard (`SSH-ACCESS`) + Étendue nommée (`PROTECT-SERVERS`) |
| **Admin** | SSH only (`transport input ssh`), `exec-timeout 5 0`, `service password-encryption`, secret MD5 |
| **Documentation** | 25 pages structurées en 10 phases, principe « Pourquoi avant Comment » |

## Plan d'adressage IP — Récapitulatif

Sous-réseau global : **10.62.0.0 / 16** — segmenté en /24 par VLAN.

| VLAN | Nom | Sous-réseau | Passerelle HSRP virtuelle | DHCP |
|---|---|---|---|---|
| **10** | MANAGEMENT | 10.62.10.0/24 | 10.62.10.254 | Réservé switches (`.2`, `.3`…) |
| **20** | SERVEURS INFRA | 10.62.20.0/24 | 10.62.20.254 | Statique (DNS `.10`, DHCP `.11`, INTRANET `.12`, MAIL `.13`) |
| **30** | (réservé) | 10.62.30.0/24 | 10.62.30.254 | — |
| **40** | IT (PC-IT-SECURE) | 10.62.40.0/24 | 10.62.40.254 | Pool local R1 (`IT_POOL`) |
| **50** | UTILISATEURS | 10.62.50.0/24 | 10.62.50.254 | DHCP central via helper |
| **60** | SURVEILLANCE (SRV-VIDEO) | 10.62.60.0/24 | 10.62.60.254 | — |
| **100** | WIFI (AP2-Laptops) | 10.62.100.0/24 | 10.62.100.254 | DHCP central via helper |
| **110, 120, 130** | Zones additionnelles | 10.62.110.0/24… | .254 | DHCP central |
| **99** | NATIF (trunks) | — | — | — |
| **999** | BLACKHOLE (ports inutilisés) | — | — | — |

> Tous les VLAN actifs (sauf MGMT, SERVEURS, IT) sont distribués par **un DHCP central sur le serveur infra** (10.62.20.11), relayé par les sous-interfaces des routeurs via `ip helper-address`.

## Les 7 mesures de sécurité réseau

### 🛡️ Mesure 1 — Port-Security avec MAC sticky

Sur les ports critiques (`PC-IT-SECURE`, VLAN 40) :

```
switchport port-security
switchport port-security maximum 2
switchport port-security mac-address sticky
switchport port-security mac-address sticky 00D0.9718.6E18
switchport port-security mac-address sticky 00D0.9718.6E20
```

- **Pourquoi** : empêcher qu'un attaquant débranche le poste IT et y branche son propre laptop.
- **Comment** : 2 MAC max (PC + téléphone IP), apprentissage automatique des MAC légitimes, action par défaut `shutdown` en cas de violation.

### 🛡️ Mesure 2 — ACL étendues nommées

Deux ACL critiques sur les routeurs :

**`SSH-ACCESS` (standard)** — restriction de l'admin SSH :

```
ip access-list standard SSH-ACCESS
 remark Autoriser uniquement le VLAN IT
 permit 10.62.40.0 0.0.0.255

line vty 0 4
 access-class SSH-ACCESS in
 transport input ssh
```

→ Seuls les postes du VLAN 40 (IT) peuvent ouvrir une session SSH sur les routeurs.

**`PROTECT-SERVERS` (étendue)** — filtrage des flux entrants vers le VLAN SERVEURS :

```
ip access-list extended PROTECT-SERVERS
 permit udp any host 10.62.20.10 eq domain        ! DNS UDP
 permit tcp any host 10.62.20.10 eq domain        ! DNS TCP
 permit tcp any host 10.62.20.12 eq www           ! HTTP intranet
 permit tcp any host 10.62.20.12 eq 443           ! HTTPS intranet
 permit tcp any host 10.62.20.13 eq smtp          ! Mail sortant
 permit tcp any host 10.62.20.13 eq pop3          ! Mail entrant
 permit icmp any 10.62.20.0 0.0.0.255             ! Ping
 deny ip any 10.62.20.0 0.0.0.255                 ! TOUT le reste interdit
 permit ip any any                                ! Autres VLAN OK
```

→ Vers le VLAN SERVEURS : **uniquement** les services métier déclarés. Tout le reste tombe (ex. SMB, RDP, NetBIOS d'un autre VLAN).

### 🛡️ Mesure 3 — DHCP Snooping

Sur les switches S1 et S2 :

```
ip dhcp snooping vlan 10,20,30,40,50,60,100,110,120,130
ip dhcp snooping
!
interface FastEthernet0/23
 ip dhcp snooping trust   ! port trunk vers le routeur
```

- **Pourquoi** : empêcher un attaquant de brancher un **DHCP pirate** sur un port utilisateur (vol de session, MITM via fausse gateway).
- **Comment** : tous les ports d'accès sont par défaut **untrusted** (les réponses DHCP venant d'eux sont bloquées). Seuls les ports trunks vers le routeur/serveur DHCP sont marqués `trust`.

### 🛡️ Mesure 4 — BPDU Guard

Sur les ports d'accès :

```
spanning-tree portfast
spanning-tree bpduguard enable
```

- **Pourquoi** : un port d'accès ne doit **jamais** recevoir de BPDU (Bridge Protocol Data Unit). Si ça arrive, c'est que quelqu'un a branché un switch sur la prise → potentiel rogue switch, boucle, ou tentative d'attaque STP.
- **Comment** : à la réception d'un BPDU, le port passe en `err-disabled` et doit être réactivé manuellement par l'admin.

### 🛡️ Mesure 5 — SSH uniquement

```
no ip domain-lookup
ip domain-name comptasoft.net
!
line vty 0 4
 transport input ssh        ! Telnet désactivé
 login local                ! Auth par compte local
 exec-timeout 5 0           ! Auto-logout 5 min d'inactivité
!
line vty 5 15
 no login
 transport input none       ! Verrouille les VTY restantes
```

### 🛡️ Mesure 6 — VLAN Blackhole 999 pour les ports inutilisés

```
interface FastEthernet0/17
 description NON-UTILISE
 switchport access vlan 999
 switchport mode access
 shutdown
```

→ Tous les ports non utilisés sont :
1. Placés dans un **VLAN sans aucune route** (999)
2. **Administrativement désactivés** (`shutdown`)
3. **Nommés explicitement** (`NON-UTILISE`) pour clarté

### 🛡️ Mesure 7 — Wi-Fi WPA2 + segmentation par VLAN

- **SSID** distincts pour les laptops staff et autres usages
- **WPA2-PSK (AES)**
- Mapping sur **VLAN 100 (WIFI)** au switch — pas de mélange avec le VLAN utilisateurs filaire

## La pièce maîtresse — Redondance HSRP

Configuration sur les sous-interfaces des deux routeurs :

**R1 (actif)** :

```
interface GigabitEthernet0/0.50
 description Passerelle UTILISATEURS
 encapsulation dot1Q 50
 ip address 10.62.50.1 255.255.255.0
 ip helper-address 10.62.20.11
 standby 50 ip 10.62.50.254      ! Adresse virtuelle partagée
 standby 50 priority 110         ! Priorité plus haute => actif
 standby 50 preempt              ! Reprend la main automatiquement après une panne
```

**R2 (standby)** :

```
interface GigabitEthernet0/0.50
 encapsulation dot1Q 50
 ip address 10.62.50.252 255.255.255.0
 ip helper-address 10.62.20.11
 standby 50 ip 10.62.50.254      ! Même adresse virtuelle
 standby 50 preempt              ! Priorité 100 (par défaut) => standby
```

**Comment ça marche** :
- Les **postes clients** ont **`10.62.50.254` en gateway** (la virtuelle, pas l'IP réelle d'un routeur)
- R1 répond aux ARP de `.254` → trafic passe par R1
- Si R1 tombe : R2 détecte l'absence de hellos HSRP, prend l'IP virtuelle et le MAC virtuel
- Bascule en **~10 secondes** sans toucher aux postes

## Démarche complète

1. **Audit du réseau V1** — identifier les points de fragilité (R1 unique, pas de DHCP Snooping, ports inutilisés actifs)
2. **Conception V2** — choisir HSRP plutôt que VRRP/GLBP (compatibilité Cisco, simplicité)
3. **Préparation des configurations** dans Notepad++ avant injection → moins d'erreurs
4. **Configuration HSRP** sur tous les VLAN routés
5. **Activation DHCP Snooping** + identification des ports trust (trunks vers R)
6. **Durcissement** : BPDU Guard, MAC sticky, blackhole VLAN 999
7. **Tests de bascule** : éteindre R1 → vérifier que les postes restent connectés
8. **Tests de sécurité** :
   - Brancher un mini-switch sur un port utilisateur → port doit passer en err-disabled
   - Lancer un faux DHCP côté client → réponses doivent être droppées
9. **Export des configurations** (`copy running-config startup-config` + `show running-config` exporté en `.txt`)
10. **Rédaction de la documentation V2.0** en 10 phases — chaque mesure expliquée d'abord en métier puis en technique

## Le principe « Pourquoi avant Comment »

Toute la documentation suit cette règle (exigée par la supervision projet) — chaque mécanisme est présenté en **deux temps** :

> **Exemple — Port Security**
>
> **Le Pourquoi (Métier)** : *« Empêcher un utilisateur ou une personne externe de connecter un équipement non autorisé (ordinateur personnel, routeur Wi-Fi pirate) sur les prises murales sensibles du service IT. »*
>
> **Le Comment (Technique)** : *« Limitation stricte à 2 adresses MAC par port (PC + Téléphone) avec fermeture automatique du port (Shutdown) en cas de violation. »*

→ Ce format est **exploitable par tous les profils** (manager, RSSI, technicien junior) sans nécessiter de connaissance Cisco approfondie.

## Difficultés rencontrées et solutions

### Problème 1 — HSRP fonctionnait mais sans bascule réelle

- **Symptôme** : R2 indiquait bien l'état `Standby` mais quand on éteignait R1, les pings restaient KO.
- **Cause** : l'option `preempt` n'était pas activée → R2 ne reprenait pas activement la main.
- **Solution** : ajout systématique de `standby <VLAN> preempt` sur les deux routeurs. Test : `shutdown` de l'interface de R1 → R2 prend la main en moins de 10 secondes (vérifié au `show standby brief`).
- **Leçon** : HSRP sans `preempt` ne sert presque à rien. C'est l'option qui rend la bascule **automatique et idempotente**.

### Problème 2 — DHCP Snooping a cassé toute la distribution DHCP

- **Symptôme** : juste après activation du Snooping, plus aucun poste ne recevait d'IP.
- **Cause** : les ports trunks vers le routeur (qui transportent les réponses DHCP en retour) n'étaient pas marqués `trust`.
- **Solution** : `ip dhcp snooping trust` sur Fa0/23, Fa0/24 et Gi0/1 (les trois liens trunks vers les autres switches et le routeur).
- **Leçon** : Snooping = **drop par défaut**. Il faut explicitement marquer comme `trust` les ports par lesquels arrivent les **vraies** réponses DHCP, sinon on bloque tout le monde.

### Problème 3 — BPDU Guard désactivait des ports légitimes

- **Symptôme** : un téléphone IP voIP connecté à un PC qui lui-même monte un dock LAN générait des BPDU.
- **Cause** : certains dock LAN intègrent un mini-switch interne qui parle STP.
- **Solution** : pour ces ports spécifiques (poste avec dock), conservation de PortFast mais retrait du BPDU Guard, **remplacé par** `port-security` strict pour conserver une protection équivalente.
- **Leçon** : BPDU Guard est efficace mais peut être contre-productif sur du matériel pro (dock LAN, certains téléphones IP). Avoir une politique différenciée selon le profil de port.

## Documentation technique — Structure (25 pages)

| Phase | Sujet |
|---|---|
| 1 | Structure & présentation (versions, sommaire, consignes de rédaction) |
| 2 | Introduction (contexte, objectifs, bénéfices) |
| 3 | Architecture réseau (schéma, légende, tableau équipements, matrice de connexions) |
| 4 | Plan d'adressage IP (récap, détail par VLAN, réservations, IP management) |
| 5 | VLANs et routage (table, trunks, routage 802.1Q, **HSRP**, optimisation STP) |
| 6 | **Sécurité réseau** (Port Security, ACL, DHCP Snooping, BPDU Guard, SSH, Blackhole, Wi-Fi) |
| 7 | Export et sauvegarde des configurations |
| 8 | Validation des tests |
| 9 | Procédures opérationnelles (dépannage, ajout d'équipement) |
| 10 | Annexes et références |

📄 [Documentation technique V2.0 — 25 pages](docs/01-documentation-technique-v2.pdf)

## Compétences validées

- Concevoir et déployer une **architecture réseau résiliente** (HSRP, doubles uplinks, doubles ISP)
- Maîtriser la **sécurité avancée niveau 2** : DHCP Snooping, BPDU Guard, MAC sticky, blackhole VLAN
- Concevoir des **ACL nommées** (standard et étendues) pour cloisonner les flux
- **Documenter** un SI réseau de manière exhaustive et exploitable
- Appliquer le principe **« Pourquoi avant Comment »** dans la rédaction
- Industrialiser **l'export et la sauvegarde** des configurations Cisco

## Livrables

- 📄 [01 — Documentation technique V2.0 (25 pages)](docs/01-documentation-technique-v2.pdf)
- 📁 [02 — Maquette Cisco Packet Tracer (.pkt)](docs/02-maquette-packet-tracer.pkt)
- ⚙️ [Configuration R1](configs/R1-running-config.txt) — routeur **actif HSRP** + ACL nommées + DHCP IT_POOL
- ⚙️ [Configuration R2](configs/R2-running-config.txt) — routeur **standby HSRP** + ACL identiques
- ⚙️ [Configuration S1](configs/S1-running-config.txt) — switch d'accès + DHCP Snooping + Port-Security MAC sticky + BPDU Guard
- ⚙️ [Configuration S2](configs/S2-running-config.txt) — switch d'accès serveurs + DHCP Snooping

## Liens

- [← Retour au portfolio](https://github.com/PortetWilfried)
- [Voir le projet 8 — Sécurisation d'un réseau local (étape précédente, base)](https://github.com/PortetWilfried/ti-p08-securite-reseau)
