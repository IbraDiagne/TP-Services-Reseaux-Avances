# Projet SMARTTECH, partie d'Ibra : DHCP, DNS et Samba

**El Hadji Ibra Diagne**, Licence 3 GLSI, ESP / UCAD, 2026-2027
Module : Services Réseaux Avancés (Dr Keba Gueye)

Cette partie sera assemblée avec celle de ma binôme dans le rapport commun.

## 1. Réseau et adressage

### 1.1 État des lieux

Avant toute modification, j'ai relevé les cartes réseau, les routes, l'état des services et les ports ouverts :

```bash
ip -br a
ip route
systemctl is-active kea-dhcp4-server named ssh smbd
sudo ss -tulnp | grep -E 'kea|named|sshd|smbd'
```

![Adresses, routes et état des services](captures/e1-01-etat-des-lieux-reseau.png)

![Ports en écoute](captures/e1-02-etat-des-lieux-ports.png)

Le DNS, SSH et Samba étaient actifs. Kea était en échec. Une adresse d'un ancien TP, `192.168.50.254`, était encore sur la carte Internet, alors que ce réseau est celui du projet. J'ai pris un instantané de la VM avant de commencer.

### 1.2 Réseau isolé

J'ai créé dans VirtualBox un réseau privé hôte en `192.168.50.0/24`, avec le serveur DHCP de VirtualBox désactivé. Seuls mon Windows et mes VM y sont reliés, donc notre DHCP ne peut pas perturber le réseau de la maison.

![Réseau privé hôte du projet](captures/e1-03-reseau-prive-hote.png)

Le serveur a deux cartes : la carte 1 (`enp0s3`), en pont, pour Internet, et la carte 2 (`enp0s8`), sur le réseau du projet.

![Carte 2 du serveur sur le réseau du projet](captures/e1-05-carte2-prive-hote.png)

Les adresses utilisées :

- `srv-glsi` : `192.168.50.10`, fixe ;
- `pc-direction` (mon Windows) : `192.168.50.20`, réservée par Kea ;
- les autres postes : de `192.168.50.100` à `192.168.50.200`, par Kea.

### 1.3 Adresse fixe du serveur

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

J'ai retiré l'ancienne adresse, appliqué la configuration avec `netplan apply` et nommé la machine `srv-glsi`.

![Le serveur a son nom et son adresse fixe](captures/e1-07-adresse-fixe-serveur.png)

## 2. Mission 2 : DHCP avec Kea

### 2.1 Configuration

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

### 2.2 Vérification et démarrage

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
sudo ss -ulnp | grep kea
```

![Test de la syntaxe et démarrage de Kea](captures/e1-10-kea-test-demarrage.png)

![Kea écoute sur 192.168.50.10, port 67](captures/e1-12-kea-port67.png)

### 2.3 Preuves côté client

Debian a reçu l'adresse `192.168.50.100`, le DNS interne et le domaine :

![Adresse et DNS reçus par Debian](captures/e1-14-client-debian-dhcp.png)

Le bail est enregistré sur le serveur avec la même adresse et la MAC de Debian :

![Le bail dans le fichier de Kea](captures/e1-13-bail-kea.png)

Une nouvelle demande avec `dhclient -v` montre les quatre messages Discover, Offer, Request et Ack. Debian garde la même adresse et annonce le prochain renouvellement automatique dans 1587 secondes.

![Échange DORA complet](captures/e1-15-dora-debian.png)

Windows reçoit bien son adresse réservée `192.168.50.20` du serveur `192.168.50.10`, avec la même adresse MAC que dans la configuration de Kea :

![Adresse réservée reçue par Windows](captures/e1-42-reservation-windows.png)

### 2.4 Réponses aux questions

**Quelle est la différence entre une adresse statique et une adresse dynamique ?**
L'adresse statique est mise à la main et ne change pas : elle convient à un serveur, que les clients doivent toujours trouver au même endroit. L'adresse dynamique est prêtée par le DHCP pour une durée limitée : elle convient aux postes des employés.

**Pourquoi le serveur DNS interne doit-il être distribué par DHCP ?**
Lui seul connaît les noms de `glsi.local`. Un DNS d'Internet ne pourrait pas les résoudre. En passant par le DHCP, tous les postes le reçoivent sans réglage manuel.

**Quels risques présente un serveur DHCP non autorisé ?**
Il peut distribuer de mauvaises adresses, et les postes perdent l'accès au réseau. Il peut aussi annoncer un faux DNS ou une fausse passerelle, pour envoyer les utilisateurs vers de faux serveurs ou espionner leur trafic.

## 3. Mission 3 : DNS avec BIND9

### 3.1 Configuration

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

### 3.2 Zone directe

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

### 3.3 Zone inverse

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

### 3.4 Vérification et preuves

```bash
sudo named-checkconf
sudo named-checkzone glsi.local /etc/bind/zones/db.glsi.local
sudo named-checkzone 50.168.192.in-addr.arpa /etc/bind/zones/db.192.168.50
sudo systemctl restart named
```

![Les deux zones sont valides et le serveur répond](captures/e1-17-dns-zones-ok.png)

Depuis le client Linux :

![Résolution directe et inverse depuis Debian](captures/e1-18-dns-client-debian.png)

![Accès au serveur par son nom depuis Debian](captures/e1-19-ping-nom-debian.png)

Depuis le client Windows :

![Résolution directe, inverse et ping par nom depuis Windows](captures/e1-21-dns-client-windows.png)

Tous les noms du tableau ont ensuite été testés depuis les deux clients. Ils donnent la bonne adresse.

![Tous les noms résolus depuis Debian](captures/e1-40-tous-les-noms-debian.png)

![Tous les noms résolus depuis Windows](captures/e1-41-tous-les-noms-windows.png)

## 4. Mission 5 : utilisateurs, groupes et partages Samba

### 4.1 Comptes et groupes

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

![Comptes Samba, groupes et mot de passe à changer](captures/e1-22-comptes-groupes.png)

### 4.2 Dossiers et permissions Linux

| Répertoire | Propriétaire | Groupe | Permissions |
| --- | --- | --- | --- |
| `/srv/partages/Direction` | root | Direction | `2770` |
| `/srv/partages/Projets` | root | Developpeurs | `2770` et ACL : Direction en lecture |
| `/srv/partages/Comptabilite` | root | Comptabilite | `2770` |
| `/srv/partages/Administratif` | root | Administration | `2770` et ACL : Direction en lecture |
| `/srv/partages/Commun` | root | Collaborateurs | `2770` |

Avec `2770`, le propriétaire et le groupe ont tous les droits et les autres n'en ont aucun. Le `2` (setgid) donne aux nouveaux fichiers le groupe du dossier. Un dossier n'a qu'un seul groupe : pour ajouter la Direction en lecture, j'ai utilisé une ACL.

```bash
sudo setfacl -m g:Direction:rx,d:g:Direction:rx Projets Administratif
```

![Permissions des dossiers et ACL de Projets](captures/e1-23-dossiers-droits-acl.png)

### 4.3 Configuration de Samba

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

![testparm, partie globale](captures/e1-24-testparm-global.png)

![testparm, les cinq partages](captures/e1-25-testparm-partages.png)

### 4.4 Permissions Linux et restrictions Samba

Un accès passe par deux contrôles. Samba vérifie d'abord si l'utilisateur peut entrer dans le partage et y écrire. Linux vérifie ensuite les droits du dossier et des fichiers. Il faut être autorisé par les deux, et le plus restrictif gagne.

Par exemple, `dev01` accède à Projets, mais il est refusé à la Comptabilité :

![dev01 autorisé sur Projets et refusé sur Comptabilite](captures/e1-26-dev01-autorise-refuse.png)

## 5. Mission 6 : matrice de contrôle des accès

J'ai testé cinq comptes sur les cinq partages depuis Debian, avec le nom `fichiers.glsi.local`. Pour chaque cas, un script tente de lister le partage, puis d'y déposer un fichier.

| Compte | Direction | Projets | Comptabilite | Administratif | Commun |
| --- | --- | --- | --- | --- | --- |
| dir01 | lecture et écriture | lecture seule | refusé | lecture seule | lecture et écriture |
| dev01 | refusé | lecture et écriture | refusé | refusé | lecture et écriture |
| compta01 | refusé | refusé | lecture et écriture | refusé | lecture et écriture |
| admin01 | refusé | refusé | refusé | lecture et écriture | lecture et écriture |
| support01 | refusé | refusé | refusé | refusé | lecture et écriture |

![Résultat des tests de la matrice](captures/e1-27-matrice-acces.png)

Nos choix pour les cases « selon politique » :

- **Direction** : lecture seule sur Projets et Administratif. Elle suit le travail sans risquer de modifier les documents.
- **Support** : accès au dossier Commun seulement. Dépanner un poste ne demande pas de lire les documents des autres services.

## 6. Mission 8 : fiches d'incidents

### 6.1 Le client ne reçoit pas d'adresse DHCP

**Symptôme.** Debian envoie des messages Discover, mais personne ne répond. La carte `enp0s3` n'a pas d'adresse IPv4.

![Discover sans réponse et pas d'adresse](captures/e1-28-panne1-symptome.png)

**Vérifications.** Sur le serveur, j'ai regardé l'état du service et le port UDP 67 :

```bash
systemctl status kea-dhcp4-server --no-pager
sudo ss -ulnp | grep :67
```

**Cause.** Le service Kea est arrêté (`inactive`) et rien n'écoute sur le port 67.

**Correction.** `sudo systemctl start kea-dhcp4-server`

![Kea arrêté, puis relancé](captures/e1-29-panne1-cause-correction.png)

**Test final.** Debian reçoit de nouveau `192.168.50.100` et joint le serveur par son nom.

![Bail reçu et ping par nom](captures/e1-30-panne1-validation.png)

### 6.2 Le nom ne se résout pas, mais l'adresse IP répond

**Symptôme.** Le ping vers `192.168.50.10` marche, mais `projets.glsi.local` donne `NXDOMAIN`.

![L'adresse répond, mais pas le nom](captures/e1-32-panne2-symptome.png)

**Vérifications.** `NXDOMAIN` veut dire que le serveur DNS a répondu et que le nom n'existe pas. Le réseau et BIND9 fonctionnent, donc j'ai cherché dans le fichier de zone :

```bash
grep projets /etc/bind/zones/db.glsi.local
```

**Cause.** La ligne de `projets` commence par `;`. C'est un commentaire, donc BIND9 l'ignore.

**Correction.** J'ai retiré le `;`, augmenté le numéro de série, vérifié la zone avec `named-checkzone` et redémarré `named`.

![Ligne en commentaire, puis zone corrigée](captures/e1-31-panne2-cause-correction.png)

**Test final.** Le nom donne de nouveau `192.168.50.10`.

![Le nom est résolu](captures/e1-33-panne2-validation.png)

### 6.3 Le partage est visible, mais l'accès est refusé

**Symptôme.** `dev01` voit le partage Projets dans la liste, mais ne peut pas l'ouvrir.

![Le partage est visible](captures/e1-35-panne3-partage-visible.png)

![Accès refusé à dev01](captures/e1-36-panne3-refus.png)

**Vérifications.** Le mot de passe est accepté, puisque la liste s'affiche. J'ai donc comparé les groupes de `dev01` et la règle du partage :

```bash
id dev01
sudo grep -A5 'Projets\]' /etc/samba/smb.conf
```

**Cause.** Le partage est réservé à `@Developpeurs` et `@Direction`, et `dev01` n'est plus dans le groupe Developpeurs.

**Correction.** `sudo gpasswd -a dev01 Developpeurs`

![Groupes de dev01, règle du partage et correction](captures/e1-34-panne3-cause-correction.png)

**Test final.** `dev01` ouvre de nouveau le partage par son nom.

![dev01 accède à Projets](captures/e1-37-panne3-validation.png)

### 6.4 Le montage CIFS répond « Permission denied »

**Symptôme.** Sur Debian, le montage du partage Projets échoue avec `mount error(13): Permission denied`. Pour provoquer la panne, j'ai utilisé un faux mot de passe.

**Vérifications.** Le nom est résolu et le serveur répond. J'ai lu les messages du noyau :

```bash
sudo dmesg | tail -3
```

**Cause.** Le message `STATUS_LOGON_FAILURE` montre que le serveur refuse l'identifiant ou le mot de passe.

![Montage refusé et message LOGON_FAILURE](captures/e1-38-panne4-symptome-cause.png)

**Correction.** J'ai relancé le montage sans écrire le mot de passe dans la commande, puis j'ai tapé le bon :

```bash
sudo mount -t cifs //projets.glsi.local/Projets /mnt/projets -o username=dev01
```

**Test final.** Le partage est monté par son nom, en SMB 3.1.1, et les fichiers sont visibles.

![Partage monté et fichiers visibles](captures/e1-39-panne4-validation.png)

## 7. Limites et recommandations

- Le même serveur porte tous les services. S'il tombe, tout s'arrête. Un deuxième serveur DNS et DHCP serait utile.
- Les mots de passe provisoires doivent être remplacés par des mots de passe personnels, aussi pour les comptes Samba.
- Il faudrait sauvegarder régulièrement `/srv/partages` et les fichiers de configuration.
- Les groupes doivent être revus à chaque arrivée et à chaque départ d'un employé.
