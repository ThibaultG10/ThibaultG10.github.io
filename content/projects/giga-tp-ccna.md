---
title: "Giga TP CCNA : le réseau de la société Corp"
date: 2026-12-27T15:30:00+01:00
draft: false
ShowToc: true
TocOpen: false
description: "Un seul réseau Packet Tracer en 15 phases qui reprend tout le programme du CCNA : VLAN, STP, HSRP, OSPF, NAT, ACL, IPv6, Wi-Fi et dépannage. Énoncé complet, sans corrigé."
tags: ["ccna", "cisco", "packet-tracer", "réseau", "lab"]
---

**Où en est ce TP.** Cet énoncé a été conçu avec l'aide de Claude, une IA. Je ne l'ai pas encore réalisé de bout en bout : il n'a donc pas été testé entièrement dans Packet Tracer, et des erreurs ou des limites du simulateur peuvent s'y cacher. Je le publie pour que ceux qui veulent monter un lab complet puissent s'y mettre dès maintenant. Si tu butes sur un point, dis-le en commentaire : je corrigerai l'énoncé au fil des retours.

**À qui il s'adresse.** À celles et ceux qui préparent le CCNA (ou s'y intéressent) et veulent passer de labs isolés à un réseau d'entreprise complet. Il faut Packet Tracer et un cours CCNA à portée de main.

**Source des labs de référence.** Chaque phase renvoie aux numéros des labs gratuits de Flackbox (Neil Anderson, [flackbox.com/cisco-ccna-lab-guide](https://flackbox.com/cisco-ccna-lab-guide)), qui servent de support de révision. Le scénario de ce TP est distinct : seuls les numéros et les modèles d'équipements en sont repris. Je ne suis pas affilié à Flackbox.

Un seul réseau, construit en 15 phases (0 à 14), qui reprend **toutes les notions des 23 labs Flackbox** (sections 04, 11 à 20, 22 à 30, 33, 34 et 37).

Les consignes disent **quoi** obtenir, jamais **comment**. À toi de chercher (cours, `?` dans l'IOS, documentation Cisco, tes notes).

> **Durée**
>
> Chaque phase est découpée en sessions de 30 min (indiquées en `⏱`). Compte **environ 55 sessions, soit 25 à 30 h** au total. Rien ne presse : mieux vaut une phase bien comprise que trois bâclées.

---

## Règles du jeu

1. **Ordre imposé.** Chaque phase s'appuie sur la précédente. Ne passe à la suivante que si tous les ✅ de la phase sont validés.
2. **Sauvegarde à chaque fin de phase** : enregistre le `.pkt` sous `giga-P01.pkt`, `giga-P02.pkt`, etc., et sauvegarde les configs dans la NVRAM de chaque équipement. Tu pourras revenir en arrière.
3. **Les 💭 se répondent par écrit** (dans tes notes) *avant* de vérifier dans Packet Tracer. Prédire puis vérifier, c'est là qu'on apprend.
4. **Pas de corrigé.** Les consignes ne donnent jamais la solution. Quand tu bloques : relis ton cours, utilise `?` dans l'IOS, consulte la documentation Cisco ou le lab Flackbox indiqué en tête de chaque phase (il contient sa propre solution). Compare ensuite tes `show run` à la consigne, point par point, avec la liste ✅ de validation.
5. **Un bug = une note.** Pour chaque blocage, note symptôme → cause → correctif. Ce sont tes meilleures fiches de révision.
6. Respecte **exactement** les noms, VLAN et adresses du plan. Un nom différent, et la recette finale (annexe C) ne colle plus.

> **Limites connues de Packet Tracer**
>
> - Les routeurs ne peuvent pas être serveur DNS : on utilise un serveur PT.
> - Le WLC ne gère pas bien les trunks (voir phase 13).
> - Selon le modèle de switch multicouche, certaines fonctions (HSRP sur SVI, EtherChannel L3, VTP serveur) peuvent manquer. Fais le test de compatibilité de la phase 0 avant de câbler. Si une fonction n'existe pas sur ton modèle, remplace-le par le modèle indiqué dans le test de compatibilité de la phase 0 et adapte la phase concernée.
> - Port Security : ne génère aucun trafic sur un port avant d'y avoir déclaré la bonne adresse MAC (voir Flackbox 27).
> - La convergence est parfois lente dans PT : attends 1 à 2 minutes avant de conclure à une panne.

---

## Phase 0 : Mise en place `⏱ 3 sessions`

Construis la topologie. Aucune configuration IOS ici, seulement des équipements, des câbles et des noms.

Conseil : fais-le en deux fois. **0a** : tout le HQ (switchs, serveurs, PC). **0b** : routeurs, ISP, agence, Wi-Fi.

### Topologie

![Topologie du réseau de la société Corp](/images/giga-tp-topologie.png)

*Schéma simplifié : les liens doubles (×2) sont deux câbles parallèles. Le détail de chaque lien est dans le tableau de câblage plus bas.*

### Équipements et modèles à prendre dans Packet Tracer

**Convention de noms** : préfixe `HQ-` = siège, `BR-` = agence (*branch*), suffixes `-RTR` = routeur, `-SW` = switch, `CORE` = cœur de réseau, `ACC` = accès. Respecte-les à la lettre.

Ce sont les modèles utilisés dans les labs Flackbox, pour que les noms de ports et les fonctions soient ceux que tu connais.

| Équipements | Modèle PT | Ports utilisés | Remarque |
|---|---|---|---|
| ISP, HQ-EDGE-RTR, BR-RTR, WAN-BACKUP-RTR | Routeur **2911** | Gi0/0, Gi0/1, Gi0/2 | 3 ports Gigabit : c'est exactement ce que le plan demande |
| HQ-CORE1, HQ-CORE2, HQ-SRV-SW | Switch multicouche **3650-24PS** | Gi1/0/1 à 1/0/24 | Même modèle que les labs Flackbox 26 (EtherChannel L3) et 37. Voir le test ci-dessous |
| HQ-ACC1, HQ-ACC2, HQ-ACC3, HQ-TRANSIT-SW, BR-SW | Switch **2960-24TT** | Fa0/1 à 0/24, Gi0/1 et 0/2 | Même modèle que les labs 22 à 27 |
| SRV-Infra, SRV-Web, Ext-Web | **Server-PT** | FastEthernet0 | Services (DNS, DHCP, TFTP, NTP, syslog, HTTP) dans l'onglet *Services* |
| PC-ENG1, PC-ENG2, PC-SALES1, PC-SALES2, PC-ADM1, BR-PC-STAFF, BR-PC-GUEST | **PC-PT** | FastEthernet0 | |
| Laptop-CORP, Laptop-GUEST | **Laptop-PT** | Wi-Fi | Remplace le module Ethernet par une carte Wi-Fi (voir lab Flackbox 37) |
| WLC | **WLC-3504** | Ethernet | Comme dans le lab 37 |
| AP | **LAP-PT** (point d'accès léger) | Ethernet | Comme dans le lab 37 |

Câbles : cuivre droit entre équipements de nature différente (routeur-switch, switch-PC), cuivre **croisé** entre équipements identiques (routeur-routeur, switch-switch, routeur-serveur ou PC-routeur). Packet Tracer propose aussi le câble automatique, mais vérifie que les voyants passent bien au vert.

> **Test de compatibilité (5 min, avant de câbler)**
>
> Place un seul 3650-24PS dans un projet vide et vérifie qu'il accepte :
> 1. une interface VLAN avec **HSRP** (la commande `standby` doit exister) ;
> 2. un lien routé agrégé (port-channel de niveau 3) ;
> 3. le mode **serveur VTP**.
>
> Si l'une de ces fonctions manque, remplace HQ-CORE1 et HQ-CORE2 par des **3560-24PS** (modèle du lab Flackbox 22) et adapte la phase concernée (note ce que tu as dû changer). Dans les labs Flackbox 24 et 25, HSRP tourne sur des routeurs, pas sur des switchs : c'est donc le point à vérifier en premier.

### Câblage

Les « ×2 » sont deux câbles parallèles. Choisis les ports que tu veux (sur le 3650, ce sont des `Gi1/0/x`), mais **note-les** dans tes notes.

| Lien | De | Vers | Câbles |
|---|---|---|---|
| L01 | Ext-Web | ISP | 1 |
| L02 | ISP | HQ-EDGE-RTR (interface Internet) | 1 |
| L03 | HQ-EDGE-RTR | HQ-TRANSIT-SW | 1 |
| L04 | HQ-CORE1 | HQ-TRANSIT-SW | 1 |
| L05 | HQ-CORE2 | HQ-TRANSIT-SW | 1 |
| L06 | WAN-BACKUP-RTR | HQ-TRANSIT-SW | 1 |
| L07 | HQ-EDGE-RTR | BR-RTR | 1 |
| L08 | WAN-BACKUP-RTR | BR-RTR | 1 |
| L09 | BR-RTR | BR-SW | 1 |
| L10 | BR-SW | BR-PC-STAFF | 1 |
| L11 | BR-SW | BR-PC-GUEST | 1 |
| L12 | HQ-CORE1 | HQ-CORE2 (futur trunk L2) | ×2 |
| L13 | HQ-CORE1 | HQ-CORE2 (futur lien routé L3) | ×2 |
| L14 | HQ-CORE1 | HQ-SRV-SW | ×2 |
| L15 | HQ-CORE2 | HQ-SRV-SW | ×2 |
| L16 | HQ-ACC1 | HQ-CORE1 | ×2 |
| L17 | HQ-ACC1 | HQ-CORE2 | ×2 |
| L18 | HQ-ACC2 | HQ-CORE1 | ×2 |
| L19 | HQ-ACC2 | HQ-CORE2 | ×2 |
| L20 | HQ-ACC3 | HQ-CORE1 | 1 |
| L21 | HQ-ACC3 | HQ-CORE2 | 1 |
| L22 | HQ-SRV-SW | SRV-Infra | 1 |
| L23 | HQ-SRV-SW | SRV-Web | 1 |
| L24 | HQ-SRV-SW | WLC | 1 |
| L25 | HQ-ACC1 | PC-ENG1 | 1 |
| L26 | HQ-ACC1 | PC-SALES1 | 1 |
| L27 | HQ-ACC2 | PC-ADM1 | 1 |
| L28 | HQ-ACC2 | PC-ENG2 | 1 |
| L29 | HQ-ACC3 | PC-SALES2 | 1 |
| L30 | HQ-ACC3 | AP | 1 |

Les deux portables Wi-Fi ne sont pas câblés (ils se connecteront en phase 13).

### Plan d'adressage IPv4

| Réseau | Sous-réseau | Notes |
|---|---|---|
| VLAN 10 ENG | 10.1.10.0/24 | .1 = passerelle virtuelle, .2 = HQ-CORE1, .3 = HQ-CORE2 |
| VLAN 20 SALES | 10.1.20.0/24 | idem |
| VLAN 30 ADMIN | 10.1.30.0/24 | idem |
| VLAN 60 WIFI-CORP | 10.1.60.0/24 | idem |
| VLAN 70 WIFI-GUEST | 10.1.70.0/24 | idem |
| VLAN 99 MGMT (HQ) | 10.1.99.0/24 | idem. HQ-ACC1 = .11, HQ-ACC2 = .12, HQ-ACC3 = .13 |
| VLAN 11 SERVERS | 10.1.11.0/24 | uniquement sur HQ-SRV-SW (.1). SRV-Infra = .10, SRV-Web = .20, WLC = .30 |
| Transit (HQ-TRANSIT-SW) | 10.1.100.0/29 | HQ-EDGE-RTR = .1, HQ-CORE1 = .2, HQ-CORE2 = .3, WAN-BACKUP-RTR = .4 |
| Triangle L3 HQ-CORE1 ↔ HQ-CORE2 | 10.1.200.0/30 | HQ-CORE1 = .1, HQ-CORE2 = .2 |
| Triangle L3 HQ-CORE1 ↔ HQ-SRV-SW | 10.1.200.4/30 | HQ-CORE1 = .5, HQ-SRV-SW = .6 |
| Triangle L3 HQ-CORE2 ↔ HQ-SRV-SW | 10.1.200.8/30 | HQ-CORE2 = .9, HQ-SRV-SW = .10 |
| WAN principal HQ-EDGE-RTR ↔ BR-RTR | 10.255.0.0/30 | HQ-EDGE-RTR = .1, BR-RTR = .2 |
| WAN secours WAN-BACKUP-RTR ↔ BR-RTR | 10.255.0.4/30 | WAN-BACKUP-RTR = .5, BR-RTR = .6 |
| Agence VLAN 110 BR-STAFF | 10.2.10.0/24 | BR-RTR = .1 |
| Agence VLAN 120 BR-GUEST | 10.2.20.0/24 | BR-RTR = .1 |
| Agence VLAN 99 BR-MGMT | 10.2.99.0/24 | BR-RTR = .1, BR-SW = .2 |
| Internet (lien HQ-EDGE-RTR) | 203.0.113.0/28 | ISP = .1, HQ-EDGE-RTR = .2 |
| Internet (serveur externe) | 198.51.100.0/24 | ISP = .1, Ext-Web = .10 |
| Loopback 0 | 192.168.255.x/32 | HQ-EDGE-RTR = .1, BR-RTR = .2, WAN-BACKUP-RTR = .3, HQ-CORE1 = .11, HQ-CORE2 = .12, HQ-SRV-SW = .21 |

Adresses fixes des postes jusqu'à la phase 7 : PC-ENG1 10.1.10.101, PC-ENG2 10.1.10.102, PC-SALES1 10.1.20.101, PC-SALES2 10.1.20.102, BR-PC-STAFF 10.2.10.101, BR-PC-GUEST 10.2.20.101. **PC-ADM1 reste en 10.1.30.10 en permanence.**

### Plan IPv6 (utilisé en phase 10)

| Réseau | Préfixe |
|---|---|
| VLAN 10 | 2001:db8:1:10::/64 |
| Transit | 2001:db8:1:100::/64 (HQ-EDGE-RTR ::1, HQ-CORE1 ::2, HQ-CORE2 ::3, WAN-BACKUP-RTR ::4) |
| WAN principal | 2001:db8:ff:1::/64 (HQ-EDGE-RTR ::1, BR-RTR ::2) |
| WAN secours | 2001:db8:ff:2::/64 (WAN-BACKUP-RTR ::1, BR-RTR ::2) |
| Agence VLAN 110 | 2001:db8:2:10::/64 (BR-RTR ::1) |

### Rôles voulus

| Élément | HQ-CORE1 | HQ-CORE2 |
|---|---|---|
| Racine STP et HSRP actif | VLAN 10, 20, 99 | VLAN 30, 60, 70 |
| Secours (racine secondaire, HSRP standby) | VLAN 30, 60, 70 | VLAN 10, 20, 99 |

### Identifiants du lab

Choisis tes propres valeurs (fictives, valables uniquement pour ce lab) et note-les dans tes notes :

| Usage | Valeur |
|---|---|
| Mot de passe privilégié | à définir |
| Mot de passe console | à définir |
| Compte SSH | `admin` + mot de passe à définir |
| Domaine | `corp.lab` |

Prends un mot de passe différent pour chaque usage, même dans un lab : c'est une bonne habitude.

### Configurations fournies (hors TP)

Deux éléments te sont donnés pour que le monde extérieur existe : colle la config de l'**ISP** (annexe A) et règle les serveurs (annexe B).

✅ **Validation phase 0**
- [ ] Le test de compatibilité du 3650 est fait (HSRP, port-channel L3, VTP serveur).
- [ ] Tous les équipements ont le bon modèle et le bon nom (nom d'affichage dans PT).
- [ ] Tous les liens du tableau sont câblés (les voyants passeront au vert après configuration).
- [ ] L'ISP est configuré selon l'annexe A, et Ext-Web a l'adresse 198.51.100.10/24 avec 198.51.100.1 comme passerelle.
- [ ] Fichier `giga-P00.pkt` sauvegardé.

---

## Phase 1 : Bases IOS et accès sécurisé `⏱ 3 sessions`

*Réf. Flackbox 04, 14, 33.*

**Entraînement (15 min)** : sur WAN-BACKUP-RTR, retrouve de mémoire les modes (utilisateur, privilégié, configuration, interface), utilise `?`, la complétion avec Tab, les abréviations et l'historique des commandes. Redémarre le routeur et regarde la séquence de démarrage.

**Consignes** (sur tous les équipements gérables, c'est-à-dire tout sauf HQ-TRANSIT-SW et l'ISP)

1. Donne à chaque équipement son nom exact.
2. Ajoute une bannière d'avertissement qui prévient que l'accès est réservé aux personnes autorisées.
3. Décris chaque interface câblée avec le format `TO-<équipement>-<port>`.
4. L'accès au mode privilégié est protégé par un mot de passe qui n'est lisible nulle part dans la configuration.
5. Aucun mot de passe ne doit apparaître en clair dans les `show`.
6. La console est protégée par mot de passe seul (pas de nom d'utilisateur). La console et les lignes distantes (0 à 15) déconnectent au bout de 15 minutes d'inactivité.
7. L'accès distant se fait **uniquement en SSH version 2**, avec un compte local. Telnet est refusé.
8. Configure les interfaces des routeurs pour les liens ISP ↔ HQ-EDGE-RTR, HQ-EDGE-RTR ↔ BR-RTR et WAN-BACKUP-RTR ↔ BR-RTR selon le plan d'adressage. N'oublie pas de les activer.
9. Sur le lien HQ-EDGE-RTR ↔ BR-RTR, fixe manuellement vitesse et duplex d'un seul côté et observe. Rétablis ensuite la négociation automatique.
10. HQ-EDGE-RTR ne doit pas révéler d'informations sur lui-même à l'ISP via le protocole de découverte Cisco, mais doit continuer à en échanger avec BR-RTR.

> **💭 Questions**
>
> - Pourquoi une interface de routeur est-elle éteinte par défaut, et pas celle d'un switch ?
> - Quelle est la différence entre un mot de passe « enable » et un « secret » ? Que fait le chiffrement des mots de passe, et que ne fait-il pas ?
> - Qu'observes-tu quand les deux côtés d'un lien ont des paramètres vitesse/duplex incohérents ? Le lien tombe-t-il ?

✅ **Validation**
- [ ] SSH de BR-RTR vers HQ-EDGE-RTR avec le compte `admin` : OK. Telnet : refusé.
- [ ] Console protégée par mot de passe seul, sans nom d'utilisateur.
- [ ] Aucun mot de passe lisible dans la config.
- [ ] Ping ISP ↔ HQ-EDGE-RTR, HQ-EDGE-RTR ↔ BR-RTR, WAN-BACKUP-RTR ↔ BR-RTR OK.
- [ ] HQ-EDGE-RTR voit BR-RTR comme voisin CDP, mais pas l'ISP.

---

## Phase 2 : VLAN, VTP et trunks `⏱ 3 sessions`

*Réf. Flackbox 22, 11.*

> **Conseil**
>
> Jusqu'à la phase 3, laisse **désactivé** un des deux câbles de chaque paire redondante (L12 à L19) pour éviter les boucles.

**Consignes**

1. Crée les VLAN du HQ avec leurs noms : 10 `ENG`, 20 `SALES`, 30 `ADMIN`, 60 `WIFI-CORP`, 70 `WIFI-GUEST`, 99 `MGMT`, 199 `NATIVE`.
2. Utilise VTP, domaine `CORP`, avec un mot de passe :
   - HQ-CORE1 est le serveur.
   - HQ-ACC1 et HQ-ACC2 apprennent les VLAN de HQ-CORE1 et ne peuvent pas être modifiés à la main.
   - HQ-CORE2 et HQ-ACC3 ne se synchronisent pas, mais ne bloquent pas la propagation. Crée leurs VLAN à la main.
3. Tous les liens entre switchs sont des trunks, sans négociation automatique. Chaque trunk n'autorise que les VLAN nécessaires. Le VLAN natif est le 199.
4. Place les ports des PC dans le bon VLAN : PC-ENG1 et PC-ENG2 en 10, PC-SALES1 et PC-SALES2 en 20, PC-ADM1 en 30, AP en 99.
5. Configure l'adresse de gestion de HQ-ACC1, HQ-ACC2 et HQ-ACC3 dans le VLAN 99 (plan d'adressage), avec une passerelle par défaut.
6. Configure les adresses fixes des PC (passerelle = .1 de leur VLAN, qui n'existe pas encore).
7. Sur BR-SW, crée les VLAN 110 `BR-STAFF`, 120 `BR-GUEST`, 99 `BR-MGMT` et 199 `NATIVE`. Place BR-PC-STAFF en 110 et BR-PC-GUEST en 120. Le lien vers BR-RTR est un trunk avec 199 comme VLAN natif.
8. **Observation des tables MAC** : sur HQ-ACC1 et HQ-CORE1, vide la table MAC dynamique, génère du trafic entre deux PC du même VLAN et regarde quelles adresses MAC apparaissent, sur quels ports.

> **💭 Questions**
>
> - Pourquoi la table MAC d'un switch du cœur contient-elle les adresses de PC branchés sur d'autres switchs ?
> - Qu'arrive-t-il à un VLAN supprimé sur le serveur VTP ? Et qu'est-ce qui rend un switch qu'on branche à chaud potentiellement dangereux pour la base VLAN ?
> - Pourquoi change-t-on le VLAN natif ?

✅ **Validation**
- [ ] PC-ENG1 ping PC-ENG2 (deux switchs d'accès différents).
- [ ] PC-ENG1 ne ping pas PC-SALES1 (normal, pas encore de routage).
- [ ] HQ-ACC1 et HQ-ACC2 voient les VLAN de HQ-CORE1 ; HQ-CORE2 et HQ-ACC3 ont les leurs localement.
- [ ] Aucun message d'incohérence de VLAN natif.
- [ ] Les trunks n'autorisent que les VLAN prévus.

---

## Phase 3 : EtherChannel et Spanning Tree `⏱ 4 sessions`

*Réf. Flackbox 26, 25.*

**EtherChannel de niveau 2** (réactive les liens désactivés en phase 2, sans casser la connectivité)

1. HQ-CORE1 ↔ HQ-CORE2 (L12) : agrégation **statique**, en trunk.
2. HQ-ACC1 vers HQ-CORE1 et vers HQ-CORE2 : **LACP**, 2 liens chacun.
3. HQ-ACC2 vers HQ-CORE1 et vers HQ-CORE2 : **PAgP**, 2 liens chacun.
4. Les trunks fonctionnent toujours à travers les agrégations. Décris chaque port-channel.

**EtherChannel de niveau 3** (triangle HQ-CORE1, HQ-CORE2, HQ-SRV-SW)

5. Active le routage IP sur HQ-CORE1, HQ-CORE2 et HQ-SRV-SW.
6. Les trois liens L13, L14 et L15 sont des **liens routés agrégés avec LACP**, adressés avec les /30 du plan.

**Spanning Tree**

7. Utilise la version rapide de STP, par VLAN, sur tous les switchs.
8. Respecte le tableau « Rôles voulus » : HQ-CORE1 est racine des VLAN 10, 20 et 99 ; HQ-CORE2 est racine des VLAN 30, 60 et 70. Chacun est racine secondaire des VLAN de l'autre.
9. Les ports vers les PC et le point d'accès passent immédiatement en transmission, et se **ferment automatiquement** si un switch est détecté de l'autre côté.
10. Un switch inconnu branché sur les ports d'accès ou les liens vers les Acc ne doit **jamais** pouvoir devenir racine. Protège les bons ports de HQ-CORE1 et HQ-CORE2.
11. Sans rien changer à la config, trouve : pour le VLAN 10, quel port de HQ-ACC3 est bloqué ? Pour le VLAN 30 ?

> **💭 Questions**
>
> - Quelle bande passante totale a-t-on entre HQ-ACC1 et HQ-CORE1 maintenant ?
> - Un EtherChannel LACP est configuré d'un côté en mode passif et de l'autre en mode passif : monte-t-il ? Et PAgP ?
> - Quels ports STP vas-tu voir bloqués dans le triangle L3 ? Pourquoi ?
> - Éteins HQ-CORE1 : prédis le temps de reconvergence, puis mesure-le.

✅ **Validation**
- [ ] Les 5 EtherChannel L2 sont en service, avec le bon protocole.
- [ ] Les 3 EtherChannel L3 sont en service et les voisins /30 se pingent.
- [ ] Les racines STP respectent le tableau, pour chaque VLAN.
- [ ] Rebrancher un switch sauvage sur un port d'accès ferme le port.
- [ ] Un switch qui annonce une priorité meilleure que la racine ne la détrône pas.

---

## Phase 4 : Passerelles, HSRP et inter-VLAN `⏱ 4 sessions`

*Réf. Flackbox 22, 24.*

**HQ**

1. Crée les interfaces VLAN (SVI) 10, 20, 30, 60, 70 et 99 sur HQ-CORE1 et HQ-CORE2 avec les adresses du plan.
2. Chaque VLAN est protégé par HSRP : la passerelle virtuelle est l'adresse .1. L'actif suit le tableau « Rôles voulus » (le même équipement que la racine STP).
3. Si l'actif d'un VLAN revient après une panne, il reprend son rôle.
4. HQ-SRV-SW : crée le VLAN 11 `SERVERS` et son interface VLAN, qui est la passerelle des serveurs. Configure les adresses fixes de SRV-Infra, SRV-Web et du WLC.
5. Les PC utilisent l'adresse virtuelle comme passerelle.

**Agence**

6. BR-RTR est la passerelle des VLAN 110, 120 et 99 (avec **une seule interface physique** vers BR-SW). Le VLAN natif du trunk est le 199.
7. BR-SW a son adresse de gestion et sa passerelle par défaut.

**Tests**

8. Vérifie l'adresse MAC de la passerelle virtuelle et celle de l'interface physique de l'actif. Quelle MAC les PC utilisent-ils ?
9. Depuis PC-ENG1, lance un ping continu vers la passerelle. Éteins HQ-CORE1 : combien de paquets perds-tu ? Rallume HQ-CORE1 : y a-t-il une coupure ?

> **💭 Questions**
>
> - Pour PC-ADM1 (VLAN 30, actif sur HQ-CORE2), quel chemin prend le trafic vers PC-ENG1 (VLAN 10, actif sur HQ-CORE1) ? Y a-t-il un détour ? Pourquoi aligne-t-on racine STP et HSRP actif ?
> - Pourquoi l'interface physique d'une passerelle virtuelle a-t-elle sa propre adresse IP en plus de la virtuelle ?
> - Quelle différence y a-t-il entre l'inter-VLAN par SVI et par sous-interfaces ?

✅ **Validation**
- [ ] PC-ENG1 ping PC-SALES1 et PC-ADM1 (inter-VLAN HQ).
- [ ] PC-ENG1 ping un serveur en 10.1.11.x ? Pas encore (pas de routage entre HQ-CORE et HQ-SRV-SW) : note-le.
- [ ] BR-PC-STAFF ping BR-PC-GUEST (inter-VLAN agence).
- [ ] Le basculement HSRP fonctionne dans les deux sens.
- [ ] Les switchs d'accès répondent au ping sur leur adresse de gestion depuis leur passerelle.

---

## Phase 5 : Routage statique `⏱ 3 sessions`

*Réf. Flackbox 16.*

**Consignes** (aucun protocole dynamique)

1. Configure les adresses du segment transit (HQ-EDGE-RTR, HQ-CORE1, HQ-CORE2, WAN-BACKUP-RTR) selon le plan. Active les interfaces.
2. Tout le HQ (PC, serveurs, switchs) doit pouvoir joindre l'agence, et réciproquement, avec **le moins de routes possible** :
   - BR-RTR atteint tous les réseaux du HQ avec **une seule route**.
   - HQ-EDGE-RTR et WAN-BACKUP-RTR atteignent tous les réseaux de l'agence avec **une seule route** chacun.
   - HQ-CORE1 et HQ-CORE2 joignent le réseau des serveurs.
   - HQ-SRV-SW joint le reste du monde.
3. HQ-EDGE-RTR a une route par défaut vers l'ISP. Tous les autres équipements l'atteignent via HQ-EDGE-RTR.
4. **Redondance par route flottante** : BR-RTR passe par HQ-EDGE-RTR pour tout, mais bascule vers WAN-BACKUP-RTR si le lien HQ-EDGE-RTR ↔ BR-RTR tombe. Idem pour HQ-SRV-SW vers HQ-CORE1 puis HQ-CORE2.
5. **Plus longue correspondance** : sans toucher à la route par défaut de BR-RTR, fais passer le trafic de BR-PC-STAFF vers SRV-Infra (10.1.11.10) par WAN-BACKUP-RTR, alors que tout le reste continue par HQ-EDGE-RTR.
6. **Équilibrage** : temporairement, fais partager par BR-RTR le trafic vers l'extérieur entre HQ-EDGE-RTR et WAN-BACKUP-RTR, puis rétablis le basculement.
7. Observe les tables de routage : routes connectées, routes locales, distance administrative des routes statiques et flottantes.

> **💭 Questions**
>
> - Pourquoi voit-on aussi une route /32 « locale » pour chaque adresse de routeur ?
> - Pourquoi un ping de BR-PC-STAFF vers Ext-Web (198.51.100.10) échoue-t-il alors que HQ-EDGE-RTR joint l'ISP ? (Ne corrige pas : c'est la phase 8.)
> - Que se passe-t-il si tu configures deux routes vers le même préfixe via deux next-hops, à la même distance ?

✅ **Validation**
- [ ] BR-PC-STAFF ↔ PC-ENG1, SRV-Infra, SRV-Web : OK.
- [ ] Tous les équipements se joignent.
- [ ] Coupe le lien HQ-EDGE-RTR ↔ BR-RTR : la connectivité reprend via WAN-BACKUP-RTR en quelques secondes.
- [ ] Le trafic BR-PC-STAFF vers SRV-Infra passe bien par WAN-BACKUP-RTR (vérifie avec un traceroute).
- [ ] BR-PC-STAFF → Ext-Web échoue (attendu).

---

## Phase 6 : Routage dynamique et OSPF `⏱ 6 sessions`

*Réf. Flackbox 17, 19, 20.*

### 6a. Expériences (tu défais tout à la fin)

1. Supprime toutes les routes statiques internes. Garde uniquement la route par défaut de HQ-EDGE-RTR vers l'ISP.
2. **RIPv2** : active-le sur tous les équipements L3 (HQ-EDGE-RTR, BR-RTR, WAN-BACKUP-RTR, HQ-CORE1, HQ-CORE2, HQ-SRV-SW), sans résumé automatique. L'ISP ne reçoit jamais tes routes. Tous les équipements apprennent la route par défaut via RIP.
3. Observe les mises à jour avec le débogage (type de trafic : broadcast, unicast, multicast ?).
4. **EIGRP (AS 100)** : active-le en parallèle sur les mêmes équipements. Prédis quelle table l'emporte, puis vérifie.
5. **OSPF** : même chose en parallèle. Prédis, puis vérifie.
6. Coupe un lien, observe ce qui change dans la table de routage et dans la base de chaque protocole.
7. Configure la loopback 0 de chaque équipement L3 (192.168.255.x/32) et annonce-les dans le protocole de ton choix.
8. Les interfaces qui mènent à des PC ou à l'ISP ne forment jamais de voisinage, mais leurs réseaux restent annoncés.
9. Supprime RIP et EIGRP. Il ne reste plus qu'OSPF.

### 6b. OSPF : conception finale

10. **Zone 0** : segment transit (HQ-EDGE-RTR, HQ-CORE1, HQ-CORE2, WAN-BACKUP-RTR), triangle, HQ-SRV-SW et leurs loopbacks. **Zone 1** : liens WAN et agence (BR-RTR). HQ-EDGE-RTR et WAN-BACKUP-RTR sont donc des routeurs de bordure de zones (ABR).
11. Fixe les identifiants de routeur de façon prévisible (sans dépendre de l'ordre d'activation).
12. Règle la bande passante de référence de façon cohérente sur tous les équipements (100 Gbit/s = coût 1). Prédis les coûts des liens FastEthernet, Gigabit et des EtherChannel L3.
13. **DR/BDR** sur le segment transit : HQ-EDGE-RTR est DR, HQ-CORE1 est BDR, WAN-BACKUP-RTR ne peut jamais être élu.
14. Fais d'abord de HQ-EDGE-RTR le chemin préféré de BR-RTR vers le HQ, avec WAN-BACKUP-RTR en secours. Puis (variante) fais équilibrer BR-RTR sur HQ-EDGE-RTR et WAN-BACKUP-RTR.
15. **Résumés** sur les ABR : la zone 1 voit une seule route pour le HQ ; la zone 0 voit une seule route pour l'agence et les liens WAN.
16. **Route par défaut** : HQ-EDGE-RTR annonce sa route vers Internet à tous les équipements OSPF, tant qu'il l'a.
17. Tests de panne : coupe HQ-EDGE-RTR ↔ BR-RTR, éteins HQ-CORE1, éteins HQ-EDGE-RTR. Que devient Internet pour chaque cas ?

> **💭 Questions**
>
> - Compare les routes retenues par RIP, EIGRP et OSPF vers un même sous-réseau : pourquoi n'en gardent-ils pas le même nombre ?
> - Quand deux protocoles connaissent le même préfixe, qui gagne : distance administrative ou métrique ?
> - Pourquoi BR-RTR ne partage-t-il pas le trafic entre HQ-EDGE-RTR et WAN-BACKUP-RTR avec les résumés ?
> - Que se passe-t-il si tu changes la priorité d'un routeur sur un segment qui a déjà un DR ?

✅ **Validation**
- [ ] Tous les voisinages OSPF attendus sont `FULL` (ou `2WAY` entre routeurs ni DR ni BDR).
- [ ] Les identifiants, DR et BDR sont ceux demandés.
- [ ] Chaque équipement a une route par défaut vers HQ-EDGE-RTR.
- [ ] BR-RTR ne voit qu'un résumé pour le HQ.
- [ ] Le basculement HQ-EDGE-RTR → WAN-BACKUP-RTR reprend en quelques secondes.
- [ ] Aucun voisinage OSPF ne se forme sur les ports des PC.

---

## Phase 7 : DHCP `⏱ 3 sessions`

*Réf. Flackbox 23.*

1. **Agence** : BR-RTR est serveur DHCP pour les VLAN 110 et 120. Les 10 premières adresses de chaque plage sont réservées. Le DNS distribué est SRV-Infra, le domaine `corp.lab`.
2. **HQ** : SRV-Infra distribue les adresses des VLAN 10, 20, 30, 60, 70 et 99 (réserve les 20 premières adresses de chaque plage).
3. Les clients du HQ doivent obtenir leur adresse depuis ce serveur central, **même si HQ-CORE1 est éteint**.
4. PC-ADM1 garde son adresse fixe 10.1.30.10.
5. Passe tous les autres PC en DHCP et vérifie les baux, côté client et côté serveur.

> **💭 Questions**
>
> - Sans configuration particulière, pourquoi un client du VLAN 10 ne reçoit-il pas d'adresse du serveur du VLAN 11 ?
> - Quelle adresse source un serveur DHCP voit-il dans la requête relayée ? Comment sait-il quel pool utiliser ?
> - Que se passe-t-il si les deux relais envoient la même requête ?

✅ **Validation**
- [ ] Tous les PC (sauf PC-ADM1) ont une adresse, une passerelle et un DNS.
- [ ] Éteins HQ-CORE1 : un PC du VLAN 30 (actif HQ-CORE2) renouvelle son bail. Un PC du VLAN 10 aussi.
- [ ] Aucune adresse réservée n'est distribuée.
- [ ] Les baux de l'agence apparaissent sur BR-RTR.

---

## Phase 8 : NAT `⏱ 3 sessions`

*Réf. Flackbox 29.*

1. Identifie les interfaces « intérieures » et « extérieure » de HQ-EDGE-RTR. Il y a **deux** interfaces intérieures.
2. **NAT statique** : SRV-Web est joignable depuis Internet à l'adresse publique 203.0.113.3. Teste depuis Ext-Web avec le navigateur.
3. **NAT dynamique** (sans PAT) : les réseaux ENG et SALES se traduisent avec la plage 203.0.113.4 à 203.0.113.12, premier arrivé premier servi. Observe la table de traduction.
4. Réduis temporairement la plage à 2 adresses et provoque l'épuisement. Observe le comportement du troisième PC.
5. Active le PAT pour que la dernière adresse soit réutilisable, observe, puis **supprime toute la configuration NAT et l'ACL associée**.
6. **PAT final** : passe l'interface extérieure de HQ-EDGE-RTR en DHCP (adresse fournie par l'ISP). Tous les réseaux privés du HQ et de l'agence partagent cette adresse. Le NAT continue à marcher si le fournisseur change l'adresse.
7. Rends **SRV-Web accessible depuis Internet** sur le port HTTP, via l'adresse publique de HQ-EDGE-RTR.
8. Observe la table de traduction et les statistiques NAT.

> **💭 Questions**
>
> - Quelle est la différence entre adresse locale interne, globale interne, locale externe et globale externe ?
> - Pourquoi les pings de l'agence vers Ext-Web échouaient avant cette phase ?
> - Que devient la route par défaut de HQ-EDGE-RTR quand l'adresse vient du DHCP ? Et sa route annoncée en OSPF ?

✅ **Validation**
- [ ] Ext-Web atteint SRV-Web (statique, puis redirection de port).
- [ ] PC-ENG1 et BR-PC-STAFF atteignent Ext-Web.
- [ ] La table NAT montre bien les traductions attendues, avec l'adresse DHCP.
- [ ] Après épuisement de la plage dynamique, tu sais expliquer ce qui s'est passé.
- [ ] La route par défaut OSPF est toujours annoncée par HQ-EDGE-RTR.

---

## Phase 9 : Sécurité L2 et listes de contrôle d'accès `⏱ 4 sessions`

*Réf. Flackbox 27, 28, 33.*

### 9a. Port Security

1. Tous les ports inutilisés des switchs sont **éteints** et placés dans le VLAN 199.
2. HQ-ACC1 (port de PC-ENG1) : 1 seule adresse MAC, apprise automatiquement et conservée dans la config. En cas de violation, le port reste ouvert mais refuse et compte les trames (pas d'extinction).
3. HQ-ACC2 (port de PC-ADM1) : seule l'adresse MAC de PC-ADM1 est autorisée, déclarée à la main. En cas de violation, le port s'éteint.
4. HQ-ACC3 (port de PC-SALES2) : paramètres par défaut.
5. Provoque une violation sur chaque port (remplace le PC par un autre) et observe les trois comportements. Rétablis chaque port.

### 9b. Politique d'accès

Mets en œuvre cette politique avec des ACL :

| Source | Règle |
|---|---|
| ADMIN (VLAN 30) | Accès à tout |
| ENG (VLAN 10) et WIFI-CORP (VLAN 60) | Pas d'accès à ADMIN (30) ni MGMT (99). Tout le reste est autorisé |
| SALES (VLAN 20) | HQ : seulement SRV-Web (HTTP/HTTPS) et le DNS de SRV-Infra. Internet autorisé. Rien d'autre en interne (agence comprise) |
| WIFI-GUEST (VLAN 70) | Internet seulement, plus DHCP et DNS vers SRV-Infra |
| BR-STAFF (VLAN 110) | SRV-Web, DNS de SRV-Infra, Internet |
| BR-GUEST (VLAN 120) | Internet seulement |

6. La politique doit tenir **quel que soit l'actif HSRP** : applique-la aux deux HQ-CORE.
7. Ajoute une règle au milieu d'une ACL existante **sans la supprimer ni la recréer**.
8. Vérifie les compteurs de chaque règle.
9. **Gestion distante** : seul PC-ADM1 (10.1.30.10) peut ouvrir une session SSH sur les équipements. Teste depuis un autre poste.
10. Protège HQ-EDGE-RTR côté Internet : à toi de définir quel trafic entrant est strictement nécessaire.

> **💭 Questions**
>
> - Où places-tu chaque ACL (près de la source, près de la destination, en entrée, en sortie) ? Pourquoi ?
> - Pourquoi les invités n'ont-ils plus d'adresse après ton ACL (si c'est le cas) ?
> - Quelle différence entre ACL standard et étendue, et pourquoi l'ordre des règles compte-t-il ?

✅ **Validation** (matrice dans l'annexe C)
- [ ] Les trois modes de violation sont observés.
- [ ] Chaque ligne « Sécurité » de la recette finale est correcte.
- [ ] Un SSH depuis PC-ENG1 échoue, depuis PC-ADM1 réussit.
- [ ] Les ACL ne cassent ni DHCP ni DNS.

> **Bonus hors Flackbox**
>
> Si ton PT le supporte : protège le DHCP des PC avec la surveillance DHCP (DHCP snooping) et l'inspection ARP dynamique (DAI) sur HQ-ACC1. Ils sont au programme du CCNA.

---

## Phase 10 : IPv6 en double pile `⏱ 3 sessions`

*Réf. Flackbox 30.*

1. Adresse IPv6 globale sur : VLAN 10 (HQ-CORE1 seul est la passerelle IPv6), transit (HQ-EDGE-RTR, HQ-CORE1, HQ-CORE2, WAN-BACKUP-RTR), les deux WAN, VLAN 110 (BR-RTR). Voir le plan IPv6.
2. Adresses locales au lien fixes : HQ-EDGE-RTR `FE80::1`, BR-RTR `FE80::2`, WAN-BACKUP-RTR `FE80::3`, HQ-CORE1 `FE80::11`, HQ-CORE2 `FE80::12`.
3. Active le routage IPv6 sur tous les équipements de transit.
4. PC-ENG1 : adresse IPv6 manuelle `2001:db8:1:10::101/64`, passerelle HQ-CORE1.
5. BR-PC-STAFF : adresse **automatique** (le routeur de l'agence annonce le préfixe).
6. Routes statiques IPv6 pour que PC-ENG1 et BR-PC-STAFF se joignent, avec le minimum de routes. Pas de protocole dynamique.
7. Observe la table des voisins IPv6, les adresses locales au lien créées automatiquement, et l'adresse EUI-64 de BR-PC-STAFF (comment est-elle construite ?).

> **💭 Questions**
>
> - Pourquoi une interface qui n'a reçu aucune adresse IPv6 globale a-t-elle quand même une adresse locale au lien ?
> - Pourquoi un ping vers une adresse non locale échoue-t-il tant que le routage IPv6 n'est pas activé ?
> - Que remplace ARP en IPv6 ?

✅ **Validation**
- [ ] PC-ENG1 ↔ BR-PC-STAFF en IPv6 (et toujours en IPv4).
- [ ] BR-PC-STAFF a une adresse construite à partir de l'adresse MAC.
- [ ] Ping des adresses locales au lien entre voisins directs.
- [ ] Seules les routes strictement nécessaires sont présentes.

---

## Phase 11 : DNS, ARP, NTP, Syslog et SNMP `⏱ 4 sessions`

*Réf. Flackbox 12, 33, 34.*

1. **DNS** : saisis les enregistrements de l'annexe B sur SRV-Infra. Tous les routeurs et switchs L3 utilisent SRV-Infra comme DNS. Vérifie que `BR-RTR` se ping depuis HQ-EDGE-RTR par son nom, et que les PC résolvent `web`.
2. **ARP** : prédis, puis vérifie, le contenu du cache ARP de HQ-EDGE-RTR. Un PC de l'agence contient-il l'adresse MAC de SRV-Infra ? Pourquoi ?
3. **NTP** : SRV-Infra est la source de temps. Tous les équipements se synchronisent avec lui, fuseau Europe/Paris (UTC+1). Les journaux ont l'heure.
4. **Syslog** : tous les équipements envoient leurs messages à SRV-Infra, tous niveaux. Provoque un événement (une interface qui tombe) et retrouve-le sur le serveur.
5. **SNMP** : définis des communautés en lecture seule et en lecture-écriture sur HQ-EDGE-RTR (choisis les noms), puis restreins l'accès à SRV-Infra.

> **💭 Questions**
>
> - Combien de niveaux de gravité syslog existent, et lequel est le plus grave ?
> - Pourquoi NTP est-il indispensable pour l'analyse d'incident ?
> - Quelle différence entre communauté en lecture seule et lecture-écriture, et pourquoi SNMPv1/v2c est-il peu sûr ?

✅ **Validation**
- [ ] Ping par nom depuis les routeurs et les PC.
- [ ] Tous les équipements affichent l'heure correcte et synchronisée.
- [ ] Les événements apparaissent sur SRV-Infra avec l'heure.
- [ ] Le serveur NTP et le DNS survivent à l'extinction de HQ-CORE1.

---

## Phase 12 : Maintenance des équipements `⏱ 3 sessions`

*Réf. Flackbox 15.*

> **Sauvegarde d'abord**
>
> Cette phase est destructive. Sauvegarde ton `.pkt` avant, et travaille sur **WAN-BACKUP-RTR** (équipement de secours) et **HQ-ACC3**.

1. Sauvegarde la config courante de **tous** les équipements sur le serveur TFTP, avec une convention de nommage claire.
2. Sauvegarde la config de WAN-BACKUP-RTR en mémoire flash et vérifie.
3. Sauvegarde l'image IOS de WAN-BACKUP-RTR sur le TFTP.
4. **Réinitialisation d'usine** de WAN-BACKUP-RTR, puis restaure sa config depuis le TFTP.
5. **Récupération de mot de passe** sur WAN-BACKUP-RTR : mets un nouveau mot de passe privilégié, puis simule un oubli et récupère l'accès sans perdre la configuration.
6. Supprime l'image IOS de WAN-BACKUP-RTR et récupère-la depuis le TFTP.
7. Mets à jour l'IOS d'HQ-ACC3 avec une image proposée par le serveur TFTP de PT, puis vérifie la nouvelle version.

> **💭 Questions**
>
> - Quel registre de configuration permet d'ignorer la config de démarrage, et pourquoi faut-il être prudent à la sortie du mode récupération ?
> - Que contient la ROMMON, et pourquoi existe-t-elle ?

✅ **Validation**
- [ ] Chaque équipement a sa sauvegarde sur le TFTP.
- [ ] WAN-BACKUP-RTR est revenu en service avec sa config d'origine et son image.
- [ ] HQ-ACC3 tourne sur la nouvelle version, et son VLAN/trunk fonctionnent encore.

---

## Phase 13 : Wi-Fi `⏱ 4 sessions`

*Réf. Flackbox 37.*

1. Le WLC (10.1.11.30) est joignable depuis PC-ADM1.
2. Le point d'accès (HQ-ACC3, VLAN 99) obtient son adresse par DHCP et **trouve tout seul** le WLC (cherche comment : DNS, annexe B) et s'enregistre.
3. WLAN `CORP-WIFI` : clients dans le VLAN 60, accès protégé par WPA2. Utilise Laptop-CORP.
4. WLAN `GUEST-WIFI` : clients dans le VLAN 70, accès protégé par un mot de passe partagé. Utilise Laptop-GUEST.
5. Les deux portables obtiennent leur adresse par DHCP (le relais du HQ).
6. La politique de sécurité de la phase 9 s'applique aux deux WLAN.

> **Piège PT**
>
> Packet Tracer gère mal le trunk côté WLC. Regarde comment le lab Flackbox 37 le contourne (routeur `MGMT_NET`). Si ça résiste, fais cette phase à côté dans le `.pkt` du lab 37 et récupère les notions.

> **💭 Questions**
>
> - Quelle est la différence entre un point d'accès autonome et un point d'accès léger ?
> - Quel tunnel relie le point d'accès au contrôleur ? Que transporte-t-il ?
> - Pourquoi sépare-t-on invités et employés dans des VLAN distincts ?

✅ **Validation**
- [ ] L'AP est enregistré sur le WLC.
- [ ] Laptop-CORP reçoit une adresse 10.1.60.x et joint les serveurs autorisés.
- [ ] Laptop-GUEST reçoit une adresse 10.1.70.x, joint Internet, pas les serveurs internes.

---

## Phase 14 : Dépannage et recette finale `⏱ 4 sessions et plus`

*Réf. Flackbox 13, 18.*

### Méthode

Pour chaque panne, tiens ce journal dans tes notes : **Symptôme → Hypothèse → Test → Cause → Correctif → Vérification que rien d'autre n'est cassé**. Choisis une approche (de bas en haut, de haut en bas, ou diviser pour régner) et tiens-t'y.

### Procédure

Quand les phases 1 à 13 sont validées :

1. Sauvegarde `giga-final.pkt`.
2. Fais casser le réseau par quelqu'un d'autre (un binôme, un camarade), **une panne à la fois**, sur une copie du fichier. Seul, prépare une liste de pannes sur des papiers pliés et tires-en un, sans regarder ce que tu as écrit avant de te lancer.
3. Cherche avec ta méthode, sans lire la configuration de bout en bout : va-t-on vite au problème, ou fouille-t-on au hasard ?
4. Quand tu penses avoir trouvé, applique le correctif, puis rejoue les tests de l'annexe C pour vérifier que rien d'autre n'est cassé.

Les pannes touchent toutes les couches. Quelques idées pour constituer ta liste :

- **Câblage et interfaces** : interface en `shutdown`, vitesse ou duplex incohérents.
- **VLAN et trunks** : mauvais VLAN sur un port d'accès, VLAN absent d'un trunk, VLAN natif différent des deux côtés.
- **STP et HSRP** : priorité modifiée, préemption retirée, mauvais numéro de groupe.
- **Routage** : route statique erronée, réseau oublié dans OSPF, interface passive à tort, mauvaise zone.
- **DHCP** : relais manquant, pool erroné, plage réservée oubliée.
- **NAT** : interfaces intérieure et extérieure inversées, ACL de traduction incomplète.
- **ACL** : règles dans le mauvais ordre, ACL appliquée sur la mauvaise interface ou dans le mauvais sens.
- **Services** : enregistrement DNS faux, serveur NTP ou syslog mal pointé.
- **Sécurité** : port security qui ferme un port légitime, SSH ouvert au mauvais poste.

### Recette finale

Voir l'annexe C. Quand toutes les lignes sont validées, le giga TP est terminé.

> **Après le TP**
>
> Refais la phase 0 à 8 **de mémoire** en 2 h, en chronométrant. C'est un excellent test avant l'examen.

---

## Annexe A : Configuration de l'ISP (fournie, hors TP)

À coller telle quelle sur le routeur ISP.

```
hostname ISP
interface GigabitEthernet0/0
 ip address 203.0.113.1 255.255.255.240
 no shutdown
interface GigabitEthernet0/1
 ip address 198.51.100.1 255.255.255.0
 no shutdown
ip dhcp excluded-address 203.0.113.1 203.0.113.12
ip dhcp pool PUBLIC
 network 203.0.113.0 255.255.255.240
 default-router 203.0.113.1
```

## Annexe B : Serveurs

| Serveur | Réglages |
|---|---|
| SRV-Infra (10.1.11.10/24, passerelle 10.1.11.1) | Services activés : DNS, DHCP (rempli en phase 7), TFTP, NTP, SYSLOG |
| SRV-Web (10.1.11.20/24, passerelle 10.1.11.1) | HTTP activé, avec une page qui permet de le reconnaître |
| Ext-Web (198.51.100.10/24, passerelle 198.51.100.1) | HTTP et HTTPS activés, avec une page différente de SRV-Web |

Enregistrements DNS (type A) sur SRV-Infra, à saisir au fur et à mesure :

| Nom | Adresse |
|---|---|
| HQ-EDGE-RTR | 192.168.255.1 |
| BR-RTR | 192.168.255.2 |
| WAN-BACKUP-RTR | 192.168.255.3 |
| HQ-CORE1 | 192.168.255.11 |
| HQ-CORE2 | 192.168.255.12 |
| HQ-SRV-SW | 192.168.255.21 |
| web | 10.1.11.20 |
| ext | 198.51.100.10 |
| cisco-capwap-controller | 10.1.11.30 |

## Annexe C : Recette finale

| # | Test | Résultat attendu |
|---|---|---|
| 1 | PC-ENG1 → SRV-Web (HTTP) | OK |
| 2 | PC-ENG1 → PC-ADM1 (ping) | Refusé |
| 3 | PC-ENG1 → Ext-Web | OK (NAT) |
| 4 | PC-SALES1 → SRV-Web (HTTP) | OK |
| 5 | PC-SALES1 → SRV-Infra (ping) | Refusé |
| 6 | PC-SALES1 → `nslookup web` | OK |
| 7 | PC-SALES1 → PC-ENG1 (ping) | Refusé |
| 8 | PC-ADM1 → n'importe quel équipement | OK |
| 9 | PC-ADM1 → SSH HQ-CORE1 | OK |
| 10 | PC-ENG1 → SSH HQ-CORE1 | Refusé |
| 11 | Laptop-GUEST → Ext-Web | OK |
| 12 | Laptop-GUEST → SRV-Web | Refusé |
| 13 | Laptop-GUEST obtient une adresse DHCP | OK |
| 14 | BR-PC-STAFF → SRV-Web (HTTP) | OK |
| 15 | BR-PC-GUEST → SRV-Web | Refusé |
| 16 | BR-PC-GUEST → Ext-Web | OK |
| 17 | Ext-Web → IP publique de HQ-EDGE-RTR, port 80 | Page de SRV-Web |
| 18 | PC-ENG1 ↔ BR-PC-STAFF en IPv6 | OK |
| 19 | Éteins HQ-CORE1 : PC-ENG1 garde Internet | OK (HSRP, STP, DHCP) |
| 20 | Coupe HQ-EDGE-RTR ↔ BR-RTR : BR-PC-STAFF garde Internet | OK (via WAN-BACKUP-RTR) |
| 21 | Tous les équipements ont l'heure NTP correcte | OK |
| 22 | Une violation de port est détectée | Port fermé ou trames refusées (selon le port) |

## Annexe D : Couverture des labs Flackbox

| Lab Flackbox | Phase |
|---|---|
| 04 IOS | 1 |
| 11 Device functions | 2 |
| 12 Life of a packet | 11 |
| 13 Troubleshooting methodology | 14 |
| 14 Router and switch basics | 1 |
| 15 Device management | 12 |
| 16 Routing fundamentals | 5 |
| 17 Dynamic routing protocols | 6a |
| 18 Connectivity troubleshooting | 14 |
| 19 IGP fundamentals | 6a |
| 20 OSPF | 6b |
| 22 VLAN and inter-VLAN | 2, 4 |
| 23 DHCP | 7 |
| 24 HSRP | 4 |
| 25 STP | 3 |
| 26 EtherChannel | 3 |
| 27 Port security | 9a |
| 28 ACL | 9b |
| 29 NAT | 8 |
| 30 IPv6 | 10 |
| 33 Device security | 1, 9, 11 |
| 34 Network device management | 11 |
| 37 Wireless | 13 |
