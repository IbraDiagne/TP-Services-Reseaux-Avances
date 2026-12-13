# TP DNS : serveurs BIND9 primaire et secondaire, intégration Kea et sécurisation

**El Hadji Ibra Diagne** et **Aminata Gueye** (binôme, groupe 2), Licence 3 GLSI, ESP / UCAD, 2026-2027
Module : Services Réseaux Avancés (Dr Keba Gueye)
Date du TP : 12 et 13 décembre 2026

## Sommaire

1. [Introduction et objectifs](#1-introduction-et-objectifs)
2. [Mise en réseau du binôme avec ZeroTier](#2-mise-en-réseau-du-binôme-avec-zerotier)
3. [Architecture et plan d'adressage](#3-architecture-et-plan-dadressage)
4. [Étape 1 : serveur cache récursif sur ns1](#4-étape-1--serveur-cache-récursif-sur-ns1)
5. [Étape 2 : zone directe groupe2.lab](#5-étape-2--zone-directe-groupe2lab)
6. [Étape 3 : zone inverse](#6-étape-3--zone-inverse)
7. [Étape 4 : intégration avec Kea DHCP](#7-étape-4--intégration-avec-kea-dhcp)
8. [Étape 5 : serveur secondaire ns2](#8-étape-5--serveur-secondaire-ns2)
9. [Étape 6 : sécurisation](#9-étape-6--sécurisation)
10. [Difficultés rencontrées](#10-difficultés-rencontrées)
11. [Conclusion](#11-conclusion)
12. [Annexe : fichiers de configuration finaux](#annexe--fichiers-de-configuration-finaux)

---

## 1. Introduction et objectifs

Le DNS est le service qui traduit les noms (comme `srv-web.groupe2.lab`) en adresses IP, et inversement. Sans lui, il faudrait retenir l'adresse de chaque machine. Dans ce TP, nous avons monté un vrai petit service DNS d'entreprise avec **BIND9**, le serveur DNS le plus utilisé sous Linux, pour le domaine `groupe2.lab` et le réseau `192.168.2.0/24`.

L'énoncé demandait six étapes :

- un **cache récursif** sur ns1, avec un redirecteur et une ACL limitée au LAN ;
- une **zone directe** avec les enregistrements SOA, NS, A, CNAME, MX et TXT, puis une connexion par nom en SSH et en noVNC ;
- une **zone inverse** avec les PTR des machines fixes ;
- l'**intégration avec Kea**, pour que le DHCP distribue les serveurs DNS et le nom de domaine ;
- un **serveur secondaire** ns2, avec transfert de zone, notify, test de propagation et test de panne de ns1 ;
- la **sécurisation** : clé TSIG sur les transferts, version de BIND masquée, filtrage du port 53 et analyse des journaux.

Nous étions deux, mais nos machines ne sont pas sur le même réseau physique. La première partie du travail a donc été de nous mettre dans un même réseau virtuel grâce à un VPN.

## 2. Mise en réseau du binôme avec ZeroTier

### 2.1 Pourquoi ZeroTier

J'ai d'abord comparé plusieurs VPN. Tailscale et WireGuard sont très simples, mais ils travaillent au **niveau 3** (IP) : ils ne transportent pas le broadcast. Or le DHCP en a besoin, puisque le client envoie son DHCPDISCOVER à `255.255.255.255` avant d'avoir une adresse. **ZeroTier** crée au contraire un vrai réseau Ethernet virtuel (**niveau 2**) : les machines se comportent comme si elles étaient branchées sur le même switch, et le broadcast passe. C'est pour ça que nous l'avons choisi.

### 2.2 Création du réseau

- J'ai créé un compte sur ZeroTier Central (central.zerotier.com), avec une organisation « TP-DNS-Ibra-Aminata » et un réseau privé « groupe2-lab ». Aminata n'a pas eu besoin de compte : il suffit que l'administrateur du réseau autorise sa machine.
- Sur chaque VM, nous avons installé ZeroTier puis rejoint le réseau avec `sudo zerotier-cli join <ID du réseau>`. La réponse `200 join OK` indique que la demande est envoyée, et j'ai ensuite autorisé chaque machine dans l'interface web.

![Figure 1 : la VM d'Ibra rejoint le réseau ZeroTier](captures/fig01.png)
*Figure 1 : la VM d'Ibra rejoint le réseau ZeroTier*

### 2.3 Adressage

Par défaut, ZeroTier attribuait des adresses en `10.152.68.x`. Pour respecter l'énoncé, j'ai défini le sous-réseau `192.168.2.0/24` dans l'onglet « Attribution IPv4 » et désactivé l'attribution automatique. Les adresses des serveurs ont ensuite été fixées à la main pour chaque membre. Sur ma VM, l'interface ZeroTier (`ztfl6bpjyp`) porte trois adresses : `.10` (ns1), `.5` (dhcp) et `.20` (srv-web).

![Figure 2 : sous-réseau 192.168.2.0/24 et attribution automatique désactivée](captures/fig02.png)
*Figure 2 : sous-réseau 192.168.2.0/24 et attribution automatique désactivée*

![Figure 3 : adresses fixes de ma VM (.10, .5 et .20)](captures/fig03.png)
*Figure 3 : adresses fixes de ma VM (.10, .5 et .20)*

Le premier ping entre ns1 et ns2 a fonctionné avec un TTL de 64, ce qui montre que les deux machines se voient comme si elles étaient sur le même segment (aucun routeur traversé). Le temps de réponse est assez élevé (120 à 300 ms) car le trafic passe par Internet.

![Figure 4 : ping de ns1 vers ns2 à travers ZeroTier](captures/fig04.png)
*Figure 4 : ping de ns1 vers ns2 à travers ZeroTier*

## 3. Architecture et plan d'adressage

L'énoncé prévoit cinq machines. Pour ne pas multiplier les VM sur nos ordinateurs, nous en avons utilisé trois, en regroupant plusieurs rôles sur ma VM grâce aux adresses multiples de ZeroTier :

- **VM d'Ibra** (Ubuntu 24.04, BIND 9.18.39, Kea) : ns1 en `192.168.2.10`, dhcp en `192.168.2.5` et srv-web en `192.168.2.20` (SSH + noVNC déjà installés lors du TP bureau à distance) ;
- **VM d'Aminata** (Ubuntu 26.04, BIND 9.20) : ns2 en `192.168.2.11` ;
- **ma VM Debian 13** : client1, sans adresse fixe, il reçoit son adresse par DHCP (`192.168.2.100`).

Chaque rôle garde sa propre adresse IP, donc du point de vue du DNS et des tests tout se passe comme avec cinq machines séparées.

## 4. Étape 1 : serveur cache récursif sur ns1

### 4.1 Installation

BIND9 était déjà installé depuis un exercice fait en classe. La commande d'installation complète est :

```bash
sudo apt install -y bind9 bind9-utils dnsutils
```

`bind9` est le serveur (le service s'appelle `named`), `bind9-utils` fournit les outils de vérification (`named-checkconf`, `named-checkzone`) et `dnsutils` fournit le client `dig`.

### 4.2 Configuration

Tout se fait dans `/etc/bind/named.conf.options` :

```
acl "lan" {
    127.0.0.1;
    192.168.2.0/24;
};

options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.2.10; };
    listen-on-v6 { none; };

    allow-query { lan; };
    recursion yes;
    allow-recursion { lan; };

    forwarders { 8.8.8.8; 1.1.1.1; };
    forward only;

    dnssec-validation auto;
};
```

Ce que fait chaque partie :

- l'**ACL** `lan` est une liste nommée d'adresses autorisées : la machine elle-même et notre réseau. Je la réutilise ensuite dans `allow-query` et `allow-recursion`, donc seules les machines du LAN peuvent interroger le serveur ;
- `listen-on` limite les interfaces d'écoute à la boucle locale et à l'adresse de ns1, et `listen-on-v6 { none; }` désactive l'IPv6 qui n'est pas utilisé dans le TP ;
- les **forwarders** (redirecteurs) sont les serveurs à qui ns1 transmet les questions qu'il ne connaît pas, ici Google et Cloudflare. Avec `forward only`, il ne fait jamais la résolution lui-même depuis les serveurs racines ;
- `dnssec-validation auto` vérifie les signatures DNSSEC des réponses (on voit le flag `ad` dans les réponses validées).

![Figure 5 : named.conf.options de ns1](captures/fig05.png)
*Figure 5 : named.conf.options de ns1*

Après `sudo named-checkconf` (aucune sortie = pas d'erreur) et `sudo systemctl restart named`, le service était actif.

### 4.3 Test du cache

J'ai lancé deux fois la même requête :

```bash
dig @192.168.2.10 www.ucad.sn
```

- la première fois, le **Query time est de 910 ms** : ns1 ne connaît pas la réponse, il interroge les redirecteurs, et le TTL vaut 86400 ;
- la deuxième fois, le **Query time tombe à 0 ms** : la réponse vient directement du cache, et le TTL est descendu à 86022, ce qui montre qu'elle a été gardée en mémoire depuis 378 secondes.

![Figure 6 : première requête, 910 ms](captures/fig06.png)
*Figure 6 : première requête, 910 ms*

![Figure 7 : deuxième requête, 0 ms grâce au cache](captures/fig07.png)
*Figure 7 : deuxième requête, 0 ms grâce au cache*

Pour vérifier l'ACL, j'ai envoyé une requête avec une adresse source hors du LAN (`dig -b 192.168.1.57`). Le serveur répond **REFUSED** avec le code EDE 18 (Prohibited), et le flag `ra` (récursion disponible) n'apparaît pas. L'ACL fonctionne.

![Figure 8 : requête refusée depuis une adresse hors du LAN](captures/fig08.png)
*Figure 8 : requête refusée depuis une adresse hors du LAN*

## 5. Étape 2 : zone directe groupe2.lab

### 5.1 Déclaration de la zone

Dans `/etc/bind/named.conf.local`, j'ai retiré les zones de l'exercice fait en classe (`glsi.local`) et déclaré notre zone :

```
zone "groupe2.lab" {
    type primary;
    file "/etc/bind/zones/db.groupe2.lab";
};
```

`type primary` veut dire que ns1 est le serveur de référence : c'est lui qui détient le fichier original de la zone.

### 5.2 Fichier de zone

J'ai créé le dossier `/etc/bind/zones` puis le fichier `db.groupe2.lab` :

```
$TTL 86400
@   IN  SOA ns1.groupe2.lab. admin.groupe2.lab. (
        2026121201  ; Serial (AAAAMMJJnn)
        3600        ; Refresh
        900         ; Retry
        604800      ; Expire
        86400 )     ; Negative cache TTL

; Serveurs de noms de la zone
@       IN  NS    ns1.groupe2.lab.
@       IN  NS    ns2.groupe2.lab.

; Serveur de messagerie
@       IN  MX 10 srv-web.groupe2.lab.

; Texte libre
@       IN  TXT   "TP DNS groupe2 - Ibra et Aminata"

; Machines fixes
ns1     IN  A     192.168.2.10
ns2     IN  A     192.168.2.11
dhcp    IN  A     192.168.2.5
srv-web IN  A     192.168.2.20

; Alias vers srv-web
ssh     IN  CNAME srv-web
novnc   IN  CNAME srv-web
```

Le rôle de chaque enregistrement :

- **SOA** (Start Of Authority) est la carte d'identité de la zone : le serveur principal, l'adresse mail de l'administrateur (`admin.groupe2.lab.` = admin@groupe2.lab), et les compteurs utilisés par le secondaire. Le **serial** est le numéro de version de la zone : il doit augmenter à chaque modification, sinon le secondaire ne voit pas le changement. Refresh, Retry et Expire disent au secondaire tous les combien vérifier, réessayer en cas d'échec, et quand abandonner la zone ;
- **NS** indique les serveurs qui font autorité sur la zone (ns1 et ns2) ;
- **A** associe un nom à une adresse IPv4. Toutes les machines fixes en ont un ;
- **CNAME** est un alias : `ssh` et `novnc` pointent vers `srv-web`. Si l'adresse de srv-web change, seule la ligne A est à modifier ;
- **MX** désigne le serveur de messagerie du domaine, avec une priorité (10, plus petit = prioritaire). Un MX doit pointer vers un nom qui a un enregistrement A, jamais vers un CNAME ;
- **TXT** contient du texte libre. En pratique, il sert surtout pour SPF, DKIM ou la vérification de domaine.

Le point final dans `ns1.groupe2.lab.` est important : sans lui, BIND ajoute le nom de la zone et on obtient `ns1.groupe2.lab.groupe2.lab`.

![Figure 9 : fichier de zone db.groupe2.lab](captures/fig09.png)
*Figure 9 : fichier de zone db.groupe2.lab*

### 5.3 Validation et tests

```bash
sudo named-checkzone groupe2.lab /etc/bind/zones/db.groupe2.lab
sudo named-checkconf -z
sudo systemctl restart named
```

![Figure 10 : named-checkzone valide la zone (serial 2026121201)](captures/fig10.png)
*Figure 10 : named-checkzone valide la zone (serial 2026121201)*

J'ai ensuite testé chaque type d'enregistrement avec `dig`. Les réponses portent le flag **aa** (authoritative answer) : ns1 répond avec autorité, sans passer par son cache.

![Figure 11 : enregistrement A de srv-web](captures/fig11.png)
*Figure 11 : enregistrement A de srv-web*

![Figure 12 : le CNAME ssh renvoie vers srv-web puis vers son adresse](captures/fig12.png)
*Figure 12 : le CNAME ssh renvoie vers srv-web puis vers son adresse*

Pour le MX, BIND ajoute directement l'adresse de srv-web dans la section ADDITIONAL, ce qui évite une deuxième requête au client.

![Figure 13 : enregistrement MX](captures/fig13.png)
*Figure 13 : enregistrement MX*

![Figure 14 : enregistrement TXT](captures/fig14.png)
*Figure 14 : enregistrement TXT*

![Figure 15 : enregistrements NS](captures/fig15.png)
*Figure 15 : enregistrements NS*

### 5.4 Connexion par nom en SSH et noVNC

Sur la VM d'Aminata, nous avons indiqué ns1 comme serveur DNS de l'interface ZeroTier (de façon temporaire) :

```bash
resolvectl dns ztfl6bpjyp 192.168.2.10
resolvectl domain ztfl6bpjyp groupe2.lab
```

Aminata a ensuite pu se connecter à srv-web en utilisant uniquement le nom :

```bash
ssh ibra@ssh.groupe2.lab
```

![Figure 16 : connexion SSH par nom depuis la VM d'Aminata](captures/fig16.png)
*Figure 16 : connexion SSH par nom depuis la VM d'Aminata*

Pour noVNC, nous avons gardé la méthode sécurisée du TP précédent : un tunnel SSH vers le port 6080, puis l'adresse `http://localhost:6080/vnc.html` dans le navigateur.

```bash
ssh -L 6080:localhost:6080 ibra@novnc.groupe2.lab
```

SSH signale que la clé est déjà connue sous un autre nom (`ssh.groupe2.lab`) : c'est normal, car les deux alias pointent vers la même machine.

![Figure 17 : tunnel SSH vers novnc.groupe2.lab](captures/fig17.png)
*Figure 17 : tunnel SSH vers novnc.groupe2.lab*

![Figure 18 : bureau de srv-web affiché par noVNC chez Aminata](captures/fig18.png)
*Figure 18 : bureau de srv-web affiché par noVNC chez Aminata*

## 6. Étape 3 : zone inverse

La zone inverse fait l'inverse de la zone directe : elle donne le nom à partir de l'adresse. Son nom s'écrit avec les octets du réseau à l'envers suivis de `in-addr.arpa`, le domaine spécial réservé à la résolution inverse IPv4. Pour `192.168.2.0/24`, cela donne `2.168.192.in-addr.arpa`.

Déclaration dans `named.conf.local` :

```
zone "2.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.2";
};
```

Fichier `/etc/bind/zones/db.192.168.2` :

```
$TTL 86400
@   IN  SOA ns1.groupe2.lab. admin.groupe2.lab. (
        2026121301 3600 900 604800 86400 )

@   IN  NS  ns1.groupe2.lab.
@   IN  NS  ns2.groupe2.lab.

10  IN  PTR ns1.groupe2.lab.
11  IN  PTR ns2.groupe2.lab.
5   IN  PTR dhcp.groupe2.lab.
20  IN  PTR srv-web.groupe2.lab.
```

Ici, le nom complet avec le point final est obligatoire dans les PTR, sinon BIND ajouterait `2.168.192.in-addr.arpa` à la fin.

![Figure 19 : validation de la zone inverse (serial 2026121301)](captures/fig19.png)
*Figure 19 : validation de la zone inverse (serial 2026121301)*

Le test se fait avec `dig -x`, qui construit tout seul le nom en `in-addr.arpa` :

![Figure 20 : dig -x 192.168.2.20 renvoie srv-web.groupe2.lab](captures/fig20.png)
*Figure 20 : dig -x 192.168.2.20 renvoie srv-web.groupe2.lab*

![Figure 21 : résolution inverse des autres machines fixes](captures/fig21.png)
*Figure 21 : résolution inverse des autres machines fixes*

## 7. Étape 4 : intégration avec Kea DHCP

### 7.1 Configuration de Kea

J'ai réutilisé le serveur Kea du TP DHCP. Après une sauvegarde de l'ancienne configuration (`/etc/kea/kea-dhcp4.conf.tp-dhcp`), j'ai adapté `/etc/kea/kea-dhcp4.conf` au nouveau réseau. Les points importants :

- Kea écoute sur l'interface ZeroTier avec l'adresse du rôle dhcp : `"interfaces": [ "ztfl6bpjyp/192.168.2.5" ]` ;
- le sous-réseau `192.168.2.0/24` distribue un pool de `192.168.2.100` à `192.168.2.150` ;
- les options DNS envoyées aux clients :

```json
"option-data": [
  { "name": "domain-name-servers", "data": "192.168.2.10, 192.168.2.11" },
  { "name": "domain-name", "data": "groupe2.lab" },
  { "name": "domain-search", "data": "groupe2.lab" }
]
```

L'option `domain-name-servers` (option 6) donne les deux serveurs DNS, `domain-name` (option 15) le nom du domaine, et `domain-search` (option 119) la liste de recherche, qui permet d'utiliser des noms courts. Je n'ai pas mis d'option `routers` car le réseau ZeroTier n'a pas de passerelle : client1 garde sa carte NAT pour Internet. Le stockage des baux dans MySQL du TP précédent a été conservé.

![Figure 22 : kea-dhcp4 -t valide la configuration et écoute sur 192.168.2.5](captures/fig22.png)
*Figure 22 : kea-dhcp4 -t valide la configuration et écoute sur 192.168.2.5*

![Figure 23 : service Kea redémarré et actif](captures/fig23.png)
*Figure 23 : service Kea redémarré et actif*

### 7.2 Vérification sur client1

Sur client1 (Debian 13), j'ai installé ZeroTier, rejoint le réseau sans lui donner d'adresse fixe, puis demandé une adresse :

```bash
sudo dhclient -v ztfl6bpjyp
```

On voit les quatre messages du cycle **DORA** (Discover, Offer, Request, Ack) : client1 obtient `192.168.2.100` de la part de `192.168.2.5`. Cela confirme aussi que le broadcast passe bien dans ZeroTier.

![Figure 24 : cycle DORA, client1 reçoit 192.168.2.100](captures/fig24.png)
*Figure 24 : cycle DORA, client1 reçoit 192.168.2.100*

Le fichier `/etc/resolv.conf` a été rempli automatiquement avec les informations envoyées par Kea : le domaine, la recherche et les deux serveurs DNS.

![Figure 25 : resolv.conf de client1 rempli par le DHCP](captures/fig25.png)
*Figure 25 : resolv.conf de client1 rempli par le DHCP*

Enfin, `ping srv-web` (nom court) fonctionne : grâce à la liste de recherche, le système complète tout seul en `srv-web.groupe2.lab`.

![Figure 26 : ping srv-web avec le nom court](captures/fig26.png)
*Figure 26 : ping srv-web avec le nom court*

## 8. Étape 5 : serveur secondaire ns2

### 8.1 Côté ns1 (primaire)

Le primaire doit autoriser ns2 à copier les zones et le prévenir à chaque modification. J'ai ajouté trois lignes dans chaque zone de `named.conf.local` :

```
allow-transfer { 192.168.2.11; };
also-notify { 192.168.2.11; };
notify yes;
```

- `allow-transfer` liste les machines autorisées à faire un transfert de zone (AXFR) ;
- `notify yes` et `also-notify` font envoyer un message NOTIFY à ns2 dès que la zone change, pour qu'il mette à jour sa copie tout de suite au lieu d'attendre le Refresh.

![Figure 27 : zones de ns1 avec allow-transfer et notify](captures/fig27.png)
*Figure 27 : zones de ns1 avec allow-transfer et notify*

### 8.2 Côté ns2 (secondaire)

Sur la VM d'Aminata, `named.conf.options` reprend la même configuration que ns1, avec `listen-on { 127.0.0.1; 192.168.2.11; };`. Dans `named.conf.local`, nous avons remplacé ses anciennes zones de classe par deux zones secondaires :

```
zone "groupe2.lab" {
    type secondary;
    primaries { 192.168.2.10; };
    file "db.groupe2.lab";
};

zone "2.168.192.in-addr.arpa" {
    type secondary;
    primaries { 192.168.2.10; };
    file "db.192.168.2";
};
```

Le secondaire n'a pas de fichier écrit à la main : il le reçoit de ns1 et l'enregistre dans `/var/cache/bind` (dossier où `named` a le droit d'écrire).

Dès le redémarrage, les journaux de ns2 montrent les deux transferts réussis : 12 enregistrements pour la zone directe et 8 pour la zone inverse.

![Figure 28 : transferts de zone réussis dans les journaux de ns2](captures/fig28.png)
*Figure 28 : transferts de zone réussis dans les journaux de ns2*

### 8.3 Propagation d'une modification

Pour tester la propagation, j'ai ajouté un alias `www` vers srv-web et augmenté le serial de `2026121201` à `2026121202`, puis rechargé la zone.

![Figure 29 : ajout de www et nouveau serial 2026121202](captures/fig29.png)
*Figure 29 : ajout de www et nouveau serial 2026121202*

![Figure 30 : vérification puis rechargement avec rndc reload](captures/fig30.png)
*Figure 30 : vérification puis rechargement avec rndc reload*

En interrogeant directement ns2, on voit le nouveau serial et le nouvel enregistrement `www` : la modification s'est propagée toute seule grâce au NOTIFY.

![Figure 31 : ns2 a reçu le serial 2026121202 et l'alias www](captures/fig31.png)
*Figure 31 : ns2 a reçu le serial 2026121202 et l'alias www*

### 8.4 Tentative d'AXFR depuis le client

Depuis client1, j'ai essayé de récupérer toute la zone :

```bash
dig @192.168.2.10 groupe2.lab AXFR
```

Le résultat est `Transfer failed` : client1 n'est pas dans `allow-transfer`. C'est le comportement attendu, car un transfert libre permettrait à n'importe qui de lister toutes les machines du réseau.

![Figure 32 : AXFR refusé pour client1](captures/fig32.png)
*Figure 32 : AXFR refusé pour client1*

### 8.5 Panne de ns1

J'ai arrêté BIND sur ns1 (`sudo systemctl stop named`) puis relancé une requête depuis client1. `dig` affiche trois erreurs « connection refused » vers `192.168.2.10`, puis obtient la réponse de **192.168.2.11** avec le flag `aa`. La résolution continue de fonctionner grâce au secondaire. J'ai redémarré ns1 ensuite.

![Figure 33 : ns1 arrêté, la réponse vient de ns2](captures/fig33.png)
*Figure 33 : ns1 arrêté, la réponse vient de ns2*

## 9. Étape 6 : sécurisation

### 9.1 Clé TSIG pour les transferts de zone

Avec `allow-transfer` basé sur l'adresse IP, une machine qui usurperait l'adresse de ns2 pourrait récupérer la zone. **TSIG** (Transaction SIGnature) ajoute une signature calculée avec une clé secrète partagée entre ns1 et ns2 : seul celui qui possède la clé peut faire le transfert.

Génération de la clé sur ns1 :

```bash
sudo tsig-keygen -a hmac-sha256 transfert-ns1-ns2 | sudo tee /etc/bind/transfert.key
sudo chown root:bind /etc/bind/transfert.key
sudo chmod 640 /etc/bind/transfert.key
```

Le fichier contient le nom de la clé, l'algorithme et le secret. Les droits `640` avec le groupe `bind` permettent à `named` de la lire, mais pas aux autres utilisateurs. Aminata a créé le même fichier sur ns2 avec exactement le même contenu (le secret n'est pas reproduit dans ce rapport).

Sur ns1, dans `named.conf.local` :

```
include "/etc/bind/transfert.key";
server 192.168.2.11 { keys { transfert-ns1-ns2; }; };
```

et dans chaque zone, `allow-transfer { key transfert-ns1-ns2; };` à la place de l'adresse IP.

Sur ns2, la même inclusion et la ligne `server 192.168.2.10 { keys { transfert-ns1-ns2; }; };`, pour que ns2 signe ses demandes envoyées à ns1.

Après `sudo rndc retransfer groupe2.lab` sur ns2, les journaux montrent que le transfert utilise la clé (`TSIG 'transfert-ns1-ns2'`) et qu'il réussit avec 13 enregistrements et le serial `2026121202`.

![Figure 34 : transfert signé par TSIG dans les journaux de ns2](captures/fig34.png)
*Figure 34 : transfert signé par TSIG dans les journaux de ns2*

Contre-épreuve : depuis ns2, un `dig AXFR` sans clé échoue alors que ns2 était autorisé par son IP avant. Avec la clé (`dig ... AXFR -k /etc/bind/transfert.key`), la zone complète s'affiche, terminée par un enregistrement TSIG, et on voit que l'AXFR passe en TCP.

![Figure 35 : AXFR sans clé refusé, même depuis ns2](captures/fig35.png)
*Figure 35 : AXFR sans clé refusé, même depuis ns2*

![Figure 36 : AXFR avec la clé TSIG, zone complète](captures/fig36.png)
*Figure 36 : AXFR avec la clé TSIG, zone complète*

### 9.2 Masquer la version de BIND

N'importe qui peut demander la version de BIND avec une requête spéciale de classe CHAOS :

```bash
dig @192.168.2.10 version.bind TXT CH +short
```

Avant la modification, ns1 répondait `9.18.39-0ubuntu0.24.04.9-Ubuntu`. Cette information aide un attaquant à chercher des failles connues pour cette version précise.

![Figure 37 : version de BIND visible avant la modification](captures/fig37.png)
*Figure 37 : version de BIND visible avant la modification*

J'ai ajouté dans le bloc `options` de `named.conf.options` :

```
version "Non disponible";
hostname none;
server-id none;
```

Après `sudo named-checkconf && sudo rndc reconfig`, la même requête renvoie `"Non disponible"`.

![Figure 38 : version masquée](captures/fig38.png)
*Figure 38 : version masquée*

### 9.3 Filtrage du port 53 avec ufw

Le DNS utilise le port **53 en UDP** pour les requêtes normales et **53 en TCP** pour les réponses trop grandes et les transferts de zone. L'ACL de BIND filtre déjà, mais un pare-feu bloque les paquets avant même qu'ils n'atteignent le service : c'est la défense en profondeur.

J'ai d'abord autorisé SSH pour ne pas couper ma propre connexion, puis le DNS uniquement depuis le LAN, le DHCP sur l'interface ZeroTier et le port de ZeroTier lui-même :

```bash
sudo ufw allow 22/tcp
sudo ufw allow from 192.168.2.0/24 to any port 53 proto udp
sudo ufw allow from 192.168.2.0/24 to any port 53 proto tcp
sudo ufw allow in on ztfl6bpjyp to any port 67 proto udp
sudo ufw allow 9993/udp
sudo ufw logging on
sudo ufw --force enable
```

Par défaut, ufw refuse tout le trafic entrant qui ne correspond à aucune règle. Les règles 80/tcp et « Nginx Full » existaient déjà avant le TP.

![Figure 39 : règles ufw actives](captures/fig39.png)
*Figure 39 : règles ufw actives*

client1 résout toujours normalement via ns1. Par contre, depuis mon PC Windows (réseau 192.168.1.0/24), `nslookup` vers l'adresse physique de la VM n'obtient que des timeouts : les paquets sont jetés sans réponse.

![Figure 40 : requête DNS bloquée depuis Windows, hors du LAN](captures/fig40.png)
*Figure 40 : requête DNS bloquée depuis Windows, hors du LAN*

### 9.4 Analyse des journaux

Les journaux du noyau montrent le blocage par ufw : une ligne `[UFW BLOCK]` arrivée sur `enp0s3` depuis `192.168.1.28` (le PC Windows), en UDP vers le port 53 (`DPT=53`). Une seule ligne apparaît pour plusieurs tentatives car ufw limite le nombre de messages pour ne pas saturer les journaux.

```bash
sudo journalctl -k --since "10 min ago" | grep "UFW BLOCK" | grep "DPT=53"
```

![Figure 41 : paquet DNS bloqué dans les journaux du noyau](captures/fig41.png)
*Figure 41 : paquet DNS bloqué dans les journaux du noyau*

Les journaux de BIND gardent aussi la trace des transferts refusés : la tentative de client1 (`192.168.2.100`) et la tentative de ns2 sans clé (`192.168.2.11`), toutes les deux marquées `denied`.

```bash
sudo journalctl -u named --since today --no-pager | grep -i -E "denied|refused"
```

![Figure 42 : transferts de zone refusés dans les journaux de BIND](captures/fig42.png)
*Figure 42 : transferts de zone refusés dans les journaux de BIND*

## 10. Difficultés rencontrées

- **Écran noir au démarrage de ma VM** : la mémoire vidéo de VirtualBox était à 16 Mo. En la passant à 128 Mo, la VM s'est affichée normalement.
- **Deux réseaux ZeroTier** : Aminata avait aussi créé son propre réseau en suivant les mêmes étapes que moi. Elle l'a quitté avec `zerotier-cli leave`, puis a rejoint le mien.
- **Adresses en 10.152.68.x** : ZeroTier attribuait des adresses automatiquement. J'ai changé le sous-réseau et désactivé l'attribution automatique. Les routes supplémentaires sont payantes, mais elles ne sont pas nécessaires : le sous-réseau suffit.
- **Erreur de frappe dans le ping** (`198.168.2.10` au lieu de `192.168.2.10`), d'où 100 % de pertes au début.
- **Mauvaise machine** : j'ai une fois modifié `named.conf.local` sur client1 au lieu de ns1, avec en plus un nom de zone inverse incomplet (`2.168.in-addr.arpa`). J'ai refait la modification sur ns1 avec le bon nom `2.168.192.in-addr.arpa`.
- **Ancienne zone cassée sur ns2** : `named-checkconf -z` échouait à cause d'un fichier de l'exercice en classe (nom `mail.glsi.local/` invalide). Nous avons remplacé ces zones par les zones secondaires.
- **« unknown option version »** : j'avais ajouté les lignes `version`, `hostname` et `server-id` après l'accolade fermante du bloc `options`. Elles doivent être à l'intérieur.
- **client1 sans IPv4** : la carte de la Debian était sur un réseau interne VirtualBox. Je l'ai passée en NAT pour que ZeroTier puisse joindre Internet. De plus, `which dhclient` ne trouvait rien car `/usr/sbin` n'est pas dans le PATH de l'utilisateur normal : avec `sudo`, la commande fonctionne.
- **`dig + short`** avec un espace : dig considère `short` comme un deuxième nom à chercher et renvoie un NXDOMAIN en plus. Il faut écrire `+short`.

## 11. Conclusion

Ce TP m'a permis de monter un service DNS complet de bout en bout : un cache récursif protégé par une ACL, des zones directe et inverse, un serveur secondaire qui se met à jour tout seul grâce au serial et au NOTIFY, puis l'intégration avec Kea pour que les clients soient configurés automatiquement.

J'ai bien compris la différence entre une réponse qui vient du cache (temps proche de 0 ms, TTL qui diminue) et une réponse qui fait autorité (flag `aa`). Le test de panne de ns1 montre concrètement l'intérêt d'avoir deux serveurs DNS.

La partie sécurité montre qu'il faut plusieurs couches : l'ACL de BIND, la clé TSIG pour les transferts, le masquage de la version et le pare-feu, avec les journaux pour vérifier ce qui a été bloqué.

Enfin, le fait de travailler à deux sur des réseaux différents nous a obligés à comprendre la différence entre un VPN de niveau 2 et de niveau 3. ZeroTier nous a permis de faire tout le TP comme si nos machines étaient dans la même salle, y compris le DHCP qui dépend du broadcast.

## Annexe : fichiers de configuration finaux

### /etc/bind/named.conf.options (ns1)

```
acl "lan" {
    127.0.0.1;
    192.168.2.0/24;
};

options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.2.10; };
    listen-on-v6 { none; };

    allow-query { lan; };
    recursion yes;
    allow-recursion { lan; };

    forwarders { 8.8.8.8; 1.1.1.1; };
    forward only;

    dnssec-validation auto;

    // Masquer les informations sur le serveur
    version "Non disponible";
    hostname none;
    server-id none;
};
```

### /etc/bind/named.conf.local (ns1)

```
include "/etc/bind/transfert.key";

server 192.168.2.11 {
    keys { transfert-ns1-ns2; };
};

// Zone directe : nom -> IP
zone "groupe2.lab" {
    type primary;
    file "/etc/bind/zones/db.groupe2.lab";
    allow-transfer { key transfert-ns1-ns2; };
    also-notify { 192.168.2.11; };
    notify yes;
};

// Zone inverse : IP -> nom
zone "2.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.2";
    allow-transfer { key transfert-ns1-ns2; };
    also-notify { 192.168.2.11; };
    notify yes;
};
```

### /etc/bind/zones/db.groupe2.lab (ns1, version finale)

```
$TTL 86400
@   IN  SOA ns1.groupe2.lab. admin.groupe2.lab. (
        2026121202  ; Serial (AAAAMMJJnn)
        3600        ; Refresh
        900         ; Retry
        604800      ; Expire
        86400 )     ; Negative cache TTL

@       IN  NS    ns1.groupe2.lab.
@       IN  NS    ns2.groupe2.lab.
@       IN  MX 10 srv-web.groupe2.lab.
@       IN  TXT   "TP DNS groupe2 - Ibra et Aminata"

ns1     IN  A     192.168.2.10
ns2     IN  A     192.168.2.11
dhcp    IN  A     192.168.2.5
srv-web IN  A     192.168.2.20

ssh     IN  CNAME srv-web
novnc   IN  CNAME srv-web
www     IN  CNAME srv-web
```

### /etc/bind/named.conf.local (ns2)

```
include "/etc/bind/transfert.key";

server 192.168.2.10 {
    keys { transfert-ns1-ns2; };
};

zone "groupe2.lab" {
    type secondary;
    primaries { 192.168.2.10; };
    file "db.groupe2.lab";
};

zone "2.168.192.in-addr.arpa" {
    type secondary;
    primaries { 192.168.2.10; };
    file "db.192.168.2";
};
```

### /etc/bind/transfert.key (ns1 et ns2, secret masqué)

```
key "transfert-ns1-ns2" {
    algorithm hmac-sha256;
    secret "****** (secret partagé, non publié) ******";
};
```

### /etc/kea/kea-dhcp4.conf (extrait, mot de passe masqué)

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "ztfl6bpjyp/192.168.2.5" ]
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
      "password": "********",
      "host": "127.0.0.1",
      "port": 3306
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "subnet4": [
      {
        "id": 2,
        "subnet": "192.168.2.0/24",
        "pools": [ { "pool": "192.168.2.100 - 192.168.2.150" } ],
        "option-data": [
          { "name": "domain-name-servers", "data": "192.168.2.10, 192.168.2.11" },
          { "name": "domain-name", "data": "groupe2.lab" },
          { "name": "domain-search", "data": "groupe2.lab" }
        ]
      }
    ]
  }
}
```
