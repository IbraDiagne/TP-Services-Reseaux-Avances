# TP 2 - Bureau à distance : RDP, VNC et noVNC

**Elhadji Ibra Diagne**, L3 GLSI, DGI / ESP / UCAD, 2026-2027
Module : Services Réseaux Avancés (Dr Keba Gueye)

## Sommaire

1. [Objectif et environnement](#1-objectif-et-environnement)
2. [Le principe du tunnel SSH](#2-le-principe-du-tunnel-ssh)
3. [Partie RDP](#3-partie-rdp)
4. [Partie VNC avec TigerVNC](#4-partie-vnc-avec-tigervnc)
5. [Partie noVNC](#5-partie-novnc)
6. [Questions de réflexion](#6-questions-de-réflexion)
7. [Comparatif RDP / VNC / noVNC](#7-comparatif-rdp--vnc--novnc)
8. [Conclusion](#8-conclusion)

---

## 1. Objectif et environnement

Le bureau à distance permet d'utiliser l'écran, le clavier et la souris d'un ordinateur depuis un autre ordinateur. Ce TP met en place trois solutions :

- **RDP** (Remote Desktop Protocol), le protocole de Microsoft, avec Windows comme serveur et des clients Windows et Linux ;
- **VNC** (Virtual Network Computing), protocole ouvert, avec TigerVNC sur Ubuntu ;
- **noVNC**, un client VNC qui fonctionne dans un simple navigateur web.

Pour ce TP j'ai utilisé trois machines :

- mon PC portable Windows 11 Professionnel 23H2 (`DESKTOP-K6HFKA2`). Il sert de serveur RDP et de client pour SSH, VNC et le navigateur. Son adresse est 192.168.1.51 en Wi-Fi (192.168.1.40 en Ethernet, mais sur un autre réseau) ;
- une VM Ubuntu 24.04 (`ibra-Diagne`) dans VirtualBox, en accès par pont. Elle fait serveur SSH, xrdp, TigerVNC et noVNC, et client Remmina. Son adresse DHCP est passée de 192.168.1.78 à 192.168.1.37 pendant le TP ;
- une VM Debian 13, affichée par le serveur VRDE de VirtualBox, qu'on joint par l'adresse de l'hôte : 192.168.1.51:5000.

Conseil : on garde deux fenêtres bien séparées, une sur Ubuntu pour configurer les serveurs, une PowerShell sur Windows pour les clients et les tunnels. Beaucoup de nos erreurs venaient d'une commande tapée sur la mauvaise machine.

## 2. Le principe du tunnel SSH

```
ssh -L port_local:127.0.0.1:port_distant utilisateur@serveur
```

Cette commande ouvre une connexion SSH chiffrée et crée une **redirection de port locale**. Tout ce qui arrive sur `port_local` du client est transporté dans la connexion chiffrée, puis livré sur `port_distant` de la machine serveur. Le client de bureau à distance se connecte donc à `localhost`, c'est-à-dire à l'entrée du tunnel.

> À retenir : le tunnel se lance **toujours depuis le poste client** (PowerShell Windows, prompt `PS C:\Users\...`), jamais depuis la machine serveur.

---

## 3. Partie RDP

RDP est le protocole de bureau à distance de Microsoft. Il utilise le port **3389 en TCP** (et en UDP pour fluidifier l'affichage). Il ouvre une vraie session utilisateur et transporte aussi le presse-papiers, le son, les imprimantes et les lecteurs.

### 3.1 Windows comme serveur RDP

#### Étape 1 : vérifier l'édition de Windows

Paramètres > Système > Informations système > Spécifications de Windows.

L'édition est **Windows 11 Professionnel**. Seules les éditions Pro, Entreprise et Éducation peuvent **recevoir** une connexion RDP ; l'édition Famille peut seulement se connecter à d'autres machines.

![Édition de Windows](captures/rdp-04-edition-windows.png)

#### Étape 2 : activer le Bureau à distance

Paramètres > Système > Bureau à distance > interrupteur sur **Activé**, puis **Confirmer**.

![Confirmation de l'activation](captures/rdp-01-confirmation-activation.png)

![Bureau à distance activé](captures/rdp-02-bureau-distance-active.png)

Le nom du PC, **DESKTOP-K6HFKA2**, peut être utilisé à la place de l'adresse IP pour se connecter.

#### Étape 3 : vérifier l'authentification au niveau du réseau (NLA)

En dépliant la flèche à côté de « Activé », on vérifie que la case « Exiger que les appareils utilisent l'authentification au niveau du réseau » est cochée. On voit aussi le port d'écoute : **3389**.

![NLA et port 3389](captures/rdp-05-nla-port.png)

Sans NLA, Windows affiche l'écran de connexion graphique avant de savoir qui se connecte : n'importe qui peut faire travailler le serveur, et des failles comme **BlueKeep** en profitent. Avec NLA, le client prouve d'abord son identité, et la session graphique n'est ouverte qu'ensuite.

#### Étape 4 : relever l'adresse IP

```powershell
ipconfig
```

![ipconfig](captures/rdp-06-ipconfig.png)

Le PC a deux cartes actives : **Ethernet 192.168.1.40** et **Wi-Fi 192.168.1.51**, toutes deux avec le masque 255.255.255.0 (/24). La VM Ubuntu (192.168.1.78) est dans le même réseau 192.168.1.0/24 : les machines se joignent directement, sans routeur. On utilise **192.168.1.40** comme adresse du serveur RDP.

#### Étape 5 : autoriser les utilisateurs

Par défaut, seuls les administrateurs peuvent se connecter. Dans « Utilisateurs du Bureau à distance », on clique sur **Ajouter**, on tape le nom du compte, puis **Vérifier les noms** et **OK**. Le message « … a déjà un accès » s'affiche pour un administrateur.

![Utilisateurs autorisés](captures/cap07.png)

![Ajout d'un utilisateur](captures/cap08.png)

#### Étape 6 : vérifier le pare-feu

`wf.msc` > Règles de trafic entrant : les règles **Bureau à distance - Mode utilisateur (TCP-Entrant)** et **(UDP-Entrant)** doivent être activées.

![Règles du pare-feu](captures/rdp-07-pare-feu.png)

Les règles **Bureau à distance - Mode utilisateur (TCP-Entrant)** et **(UDP-Entrant)** sont activées (coche verte, « Oui », action Autoriser, profil Tout). Elles ouvrent le port 3389 en TCP (la session) et en UDP (affichage plus fluide). Les règles **TCP-WS / TCP-WSS** (variantes WebSocket, utilisées avec une passerelle web) restent désactivées : elles ne sont pas nécessaires ici.

#### Étape 7 : vérifier que le serveur écoute

```powershell
netstat -an | findstr 3389
```

![netstat 3389](captures/rdp-08-netstat.png)

`0.0.0.0:3389 LISTENING` signifie que Windows attend des connexions RDP en TCP sur **toutes** ses cartes réseau IPv4 ; `[::]:3389` est l'équivalent en IPv6. Les lignes **UDP** sur 3389 correspondent au transport UDP de RDP (affichage plus fluide). À comparer avec le serveur VNC, qui n'écoute que sur 127.0.0.1.

### 3.2 Connexion depuis un client Windows (mstsc)

Le client RDP intégré à Windows se lance avec **Win + R > `mstsc`**. Dans le champ **Ordinateur**, on indique l'adresse IP ou le nom du serveur, éventuellement suivi du port (`127.0.0.1:13389` pour le tunnel SSH de la section 3.5). Le bouton **Afficher les options** donne accès aux réglages de la connexion.

![mstsc : Général](captures/mstsc-01-general.png)

**Affichage** : taille du bureau distant (jusqu'au plein écran, éventuellement sur tous les moniteurs) et profondeur de couleur (ici 32 bits, qualité optimale). Plus la profondeur est élevée, plus la bande passante consommée est importante.

![mstsc : Affichage](captures/mstsc-02-affichage.png)

**Ressources locales** : son de l'ordinateur distant, combinaisons de touches Windows (Alt+Tab envoyé au poste distant ou local) et **redirection des périphériques locaux** : imprimantes, presse-papiers et, via « Autres… », lecteurs, ports et périphériques. C'est ce qui permet de **transférer des fichiers** dans la session. C'est une différence importante avec VNC, qui ne transmet que l'image, le clavier et la souris.

![mstsc : Ressources locales](captures/mstsc-03-ressources-locales.png)

**Expérience** : qualité de la connexion (détection automatique, ou choix LAN / haut débit / modem…). Selon la bande passante, RDP désactive l'arrière-plan, le lissage des polices, les animations, etc. La mise en cache des bitmaps et la reconnexion automatique améliorent les performances et la stabilité.

![mstsc : Expérience](captures/mstsc-04-experience.png)

### 3.3 Connexion depuis un client Linux (Remmina)

Ici, **Windows est le serveur** et la VM **Ubuntu est le client**. Remmina est un client de bureau à distance pour Linux ; le paquet `remmina-plugin-rdp` lui ajoute le protocole RDP (il s'appuie sur FreeRDP).

#### Étape 1 : installer Remmina

```bash
sudo apt install remmina remmina-plugin-rdp -y
```

Remmina était déjà installé par défaut sur Ubuntu 24.04 (version 1.4.43).

> **Problème rencontré : « Impossible de trouver le paquet remina »**
> Cause : faute de frappe (un seul « m »). Solution : `remmina`, avec deux « m ».

#### Étape 2 : ouvrir une session graphique sur la VM

L'écran de la VM ne s'affichait pas. On a donc réutilisé le bureau XFCE de la partie VNC (voir section 4) : serveur `vncserver :2`, tunnel `ssh -L 5902:127.0.0.1:5902 ibra@192.168.1.37` lancé **depuis Windows**, puis TigerVNC Viewer sur `localhost:5902`.

![Bureau XFCE via VNC](captures/rdp-09-xfce-via-vnc.png)

> **Problème rencontré : « REMOTE HOST IDENTIFICATION HAS CHANGED! »**
> Cause : la VM avait reçu une nouvelle adresse par DHCP (192.168.1.37 au lieu de .78). Le fichier `known_hosts` de Windows contenait déjà, pour 192.168.1.37, la clé d'une **autre** machine : SSH a bloqué la connexion, comme il le ferait face à une attaque de l'homme du milieu (MITM).
> Solution : vérifier l'empreinte **sur le vrai serveur** (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` : `SHA256:+qeWsGps0Yh…`, identique à celle annoncée), puis supprimer l'ancienne entrée sur Windows avec `ssh-keygen -R 192.168.1.37` et se reconnecter.

![Alerte SSH](captures/pb-ssh-host-key-changed.png)

![Empreinte vérifiée sur le serveur](captures/pb-ssh-empreinte-serveur.png)

![Suppression de l'ancienne clé](captures/pb-ssh-keygen-R.png)

> **Problème rencontré : « bind [127.0.0.1]:5902: Address already in use »**
> Cause : le tunnel avait été tapé dans la session SSH, donc **sur Ubuntu** (prompt `ibra@ibra-Diagne:~$`), et non sur Windows. Solution : `exit`, puis lancer le tunnel dans un PowerShell Windows (prompt `PS C:\>`).

#### Étape 3 : lancer Remmina

> **Problème rencontré : Remmina ne s'affiche pas (`Gdk-CRITICAL … GDK_IS_DISPLAY (display) failed`)**
> Cause : Remmina ne trouvait pas l'écran X sur lequel s'afficher.
> Solution : lui indiquer explicitement l'écran VNC et le moteur X11 :
> ```bash
> DISPLAY=:2 GDK_BACKEND=x11 remmina
> ```

![Erreur GDK](captures/pb-remmina-gdk-display.png)

![Remmina ouvert](captures/rdp-11-remmina-ouvert.png)

#### Étape 4 : créer le profil de connexion

Bouton **+**, protocole **RDP**, serveur, nom d'utilisateur et mot de passe. L'onglet **Tunnel SSH** montre que Remmina peut aussi faire passer RDP dans un tunnel SSH automatiquement.

![Profil Remmina](captures/rdp-12-remmina-profil.png)

> **Problème rencontré : « Failed to connect to the RDP server 192.168.1.40 »**
> Cause : le PC a deux cartes sur **deux réseaux différents** qui utilisent la même plage d'adresses : Ethernet 192.168.1.40 (passerelle .254) et Wi-Fi 192.168.1.51 (passerelle .1). La VM est sur le réseau Wi-Fi (la connexion SSH venait de 192.168.1.51) et ne peut pas joindre la carte Ethernet.
> Vérification depuis Ubuntu :
> ```bash
> nc -zv 192.168.1.51 3389
> # Connection to 192.168.1.51 3389 port [tcp/ms-wbt-server] succeeded!
> ```
> Solution : utiliser **192.168.1.51**. Leçon : une même plage d'adresses ne suffit pas, il faut être sur le même réseau physique ; la passerelle par défaut est un bon indice.

![Échec vers .40](captures/pb-remmina-failed-40.png)

#### Étape 5 : accepter le certificat

![Certificat RDP](captures/rdp-13-remmina-certificat.png)

Sujet = Émetteur = `DESKTOP-K6HFKA2` : c'est un certificat **auto-signé**, créé par Windows lui-même. Il sert au chiffrement **TLS** de la session RDP. Remmina ne peut pas le valider auprès d'une autorité de certification : c'est à l'utilisateur de vérifier l'empreinte et de l'accepter, comme pour la clé d'un serveur SSH.

#### Étape 6 : authentification

> **Problème rencontré : `ERRCONNECT_LOGON_FAILURE` avec le compte Microsoft**
> Cause : Windows refuse l'authentification RDP du compte Microsoft (cas fréquent quand on ne s'est connecté au PC qu'avec le PIN Windows Hello : le mot de passe du compte n'est pas connu localement).
> Solution : créer un **compte local dédié** au RDP, membre du seul groupe « Utilisateurs du Bureau à distance » (PowerShell administrateur) :
> ```powershell
> net user rdpuser Rdp2026! /add
> Add-LocalGroupMember -SID S-1-5-32-555 -Member rdpuser
> ```
> `S-1-5-32-555` est l'identifiant fixe du groupe « Utilisateurs du Bureau à distance », quelle que soit la langue de Windows. C'est aussi une bonne pratique : **principe du moindre privilège** (compte non administrateur, qui n'a que le droit RDP).

![Échec d'authentification](captures/pb-remmina-logon-failure.png)

![Création de rdpuser](captures/rdp-14-compte-rdpuser.png)

#### Étape 7 : ouverture de la session

![Une seule session à la fois](captures/rdp-17-session-unique-maximise.png)

L'authentification de `rdpuser` est acceptée (NLA validée). Windows affiche alors : « Un autre utilisateur est actuellement connecté. Si vous continuez, il sera déconnecté ». Une édition **client** de Windows (10/11 Pro) n'accepte **qu'une seule session interactive à la fois** ; pour plusieurs sessions simultanées, il faut **Windows Server** avec les services Bureau à distance (RDS).

![Journal de fin de session](captures/rdp-18-fin-session-log.png)

Le journal de Remmina confirme l'ouverture de la session : à 22:45:09, FreeRDP charge les canaux virtuels `rdpgfx` (affichage graphique) et `ainput` (clavier/souris). À 22:46:11, `ERRINFO_RPC_INITIATED_DISCONNECT_BY_USER` : la session de `rdpuser` est fermée lorsque l'utilisateur principal se reconnecte sur le PC, ce qui illustre à nouveau la règle de la session unique.



### 3.4 Serveur RDP intégré à VirtualBox (VRDE)

VirtualBox embarque son propre serveur RDP, appelé **VRDE** (VirtualBox Remote Desktop Extension, protocole VRDP). Il permet d'afficher l'écran d'une VM à distance **même si l'OS invité n'a aucun serveur RDP installé** : c'est l'**hôte** (Windows) qui fait serveur, pas l'invité.

**Étape 1 : vérifier le pack d'extension.** La liste des extensions était vide. Le VRDE n'existe qu'avec l'*Oracle VirtualBox Extension Pack*.

![Extensions vides](captures/vbox-01-extensions-vide.png)

**Étape 2 : relever la version exacte de VirtualBox** (Aide > À propos) : **7.1.6**. Le pack doit avoir exactement la même version, sinon il est refusé.

![Version VirtualBox](captures/vbox-02-version.png)

**Étape 3 : installer le pack** `Oracle_VirtualBox_Extension_Pack-7.1.6.vbox-extpack` (Fichier > Outils > Gestionnaire d'extensions > Installer).

![Installation extension pack](captures/vbox-03-installation-extpack.png)
![Extension pack installé](captures/vbox-04-extpack-installe.png)

**Étape 4 : activer le serveur sur la VM Debian13** (Configuration > Affichage > Bureau à distance) :

Les réglages choisis :

- serveur activé, pour que le VRDE démarre en même temps que la VM ;
- port 5000, parce que le 3389 est déjà utilisé par le serveur RDP de Windows (partie 3.1) ;
- authentification « Aucune » (Null), ce qui suffit en labo. « Externe » utiliserait les comptes de l'hôte et « Invité » ceux de la VM ;
- chiffrement TLS, pour que le flux RDP ne passe pas en clair.

![Configuration VRDE](captures/vbox-05-vrde-config.png)

Équivalent en ligne de commande :

```powershell
VBoxManage modifyvm "Debian13" --vrde on --vrdeport 5000 --vrdeauthtype null
VBoxManage startvm "Debian13" --type headless
```

**Étape 5 : démarrer la VM en mode sans interface** (*headless*, Démarrer > Démarrage sans interface) : la VM tourne sans fenêtre, on la voit uniquement par RDP.

**Étape 6 : se connecter avec mstsc** à l'**IP de l'hôte** et au port VRDE : `192.168.1.51:5000`. L'écran de connexion de Debian s'affiche.

![mstsc vers la VM Debian via VRDE](captures/vbox-06-mstsc-debian.png)

> **Remarque :** on se connecte à l'IP de Windows (l'hôte) et non à une IP de la VM, car c'est le processus VirtualBox de l'hôte qui écoute sur le port 5000. Avec l'authentification « Aucune », n'importe qui sur le réseau peut voir l'écran de la VM : en production, il faut choisir *Externe* et garder TLS.

### 3.5 Bonus : Ubuntu comme serveur RDP avec xrdp, à travers un tunnel SSH

Ubuntu n'a pas de serveur RDP : on installe **xrdp**, un serveur RDP libre.

```bash
sudo apt install xrdp
sudo nano /etc/xrdp/xrdp.ini      # configuration principale (port, sécurité, sessions)
sudo systemctl restart xrdp
sudo systemctl status xrdp
```

`active (running)` indique que le service tourne, `enabled` qu'il démarrera avec la machine, et le journal montre `listening to port 3389`.

![Installation de xrdp](captures/cap01.png)

![Service xrdp actif](captures/cap02.png)

On relève l'adresse de la VM avec `ip a` : la carte `enp0s3` (accès par pont) a l'adresse 192.168.1.78. Les adresses 10.0.2.15 (NAT VirtualBox) et 127.0.0.1 (boucle locale) ne sont pas joignables depuis Windows.

![Adresses IP de la VM](captures/cap03.png)

> **Problème rencontré : « Connection timed out »**
> Cause : l'adresse utilisée n'était plus la bonne ; en accès par pont, la box attribue l'adresse par DHCP et elle peut changer.
> Solution : vérifier l'adresse avec `ip a` avant de se connecter.

Depuis Windows, on crée le tunnel :

```powershell
ssh -L 13389:127.0.0.1:3389 ibra@192.168.1.78
```

On utilise le port local **13389** et non 3389, car le port 3389 de Windows est déjà pris par son propre serveur RDP. À la première connexion, SSH affiche l'empreinte (fingerprint) de la clé du serveur ; on l'accepte et elle est enregistrée dans `known_hosts`.

![Tunnel SSH vers xrdp](captures/cap04.png)

Dans « Connexion Bureau à distance » (`mstsc`), on se connecte à `127.0.0.1:13389` avec le compte Ubuntu.

![mstsc connecté au tunnel](captures/cap05.png)

---

## 4. Partie VNC avec TigerVNC

VNC repose sur le protocole **RFB** (Remote Framebuffer) : le serveur envoie des images de l'écran (seulement les blocs modifiés), le client renvoie les clics et les touches. Chaque écran VNC a un numéro : **port = 5900 + numéro** (`:1` → 5901, `:2` → 5902). Nous utilisons l'écran **:2**, donc le port **5902** (l'énoncé utilise `:1` / 5901, le principe est identique).

### Étape 1 : installer le serveur TigerVNC

```bash
sudo apt install tigervnc-standalone-server tigervnc-common -y
```

`tigervnc-standalone-server` crée un écran virtuel indépendant de l'écran physique.

> **Problème rencontré : « Impossible de trouver le paquet tigervmc-standalone-server »**
> Cause : faute de frappe (« vmc » au lieu de « vnc »). Solution : retaper le nom correct.

![Faute de frappe](captures/cap09.png)

![Installation de TigerVNC](captures/cap10.png)

![Version de TigerVNC](captures/cap11.png)

### Étape 2 : installer un bureau léger (XFCE)

```bash
sudo apt update
sudo apt install -y xfce4 xfce4-goodies dbus-x11
```

GNOME fonctionne mal dans une session VNC ; XFCE est plus léger. `dbus-x11` permet aux programmes du bureau de communiquer entre eux.

> **Problème rencontré : « Could not get lock /var/lib/dpkg/lock-frontend »**
> Cause : un deuxième `apt` lancé pendant que le premier tournait. Solution : attendre le retour du prompt.

![Verrou apt](captures/cap12.png)

> **Problème rencontré : « 404 Not Found » sur mesa-va-drivers**
> Cause : liste des paquets périmée. Solution : `sudo apt update`, puis relancer l'installation.

![Erreur 404](captures/cap13.png)

Pendant l'installation, on garde **gdm3** comme gestionnaire d'affichage.

![Choix du gestionnaire d'affichage](captures/cap14.png)

![XFCE installé](captures/cap15.png)

### Étape 3 : configurer le serveur VNC

```bash
mkdir -p ~/.vnc
nano ~/.vnc/config
vncpasswd
```

Dans `~/.vnc/config`, **`localhost=yes`** est le réglage le plus important : le serveur n'accepte que les connexions venant de la machine elle-même, ce qui oblige à passer par le tunnel SSH. `geometry` fixe la résolution et `depth=24` le nombre de bits par couleur.

![Fichier ~/.vnc/config](captures/cap16.png)

`vncpasswd` définit le mot de passe VNC (seuls les 8 premiers caractères comptent) et propose un mot de passe « view-only » pour regarder sans agir.

![vncpasswd](captures/cap17.png)

### Étape 4 : le script de démarrage `~/.vnc/xstartup`

```sh
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
unset WAYLAND_DISPLAY
export XDG_SESSION_TYPE=x11
export GDK_BACKEND=x11
export XKL_CFG_DIR=/etc/X11/xkb
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
exec dbus-launch --exit-with-session startxfce4
```

```bash
chmod +x ~/.vnc/xstartup
```

Les `unset` effacent les variables héritées de la session GNOME. `XDG_SESSION_TYPE=x11` et `GDK_BACKEND=x11` forcent l'affichage sur l'écran X11 créé par VNC. `dbus-launch` crée le bus de communication dont XFCE a besoin.

### Étape 5 : démarrer et vérifier le serveur

```bash
vncserver :2 -localhost yes -geometry 1280x800 -xstartup ~/.vnc/xstartup
vncserver -list
ss -tlnp | grep 5902
```

![Session VNC sur l'écran 2](captures/cap18.png)

![Écoute sur 127.0.0.1 uniquement](captures/cap19.png)

`ss -tlnp` montre que `Xtigervnc` écoute **seulement sur 127.0.0.1:5902** : il n'est pas joignable directement depuis le réseau.

> **Problème rencontré : « A VNC server is already running as :2 » alors que la liste est vide**
> Cause : le port 5902 était occupé par un tunnel SSH lancé par erreur depuis Ubuntu vers elle-même.
> Solution : fermer cette session SSH (`exit`).

![Address already in use](captures/cap20.png)

### Étape 6 : tunnel SSH depuis Windows

```powershell
ssh -L 5902:127.0.0.1:5902 ibra@192.168.1.78
```

> **Problème rencontré : « l'ordinateur cible l'a expressément refusée »**
> Cause : le tunnel avait été tapé dans une session déjà connectée à Ubuntu, donc pas ouvert sur Windows.
> Solution : ouvrir un nouveau PowerShell Windows (prompt `PS C:\`) et y lancer le tunnel.

![Connexion refusée](captures/cap21.png)

### Étape 7 : connexion avec TigerVNC Viewer

On utilise `vncviewer64-1.16.2.exe` (sans installation) et on se connecte à **`localhost:5902`**.

![TigerVNC Viewer](captures/cap22.png)

L'avertissement « This connection is not secure » signifie que le chiffrement propre à VNC n'est pas activé ; ce n'est pas grave ici, car tout passe dans le tunnel SSH chiffré.

![Authentification VNC](captures/cap23.png)

> **Problème rencontré : écran noir après la connexion**
> Cause 1 : XFCE ne démarrait pas sans D-Bus. Solution : `exec dbus-launch --exit-with-session startxfce4`.
> Cause 2 : le journal `~/.vnc/ibra-Diagne:2.log` indiquait « Unable to open display … wayland-0 » : XFCE héritait des variables Wayland de GNOME. Solution : `unset WAYLAND_DISPLAY` et forcer X11, puis `vncserver -kill :2` et relancer.

![Écran noir](captures/cap24.png)

![Journal : XFCE cherche Wayland](captures/cap25.png)

### Étape 8 : vérification du passage par le tunnel

Le journal du serveur VNC montre que le client arrive depuis **127.0.0.1** : il passe donc bien par le tunnel SSH, puis s'authentifie.

![Journal du serveur VNC](captures/cap26.png)

### Résultat

![Bureau XFCE dans TigerVNC](captures/cap27.png)

Pour arrêter le serveur : `vncserver -kill :2`.

---

## 5. Partie noVNC

noVNC est un **client VNC écrit en HTML5/JavaScript** : il s'exécute dans le navigateur, sans rien installer sur le poste client. Un navigateur ne sait pas ouvrir une connexion TCP brute vers un serveur VNC ; il ne parle que HTTP et **WebSocket**. C'est le rôle de **websockify**, un proxy qui traduit WebSocket ↔ RFB/TCP.

```
Navigateur (Windows) --HTTP/WebSocket :6080--> websockify (VM) --RFB/TCP localhost:5902--> TigerVNC (écran :2)
```

Le serveur TigerVNC de la partie 4 (écran :2, `localhost=yes`) est réutilisé. Le proxy noVNC tourne sur la même machine, il peut donc joindre `localhost:5902`.

### Étape 1 : récupérer noVNC

```bash
sudo apt install git -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
ls /opt/noVNC
```

On retrouve `vnc.html` (la page du client) et le dossier `utils` (script `novnc_proxy`).

![Clonage de noVNC](captures/novnc-01-git-clone.png)

### Étape 2 : installer websockify

Le TP propose `sudo pip3 install websockify`. Sur Ubuntu 24.04, cette commande est refusée (*externally-managed-environment*, PEP 668 : le Python du système est protégé contre pip). On utilise donc le paquet de la distribution :

```bash
sudo apt install websockify -y
websockify --help | head -3
```

![websockify installé](captures/novnc-02-websockify.png)

La syntaxe `websockify [source_addr:]source_port [target_addr:target_port]` résume son rôle : écouter en WebSocket sur un port et relayer vers une cible TCP.

### Étape 3 : vérifier le serveur VNC et lancer le proxy

```bash
vncserver -list
```

![Serveur VNC sur l'écran 2, port 5902](captures/novnc-03-vncserver-list.png)

Le TP utilise l'écran :1 (port 5901). Ici, le serveur tourne sur l'écran **:2**, donc on vise **5902** :

```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```

![Proxy noVNC lancé](captures/novnc-04-proxy-lance.png)

Lecture de la sortie :
- `Using installed websockify at /usr/bin/websockify` : le script réutilise le websockify installé par apt.
- `Listen on :6080` : le serveur web + WebSocket écoute sur le port **6080**.
- `proxying from :6080 to localhost:5902` : la traduction WebSocket → VNC.
- `Warning: could not find self.pem` / `No SSL/TLS support` : aucun certificat, donc **pas de chiffrement** (http et ws://).

### Étape 4 : accès depuis le navigateur

Depuis Chrome sur Windows : `http://192.168.1.37:6080/vnc.html` (adresse tapée en entier, avec `http://`, sinon le navigateur part sur une recherche ou sur le site novnc.com).

![Page noVNC](captures/novnc-05-page-connecter.png)

Le bandeau rouge « Lancer sans HTTPS n'est pas recommandé » et la mention « Non sécurisé » confirment l'absence de TLS. Après **Connecter** et le mot de passe VNC, le bureau XFCE s'affiche dans l'onglet :

![Bureau XFCE dans le navigateur](captures/novnc-06-bureau-navigateur.png)

### Étape 5 : sécuriser avec un tunnel SSH

Comme le flux n'est pas chiffré, on le fait passer dans SSH. Dans un PowerShell **sur Windows** :

```powershell
ssh -L 6080:localhost:6080 ibra@192.168.1.37
```

`-L 6080:localhost:6080` : le port 6080 du PC Windows est transporté, chiffré dans SSH (port 22), jusqu'au port 6080 de la VM.

![Tunnel SSH ouvert](captures/novnc-07-tunnel-ssh.png)

Puis dans le navigateur : `http://localhost:6080/vnc.html`.

![noVNC via le tunnel](captures/novnc-08-navigateur-localhost.png)

L'adresse est maintenant `localhost:6080` et la mention « Non sécurisé » a disparu : le trafic sort du PC uniquement à l'intérieur de SSH. En production, il faudrait en plus fermer le port 6080 au réseau (pare-feu, ou `novnc_proxy --listen localhost:6080`) pour n'autoriser que le tunnel.

### Étape 6 : démarrage automatique (systemd) et test de redémarrage

Lancés à la main, le serveur VNC et le proxy s'arrêtent au redémarrage. On crée deux services systemd.

On arrête d'abord les processus lancés à la main (`Ctrl+C` sur le proxy, puis `vncserver -kill :2`).

![Arrêt du serveur VNC manuel](captures/novnc-09-kill-vnc.png)

**Service VNC** — `/etc/systemd/system/vncserver@.service` :

```ini
[Unit]
Description=TigerVNC ecran :%i
After=network.target

[Service]
Type=forking
User=ibra
ExecStart=/usr/bin/vncserver :%i -localhost yes
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target
```

Le `@` en fait un **modèle** : `%i` est remplacé par ce qui suit le `@`, donc `vncserver@2` lance l'écran :2. `Type=forking` car `vncserver` lance Xtigervnc en arrière-plan puis rend la main.

![Fichier vncserver@.service](captures/novnc-10-service-vncserver.png)

**Service noVNC** — `/etc/systemd/system/novnc.service` :

```ini
[Unit]
Description=noVNC (websockify 6080 vers VNC 5902)
After=vncserver@2.service
Requires=vncserver@2.service

[Service]
Type=simple
User=ibra
ExecStart=/opt/noVNC/utils/novnc_proxy --vnc localhost:5902
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

`After` + `Requires` : noVNC démarre après le serveur VNC et en dépend. `Restart=on-failure` le relance en cas de plantage.

Activation :

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now vncserver@2 novnc
systemctl status vncserver@2 novnc --no-pager
```

![Services actifs](captures/novnc-11-status-services.png)

Test de stabilité : les deux services sont `active` et `enabled`, puis on redémarre la VM.

```bash
systemctl is-active vncserver@2 novnc
systemctl is-enabled vncserver@2 novnc
sudo reboot
```

![is-active / is-enabled puis reboot](captures/novnc-12-is-active-reboot.png)

Après le redémarrage, sans rien lancer à la main : nouveau tunnel SSH depuis Windows, puis `http://localhost:6080/vnc.html`.

![Tunnel après redémarrage](captures/novnc-13-tunnel-apres-reboot.png)

![Bureau XFCE accessible après redémarrage](captures/novnc-14-bureau-apres-reboot.png)

Le bureau s'affiche directement : **les services démarrent automatiquement**. La fenêtre « Déverrouiller le trousseau de connexion » est normale : la session XFCE a été ouverte par systemd, sans saisie de mot de passe à l'ouverture de session, donc le trousseau GNOME reste verrouillé.

---

## 6. Questions de réflexion

**1. Quelle est l'utilité de websockify dans l'architecture de noVNC ?**

Un navigateur ne peut pas ouvrir une connexion TCP brute vers un serveur VNC : JavaScript n'a accès qu'à HTTP et WebSocket. Or les serveurs VNC parlent RFB sur TCP (port 5900 + n). websockify est une **passerelle** : il accepte les connexions **WebSocket** du navigateur (ici port 6080), extrait les données et les relaie en **TCP** vers le serveur VNC (`localhost:5902`), et inversement. Il sert aussi les fichiers web de noVNC (`vnc.html`, JS) et peut ajouter le chiffrement TLS (`wss://`) si on lui fournit un certificat (`self.pem`). Sans websockify, noVNC ne peut pas joindre le serveur VNC.

**2. Quelles sont les différences entre noVNC et les autres clients VNC standards ?**

noVNC est une page web (HTML5/JavaScript) qui tourne dans le navigateur, alors qu'un client classique comme TigerVNC Viewer ou RealVNC est une application qu'il faut installer.

Un client classique se connecte directement en TCP au port 5900 + n du serveur. noVNC, lui, passe par WebSocket et a besoin du proxy websockify : côté serveur, il faut donc le serveur VNC plus websockify, et le client utilise un port web (6080 ici, ou 80/443 derrière un reverse proxy).

noVNC marche sur tout appareil qui a un navigateur récent (PC, tablette, téléphone), alors qu'un client natif dépend des versions publiées par l'éditeur. Pour le chiffrement, noVNC compte sur le TLS du proxy (HTTPS/WSS) ou sur un tunnel SSH ; un client natif utilise le TLS de TigerVNC s'il est disponible, ou lui aussi un tunnel SSH.

**3. Avantages et inconvénients de noVNC par rapport à une application VNC native**

Avantages :
- **Aucune installation** côté client : un navigateur suffit, pratique sur un poste où on n'est pas administrateur.
- **Multiplateforme** (Windows, Linux, macOS, Android, iOS).
- Passe mieux les pare-feu d'entreprise s'il est publié en HTTPS sur le port 443.
- Facile à intégrer dans une interface web : c'est la console des VM dans **Proxmox, OpenStack, OpenNebula**.

Inconvénients :
- Un **composant en plus** (websockify) à installer, sécuriser et superviser.
- Sans certificat, le flux passe **en clair** (http/ws) : il faut TLS ou un tunnel SSH.
- Exposer une page web d'accès au bureau **augmente la surface d'attaque**.
- **Performances** en général plus faibles qu'un client natif (décodage en JavaScript, latence du proxy).
- Moins de fonctions avancées (transfert de fichiers, multi-écrans, raccourcis clavier système parfois capturés par le navigateur).

---

## 7. Comparatif RDP / VNC / noVNC

- **RDP** est le protocole de Microsoft (propriétaire). Il utilise le port 3389 en TCP (et UDP), s'utilise avec mstsc, Remmina ou FreeRDP, et chiffre nativement avec TLS et NLA. On l'utilise surtout pour les postes et serveurs Windows.
- **VNC** est un protocole ouvert (RFB) sur le port 5900 + n. Il faut une visionneuse VNC comme TigerVNC Viewer, et le chiffrement est faible ou absent selon l'implémentation, d'où le tunnel SSH. Il sert surtout pour des bureaux Linux et en multiplateforme.
- **noVNC** est un client VNC web. Il passe par le port du proxy websockify (6080) et ne demande qu'un navigateur. Son chiffrement dépend du proxy (HTTPS/WSS) ou d'un tunnel. On le retrouve comme console de VM dans Proxmox ou OpenStack, ou quand on ne peut rien installer sur le poste client.

## 8. Conclusion

Ce TP a permis de mettre en place et de comparer plusieurs solutions de bureau à distance :

- **RDP** (port 3389) : Windows 11 Pro comme serveur, avec NLA et TLS, accessible depuis **mstsc** et **Remmina**. Un compte local dédié (`rdpuser`) a été utilisé, et la limite d'**une seule session à la fois** sur une édition client de Windows a été observée. Le serveur **VRDE** de VirtualBox (port 5000, avec l'Extension Pack de même version) montre qu'on peut afficher une VM même sans serveur RDP dans l'invité.
- **VNC** (TigerVNC, port 5900 + n) : serveur restreint à `localhost` et accessible uniquement par un **tunnel SSH**, ce qui compense le chiffrement faible du protocole RFB.
- **noVNC** : le même bureau, dans un **simple navigateur**, grâce à la passerelle **websockify** (WebSocket ↔ TCP). Sans certificat, le flux n'est pas chiffré, d'où le tunnel SSH. Les deux services ont été rendus **persistants avec systemd** et vérifiés après redémarrage.

Les problèmes rencontrés (changement de clé d'hôte SSH après changement d'IP, échec d'authentification RDP avec un compte Microsoft, mauvais réseau Wi-Fi, `pip` bloqué sur Ubuntu 24.04, choix du bon numéro d'écran) montrent qu'en administration il faut toujours **vérifier les ports, les adresses et les journaux** avant de conclure. Le principe retenu pour la sécurité est le même pour les trois protocoles : **ne jamais exposer un bureau à distance en clair**, et passer par TLS ou un tunnel SSH.

