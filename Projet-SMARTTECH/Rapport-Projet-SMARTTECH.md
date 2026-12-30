# Projet de mi-parcours : infrastructure réseau de SMARTTECH INFORMATIQUE

**École Supérieure Polytechnique (ESP), Université Cheikh Anta Diop de Dakar (UCAD)**
Département Génie Informatique

**Licence 3 GLSI**, année universitaire 2026-2027
Module : Services Réseaux Avancés
Enseignant : Dr Keba Gueye

**Réalisé par :**

- El Hadji Ibra Diagne : DHCP, DNS, comptes et partages Samba
- Aminata Gueye : accès à distance, clients et montages

Date : décembre 2026

---

## Sommaire

1. [Contexte et organisation](#1-contexte-et-organisation)
2. [Architecture](#2-architecture)
3. [Mission 1 : état des lieux](#3-mission-1--état-des-lieux)
4. [Préparation du réseau](#4-préparation-du-réseau)
5. [Mission 2 : DHCP avec Kea](#5-mission-2--dhcp-avec-kea)
6. [Mission 3 : DNS avec BIND9](#6-mission-3--dns-avec-bind9)
7. [Mission 4 : accès à distance](#7-mission-4--accès-à-distance)
8. [Mission 5 : comptes et partages Samba](#8-mission-5--comptes-et-partages-samba)
9. [Mission 6 : matrice des accès](#9-mission-6--matrice-des-accès)
10. [Mission 7 : arrivée d'un nouveau développeur](#10-mission-7--arrivée-dun-nouveau-développeur)
11. [Mission 8 : fiches d'incidents](#11-mission-8--fiches-dincidents)
12. [Conclusion, limites et recommandations](#12-conclusion-limites-et-recommandations)

---

## 1. Contexte et organisation

SMARTTECH INFORMATIQUE est une entreprise fictive. Ses postes Windows et Linux sont reliés à un serveur central, `srv-glsi`. Notre travail est de configurer, sécuriser, tester et dépanner les services de ce serveur : DHCP, DNS, accès à distance et partage de fichiers.

La règle principale est d'accéder aux services par leur **nom DNS complet** (FQDN), par exemple `projets.glsi.local`. Les adresses IP servent seulement à configurer et à dépanner.

Nous avons travaillé chacun sur notre PC, avec deux maquettes identiques : mêmes noms, mêmes adresses et mêmes fichiers de configuration. Ibra a préparé Kea, BIND9 et Samba, puis Aminata a installé ces fichiers sur son serveur et a testé les accès à distance et les clients. Les captures viennent donc des deux maquettes : sur le serveur, l'utilisateur est `ibra` pour l'une, `aminata` ou `admin_glsi` pour l'autre.

## 2. Architecture

### 2.1 Schéma

![Figure 1 : Architecture du réseau SMARTTECH](captures/schema-architecture.png)
*Figure 1 : architecture du réseau SMARTTECH*

### 2.2 Inventaire des machines

| Machine | Système | Rôle | Adresse |
| --- | --- | --- | --- |
| `srv-glsi` (VM) | Ubuntu 24.04 (Ibra), Ubuntu 26.04 (Aminata) | Tous les services | `192.168.50.10`, fixe |
| `pc-direction` (PC hôte) | Windows 11 | Client, cible RDP | `192.168.50.20`, réservée |
| Client Linux (VM) | Debian 13 | Client | `192.168.50.100`, par Kea |

### 2.3 Plan d'adressage

| Paramètre | Valeur |
| --- | --- |
| Réseau | `192.168.50.0/24` |
| Masque | `255.255.255.0` |
| Serveur | `192.168.50.10` |
| Plage DHCP | `192.168.50.100` à `192.168.50.200` |
| DNS des clients | `192.168.50.10` |
| Domaine | `glsi.local` |
| Passerelle | aucune, le réseau est isolé |

Le tableau des noms DNS est dans la [partie 6](#6-mission-3--dns-avec-bind9).

## 3. Mission 1 : état des lieux

Avant toute modification, nous avons pris un instantané des VM, puis relevé les systèmes, les cartes, les routes, les services, les ports et les journaux.

![Figure 2 : Instantanés des VM](captures/e2-diag-01-instantanes.png)
*Figure 2 : instantanés des VM*

Commandes utilisées sur le serveur :

```bash
hostnamectl
ip -br address
ip route
systemctl list-units --all --type=service,socket | grep -Ei 'ssh|kea|named|bind|vnc|websockify|rdp|smb|nmb'
sudo ss -tulnp
```

### 3.1 Fiche de diagnostic

Configuration réseau relevée sur la maquette d'Aminata :

| Machine | Carte | Adresse | Passerelle | DNS |
| --- | --- | --- | --- | --- |
| Serveur Ubuntu | enp0s3 | `192.168.1.46/24` | `192.168.1.1` | `192.168.1.1` |
| Serveur Ubuntu | enp0s8 | `192.168.1.47/24` | `192.168.1.1` | `192.168.1.1` |
| Serveur Ubuntu | enp0s9 | `10.0.4.15/24` | `10.0.4.2` | `1.1.1.1`, `8.8.8.8` |
| Client Debian | enp0s8 | `192.168.1.48/24` | `192.168.1.1` | `192.168.1.1` |
| PC Windows | Wi-Fi | `192.168.1.27/24` | `192.168.1.1` | `1.1.1.1`, `8.8.8.8` |
| PC Windows | Host-Only | `192.168.56.1/24` | aucune | aucun |

Services du serveur au départ :

| Service | État | Port |
| --- | --- | --- |
| OpenSSH | actif | TCP 22 |
| BIND9 | actif | 53, sur l'ancien réseau de TP |
| Kea DHCPv4 | actif | UDP 67, sur le réseau de la maison |
| Samba | actif | TCP 139 et 445 |
| TigerVNC | installé, arrêté | 5902 |
| noVNC | installé, arrêté | 6080 |

![Figure 3 : Services présents sur le serveur](captures/e2-diag-04-services.png)
*Figure 3 : services présents sur le serveur*

Schéma observé au départ :

```
Internet
   |
Box 192.168.1.1 (DHCP de la maison)
   |
   +-- PC Windows (Wi-Fi 192.168.1.27)
   +-- Serveur Ubuntu (enp0s3 .46, enp0s8 .47)
   +-- Client Debian (enp0s8 .48)
```

Sur la maquette d'Ibra, SSH, BIND9 et Samba étaient actifs, et Kea était en échec. L'adresse `192.168.50.254` d'un ancien TP était encore sur la carte Internet.

![Figure 4 : État des lieux sur la maquette d'Ibra](captures/e1-01-etat-des-lieux-reseau.png)
*Figure 4 : état des lieux sur la maquette d'Ibra*

### 3.2 Journaux et constats

Les journaux montrent deux avertissements sans conséquence : BIND9 n'a pas pu récupérer une clé DNSSEC, et les droits du dossier de Kea sont différents de ceux attendus.

![Figure 5 : Avertissements dans les journaux](captures/e2-diag-09-journaux.png)
*Figure 5 : avertissements dans les journaux*

Deux points étaient à corriger :

- les machines étaient sur le réseau de la maison, le réseau `192.168.50.0/24` n'existait pas encore ;
- Kea pouvait répondre sur le réseau de la maison et gêner la box. Il a été arrêté tout de suite, puis remis en marche seulement sur le réseau du projet.

![Figure 6 : Arrêt de Kea sur le réseau de la maison](captures/e2-diag-06-arret-kea.png)
*Figure 6 : arrêt de Kea sur le réseau de la maison*

## 4. Préparation du réseau

### 4.1 Réseau isolé

Nous avons créé dans VirtualBox un réseau privé hôte en `192.168.50.0/24`, avec le serveur DHCP de VirtualBox désactivé. Seuls le PC Windows et ses VM y sont reliés, donc notre DHCP ne peut pas perturber le réseau de la maison.

![Figure 7 : Réseau privé hôte du projet](captures/e1-03-reseau-prive-hote.png)
*Figure 7 : réseau privé hôte du projet*

Le serveur a deux cartes : la carte 1 pour Internet, et la carte 2 sur le réseau du projet, sans passerelle.

![Figure 8 : Carte 2 du serveur sur le réseau du projet](captures/e1-05-carte2-prive-hote.png)
*Figure 8 : carte 2 du serveur sur le réseau du projet*

### 4.2 Adresse fixe du serveur

L'adresse est écrite dans `/etc/netplan/60-projet.yaml` :

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.50.10/24
      nameservers:
        addresses: [192.168.50.10]
        search: [glsi.local]
```

Nous avons retiré l'ancienne adresse, appliqué la configuration avec `netplan apply` et nommé la machine `srv-glsi`.

![Figure 9 : Le serveur a son nom et son adresse fixe](captures/e1-07-adresse-fixe-serveur.png)
*Figure 9 : le serveur a son nom et son adresse fixe*

Sur la maquette d'Aminata, la même adresse a été donnée avec `nmcli`. Windows joint le serveur :

![Figure 10 : Le serveur répond à Windows](captures/e2-maq-09-ping-windows.png)
*Figure 10 : le serveur répond à Windows*

## 5. Mission 2 : DHCP avec Kea

### 5.1 Configuration

Le fichier `/etc/kea/kea-dhcp4.conf` :

```json
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": [ "enp0s8" ] },
    "lease-database": { "type": "memfile", "persist": true, "name": "/var/lib/kea/kea-leases4.csv" },
    "control-socket": { "socket-type": "unix", "socket-name": "/run/kea/kea4-ctrl-socket" },
    "authoritative": true,
    "valid-lifetime": 3600,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.50.0/24",
        "pools": [ { "pool": "192.168.50.100 - 192.168.50.200" } ],
        "option-data": [
          { "name": "domain-name-servers", "data": "192.168.50.10" },
          { "name": "domain-name", "data": "glsi.local" },
          { "name": "domain-search", "data": "glsi.local" }
        ],
        "reservations": [
          { "hw-address": "0A:00:27:00:00:3F", "ip-address": "192.168.50.20", "hostname": "pc-direction" }
        ]
      }
    ]
  }
}
```

- `interfaces` : Kea écoute seulement sur la carte du réseau de l'entreprise.
- `lease-database` : les baux sont gardés dans un fichier.
- `valid-lifetime` : un bail dure 3600 secondes, soit une heure.
- `pools` : la plage d'adresses distribuée.
- `option-data` : le DNS et le domaine donnés aux clients.
- `reservations` : le poste Windows reçoit toujours `192.168.50.20`, grâce à son adresse MAC.

Paramètres distribués aux clients :

| Paramètre | Valeur |
| --- | --- |
| Adresse | `192.168.50.100` à `192.168.50.200` |
| Masque | `255.255.255.0` |
| Serveur DNS | `192.168.50.10` |
| Domaine | `glsi.local` |
| Durée du bail | 3600 secondes |
| Passerelle | non distribuée |

Le plan du sujet propose la passerelle `192.168.50.1`. Notre réseau est isolé et n'a pas de routeur : nous avons choisi de ne pas l'annoncer, car les clients auraient une route vers une machine qui n'existe pas.

### 5.2 Vérification et démarrage

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
sudo ss -ulnp | grep kea
```

![Figure 11 : Test de la syntaxe et démarrage de Kea](captures/e1-10-kea-test-demarrage.png)
*Figure 11 : test de la syntaxe et démarrage de Kea*

![Figure 12 : Kea écoute sur 192.168.50.10, port 67](captures/e1-12-kea-port67.png)
*Figure 12 : Kea écoute sur 192.168.50.10, port 67*

### 5.3 Preuves côté client

Debian a reçu l'adresse `192.168.50.100`, le DNS interne et le domaine :

![Figure 13 : Adresse et DNS reçus par Debian](captures/e1-14-client-debian-dhcp.png)
*Figure 13 : adresse et DNS reçus par Debian*

Le bail est enregistré sur le serveur avec la même adresse et la MAC de Debian :

![Figure 14 : Le bail dans le fichier de Kea](captures/e1-13-bail-kea.png)
*Figure 14 : le bail dans le fichier de Kea*

Une nouvelle demande avec `dhclient -v` montre les quatre messages Discover, Offer, Request et Ack. Debian garde la même adresse et annonce le prochain renouvellement automatique dans 1587 secondes.

![Figure 15 : Échange DORA complet](captures/e1-15-dora-debian.png)
*Figure 15 : échange DORA complet*

Windows reçoit bien son adresse réservée `192.168.50.20` du serveur `192.168.50.10`, avec la même adresse MAC que dans la configuration de Kea :

![Figure 16 : Adresse réservée reçue par Windows](captures/e1-42-reservation-windows.png)
*Figure 16 : adresse réservée reçue par Windows*

### 5.4 Réponses aux questions

**Quelle est la différence entre une adresse statique et une adresse dynamique ?**
L'adresse statique est mise à la main et ne change pas : elle convient à un serveur, que les clients doivent toujours trouver au même endroit. L'adresse dynamique est prêtée par le DHCP pour une durée limitée : elle convient aux postes des employés.

**Pourquoi le serveur DNS interne doit-il être distribué par DHCP ?**
Lui seul connaît les noms de `glsi.local`. Un DNS d'Internet ne pourrait pas les résoudre. En passant par le DHCP, tous les postes le reçoivent sans réglage manuel.

**Quels risques présente un serveur DHCP non autorisé ?**
Il peut distribuer de mauvaises adresses, et les postes perdent l'accès au réseau. Il peut aussi annoncer un faux DNS ou une fausse passerelle, pour envoyer les utilisateurs vers de faux serveurs ou espionner leur trafic.

### 5.5 La même configuration sur la deuxième maquette

Aminata a installé le même fichier, en changeant seulement l'adresse MAC de la réservation. Son Debian reçoit `192.168.50.100` et son Windows `192.168.50.20`. Les deux baux sont enregistrés :

![Figure 17 : Baux de Debian et de Windows sur la deuxième maquette](captures/e2-kea-06-baux.png)
*Figure 17 : baux de Debian et de Windows sur la deuxième maquette*

![Figure 18 : Adresse réservée reçue par le deuxième Windows](captures/e2-kea-05-windows.png)
*Figure 18 : adresse réservée reçue par le deuxième Windows*

## 6. Mission 3 : DNS avec BIND9

### 6.1 Configuration

Dans `named.conf.options`, BIND9 écoute sur `127.0.0.1` et `192.168.50.10`, et ne répond qu'au réseau `192.168.50.0/24`. Les questions sur les noms d'Internet sont transmises à `8.8.8.8` et `1.1.1.1`.

Les deux zones sont déclarées dans `named.conf.local` :

```
zone "glsi.local" {
    type primary;
    file "/etc/bind/zones/db.glsi.local";
    allow-transfer { none; };
};

zone "50.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.50";
    allow-transfer { none; };
};
```

`allow-transfer { none; }` empêche un poste de copier toute la zone.

### 6.2 Zone directe

```
$TTL 86400
@   IN  SOA dns.glsi.local. admin.glsi.local. (
        2026122902 3600 900 604800 86400 )
@               IN  NS  dns.glsi.local.
srv-glsi        IN  A   192.168.50.10
dns             IN  A   192.168.50.10
dhcp            IN  A   192.168.50.10
fichiers        IN  A   192.168.50.10
projets         IN  A   192.168.50.10
comptabilite    IN  A   192.168.50.10
administratif   IN  A   192.168.50.10
pc-direction    IN  A   192.168.50.20
```

### 6.3 Zone inverse

```
$TTL 86400
@   IN  SOA dns.glsi.local. admin.glsi.local. (
        2026122901 3600 900 604800 86400 )
@   IN  NS  dns.glsi.local.
10  IN  PTR srv-glsi.glsi.local.
20  IN  PTR pc-direction.glsi.local.
```

La résolution inverse retrouve le nom à partir de l'adresse. Elle sert surtout au diagnostic et aux journaux. Plusieurs noms pointent vers `192.168.50.10`, mais l'adresse n'a qu'un seul PTR, vers le nom principal `srv-glsi`.

Tableau des enregistrements :

| Nom | Type | Cible |
| --- | --- | --- |
| `srv-glsi.glsi.local` | A | `192.168.50.10` |
| `dns.glsi.local` | A | `192.168.50.10` |
| `dhcp.glsi.local` | A | `192.168.50.10` |
| `fichiers.glsi.local` | A | `192.168.50.10` |
| `projets.glsi.local` | A | `192.168.50.10` |
| `comptabilite.glsi.local` | A | `192.168.50.10` |
| `administratif.glsi.local` | A | `192.168.50.10` |
| `pc-direction.glsi.local` | A | `192.168.50.20` |
| `192.168.50.10` | PTR | `srv-glsi.glsi.local` |
| `192.168.50.20` | PTR | `pc-direction.glsi.local` |

### 6.4 Vérification et preuves

```bash
sudo named-checkconf
sudo named-checkzone glsi.local /etc/bind/zones/db.glsi.local
sudo named-checkzone 50.168.192.in-addr.arpa /etc/bind/zones/db.192.168.50
sudo systemctl restart named
```

![Figure 19 : Les deux zones sont valides et le serveur répond](captures/e1-17-dns-zones-ok.png)
*Figure 19 : les deux zones sont valides et le serveur répond*

Depuis le client Linux :

![Figure 20 : Résolution directe et inverse depuis Debian](captures/e1-18-dns-client-debian.png)
*Figure 20 : résolution directe et inverse depuis Debian*

![Figure 21 : Accès au serveur par son nom depuis Debian](captures/e1-19-ping-nom-debian.png)
*Figure 21 : accès au serveur par son nom depuis Debian*

Depuis le client Windows :

![Figure 22 : Résolution directe, inverse et ping par nom depuis Windows](captures/e1-21-dns-client-windows.png)
*Figure 22 : résolution directe, inverse et ping par nom depuis Windows*

Tous les noms du tableau ont ensuite été testés depuis les deux clients. Ils donnent la bonne adresse.

![Figure 23 : Tous les noms résolus depuis Debian](captures/e1-40-tous-les-noms-debian.png)
*Figure 23 : tous les noms résolus depuis Debian*

![Figure 24 : Tous les noms résolus depuis Windows](captures/e1-41-tous-les-noms-windows.png)
*Figure 24 : tous les noms résolus depuis Windows*

## 7. Mission 4 : accès à distance

### 7.1 Tableau des tests

| Service | Depuis | Nom utilisé | Port | Compte | Résultat |
| --- | --- | --- | --- | --- | --- |
| SSH | Debian | `srv-glsi.glsi.local` | 22 | admin_glsi | accepté |
| SSH | Windows | `srv-glsi.glsi.local` | 22 | admin_glsi | accepté |
| RDP | Debian | `pc-direction.glsi.local` | 3389 | rdp_glsi | accepté |
| VNC | Debian | `srv-glsi.glsi.local`, par tunnel SSH | 5902 | mot de passe VNC | accepté |
| noVNC | Navigateur sur Debian | `srv-glsi.glsi.local` | 6080 | mot de passe VNC | accepté |

Avant l'installation du DNS, un essai SSH avec un mauvais mot de passe a aussi été fait : il est refusé.

### 7.2 SSH

SSH permet d'administrer le serveur par une connexion chiffrée, sur le port TCP 22.

```bash
systemctl status ssh --no-pager
sudo ss -tlnp | grep ssh
```

![Figure 25 : Service SSH actif sur le port 22](captures/e2-ssh-01-service-port.png)
*Figure 25 : service SSH actif sur le port 22*

Nous avons créé un compte d'administration dédié, `admin_glsi`, membre du groupe `sudo`. On sait ainsi qui s'est connecté, et on n'utilise pas `root`.

Connexion par nom depuis Debian, puis depuis Windows :

![Figure 26 : Connexion SSH par nom depuis Debian](captures/e2-ssh-07b-fqdn.png)
*Figure 26 : connexion SSH par nom depuis Debian*

![Figure 27 : Session SSH ouverte sur le serveur](captures/e2-ssh-07c-fqdn.png)
*Figure 27 : session SSH ouverte sur le serveur*

![Figure 28 : Connexion SSH par nom depuis Windows](captures/e2-ssh-08b-windows-fqdn.png)
*Figure 28 : connexion SSH par nom depuis Windows*

Les journaux gardent les connexions acceptées, l'échec, et l'adresse du client. La commande `sudo -l -U admin_glsi` montre les droits du compte :

![Figure 29 : Journaux de connexion et droits du compte](captures/e2-ssh-06b-journaux.png)
*Figure 29 : journaux de connexion et droits du compte*

### 7.3 RDP

RDP permet d'utiliser le bureau d'un poste Windows à distance, sur le port 3389. La cible est `pc-direction`, sous Windows 11 Professionnel : l'édition Famille ne peut pas être une cible.

Il faut trois choses : le service activé, un utilisateur autorisé et un pare-feu ouvert.

![Figure 30 : Bureau à distance activé avec l'authentification au niveau du réseau](captures/e2-rdp-01-activation.png)
*Figure 30 : bureau à distance activé avec l'authentification au niveau du réseau*

![Figure 31 : Compte rdp_glsi autorisé](captures/e2-rdp-02-utilisateur.png)
*Figure 31 : compte rdp_glsi autorisé*

Le pare-feu n'accepte RDP que depuis `192.168.50.0/24` :

![Figure 32 : Règles RDP limitées au réseau du projet](captures/e2-rdp-03-parefeu.png)
*Figure 32 : règles RDP limitées au réseau du projet*

Connexion depuis Debian :

```bash
xfreerdp3 /v:pc-direction.glsi.local /u:rdp_glsi /cert:tofu /size:1280x720
```

![Figure 33 : Bureau de Windows ouvert depuis Debian](captures/e2-rdp-05b-bureau-distant.png)
*Figure 33 : bureau de Windows ouvert depuis Debian*

Le journal de Windows confirme la session de `rdp_glsi` depuis le client Linux :

![Figure 34 : Journal des sessions RDP](captures/e2-rdp-06-journal.png)
*Figure 34 : journal des sessions RDP*

### 7.4 TigerVNC et noVNC

TigerVNC partage un bureau graphique du serveur. noVNC l'affiche dans un navigateur, et `websockify` fait le lien entre les deux.

```bash
vncserver :2
websockify -D --web /opt/noVNC 192.168.50.10:6080 localhost:5902
```

TigerVNC écoute seulement sur le serveur lui-même (`127.0.0.1:5902`). noVNC écoute seulement sur l'adresse du réseau du projet, port 6080.

![Figure 35 : Session TigerVNC et port 5902](captures/e2-vnc-02-session.png)
*Figure 35 : session TigerVNC et port 5902*

![Figure 36 : noVNC écoute sur le port 6080](captures/e2-vnc-03b-port6080.png)
*Figure 36 : noVNC écoute sur le port 6080*

Accès par le navigateur, avec le nom du serveur :

![Figure 37 : Bureau du serveur dans le navigateur](captures/e2-vnc-04-novnc.png)
*Figure 37 : bureau du serveur dans le navigateur*

Accès avec un client VNC. Comme le port 5902 est fermé de l'extérieur, la connexion passe par un tunnel SSH :

![Figure 38 : Tunnel SSH et lancement du client VNC](captures/e2-vnc-05b-tunnel.png)
*Figure 38 : tunnel SSH et lancement du client VNC*

![Figure 39 : Bureau du serveur dans le client TigerVNC](captures/e2-vnc-05a-client.png)
*Figure 39 : bureau du serveur dans le client TigerVNC*

### 7.5 Observations de sécurité

- SSH est chiffré, mais accepte encore les mots de passe. Une clé serait plus sûre.
- Le certificat RDP est auto-signé et son nom ne correspond pas à `pc-direction.glsi.local`, d'où un avertissement à la connexion.
- noVNC fonctionne en HTTP, donc sans chiffrement. Il faudrait passer en HTTPS.
- Le client VNC est protégé par le tunnel SSH.

## 8. Mission 5 : comptes et partages Samba

### 8.1 Comptes et groupes

Les droits sont donnés aux groupes, pas aux personnes. Pour donner ses accès à un nouvel employé, il suffit de l'ajouter au bon groupe.

| Groupe | Utilisateurs | Droits |
| --- | --- | --- |
| Direction | dir01, dir02 | Direction : lecture et écriture. Projets et Administratif : lecture |
| Developpeurs | dev01, dev02 | Projets : lecture et écriture |
| Comptabilite | compta01, compta02 | Comptabilite : lecture et écriture |
| Administration | admin01, admin02 | Administratif : lecture et écriture |
| Support | support01, support02 | aucun dossier de service |
| Collaborateurs | tous les comptes | Commun : lecture et écriture |

Chaque utilisateur a un compte Linux, qui donne les droits sur les fichiers, et un compte Samba, qui sert à se connecter au partage. Les comptes de la Direction, de la Comptabilité et de l'Administration n'ont pas de terminal (`nologin`). Les développeurs et le support peuvent ouvrir une session SSH, et doivent changer leur mot de passe provisoire à la première connexion (`chage -d 0`).

`admin01` est un employé du service Administration. Il n'a aucun droit d'administrateur sur le serveur.

![Figure 40 : Comptes Samba, groupes et mot de passe à changer](captures/e1-22-comptes-groupes.png)
*Figure 40 : comptes Samba, groupes et mot de passe à changer*

### 8.2 Dossiers et permissions Linux

| Répertoire | Propriétaire | Groupe | Permissions |
| --- | --- | --- | --- |
| `/srv/partages/Direction` | root | Direction | `2770` |
| `/srv/partages/Projets` | root | Developpeurs | `2770` et ACL : Direction en lecture |
| `/srv/partages/Comptabilite` | root | Comptabilite | `2770` |
| `/srv/partages/Administratif` | root | Administration | `2770` et ACL : Direction en lecture |
| `/srv/partages/Commun` | root | Collaborateurs | `2770` |

Avec `2770`, le propriétaire et le groupe ont tous les droits et les autres n'en ont aucun. Le `2` (setgid) donne aux nouveaux fichiers le groupe du dossier. Un dossier n'a qu'un seul groupe : pour ajouter la Direction en lecture, nous avons utilisé une ACL.

```bash
sudo setfacl -m g:Direction:rx,d:g:Direction:rx Projets Administratif
```

![Figure 41 : Permissions des dossiers et ACL de Projets](captures/e1-23-dossiers-droits-acl.png)
*Figure 41 : permissions des dossiers et ACL de Projets*

### 8.3 Configuration de Samba

```ini
[global]
   workgroup = WORKGROUP
   server string = Serveur de fichiers SMARTTECH
   server role = standalone server
   security = user
   map to guest = Never
   hosts allow = 127. 192.168.50.
   server min protocol = SMB3_00
   server signing = mandatory
   server smb encrypt = required
   log file = /var/log/samba/log.%m
   max log size = 1000
   load printers = no
   printcap name = /dev/null
   disable spoolss = yes
   create mask = 0660
   directory mask = 2770

[Direction]
   path = /srv/partages/Direction
   browseable = yes
   read only = no
   valid users = @Direction

[Projets]
   path = /srv/partages/Projets
   browseable = yes
   read only = yes
   valid users = @Developpeurs @Direction
   write list = @Developpeurs

[Comptabilite]
   path = /srv/partages/Comptabilite
   browseable = yes
   read only = no
   valid users = @Comptabilite

[Administratif]
   path = /srv/partages/Administratif
   browseable = yes
   read only = yes
   valid users = @Administration @Direction
   write list = @Administration

[Commun]
   path = /srv/partages/Commun
   browseable = yes
   read only = no
   valid users = @Collaborateurs
```

- `map to guest = Never` : aucun accès sans compte.
- `hosts allow` : seulement le réseau de l'entreprise.
- `server min protocol`, `server signing` et `server smb encrypt` : SMB 3 obligatoire, avec signature et chiffrement.
- `path` : le dossier partagé.
- `browseable` : le partage apparaît dans la liste.
- `valid users` : qui peut entrer. Le `@` désigne un groupe.
- `read only` et `write list` : le partage est en lecture seule, sauf pour le groupe indiqué.
- `create mask` et `directory mask` : les droits des fichiers et des dossiers créés.

La commande `testparm` ne signale pas d'erreur :

![Figure 42 : testparm, partie globale](captures/e1-24-testparm-global.png)
*Figure 42 : testparm, partie globale*

![Figure 43 : testparm, les cinq partages](captures/e1-25-testparm-partages.png)
*Figure 43 : testparm, les cinq partages*

### 8.4 Permissions Linux et restrictions Samba

Un accès passe par deux contrôles. Samba vérifie d'abord si l'utilisateur peut entrer dans le partage et y écrire. Linux vérifie ensuite les droits du dossier et des fichiers. Il faut être autorisé par les deux, et le plus restrictif gagne.

Par exemple, `dev01` accède à Projets, mais il est refusé à la Comptabilité :

![Figure 44 : dev01 autorisé sur Projets et refusé sur Comptabilite](captures/e1-26-dev01-autorise-refuse.png)
*Figure 44 : dev01 autorisé sur Projets et refusé sur Comptabilite*

### 8.5 Accès depuis Windows

Nous vérifions le nom, le port 445, puis la liste des partages :

```powershell
nslookup fichiers.glsi.local
Test-NetConnection fichiers.glsi.local -Port 445
net view \\srv-glsi.glsi.local
net use P: \\projets.glsi.local\Projets /user:dev01 *
```

Le `*` fait demander le mot de passe : il n'est donc pas écrit dans la commande.

![Figure 45 : Nom, port 445 et liste des partages](captures/e2-smb-05a-windows.png)
*Figure 45 : nom, port 445 et liste des partages*

`dev01` ouvre Projets avec le lecteur `P:` et y crée un fichier, mais il est refusé sur Comptabilite :

![Figure 46 : Lecteur P et refus sur Comptabilite](captures/e2-smb-05b-windows.png)
*Figure 46 : lecteur P et refus sur Comptabilite*

`compta01` ouvre Comptabilite dans l'Explorateur, par le nom du serveur de fichiers :

![Figure 47 : Comptabilite dans l'Explorateur](captures/e2-smb-06-explorateur.png)
*Figure 47 : Comptabilite dans l'Explorateur*

### 8.6 Accès depuis Linux avec CIFS

```bash
sudo mkdir -p /mnt/projets
sudo mount -t cifs //projets.glsi.local/Projets /mnt/projets -o username=dev01,vers=3.0,uid=$(id -u)
findmnt -t cifs
df -hT /mnt/projets
```

Linux lit le fichier créé sous Windows, puis crée `depuis-linux.txt` :

![Figure 48 : Montage CIFS et lecture du fichier de Windows](captures/e2-smb-07-montage-linux.png)
*Figure 48 : montage CIFS et lecture du fichier de Windows*

Windows voit les deux fichiers dans le même partage :

![Figure 49 : Les deux fichiers vus depuis Windows](captures/e2-smb-08-verif-windows.png)
*Figure 49 : les deux fichiers vus depuis Windows*

### 8.7 Montage persistant

Les identifiants sont dans `/root/.smbcredentials`, lisible seulement par `root` (droits `600`). La ligne ajoutée dans `/etc/fstab` :

```
//projets.glsi.local/Projets /mnt/projets cifs credentials=/root/.smbcredentials,vers=3.0,uid=1000,_netdev,nofail 0 0
```

- `credentials` : le fichier qui contient les identifiants. Le mot de passe n'est pas dans `fstab`, que tout le monde peut lire.
- `vers=3.0` : la version du protocole SMB.
- `uid=1000` : les fichiers appartiennent à l'utilisateur du poste.
- `_netdev` : c'est un montage réseau, il attend que le réseau soit prêt.
- `nofail` : le système démarre même si le partage est absent.

![Figure 50 : Ligne fstab vérifiée et partage monté](captures/e2-smb-10-fstab-corrige.png)
*Figure 50 : ligne fstab vérifiée et partage monté*

Après un redémarrage, le partage est monté automatiquement :

![Figure 51 : Partage monté après le redémarrage](captures/e2-smb-11-apres-redemarrage.png)
*Figure 51 : partage monté après le redémarrage*

## 9. Mission 6 : matrice des accès

Nous avons testé cinq comptes sur les cinq partages depuis Debian, avec le nom `fichiers.glsi.local`. Pour chaque cas, un script tente de lister le partage, puis d'y déposer un fichier.

| Compte | Direction | Projets | Comptabilite | Administratif | Commun |
| --- | --- | --- | --- | --- | --- |
| dir01 | lecture et écriture | lecture seule | refusé | lecture seule | lecture et écriture |
| dev01 | refusé | lecture et écriture | refusé | refusé | lecture et écriture |
| compta01 | refusé | refusé | lecture et écriture | refusé | lecture et écriture |
| admin01 | refusé | refusé | refusé | lecture et écriture | lecture et écriture |
| support01 | refusé | refusé | refusé | refusé | lecture et écriture |

![Figure 52 : Résultat des tests de la matrice](captures/e1-27-matrice-acces.png)
*Figure 52 : résultat des tests de la matrice*

Nos choix pour les cases « selon politique » :

- **Direction** : lecture seule sur Projets et Administratif. Elle suit le travail sans risquer de modifier les documents.
- **Support** : accès au dossier Commun seulement. Dépanner un poste ne demande pas de lire les documents des autres services.

## 10. Mission 7 : arrivée d'un nouveau développeur

Un nouveau développeur, `dev03`, arrive dans l'entreprise. Nous suivons son parcours du début à la fin, en utilisant toujours les noms DNS. Ce test a été fait après un redémarrage du serveur : Kea, BIND9, Samba et SSH sont repartis tout seuls.

### 10.1 Création du compte

Il suffit de mettre `dev03` dans les bons groupes pour qu'il ait tous ses accès :

```bash
sudo useradd -m -s /bin/bash -G Developpeurs,Collaborateurs dev03
sudo passwd dev03
sudo smbpasswd -a dev03
sudo chage -d 0 dev03
```

![Figure 53 : Groupes et compte Samba de dev03](captures/e1-44-m7-compte-dev03.png)
*Figure 53 : groupes et compte Samba de dev03*

### 10.2 Adresse et noms

Son poste Linux reçoit automatiquement une adresse de Kea :

![Figure 54 : Le poste reçoit son adresse par DHCP](captures/e1-45-m7-dhcp.png)
*Figure 54 : le poste reçoit son adresse par DHCP*

Il utilise ensuite le DNS interne pour trouver `srv-glsi.glsi.local` et `projets.glsi.local` :

![Figure 55 : Adresse du poste et résolution des deux noms](captures/e1-46-m7-dns.png)
*Figure 55 : adresse du poste et résolution des deux noms*

### 10.3 Connexion SSH

Le rôle de développeur autorise l'accès SSH. À la première connexion à `srv-glsi.glsi.local`, le serveur oblige `dev03` à remplacer son mot de passe provisoire, et refuse un mot de passe de moins de 8 caractères :

![Figure 56 : Changement du mot de passe à la première connexion](captures/e1-47-m7-ssh-changement.png)
*Figure 56 : changement du mot de passe à la première connexion*

Avec son nouveau mot de passe, il ouvre une session sur le serveur :

![Figure 57 : Session SSH de dev03 sur le serveur](captures/e1-48-m7-ssh-session.png)
*Figure 57 : session SSH de dev03 sur le serveur*

### 10.4 Partage Projets depuis Windows et Linux

Depuis Windows, il connecte le partage au lecteur `P:` et crée `arrivee.txt` :

```powershell
net use P: \\projets.glsi.local\Projets /user:dev03 *
```

![Figure 58 : Partage Projets ouvert depuis Windows](captures/e1-49-m7-windows-projets.png)
*Figure 58 : partage Projets ouvert depuis Windows*

Depuis Linux, il monte le même partage, lit `arrivee.txt` et crée `reponse.txt` :

```bash
sudo mount -t cifs //projets.glsi.local/Projets /mnt/projets -o username=dev03,uid=$(id -u)
```

![Figure 59 : Le même partage monté sous Linux](captures/e1-50-m7-linux-projets.png)
*Figure 59 : le même partage monté sous Linux*

### 10.5 Refus sur Comptabilite

Windows lit le fichier créé sous Linux. En revanche, `dev03` n'est pas dans le groupe Comptabilite : l'accès à ce partage lui est refusé.

![Figure 60 : Fichier de Linux lu sous Windows, puis accès refusé](captures/e1-51-m7-windows-refus.png)
*Figure 60 : fichier de Linux lu sous Windows, puis accès refusé*

Le refus est le même depuis Linux. La capture montre deux réponses différentes :

- avec le bon mot de passe, `NT_STATUS_ACCESS_DENIED` : le compte est reconnu, mais il n'a pas le droit d'entrer ;
- avec un mauvais mot de passe, `NT_STATUS_LOGON_FAILURE` : le compte n'est même pas identifié.

![Figure 61 : Refus sur Comptabilite depuis Linux](captures/e1-52-m7-debian-refus.png)
*Figure 61 : refus sur Comptabilite depuis Linux*

### 10.6 La chaîne complète

1. **DHCP** : le poste demande une adresse. Kea lui donne aussi l'adresse du DNS et le domaine.
2. **DNS** : le poste demande `projets.glsi.local`. BIND9 répond `192.168.50.10`.
3. **Connexion au service** : le poste contacte cette adresse, sur le port 22 pour SSH ou 445 pour Samba.
4. **Authentification** : le serveur vérifie l'identifiant et le mot de passe.
5. **Permissions** : Samba vérifie le groupe, puis Linux vérifie les droits du dossier. `dev03` entre dans Projets, mais pas dans Comptabilite.

Si une étape échoue, les suivantes ne marchent pas. C'est pourquoi le dépannage se fait dans le même ordre.

## 11. Mission 8 : fiches d'incidents

Chaque panne a été provoquée exprès. Nous suivons toujours la même méthode : symptôme, vérifications, cause, correction et test final.

### 11.1 Le client ne reçoit pas d'adresse DHCP

**Symptôme.** Debian envoie des messages Discover, mais personne ne répond. La carte `enp0s3` n'a pas d'adresse IPv4.

![Figure 62 : Discover sans réponse et pas d'adresse](captures/e1-28-panne1-symptome.png)
*Figure 62 : Discover sans réponse et pas d'adresse*

**Vérifications.** Sur le serveur, nous avons regardé l'état du service et le port UDP 67 :

```bash
systemctl status kea-dhcp4-server --no-pager
sudo ss -ulnp | grep :67
```

**Cause.** Le service Kea est arrêté (`inactive`) et rien n'écoute sur le port 67.

**Correction.** `sudo systemctl start kea-dhcp4-server`

![Figure 63 : Kea arrêté, puis relancé](captures/e1-29-panne1-cause-correction.png)
*Figure 63 : Kea arrêté, puis relancé*

**Test final.** Debian reçoit de nouveau `192.168.50.100` et joint le serveur par son nom.

![Figure 64 : Bail reçu et ping par nom](captures/e1-30-panne1-validation.png)
*Figure 64 : bail reçu et ping par nom*

### 11.2 Le nom ne se résout pas, mais l'adresse IP répond

**Symptôme.** Le ping vers `192.168.50.10` marche, mais `projets.glsi.local` donne `NXDOMAIN`.

![Figure 65 : L'adresse répond, mais pas le nom](captures/e1-32-panne2-symptome.png)
*Figure 65 : l'adresse répond, mais pas le nom*

**Vérifications.** `NXDOMAIN` veut dire que le serveur DNS a répondu et que le nom n'existe pas. Le réseau et BIND9 fonctionnent, donc nous avons cherché dans le fichier de zone :

```bash
grep projets /etc/bind/zones/db.glsi.local
```

**Cause.** La ligne de `projets` commence par `;`. C'est un commentaire, donc BIND9 l'ignore.

**Correction.** Nous avons retiré le `;`, augmenté le numéro de série, vérifié la zone avec `named-checkzone` et redémarré `named`.

![Figure 66 : Ligne en commentaire, puis zone corrigée](captures/e1-31-panne2-cause-correction.png)
*Figure 66 : ligne en commentaire, puis zone corrigée*

**Test final.** Le nom donne de nouveau `192.168.50.10`.

![Figure 67 : Le nom est résolu](captures/e1-33-panne2-validation.png)
*Figure 67 : le nom est résolu*

### 11.3 Le partage est visible, mais l'accès est refusé

**Symptôme.** `dev01` voit le partage Projets dans la liste, mais ne peut pas l'ouvrir.

![Figure 68 : Le partage est visible](captures/e1-35-panne3-partage-visible.png)
*Figure 68 : le partage est visible*

![Figure 69 : Accès refusé à dev01](captures/e1-36-panne3-refus.png)
*Figure 69 : accès refusé à dev01*

**Vérifications.** Le mot de passe est accepté, puisque la liste s'affiche. Nous avons donc comparé les groupes de `dev01` et la règle du partage :

```bash
id dev01
sudo grep -A5 'Projets\]' /etc/samba/smb.conf
```

**Cause.** Le partage est réservé à `@Developpeurs` et `@Direction`, et `dev01` n'est plus dans le groupe Developpeurs.

**Correction.** `sudo gpasswd -a dev01 Developpeurs`

![Figure 70 : Groupes de dev01, règle du partage et correction](captures/e1-34-panne3-cause-correction.png)
*Figure 70 : groupes de dev01, règle du partage et correction*

**Test final.** `dev01` ouvre de nouveau le partage par son nom.

![Figure 71 : dev01 accède à Projets](captures/e1-37-panne3-validation.png)
*Figure 71 : dev01 accède à Projets*

### 11.4 Le montage CIFS répond « Permission denied »

**Symptôme.** Sur Debian, le montage du partage Projets échoue avec `mount error(13): Permission denied`. Pour provoquer la panne, nous avons utilisé un faux mot de passe.

**Vérifications.** Le nom est résolu et le serveur répond. Nous avons lu les messages du noyau :

```bash
sudo dmesg | tail -3
```

**Cause.** Le message `STATUS_LOGON_FAILURE` montre que le serveur refuse l'identifiant ou le mot de passe.

![Figure 72 : Montage refusé et message LOGON_FAILURE](captures/e1-38-panne4-symptome-cause.png)
*Figure 72 : montage refusé et message LOGON_FAILURE*

**Correction.** Nous avons relancé le montage sans écrire le mot de passe dans la commande, puis tapé le bon :

```bash
sudo mount -t cifs //projets.glsi.local/Projets /mnt/projets -o username=dev01
```

**Test final.** Le partage est monté par son nom, en SMB 3.1.1, et les fichiers sont visibles.

![Figure 73 : Partage monté et fichiers visibles](captures/e1-39-panne4-validation.png)
*Figure 73 : partage monté et fichiers visibles*

### 11.5 SSH refuse la connexion

**Symptôme.** La connexion à `srv-glsi.glsi.local` répond `Connection refused` sur le port 22.

**Vérifications.** Le nom est résolu et le ping répond. Le problème vient donc du service, pas du réseau.

![Figure 74 : Connexion refusée, mais nom et ping corrects](captures/e2-panne1-01-symptome.png)
*Figure 74 : connexion refusée, mais nom et ping corrects*

**Cause.** `ssh.service` et `ssh.socket` sont arrêtés et rien n'écoute sur le port 22.

![Figure 75 : Service SSH arrêté](captures/e2-panne1-02a-cause.png)
*Figure 75 : service SSH arrêté*

**Correction.** `sudo systemctl start ssh.socket ssh.service`

![Figure 76 : Service SSH relancé](captures/e2-panne1-02b-correction.png)
*Figure 76 : service SSH relancé*

**Test final.** La connexion par nom fonctionne.

![Figure 77 : Connexion SSH rétablie](captures/e2-panne1-03-test.png)
*Figure 77 : connexion SSH rétablie*

### 11.6 RDP échoue

**Symptôme.** Depuis Debian, le port 3389 de `pc-direction.glsi.local` est bloqué, alors que le nom est résolu.

![Figure 78 : Port 3389 bloqué](captures/e2-panne2-01-symptome.png)
*Figure 78 : port 3389 bloqué*

**Vérifications.** Sur Windows, le service Bureau à distance tourne et écoute sur le port 3389.

**Cause.** Les règles RDP du pare-feu sont désactivées (`Enabled : False`).

![Figure 79 : Service actif, mais règles désactivées](captures/e2-panne2-02a-cause.png)
*Figure 79 : service actif, mais règles désactivées*

**Correction.** `Enable-NetFirewallRule` sur le groupe Bureau à distance.

![Figure 80 : Règles réactivées](captures/e2-panne2-02b-correction.png)
*Figure 80 : règles réactivées*

**Test final.** Le port est ouvert et le journal de Windows montre la session de `rdp_glsi` depuis `192.168.50.100`.

![Figure 81 : Port 3389 ouvert](captures/e2-panne2-02c-port-ouvert.png)
*Figure 81 : port 3389 ouvert*

![Figure 82 : Session RDP dans le journal](captures/e2-panne2-03-journal.png)
*Figure 82 : session RDP dans le journal*

### 11.7 noVNC est inaccessible

**Symptôme.** La page noVNC affiche « Échec de connexion au serveur ».

![Figure 83 : Échec de connexion dans noVNC](captures/e2-panne3-01a-page.png)
*Figure 83 : échec de connexion dans noVNC*

**Vérifications.** Le nom est résolu et TigerVNC écoute sur le port 5902, mais rien n'écoute sur le port 6080.

**Cause.** `websockify` est arrêté.

**Correction.** Nous avons relancé `websockify`, qui écoute de nouveau sur le port 6080.

![Figure 84 : websockify relancé](captures/e2-panne3-02-correction.png)
*Figure 84 : websockify relancé*

**Test final.** Le bureau s'affiche avec `http://srv-glsi.glsi.local:6080/vnc.html`.

![Figure 85 : Bureau affiché dans le navigateur](captures/e2-panne3-03-test.png)
*Figure 85 : bureau affiché dans le navigateur*

### 11.8 Le montage persistant échoue au démarrage

**Symptôme.** Après un redémarrage, le partage n'est pas monté et `mnt-projets.mount` est en échec. Le système a quand même démarré grâce à `nofail`.

![Figure 86 : Montage en échec au démarrage](captures/e2-panne4-01-symptome.png)
*Figure 86 : montage en échec au démarrage*

**Vérifications.** Le nom est résolu. Le journal indique que le fichier d'identifiants ne peut pas être ouvert.

**Cause.** Le fichier `/root/.smbcredentials` n'existe plus sous ce nom.

**Correction.** Nous avons remis le fichier sous son bon nom, avec les droits `600`, puis redémarré.

![Figure 87 : Message du journal et correction](captures/e2-panne4-02-cause-correction.png)
*Figure 87 : message du journal et correction*

**Test final.** Le partage est monté automatiquement et le fichier est lisible.

![Figure 88 : Partage monté au démarrage](captures/e2-panne4-03-test.png)
*Figure 88 : partage monté au démarrage*

## 12. Conclusion, limites et recommandations

L'infrastructure fonctionne de bout en bout. Les clients reçoivent leur adresse et leur DNS de Kea, trouvent les services par leur nom grâce à BIND9, administrent les machines à distance et partagent des fichiers selon les droits de leur groupe. Le DNS est au centre : si un nom change d'adresse, il suffit de modifier la zone, sans toucher aux clients.

**Limites**

- Un seul serveur porte tous les services. S'il tombe, tout s'arrête.
- TigerVNC et noVNC sont démarrés à la main et ne reviennent pas après un redémarrage.
- noVNC n'est pas chiffré.
- Les comptes de test ont le même mot de passe provisoire.
- Sur la maquette d'Aminata, le pare-feu du serveur est inactif.

**Recommandations**

- Ajouter un deuxième serveur DNS et DHCP.
- Passer noVNC en HTTPS et le démarrer automatiquement.
- Utiliser des clés SSH à la place des mots de passe.
- Activer le pare-feu sur tous les serveurs, avec seulement les ports utiles.
- Donner un mot de passe personnel à chaque utilisateur et retirer les anciens comptes de TP.
- Installer les mises à jour de sécurité.
- Sauvegarder régulièrement `/srv/partages` et les fichiers de configuration.
- Revoir les groupes à chaque arrivée et à chaque départ.
