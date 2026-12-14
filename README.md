---
title: "La redondance de couche 3"
description: "Découvre les protocoles de redondance de premier saut (VRRP, HSRP, GLBP, CARP) pour éviter un SPOF au niveau de la passerelle, et configure HSRP sur des routeurs Cisco."
show_toc: true
---

## 😎 Introduction

Bienvenue dans cette ressource consacrée à la **redondance de couche 3**.

Si tu es ici, c'est que tu as probablement déjà une base en réseaux et que tu comprends l'importance de maintenir un service disponible et performant, même en cas de panne matérielle ou logicielle.

Cette ressource te propose d'aborder le concept de redondance de couche 3, qui permet de répondre à la question :

> Comment éviter un **SPOF (Single Point Of Failure)** au niveau de ta passerelle au sein de ton infrastructure d'entreprise ?

![](images/redondance-couche-3-illustration.png)

## 🎯 Objectifs

À la fin de cette ressource, tu seras capable de :

- ✅ Comprendre le concept de redondance de couche 3 dans un réseau informatique
- ✅ Identifier les protocoles et mécanismes utilisés pour assurer la redondance
- ✅ Configurer une redondance de routeurs en utilisant HSRP.

---

## 📌 Redondance de couche 3

Pour bien démarrer, un petit rappel s'impose.

La **couche 3**, appelée aussi **couche réseau** dans le modèle OSI, est le niveau qui s'occupe de l'**acheminement des paquets** d'un réseau source à un réseau destination, souvent à travers plusieurs sous-réseaux :

- C'est la couche qui gère les adresses IP et les routes.
- Elle s'appuie sur des protocoles comme **IPv4** et **IPv6**.
- Elle utilise des équipements comme les **routeurs** et les **pare-feu** pour acheminer le trafic correctement.

Imagine une situation dans un réseau d'entreprise : tous les flux de données passent par un seul et unique **routeur**. Ce dernier est configuré pour gérer le trafic entrant et sortant, et il fait bien son travail… jusqu'à ce qu'il tombe en panne.

Et là, c'est le drame :

- Les utilisateurs ne peuvent plus accéder à Internet.
- Les services internes ne communiquent plus entre eux.
- Le site web de l'entreprise devient inaccessible depuis l'extérieur.

C'est ici que la **redondance de couche 3** intervient.

L'objectif est simple :

> **Éviter qu'une panne (qu'elle soit matérielle ou logicielle) ne compromette l'accès au réseau. L'objectif est donc de garantir la disponibilité de la passerelle, même en cas de panne d'un routeur ou d'un lien, en éliminant les points de défaillance uniques (Single Point of Failure, SPOF).**

Cette disponibilité implique de la redondance, mais n'est pas uniquement une question de basculement en cas de panne (**failover**), elle peut également permettre de répartir le trafic sur plusieurs équipements, améliorant les performances du réseau (**load balancing**).

## 🔎 Protocoles de Redondance de Couche 3

Après avoir posé les bases sur l'importance de la redondance de couche 3, il est temps d'entrer dans le vif du sujet : les **protocoles de redondance de routeurs**.

Dans cette ressource, tous les protocoles ou solutions de redondance ne seront pas abordés, seulement les principaux protocoles utilisés.  
Les mécanismes qui permettent d'offrir des passerelles par défaut alternatives sont fournis par les **protocoles de redondance de premier saut (FHRP - First Hop Redundancy Protocol)**. Les protocoles présentés ci-après font partie de la famille des protocoles FHRP.

### Contexte

Imagine une entreprise avec deux routeurs connectés à Internet, si un routeur tombe, le second prend le relais (failover).

**Mais voici le problème** : comment les hôtes du réseau (les serveurs, postes de travail, etc.) savent-ils quel routeur utiliser en cas de panne ?  
Dans un réseau commuté, chaque client reçoit une seule adresse de passerelle par défaut. Il n'est pas possible d'utiliser une passerelle secondaire, même s'il existe un deuxième chemin pour transporter les paquets hors du segment local.

Cette adresse ne change pas lorsque la topologie de réseau est modifiée. Si cette adresse IPv4 de passerelle par défaut n'est pas accessible, le périphérique local ne pourra pas envoyer des paquets sur d'autres réseaux.

Pour éviter tout risque de **point de défaillance unique (SPOF) au niveau de la passerelle par défaut**, il est possible d'implémenter un **routeur virtuel**. Pour implémenter ce type de redondance de routeur, plusieurs routeurs sont configurés pour un fonctionnement conjoint, de manière à présenter l'illusion d'un routeur unique au regard des hôtes du LAN.

En **partageant une adresse IP et une adresse MAC**, plusieurs routeurs peuvent jouer le rôle d'un routeur **virtuel unique**.
{:.alert-info}

C'est là qu'interviennent les **protocoles de redondance de couche 3**, qui permettent à tes routeurs de fonctionner comme une équipe.

Leur rôle est de :

1. **Créer une passerelle IP virtuelle** partagée entre plusieurs routeurs.
2. **Surveiller la santé des routeurs** et détecter les pannes en temps réel.
3. **Assurer un basculement transparent** (failover) pour que les utilisateurs ne remarquent rien.

![](images/routeurs-ip-virtuelle-partagee.png)

### Les principaux protocoles de redondance des routeurs

#### VRRP (protocole de redondance de routeur virtuel)

Le **VRRP** (**Virtual Router Redundancy Protocol**) est probablement le protocole de redondance le plus répandu et utilisé dans les environnements multi-constructeurs.

- VRRP v2 ([RFC 3768](https://datatracker.ietf.org/doc/html/rfc3768) - Obsolète) : prise en charge des adresses IPv4 seulement
- VRRP v3 ([RFC 5798](https://datatracker.ietf.org/doc/html/rfc5798)) : prise en charge d'IPv4 et IPv6

Voici ses principales caractéristiques :

- **IP virtuelle partagée** : Les routeurs d'un cluster se coordonnent pour partager une IP virtuelle (VIP - Virtual IP). Cette adresse est utilisée comme passerelle par les hôtes du réseau. C'est donc cette adresse que tu configures comme passerelle sur tes machines.
- **Élection du routeur principal** : Un routeur est désigné comme maître (Master) et gère tout le trafic. Les autres routeurs sont en mode secours (Backup).
- L'administrateur pourra choisir la priorité d'un routeur en fonction de plusieurs facteurs (lien, matériel...). Les priorités utilisées vont de 0 à 254. Le routeur avec la priorité la plus élevée dans le cluster VRRP devient le routeur master.
- Si le routeur maître devient indisponible, un des routeurs Backup prend le relais automatiquement.
- **Interopérabilité** : Compatible avec la plupart des équipements réseau, car c'est un protocole standard et non propriétaire.
- Un routeur VRRP peut participer à un ou plusieurs clusters de routeurs.
- On peut utiliser le protocole VRRP pour fournir une redondance de type failover ou load balancing.

**Fonctionnement :**  
Dans un réseau IPv4, le routeur actif répond aux requêtes ARP concernant l'adresse IP virtuelle.  
Il porte une adresse MAC virtuelle en plus de sa propre adresse MAC.  
Si le routeur maître tombe en panne, un esclave répondra alors aux requêtes ARP de l'adresse MAC virtuelle et deviendra le nouveau maître.  
En IPv4, les routeurs du groupe VRRP s'échangent des paquets VRRP en multicast, sur l'adresse `224.0.0.18`. Pour IPv6, l'adresse multidiffusion est `FF02:0:0:0:0:0:0:12`. Les échanges (publicités) ont lieu toutes les secondes (par défaut).

Ce protocole utilise le mode cluster actif/passif : un unique équipement est utilisé pour le transit (actif) pendant qu'un ou plusieurs autres (passifs) sont prêts à prendre le relais si une panne est détectée sur l'actif.  
Ce mode de fonctionnement est opposé au mode cluster actif/actif, qui permet à une série d'équipements de se partager la tâche d'acheminement des paquets permettant ainsi de répartir la charge.
{:.alert-info}

#### HSRP (protocole de routeur de secours à chaud)

Le **HSRP** (**Hot Standby Router Protocol**, et sa version pour IPv6 : HSRP pour IPv6) est une alternative développée par Cisco. Bien qu'il soit similaire à VRRP dans ses principes, il présente quelques différences :

- **Propriétaire Cisco** : Fonctionne uniquement sur les équipements Cisco.
- **Groupe d'IP virtuelles** : Comme VRRP, il crée une passerelle IP virtuelle partagée entre les routeurs.

Une particularité intéressante du HSRP est son support pour les configurations avancées, comme les basculements plus rapides grâce aux mécanismes de suivi (tracking).

#### GLBP (protocole d'équilibrage de charge de passerelle)

Le **GLBP** (Gateway Load Balancing Protocol, et sa version IPv6 : GLBP pour IPv6) est un protocole plus avancé, également propriétaire Cisco, qui combine redondance **et équilibrage de charge**. Contrairement à VRRP et HSRP, où un seul routeur est actif à un moment donné, GLBP permet à plusieurs routeurs d'être actifs simultanément.

Ses points forts :

- **Répartition des charges** : Plusieurs routeurs partagent le trafic en utilisant un algorithme d'équilibrage (round-robin, pondéré, etc.).
- **IP virtuelle unique** : Les hôtes du réseau utilisent une seule adresse IP comme passerelle, mais GLBP répartit les requêtes entre plusieurs routeurs.
- **Failover inclus** : Si un routeur tombe, les autres prennent immédiatement en charge son trafic.

> Exemple pratique :  
> Avec GLBP, tu peux configurer trois routeurs qui partagent l'adresse IP virtuelle 10.0.0.1. Le premier routeur traite 50 % du trafic, le deuxième 30 %, et le troisième 20 %, selon leur capacité.

#### CARP (Common Address Redundancy Protocol)

**CARP** est un protocole open source permettant à un groupe d'hôtes sur un même segment réseau de partager une adresse IP.

CARP est une alternative sécurisée et libre aux protocoles VRRP et HSRP. Il a été créé pour contourner des brevets. Ce protocole peut être utilisé pour faire de la redondance et de la répartition de charge.

**CARP** supporte IPv4 et IPv6, et a le numéro de **protocole 112**. Il est supporté par OpenBSD (3.5), FreeBSD (sur la branche 5 à partir de la 5.4 et aussi en 6.0), et NetBSD (4.0) (et donc pfSense, OPNsense...). Il peut aussi être utilisé sous Linux via UCARP (en espace utilisateur).

---

## 🔧 Configuration HSRP

Soit un routeur **R1** avec son interface **G0/0** qui fait office de passerelle pour le réseau **192.168.1.0/24**. Son adresse IPv4 est **192.168.1.1/24**.

Soit un second routeur **R2** avec son interface **G0/1** qui est aussi une passerelle pour le réseau **192.168.1.0/24**. Son adresse IPv4 est **192.168.1.2/24**.

Les machines du LAN doivent choisir entre utiliser l'adresse IPv4 de l'interface **G0/0 de R1** en tant que passerelle, ou l'adresse IPv4 de l'interface **G0/1 de R2**.

Avec l'implémentation du protocole propriétaire Cisco HSRP, ces 2 routeurs partagent la même adresse IP virtuelle et la même adresse MAC et peuvent agir comme un seul routeur virtuel, qui servira de passerelle pour les machines du LAN.

👉 Nous allons utiliser comme **VIP (Virtual IP) l'adresse 192.168.1.3/24**  
👉 Nous voulons aussi que ce soit **R1** qui soit le **routeur actif**, et **R2 le routeur de secours**. Nous allons donc attribuer la **priorité 150 sur R1** et laisser la **priorité par défaut sur R2** (La priorité est de 100 par défaut).

✨ **Sur R1 :**

```text
R1(config)# interface g0/0
R1(config-if)# standby version 2
R1(config-if)# standby 1 ip 192.168.1.3
R1(config-if)# standby 1 priority 150
R1(config-if)# standby 1 preempt
```

Informations sur les commandes :

- ***Ligne 1*** : sélection de l'interface physique qui fait actuellement office de gateway
- ***Ligne 2*** : indication sur le numéro de version du protocole HSRP. La version la plus récente est la version 2
- ***Ligne 3*** : configuration de l'adresse IPv4 de la passerelle virtuelle. Cette adresse doit être configurée aussi sur l'interface G0/1 de R2. Elle remplace l'adresse de l'interface physique du routeur précédemment configurée (192.168.1.1)
- ***Ligne 4*** : configuration de la priorité 150. La valeur par défaut est 100. Une valeur plus élevée déterminera quel routeur est le routeur actif.
- ***Ligne 5*** : S'il est souhaitable que le routeur actif reprenne ce rôle lorsqu'il est à nouveau disponible, configure-le pour préemption du service du routeur de secours. Le routeur actif reprend en charge le rôle de passerelle lorsqu'il redevient opérationnel.

✨ **Sur R2 :**

```text
R2(config)# interface g0/1
R2(config-if)# standby version 2
R2(config-if)# standby 1 ip 192.168.1.3
```

**Et voilà, le tour est joué ! Très simple, n'est-ce pas ?**

Tu peux vérifier la configuration HSRP en exécutant la commande `show standby` sur **R1** et **R2** :

```text
R1# show standby 
GigabitEthernet0/0 - Group 1 (version 2) 
  State is Active 
    4 state changes, last state change 00:00:30 
  Virtual IP address is 192.168.1.3 
  Active virtual MAC address is 0000.0C9F.F001
    Local virtual MAC address is 0000.0C9F.F001 (v2 default) 
  Hello time 3 sec, hold time 10 sec 
    Next hello sent in 1.696 secs 
  Preemption enabled 
  Active router is local 
  Standby router is 192.168.1.2 
  Priority 150 (configured 150) 
  Group name is "hsrp-Gi0/0-1" (default)
```

```text
R2# show standby 
GigabitEthernet0/1 - Group 1 (version 2) 
  State is Standby 
    4 state changes, last state change 00:02:29 
  Virtual IP address is 192.168.1.3 
  Active virtual MAC address is 0000.0C9F.F001 
    Local virtual MAC address is 0000.0C9F.F001 (v2 default) 
  Hello time 3 sec, hold time 10 sec 
    Next hello sent in 0.720 secs 
  Preemption disabled 
  Active router is 192.168.1.1 
    MAC address is d48c.b5ce.a0c1 
  Standby router is local 
  Priority 100 (default 100) 
  Group name is "hsrp-Gi0/1-1" (default)
```

---

## ☝️ Résumé

La redondance de couche 3 est une solution clé pour éviter les interruptions réseau en cas de panne d'un routeur. Elle consiste à créer une **passerelle IP virtuelle** partagée entre plusieurs routeurs, permettant aux hôtes du réseau d'utiliser une passerelle unique sans se soucier de l'état des routeurs individuels.

Les principaux protocoles de redondance, regroupés sous les **FHRP (First Hop Redundancy Protocols)**, assurent un basculement transparent ou une répartition des charges selon le protocole choisi :

- **VRRP (Virtual Router Redundancy Protocol)** : Protocole standard multi-constructeurs basé sur un mode actif/passif.
- **HSRP (Hot Standby Router Protocol)** : Protocole propriétaire Cisco similaire à VRRP.
- **GLBP (Gateway Load Balancing Protocol)** : Redondance + Équilibrage de charge actif/actif pour plusieurs routeurs Cisco.
- **CARP (Common Address Redundancy Protocol)** : Alternative open source pour les environnements Unix/Linux.

En configurant un cluster de routeurs, on peut assurer à la fois la **haute disponibilité (failover)** et une **meilleure performance (équilibrage de charge)**, éliminant ainsi les **Single Point of Failure (SPOF)** dans les réseaux critiques.
{:.alert-info}
