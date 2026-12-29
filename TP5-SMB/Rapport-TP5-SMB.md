# TP SMB/CIFS et Samba : partage de fichiers entre Windows et Linux

**El Hadji Ibra Diagne**, Licence 3 GLSI, ESP / UCAD, 2026-2027
Module : Services Réseaux Avancés (Dr Keba Gueye)
Date du TP : 25 et 28 décembre 2026

## Sommaire

1. [Introduction et objectifs](#1-introduction-et-objectifs)
2. [Maquette](#2-maquette)
3. [Partie A : préparer Windows comme serveur](#3-partie-a--préparer-windows-comme-serveur)
4. [Partie A : partage, utilisateur et droits](#4-partie-a--partage-utilisateur-et-droits)
5. [Partie A : accès depuis Ubuntu](#5-partie-a--accès-depuis-ubuntu)
6. [Partie B : serveur Samba sur Ubuntu](#6-partie-b--serveur-samba-sur-ubuntu)
7. [Partie B : accès depuis Windows](#7-partie-b--accès-depuis-windows)
8. [Sécurisation](#8-sécurisation)
9. [Réponses aux questions du cours](#9-réponses-aux-questions-du-cours)
10. [Conclusion](#10-conclusion)
11. [Annexe : fichiers de configuration](#annexe--fichiers-de-configuration)

---

## 1. Introduction et objectifs

SMB (Server Message Block) est le protocole de partage de fichiers et d'imprimantes intégré à Windows. Il utilise le port TCP 445. CIFS est le nom de son ancienne version 1, aujourd'hui obsolète et dangereuse : le rançongiciel WannaCry s'est propagé en 2017 grâce à une faille de SMBv1. Samba est le logiciel libre qui permet à Linux d'être serveur SMB.

Le but du TP est de partager des fichiers dans les deux sens :

- **Partie A** : Windows partage un dossier et Ubuntu y accède ;
- **Partie B** : Ubuntu partage un dossier avec Samba et Windows y accède.

À la fin, j'ai rendu les deux serveurs plus sûrs avec la signature et le chiffrement.

## 2. Maquette

- **Windows 11** (machine physique, nom `DESKTOP-K6HFKA2`) : `192.168.1.28`, serveur dans la partie A et client dans la partie B ;
- **Ubuntu 24.04** (VM VirtualBox en accès par pont, nom `ibra-Diagne`) : `192.168.1.76`, client dans la partie A et serveur dans la partie B.

Les deux machines sont sur le réseau de ma box, `192.168.1.0/24`, et reçoivent leur adresse par DHCP.

## 3. Partie A : préparer Windows comme serveur

Toutes les commandes Windows de cette partie sont lancées dans PowerShell en administrateur.

### 3.1 Profil réseau

Windows classe chaque réseau dans un profil (Public, Privé ou Domaine), qui décide des règles de pare-feu appliquées. En Public, le partage est bloqué par défaut.

```powershell
Get-NetConnectionProfile
```

![Figure 1 : le Wi-Fi est classé en Public](captures/fig01-profil-public.png)
*Figure 1 : le Wi-Fi est classé en Public*

Mon Wi-Fi était en Public. Je l'ai passé en Privé, puis j'ai vérifié :

```powershell
Set-NetConnectionProfile -InterfaceAlias "Wi-Fi" -NetworkCategory Private
Get-NetConnectionProfile
```

![Figure 2 : passage du Wi-Fi en réseau privé](captures/fig02-passage-prive.png)
*Figure 2 : passage du Wi-Fi en réseau privé*

![Figure 3 : le profil est maintenant Private](captures/fig03-profil-prive.png)
*Figure 3 : le profil est maintenant Private*

### 3.2 Pare-feu

Les règles du groupe « Partage de fichiers et d'imprimantes » étaient toutes désactivées. J'ai désigné le groupe par son identifiant interne, qui marche quelle que soit la langue de Windows.

```powershell
Get-NetFirewallRule -Group "@FirewallAPI.dll,-28502" | Format-Table DisplayName, Enabled, Profile, Direction -AutoSize
```

![Figure 4 : toutes les règles de partage sont désactivées](captures/fig04-pare-feu-avant.png)
*Figure 4 : toutes les règles de partage sont désactivées*

La règle SMB-Entrée portait sur les profils Privé et Public à la fois. Pour ne pas ouvrir le partage sur un réseau public, je l'ai activée uniquement pour le profil Privé :

```powershell
Get-NetFirewallRule -Group "@FirewallAPI.dll,-28502" | Where-Object { $_.Profile -match "Private" } | Set-NetFirewallRule -Enabled True -Profile Private
```

![Figure 5 : activation des règles pour le profil privé](captures/fig05-pare-feu-activation.png)
*Figure 5 : activation des règles pour le profil privé*

![Figure 6 : les règles sont actives, en Private seulement](captures/fig06-pare-feu-apres.png)
*Figure 6 : les règles sont actives, en Private seulement*

### 3.3 Service Serveur et port 445

LanmanServer est le service qui joue le rôle de serveur SMB sous Windows. Il doit être démarré et écouter sur le port 445.

```powershell
Get-Service LanmanServer
Get-NetTCPConnection -LocalPort 445 -State Listen
```

![Figure 7 : le service LanmanServer est démarré](captures/fig07-lanmanserver.png)
*Figure 7 : le service LanmanServer est démarré*

![Figure 8 : Windows écoute sur le port 445](captures/fig08-port-445.png)
*Figure 8 : Windows écoute sur le port 445*

### 3.4 SMBv1 désactivé

```powershell
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol, EnableSMB2Protocol
```

`EnableSMB1Protocol` est à `False` : l'ancienne version est refusée. `EnableSMB2Protocol` est à `True`, et ce réglage couvre SMB 2 et SMB 3. Il ne faut donc pas le désactiver.

![Figure 9 : SMBv1 désactivé, SMB 2 et 3 actifs](captures/fig09-smbv1-desactive.png)
*Figure 9 : SMBv1 désactivé, SMB 2 et 3 actifs*

## 4. Partie A : partage, utilisateur et droits

### 4.1 Création du dossier et du partage

```powershell
New-Item -Path "C:\Partages\Projets" -ItemType Directory
New-SmbShare -Name "Projets" -Path "C:\Partages\Projets" -Description "Partage TP L3 GLSI" -FullAccess "$env:COMPUTERNAME\$env:USERNAME" -FolderEnumerationMode AccessBased
```

L'option `AccessBased` fait que chaque utilisateur voit seulement les fichiers et dossiers qu'il a le droit de lire.

![Figure 10 : création du dossier Projets](captures/fig10-dossier-projets.png)
*Figure 10 : création du dossier Projets*

![Figure 11 : création du partage Projets](captures/fig11-creation-partage.png)
*Figure 11 : création du partage Projets*

Au départ, seul mon compte a accès au partage :

```powershell
Get-SmbShareAccess -Name "Projets"
```

![Figure 12 : seul mon compte a accès au partage](captures/fig12-acces-partage.png)
*Figure 12 : seul mon compte a accès au partage*

### 4.2 Groupe et utilisateur

Je donne les droits à un groupe plutôt qu'à chaque utilisateur : pour changer les accès d'une personne, il suffit de l'ajouter au groupe ou de l'en retirer.

```powershell
New-LocalGroup -Name "GRP_Etudiants" -Description "Etudiants L3 GLSI - acces au partage Projets"
```

![Figure 13 : création du groupe GRP_Etudiants](captures/fig13-groupe.png)
*Figure 13 : création du groupe GRP_Etudiants*

Pour l'utilisateur, le mot de passe est saisi de façon masquée. Si on l'écrivait directement dans la commande, il serait visible à l'écran et resterait dans l'historique de PowerShell.

```powershell
$password = Read-Host "Mot de passe" -AsSecureString
New-LocalUser -Name "etudiant1" -Password $password -FullName "Etudiant L3 GLSI" -Description "Compte TP SMB"
```

![Figure 14 : saisie masquée du mot de passe](captures/fig14-mot-de-passe-masque.png)
*Figure 14 : saisie masquée du mot de passe*

![Figure 15 : création du compte local etudiant1](captures/fig15-utilisateur.png)
*Figure 15 : création du compte local etudiant1*

```powershell
Add-LocalGroupMember -Group "GRP_Etudiants" -Member "etudiant1"
Get-LocalGroupMember -Group "GRP_Etudiants"
```

![Figure 16 : etudiant1 est membre du groupe](captures/fig16-membre-groupe.png)
*Figure 16 : etudiant1 est membre du groupe*

### 4.3 Les deux niveaux de permission

L'accès par le réseau dépend de deux niveaux : les droits du **partage**, qui comptent seulement par le réseau, et les droits **NTFS** du dossier, qui comptent toujours. C'est le plus restrictif des deux qui s'applique.

**Droit sur le partage.** `Change` permet de lire, créer, modifier et supprimer. Je n'ai pas donné `Full`, qui n'est pas nécessaire ici (moindre privilège).

```powershell
Grant-SmbShareAccess -Name "Projets" -AccountName "$env:COMPUTERNAME\GRP_Etudiants" -AccessRight Change -Force
```

![Figure 17 : le groupe a le droit Change sur le partage](captures/fig17-acces-groupe.png)
*Figure 17 : le groupe a le droit Change sur le partage*

**Droit NTFS.** J'ai d'abord regardé les droits du dossier :

```powershell
icacls "C:\Partages\Projets"
```

![Figure 18 : droits NTFS avant modification](captures/fig18-ntfs-avant.png)
*Figure 18 : droits NTFS avant modification*

Le groupe n'y figurait pas. Les comptes authentifiés avaient déjà le droit de modification par héritage, mais j'ai donné au groupe son propre droit pour que l'accès soit clair :

```powershell
icacls "C:\Partages\Projets" /grant "GRP_Etudiants:(OI)(CI)M"
```

`M` signifie modifier, et `(OI)(CI)` applique le droit aux fichiers et aux sous-dossiers.

![Figure 19 : droit NTFS donné au groupe](captures/fig19-ntfs-grant.png)
*Figure 19 : droit NTFS donné au groupe*

## 5. Partie A : accès depuis Ubuntu

### 5.1 Installation des outils

```bash
sudo apt install -y cifs-utils smbclient netcat-openbsd nmap
```

- `cifs-utils` monte un partage comme un dossier local ;
- `smbclient` parcourt et teste un partage en ligne de commande ;
- `nc` et `nmap` testent le port et les versions de SMB.

Le serveur Samba n'est pas nécessaire ici, puisque Ubuntu est seulement client.

![Figure 20 : installation des outils](captures/fig20-install-outils.png)
*Figure 20 : installation des outils*

![Figure 21 : fin de l'installation](captures/fig21-install-fin.png)
*Figure 21 : fin de l'installation*

### 5.2 Tests de connexion

J'ai relevé l'adresse de Windows, puis testé le port 445 depuis Ubuntu :

![Figure 22 : adresse IP de Windows](captures/fig22-ip-windows.png)
*Figure 22 : adresse IP de Windows*

```bash
nc -zv 192.168.1.28 445
```

![Figure 23 : le port 445 est joignable](captures/fig23-nc-445.png)
*Figure 23 : le port 445 est joignable*

```bash
nmap -Pn -p 445 --script smb-protocols,smb2-security-mode 192.168.1.28
```

Windows accepte les versions 2.0.2 à 3.1.1, et SMBv1 n'apparaît pas. La signature est activée mais pas obligatoire : je l'ai corrigé dans la partie sécurisation.

![Figure 24 : versions de SMB acceptées par Windows](captures/fig24-nmap-smb.png)
*Figure 24 : versions de SMB acceptées par Windows*

```bash
smbclient -L //192.168.1.28 -U etudiant1 -W DESKTOP-K6HFKA2
```

![Figure 25 : liste des partages de Windows](captures/fig25-smbclient-liste.png)
*Figure 25 : liste des partages de Windows*

Les partages terminés par `$` sont créés par Windows pour l'administration.

### 5.3 Dépôt d'un fichier avec smbclient

```bash
echo "Rapport depuis Linux" > rapport.txt
smbclient //192.168.1.28/Projets -U etudiant1 -W DESKTOP-K6HFKA2 -m SMB3
```

![Figure 26 : dépôt de rapport.txt dans le partage](captures/fig26-smbclient-put.png)
*Figure 26 : dépôt de rapport.txt dans le partage*

![Figure 27 : le fichier est lisible sur Windows](captures/fig27-rapport-windows.png)
*Figure 27 : le fichier est lisible sur Windows*

L'écriture fonctionne, donc les deux niveaux de permission l'autorisent.

### 5.4 Montage du partage

Avec `smbclient`, il faut télécharger et renvoyer les fichiers. Avec un montage, le partage devient un dossier d'Ubuntu et on travaille directement dessus.

Les identifiants sont dans un fichier que seul root peut lire, pour ne pas écrire le mot de passe dans la commande ou dans `/etc/fstab` :

```bash
sudo mkdir -p /mnt/partage_win
sudo nano /root/.smbcred-win
sudo chmod 600 /root/.smbcred-win
```

![Figure 28 : le fichier d'identifiants est protégé (600)](captures/fig28-credentials-600.png)
*Figure 28 : le fichier d'identifiants est protégé (600)*

```bash
sudo mount -t cifs //192.168.1.28/Projets /mnt/partage_win -o credentials=/root/.smbcred-win,vers=3.1.1,uid=$(id -u),gid=$(id -g),file_mode=0664,dir_mode=0775
```

`vers=3.1.1` impose la version de SMB. `uid` et `gid` font que les fichiers m'appartiennent, donc je peux écrire sans `sudo`.

![Figure 29 : montage du partage](captures/fig29-mount-cifs.png)
*Figure 29 : montage du partage*

![Figure 30 : le partage est monté et le fichier modifié directement](captures/fig30-montage-verif.png)
*Figure 30 : le partage est monté et le fichier modifié directement*

Sur Windows, la session d'Ubuntu apparaît avec le compte `etudiant1` et la version 3.1.1 :

![Figure 31 : session SMB vue depuis Windows](captures/fig31-session-smb.png)
*Figure 31 : session SMB vue depuis Windows*

### 5.5 Montage permanent

Après avoir sauvegardé `/etc/fstab`, j'ai ajouté cette ligne :

```
//192.168.1.28/Projets /mnt/partage_win cifs credentials=/root/.smbcred-win,vers=3.1.1,uid=1000,gid=1000,file_mode=0664,dir_mode=0775,_netdev,nofail 0 0
```

- `_netdev` attend que le réseau soit prêt avant de monter ;
- `nofail` évite de bloquer le démarrage si Windows est éteint.

![Figure 32 : ajout de la ligne dans fstab](captures/fig32-fstab.png)
*Figure 32 : ajout de la ligne dans fstab*

J'ai démonté le partage, puis relancé `sudo mount -a`, qui relit `fstab` :

![Figure 33 : le partage est remonté par fstab](captures/fig33-mount-a.png)
*Figure 33 : le partage est remonté par fstab*

La limite de cette solution est l'adresse IP : si le DHCP la change, le montage échoue. Il faut une réservation DHCP dans la box ou un nom DNS.

## 6. Partie B : serveur Samba sur Ubuntu

### 6.1 Installation et pare-feu

```bash
sudo apt install -y samba
systemctl status smbd --no-pager
sudo ss -tlnp | grep smbd
```

`smbd` est l'équivalent de LanmanServer sous Linux. Il écoute sur les ports 445 et 139.

![Figure 34 : smbd est actif et écoute sur 445](captures/fig34-samba-actif.png)
*Figure 34 : smbd est actif et écoute sur 445*

Le pare-feu `ufw` était déjà actif sur ma VM. J'ai ouvert le port 445 pour mon réseau local seulement :

```bash
sudo ufw allow from 192.168.1.0/24 to any port 445 proto tcp
```

![Figure 35 : port 445 ouvert pour le réseau local](captures/fig35-ufw-445.png)
*Figure 35 : port 445 ouvert pour le réseau local*

### 6.2 Groupe et utilisateur

Un utilisateur Samba doit exister deux fois : comme compte Linux, pour les droits sur les fichiers, et comme compte Samba, pour le mot de passe réseau.

```bash
sudo groupadd glsi
sudo useradd -M -s /usr/sbin/nologin -G glsi etudiant2
sudo smbpasswd -a etudiant2
sudo pdbedit -L
```

`-M` ne crée pas de dossier personnel et `nologin` empêche ce compte d'ouvrir un terminal.

![Figure 36 : compte etudiant2 créé sous Linux et dans Samba](captures/fig36-compte-samba.png)
*Figure 36 : compte etudiant2 créé sous Linux et dans Samba*

### 6.3 Dossier partagé

```bash
sudo mkdir -p /srv/samba/partage
sudo chown root:glsi /srv/samba/partage
sudo chmod 2770 /srv/samba/partage
```

`770` donne tous les droits à root et au groupe `glsi`, et rien aux autres. Le `2` est le bit setgid : les nouveaux fichiers prennent le groupe `glsi`.

![Figure 37 : droits du dossier partagé](captures/fig37-dossier-2770.png)
*Figure 37 : droits du dossier partagé*

### 6.4 Configuration

J'ai gardé une copie du fichier d'origine, puis écrit mon propre `/etc/samba/smb.conf` (version finale en annexe). Les réglages importants sont :

- `map to guest = Never` : aucun accès sans compte ;
- `valid users = @glsi` : seuls les membres du groupe `glsi` peuvent entrer ;
- `read only = no` : l'écriture est permise ;
- `force group = glsi` : les fichiers créés appartiennent au groupe `glsi` ;
- `create mask` et `directory mask` : les permissions maximales des fichiers et dossiers créés.

J'ai vérifié la syntaxe avec `testparm` avant de redémarrer le service :

```bash
testparm -s
sudo systemctl restart smbd
```

![Figure 38 : testparm ne trouve pas d'erreur](captures/fig38-testparm.png)
*Figure 38 : testparm ne trouve pas d'erreur*

## 7. Partie B : accès depuis Windows

J'ai d'abord testé le partage sur Ubuntu lui-même. Ainsi, un échec depuis Windows serait dû au réseau et non à la configuration.

```bash
echo "Depose depuis Linux" > /tmp/test-linux.txt
smbclient //localhost/partage -U etudiant2 -c "lcd /tmp; put test-linux.txt; ls"
```

![Figure 39 : test local du partage Samba](captures/fig39-test-local.png)
*Figure 39 : test local du partage Samba*

Ensuite, depuis Windows, j'ai testé le port et connecté le partage à la lettre `S:`. L'étoile demande le mot de passe sans l'afficher.

```powershell
Test-NetConnection 192.168.1.76 -Port 445
net use S: \\192.168.1.76\partage /user:etudiant2 *
```

![Figure 40 : connexion au partage Samba depuis Windows](captures/fig40-net-use.png)
*Figure 40 : connexion au partage Samba depuis Windows*

```powershell
Set-Content S:\depuis-windows.txt "Bonjour depuis Windows"
Get-ChildItem S:\
```

![Figure 41 : création d'un fichier depuis Windows](captures/fig41-fichier-windows.png)
*Figure 41 : création d'un fichier depuis Windows*

Sur Ubuntu, les deux fichiers appartiennent bien à `etudiant2` et au groupe `glsi`, avec les droits `rw-rw----` :

![Figure 42 : propriétaire et groupe des fichiers créés](captures/fig42-groupe-glsi.png)
*Figure 42 : propriétaire et groupe des fichiers créés*

## 8. Sécurisation

La **signature** empêche de modifier les messages en route, et le **chiffrement** empêche de les lire. J'ai rendu la signature obligatoire et activé le chiffrement des deux côtés.

Sur Windows :

```powershell
Set-SmbServerConfiguration -RequireSecuritySignature $true -Force
Set-SmbShare -Name "Projets" -EncryptData $true -Force
```

![Figure 43 : signature obligatoire et chiffrement sur Windows](captures/fig43-securite-windows.png)
*Figure 43 : signature obligatoire et chiffrement sur Windows*

Sur Ubuntu, dans la section `[global]` de `smb.conf` :

```ini
server min protocol = SMB3_00
server signing = mandatory
server smb encrypt = required
```

![Figure 44 : nouvelle configuration de Samba validée par testparm](captures/fig44-securite-samba.png)
*Figure 44 : nouvelle configuration de Samba validée par testparm*

Un nouveau test avec `nmap` montre l'effet sur Windows : la signature est passée de « enabled but not required » à « enabled and required ». Après un nouveau montage, le fichier est toujours lisible, donc Ubuntu accepte ces réglages.

![Figure 45 : la signature est maintenant obligatoire sur Windows](captures/fig45-signature-requise.png)
*Figure 45 : la signature est maintenant obligatoire sur Windows*

Côté Samba, `sudo smbstatus` montre la session de Windows. Le compte `etudiant2` est connecté en SMB 3.1.1, avec un chiffrement AES-128-GCM et une signature AES-128-CMAC.

![Figure 46 : session de Windows chiffrée et signée, vue par Samba](captures/fig46-smbstatus-chiffre.png)
*Figure 46 : session de Windows chiffrée et signée, vue par Samba*

Les autres mesures appliquées pendant le TP :

- SMBv1 désactivé ;
- partage ouvert seulement sur le profil réseau privé et sur mon réseau local ;
- aucun accès invité ;
- droits donnés à des groupes, limités au nécessaire ;
- mots de passe jamais écrits dans les commandes ni dans `fstab`.

## 9. Réponses aux questions du cours

**Q1. Pourquoi un même poste peut-il être à la fois client et serveur SMB ?**
Parce que ce sont deux programmes séparés. Sous Windows, le serveur est le service LanmanServer et le client est LanmanWorkstation. Sous Linux, le serveur est `smbd` (Samba) et le client est le module `cifs` du noyau ou `smbclient`.

**Q2. Que montre Get-SmbShareAccess ? Pourquoi AccessBased améliore-t-il la confidentialité ?**
La commande montre les permissions du partage : quels comptes ou groupes y ont accès, et avec quel droit. Avec `AccessBased`, un utilisateur ne voit que les fichiers et dossiers qu'il a le droit de lire. Il ne peut donc même pas connaître le nom des autres.

**Q3. La connexion réussit mais l'écriture est refusée alors que le partage accorde « Modifier ». Qu'est-ce qui bloque ?**
Ce sont les permissions NTFS du dossier. Il faut donner au groupe le droit de modification avec `icacls`.

**Q4. Pourquoi depuis-windows.txt appartient-il au groupe glsi ? Que se passerait-il sans force group ni setgid ?**
C'est grâce à `force group = glsi` et au bit setgid du dossier. Sans eux, le fichier appartiendrait au groupe principal de l'utilisateur, ici `etudiant2`. Un autre membre de `glsi` ne pourrait pas le modifier.

## 10. Conclusion

Ce TP m'a permis de partager des fichiers entre Windows et Linux dans les deux sens. J'ai retenu trois idées. SMB est le même protocole des deux côtés, et Samba permet à Linux de le parler comme serveur. L'accès réel dépend toujours de deux niveaux de droits, ceux du partage et ceux du dossier, et le plus restrictif s'applique. Enfin, un partage doit être protégé : SMBv1 désactivé, pas d'invités, signature et chiffrement.

La suite logique est de remplacer les adresses IP par des noms DNS, pour que les montages ne dépendent plus du DHCP.

---

## Annexe : fichiers de configuration

### /etc/samba/smb.conf (version finale)

```ini
[global]
   workgroup = WORKGROUP
   server string = Serveur Samba L3 GLSI
   server role = standalone server
   security = user
   map to guest = Never
   server min protocol = SMB3_00
   server signing = mandatory
   server smb encrypt = required
   log file = /var/log/samba/log.%m
   max log size = 1000
   load printers = no
   printcap name = /dev/null
   disable spoolss = yes

[partage]
   comment = Partage Linux pour postes Windows
   path = /srv/samba/partage
   browseable = yes
   read only = no
   valid users = @glsi
   force group = glsi
   create mask = 0660
   directory mask = 2770
```

### /root/.smbcred-win (mot de passe masqué)

```
username=etudiant1
password=********
domain=DESKTOP-K6HFKA2
```
