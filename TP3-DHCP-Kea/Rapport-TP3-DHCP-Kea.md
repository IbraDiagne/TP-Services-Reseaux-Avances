# TP 3 - DHCP : serveur ISC Kea avec stockage des baux dans MariaDB

**El Hadji Ibra Diagne**, Licence 3 GLSI (groupe A), ESP / UCAD, 2026-2027
Module : Services Réseaux Avancés (Dr Keba Gueye)
Date du TP : 3 décembre 2026

Version détaillée : pool, réservation par MAC, cycle DORA et API REST.

## Sommaire

1. [Introduction et objectifs](#1-introduction-et-objectifs)
2. [Environnement de travail](#2-environnement-de-travail)
3. [Installation des paquets](#3-installation-des-paquets)
4. [Configuration de Kea](#4-configuration-de-kea)
5. [Préparation de la base de données MariaDB](#5-préparation-de-la-base-de-données-mariadb)
6. [Bascule du stockage des baux vers MySQL](#6-bascule-du-stockage-des-baux-vers-mysql)
7. [Réseau interne et réservation par adresse MAC](#7-réseau-interne-et-réservation-par-adresse-mac)
8. [Observation du cycle DORA](#8-observation-du-cycle-dora)
9. [Vérification de la réservation et des baux en base](#9-vérification-de-la-réservation-et-des-baux-en-base)
10. [Interrogation des baux via l'API REST](#10-interrogation-des-baux-via-lapi-rest)
11. [Difficultés rencontrées](#11-difficultés-rencontrées)
12. [Conclusion](#12-conclusion)
13. [Annexe : configuration finale](#annexe--configuration-finale-de-etckeakea-dhcp4conf)

---

## 1. Introduction et objectifs

Dans un réseau, configurer chaque poste à la main (adresse IP, passerelle, DNS) devient vite ingérable. Le protocole DHCP règle ce problème en distribuant automatiquement ces paramètres aux machines qui se connectent. Pendant ce TP, j'ai mis en place un serveur DHCP avec **Kea**, le serveur développé par l'ISC pour remplacer l'ancien isc-dhcp-server, puis je l'ai relié à une base **MariaDB** pour y enregistrer les baux.

Le travail demandé tenait en cinq points :

- installer `kea-dhcp4-server` et configurer un sous-réseau avec un pool d'adresses et une réservation par adresse MAC ;
- valider la syntaxe de la configuration avec `kea-dhcp4 -t`, puis redémarrer le service ;
- provoquer une demande d'adresse depuis un poste client et observer le cycle DORA ;
- vérifier que le poste dont la MAC est réservée reçoit toujours la même adresse ;
- basculer le stockage des baux vers MySQL (`kea-admin db-init`) et interroger les baux actifs via l'API REST (`lease4-get-all`).

Ce rapport suit l'ordre dans lequel j'ai réellement travaillé. J'y ai aussi gardé les erreurs rencontrées en chemin, parce qu'elles m'ont souvent appris plus que les étapes qui ont marché du premier coup.

## 2. Environnement de travail

Tout le TP a été réalisé sur VirtualBox, avec deux machines virtuelles :

- la **VM serveur** sous Ubuntu 24.04 (hôte `ibra-Diagne`), avec Kea DHCPv4 2.4.1 et MariaDB 10.11.14 ;
- la **VM cliente** sous Debian 13, dont l'adresse MAC est `08:00:27:2c:0e:98`.

La carte 1 des deux VM (`enp0s3`) est branchée sur le réseau interne VirtualBox « intnet » : c'est le réseau du TP. Le serveur a une deuxième carte (`enp0s8`) en NAT, qui sert uniquement à l'accès Internet pour installer les paquets.

Le plan d'adressage vient de la configuration fournie par le professeur :

- sous-réseau `192.168.10.0/24`, avec le serveur et la passerelle en `192.168.10.1` ;
- plage dynamique (pool) de `192.168.10.100` à `192.168.10.200` ;
- adresse `192.168.10.50` réservée au client Debian, volontairement hors du pool ;
- serveurs DNS distribués : `1.1.1.1` et `8.8.8.8` ;
- nom de domaine `glsi.local` (futur serveur DNS du cours) ;
- durée de bail de 3600 s, avec renouvellement à 900 s et rebind à 1800 s.

## 3. Installation des paquets

Avant d'installer quoi que ce soit, j'ai vérifié que la VM serveur avait bien accès à Internet.

![Figure 1 : état des interfaces et test de connectivité avant l'installation](captures/fig01.png)
*Figure 1 : état des interfaces et test de connectivité avant l'installation*

J'ai ensuite installé en une seule commande le serveur Kea, l'outil d'administration de sa base (`kea-admin`) et MariaDB :

```bash
apt install kea-dhcp4-server kea-admin mariadb-server -y
```

![Figure 2 : installation de Kea, kea-admin et MariaDB](captures/fig02.png)
*Figure 2 : installation de Kea, kea-admin et MariaDB*

Un serveur isc-dhcp-server tournait déjà sur la machine depuis un TP précédent. Comme les deux serveurs écoutent sur le port UDP 67, ils ne peuvent pas fonctionner en même temps : je l'ai donc arrêté et désactivé. Kea démarrait bien, mais le journal affichait l'avertissement `NO_SOCKETS_OPEN` : la configuration par défaut ne précise aucune interface d'écoute.

![Figure 3 : arrêt de l'ancien serveur ISC et premier démarrage de Kea](captures/fig03.png)
*Figure 3 : arrêt de l'ancien serveur ISC et premier démarrage de Kea*

## 4. Configuration de Kea

### 4.1 Interface d'écoute

La première modification consistait à indiquer à Kea la carte sur laquelle il doit écouter, dans `/etc/kea/kea-dhcp4.conf` :

![Figure 4 : déclaration de l'interface enp0s3](captures/fig04.png)
*Figure 4 : déclaration de l'interface enp0s3*

### 4.2 Configuration du sous-réseau

J'ai d'abord sauvegardé le fichier d'exemple, puis je l'ai vidé pour y coller la configuration donnée par le professeur (sous-réseau, pool, passerelle, DNS et nom de domaine). Le serveur doit lui-même avoir une adresse dans le sous-réseau qu'il sert, sinon Kea ne répond à personne. J'ai donc ajouté l'adresse `192.168.10.1` à la carte `enp0s3` :

```bash
cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak
> /etc/kea/kea-dhcp4.conf
nano /etc/kea/kea-dhcp4.conf
ip addr add 192.168.10.1/24 dev enp0s3
```

### 4.3 Validation de la syntaxe et redémarrage

Avant chaque redémarrage, je fais vérifier le fichier par Kea lui-même avec l'option `-t`. Ce test lit la configuration sans lancer le service : en cas d'erreur, l'ancienne configuration reste en place. Ici, aucune ligne `ERROR` : le sous-réseau `192.168.10.0/24` est chargé et Kea écoute bien sur `enp0s3`.

```bash
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
systemctl restart kea-dhcp4-server
```

![Figure 5 : validation de la configuration avec kea-dhcp4 -t](captures/fig05.png)
*Figure 5 : validation de la configuration avec kea-dhcp4 -t*

![Figure 6 : le service kea-dhcp4-server est actif après redémarrage](captures/fig06.png)
*Figure 6 : le service kea-dhcp4-server est actif après redémarrage*

Les avertissements `WARN` concernent le multi-threading et ne bloquent rien.

## 5. Préparation de la base de données MariaDB

Par défaut, Kea enregistre ses baux dans un fichier CSV (backend « memfile »). L'objectif était de les stocker dans une vraie base, ce qui permet de les interroger en SQL et de partager les données entre plusieurs serveurs.

### 5.1 Création de la base et de l'utilisateur

![Figure 7 : création de la base kea et de l'utilisateur kea](captures/fig07.png)
*Figure 7 : création de la base kea et de l'utilisateur kea*

![Figure 8 : attribution des droits ; la base est encore vide à ce stade](captures/fig08.png)
*Figure 8 : attribution des droits ; la base est encore vide à ce stade*

### 5.2 Autoriser la création de fonctions

Le script d'initialisation de Kea crée des fonctions et des triggers. Avec la journalisation binaire activée, MariaDB les refuse par défaut ; il faut donc activer `log_bin_trust_function_creators` :

![Figure 9 : activation de log_bin_trust_function_creators](captures/fig09.png)
*Figure 9 : activation de log_bin_trust_function_creators*

### 5.3 Initialisation du schéma avec kea-admin

```bash
kea-admin db-init mysql -u kea -p passer123 -n kea
```

![Figure 10 : initialisation du schéma : status code 0, version 19.0](captures/fig10.png)
*Figure 10 : initialisation du schéma : status code 0, version 19.0*

Pour m'assurer que tout avait bien été créé, j'ai vérifié la version du schéma et compté les tables : 58 au total.

![Figure 11 : version du schéma et nombre de tables](captures/fig11.png)
*Figure 11 : version du schéma et nombre de tables*

La table qui nous intéresse le plus est `lease4`, où chaque bail IPv4 sera enregistré (adresse, MAC, durée de validité, expiration, nom d'hôte, état…).

![Figure 12 : structure de la table lease4](captures/fig12.png)
*Figure 12 : structure de la table lease4*

## 6. Bascule du stockage des baux vers MySQL

Dans la configuration, j'ai remplacé le bloc `lease-database` de type `memfile` par un bloc de type `mysql` qui pointe vers la base créée juste avant :

![Figure 13 : nouveau bloc lease-database de type mysql](captures/fig13.png)
*Figure 13 : nouveau bloc lease-database de type mysql*

Le test de syntaxe passait, mais au redémarrage le service s'arrêtait aussitôt. Le journal donnait la raison : `Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (13)`. Le code 13 signifie « permission refusée » : sur Ubuntu 24.04, le profil AppArmor de Kea l'empêche d'utiliser le socket local de MariaDB.

![Figure 14 : échec de connexion de Kea au socket de MariaDB](captures/fig14.png)
*Figure 14 : échec de connexion de Kea au socket de MariaDB*

J'ai contourné le problème en remplaçant `"host": "localhost"` par `"host": "127.0.0.1"`. La connexion passe alors par TCP au lieu du socket. Comme le professeur, j'ai aussi réglé MariaDB pour écouter sur toutes les interfaces (`bind-address = 0.0.0.0`), dans `/etc/mysql/mariadb.conf.d/50-server.cnf`.

![Figure 15 : modification de bind-address dans la configuration de MariaDB](captures/fig15.png)
*Figure 15 : modification de bind-address dans la configuration de MariaDB*

![Figure 16 : MariaDB écoute sur 0.0.0.0:3306 et Kea démarre sans erreur](captures/fig16.png)
*Figure 16 : MariaDB écoute sur 0.0.0.0:3306 et Kea démarre sans erreur*

## 7. Réseau interne et réservation par adresse MAC

### 7.1 Isolement du réseau du TP

Jusque-là, la carte `enp0s3` du serveur était en mode « accès par pont », donc branchée directement sur le réseau de ma maison. Pour que Kea ne serve que les machines du TP, j'ai passé la carte 1 des deux VM en réseau interne, avec le même nom « intnet ». J'en ai profité pour relever l'adresse MAC du client Debian.

![Figure 17 : carte 1 de la VM serveur en réseau interne « intnet »](captures/fig17.png)
*Figure 17 : carte 1 de la VM serveur en réseau interne « intnet »*

![Figure 18 : carte 1 de la VM Debian, avec son adresse MAC 08:00:27:2C:0E:98](captures/fig18.png)
*Figure 18 : carte 1 de la VM Debian, avec son adresse MAC 08:00:27:2C:0E:98*

### 7.2 Ajout de la réservation

Dans le bloc du sous-réseau, j'ai ajouté une réservation qui associe la MAC de la Debian à l'adresse `192.168.10.50`. Cette adresse est en dehors du pool (.100 à .200) : Kea ne risque donc pas de la donner à une autre machine.

![Figure 19 : bloc reservations dans kea-dhcp4.conf](captures/fig19.png)
*Figure 19 : bloc reservations dans kea-dhcp4.conf*

![Figure 20 : validation et redémarrage avec la réservation](captures/fig20.png)
*Figure 20 : validation et redémarrage avec la réservation*

## 8. Observation du cycle DORA

La VM serveur n'a pas d'interface graphique. J'ai donc capturé le trafic avec `tcpdump`, qui fait le même travail que Wireshark en ligne de commande. Le filtre `port 67 or port 68` correspond au filtre `bootp` de Wireshark :

```bash
tcpdump -i enp0s3 -n port 67 or port 68
```

Pendant la capture, j'ai libéré puis redemandé une adresse sur la Debian :

```bash
dhclient -r
dhclient -v
```

![Figure 21 : côté client : les quatre messages DHCP vus par dhclient](captures/fig21.png)
*Figure 21 : côté client : les quatre messages DHCP vus par dhclient*

![Figure 22 : côté serveur : capture tcpdump des échanges DHCP](captures/fig22.png)
*Figure 22 : côté serveur : capture tcpdump des échanges DHCP*

Les deux captures se complètent et montrent bien les quatre étapes du cycle :

1. **Discover** : le client, qui n'a pas encore d'adresse (`0.0.0.0`), envoie un broadcast pour chercher un serveur DHCP.
2. **Offer** : le serveur `192.168.10.1` répond au client et lui propose `192.168.10.50`.
3. **Request** : le client accepte l'offre, toujours en broadcast, pour que tous les serveurs sachent quelle offre il a retenue.
4. **ACK** : le serveur confirme, et le bail commence.

Dans tcpdump, les messages apparaissent sous la forme « Request » et « Reply ». C'est normal : tcpdump affiche le type BOOTP (requête du client, réponse du serveur), alors que Wireshark décode en plus le type de message DHCP. On reconnaît bien les paires Discover/Offer puis Request/ACK.

![Figure 23 : la Debian a reçu l'adresse 192.168.10.50](captures/fig23.png)
*Figure 23 : la Debian a reçu l'adresse 192.168.10.50*

## 9. Vérification de la réservation et des baux en base

Pour vérifier que la réservation est systématique, j'ai relancé la demande plusieurs fois. La Debian retombe à chaque fois sur `192.168.10.50`.

![Figure 24 : nouvelle demande : même adresse 192.168.10.50](captures/fig24.png)
*Figure 24 : nouvelle demande : même adresse 192.168.10.50*

Je suis ensuite allé voir directement dans la table `lease4`. Le bail y figure bien, ce qui confirme que Kea écrit désormais dans MariaDB et plus dans le fichier CSV.

```bash
mariadb -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac, expire FROM lease4;" kea
```

![Figure 25 : le bail de 192.168.10.50 est enregistré dans la table lease4](captures/fig25.png)
*Figure 25 : le bail de 192.168.10.50 est enregistré dans la table lease4*

## 10. Interrogation des baux via l'API REST

### 10.1 Activation des commandes sur les baux

Pour que Kea accepte des commandes, il lui faut un **socket de contrôle**. Pour qu'il comprenne `lease4-get-all`, il faut aussi charger la bibliothèque `libdhcp_lease_cmds.so`. J'ai vérifié que la bibliothèque était présente, puis j'ai ajouté ces deux blocs à la configuration.

![Figure 26 : la bibliothèque lease_cmds est bien installée](captures/fig26.png)
*Figure 26 : la bibliothèque lease_cmds est bien installée*

![Figure 27 : ajout du socket de contrôle et du hook lease_cmds](captures/fig27.png)
*Figure 27 : ajout du socket de contrôle et du hook lease_cmds*

![Figure 28 : le hook est chargé et Kea redémarre sans erreur](captures/fig28.png)
*Figure 28 : le hook est chargé et Kea redémarre sans erreur*

### 10.2 Installation de l'agent de contrôle

L'API REST passe par un programme à part, `kea-ctrl-agent`. Il reçoit les requêtes HTTP sur le port **8000** et les transmet à Kea par le socket de contrôle. Depuis la version 2.4, le paquet impose une authentification : j'ai choisi de définir moi-même le mot de passe de l'utilisateur `kea-api`, qui est stocké dans `/etc/kea/kea-api-password`.

![Figure 29 : saisie du mot de passe de l'utilisateur de l'API](captures/fig29.png)
*Figure 29 : saisie du mot de passe de l'utilisateur de l'API*

![Figure 30 : configuration de l'agent : port 8000, authentification et socket dhcp4](captures/fig30.png)
*Figure 30 : configuration de l'agent : port 8000, authentification et socket dhcp4*

![Figure 31 : l'agent de contrôle écoute sur 127.0.0.1:8000](captures/fig31.png)
*Figure 31 : l'agent de contrôle écoute sur 127.0.0.1:8000*

### 10.3 Requête lease4-get-all

```bash
curl -s -u kea-api -X POST http://127.0.0.1:8000/ \
  -H "Content-Type: application/json" \
  -d '{"command":"lease4-get-all","service":["dhcp4"]}' | python3 -m json.tool
```

![Figure 32 : réponse de l'API : un bail actif trouvé](captures/fig32.png)
*Figure 32 : réponse de l'API : un bail actif trouvé*

La réponse est cohérente avec tout ce qui précède : `"result": 0` indique que la commande a réussi, et l'unique bail actif est celui de la Debian (`192.168.10.50`, MAC `08:00:27:2c:0e:98`), avec une durée de validité de 3600 s et l'état 0, c'est-à-dire actif.

## 11. Difficultés rencontrées

**Mon iPhone a reçu une adresse de l'ancien serveur ISC.** La carte du serveur était en mode pont, donc sur le réseau de la maison. J'ai réglé le problème en passant les deux VM en réseau interne « intnet ».

![Figure 33 : bail accordé par erreur à mon téléphone quand le serveur était en mode pont](captures/fig33.png)
*Figure 33 : bail accordé par erreur à mon téléphone quand le serveur était en mode pont*

**Erreur « reservation '192.0.2.201' is not within the IPv4 subnet ».** Il restait des adresses d'exemple (192.0.2.x) dans le fichier par défaut. J'ai remplacé tout le fichier par la configuration du professeur.

![Figure 34 : kea-dhcp4 -t refuse la réservation d'exemple 192.0.2.201](captures/fig34.png)
*Figure 34 : kea-dhcp4 -t refuse la réservation d'exemple 192.0.2.201*

**Kea s'arrêtait au démarrage avec l'erreur (13) sur mysqld.sock.** AppArmor bloque l'accès de Kea au socket de MariaDB. La solution a été de passer par TCP avec `"host": "127.0.0.1"`.

**La requête curl ne répondait pas.** J'avais fait une faute de frappe (`applications/json`) et mal placé les `\` de fin de ligne. J'ai corrigé la commande et je l'ai tapée sur une seule ligne.

**L'adresse 192.168.10.1 disparaissait au redémarrage de la VM.** `ip addr add` ne crée qu'une adresse temporaire. Il faut la remettre à chaque démarrage, ou la fixer dans Netplan.

Ces épisodes m'ont fait comprendre concrètement pourquoi on isole un serveur DHCP de test : sur un réseau partagé, il entre en concurrence avec le vrai serveur et peut priver d'autres appareils d'accès Internet.

## 12. Conclusion

Les cinq objectifs du TP sont atteints. Kea distribue des adresses sur le sous-réseau `192.168.10.0/24`, le client Debian reçoit toujours l'adresse qui lui est réservée, le cycle DORA est visible des deux côtés, les baux sont stockés dans MariaDB et on peut les consulter à distance grâce à l'API REST.

Par rapport à isc-dhcp-server, que j'avais utilisé avant, Kea demande un peu plus de mise en place : configuration en JSON, base à initialiser, agent séparé pour l'API. En échange, il est beaucoup plus facile à intégrer. Les baux sont lisibles en SQL et le serveur se pilote par de simples requêtes HTTP, ce qui ouvre la porte à un tableau de bord ou à des scripts d'automatisation. La suite logique sera de remplacer les DNS publics par le serveur DNS du domaine `glsi.local` que nous mettrons en place.

## Annexe : configuration finale de /etc/kea/kea-dhcp4.conf

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "enp0s3" ]
    },

    "control-socket": {
      "socket-type": "unix",
      "socket-name": "/run/kea/kea4-ctrl-socket"
    },

    "hooks-libraries": [
      { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so" }
    ],

    "lease-database": {
      "type": "mysql",
      "name": "kea",
      "user": "kea",
      "password": "passer123",
      "host": "127.0.0.1",
      "port": 3306
    },

    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,

    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.10.0/24",
        "pools": [ { "pool": "192.168.10.100 - 192.168.10.200" } ],
        "option-data": [
          { "name": "routers", "data": "192.168.10.1" },
          { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name", "data": "glsi.local" }
        ],
        "reservations": [
          {
            "hw-address": "08:00:27:2c:0e:98",
            "ip-address": "192.168.10.50"
          }
        ]
      }
    ]
  }
}
```
