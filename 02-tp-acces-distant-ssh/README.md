# TP : Accès distant sécurisé avec SSH, VNC, RDP et noVNC

**Université Cheikh Anta Diop – École Supérieure Polytechnique**
Département Génie Informatique – Licence 3 GLSI A – Module : Service réseau avancé
Enseignant : Dr. KEBA GUEYE – Année 2026-2027

**Réalisé par :**

* El Hadji Makhtar DRAMÉ (machine serveur, Ubuntu sous VirtualBox / machine cliente, Windows)

---

## Sommaire

1. [Introduction et objectifs](#introduction-et-objectifs)
2. [Environnement de travail](#environnement-de-travail)
3. [Partie 1 : SSH (serveur, clés, tunnels Web et MariaDB)](#partie-1--ssh)
4. [Partie 2 : VNC via tunnel SSH](#partie-2--vnc-via-tunnel-ssh)
5. [Partie 3 : RDP via tunnel SSH](#partie-3--rdp-via-tunnel-ssh)
6. [Partie 4 : noVNC via tunnel SSH](#partie-4--novnc-via-tunnel-ssh)
7. [Difficultés rencontrées et solutions](#difficultés-rencontrées-et-solutions)
8. [Récapitulatif des tunnels](#récapitulatif-des-tunnels)
9. [Conclusion](#conclusion)

---

## Introduction et objectifs

SSH (Secure Shell) est un protocole qui permet d'accéder de façon sécurisée à une machine distante grâce au chiffrement des échanges.

Ce TP a pour objectifs :

* installer et configurer un serveur SSH sur Ubuntu ;
* s'y connecter depuis un client Windows ;
* configurer l'authentification par clés ;
* utiliser des tunnels SSH pour sécuriser l'accès à des services (Web et base de données) ;
* accéder au bureau graphique du serveur avec trois protocoles de bureau distant (VNC, RDP et noVNC), en les faisant tous passer par un tunnel SSH.

## Environnement de travail

| Élément | Serveur | Client |
|---|---|---|
| Système | Ubuntu 24.04 (VirtualBox) | Windows |
| Adresse IP | 192.168.1.97 | 192.168.1.40 |
| Utilisateur | makhtxr | pc |
| Mode réseau VirtualBox | Accès par pont (Bridged) | / |

La machine virtuelle est configurée en **accès par pont** afin d'être sur le même réseau que la machine Windows.

![Réseau VirtualBox en accès par pont](images/01-virtualbox-reseau-pont.png)

Adresse IP du serveur Linux, obtenue avec `hostname -I` :

![Adresse IP du serveur](images/02-ip-serveur.png)

---

# Partie 1 : SSH

## 1.1 Serveur Linux : installation et configuration du serveur SSH

### Installation

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh
apt policy openssh-server
```

Vérification de la version installée (`apt policy openssh-server`) :

![apt policy openssh-server](images/03-apt-policy-openssh.png)

Vérification de l'état du service (`sudo systemctl status ssh`) : le service est **active (running)** et écoute sur le port 22.

![Statut du service SSH](images/04-statut-service-ssh.png)

### Vérification du port 22

```bash
sudo netstat -anp | grep -w 22
```

Le serveur est bien en écoute (`LISTEN`) sur le port 22, en IPv4 et en IPv6.

![Port 22 en écoute](images/05-port-22.png)

## 1.2 Client Windows : connexion SSH

```powershell
ssh makhtxr@192.168.1.97
```

**Première connexion et acceptation de l'empreinte du serveur :**

![Première connexion](images/06-premiere-connexion.png)

**Connexion réussie, invite de commande du serveur :**

![Connexion réussie](images/07-connexion-reussie.png)

À la première connexion, l'empreinte du serveur est enregistrée dans le fichier `known_hosts` du client afin de détecter une éventuelle usurpation ultérieure.

## 1.3 Configuration des clés SSH

### Génération de la paire de clés sur le serveur (makhtxr)

```bash
ssh-keygen -t ed25519
```

![ssh-keygen sur le serveur](images/08-keygen-serveur.png)

Contenu de la clé publique :

```bash
cat ~/.ssh/id_ed25519.pub
```

![Clé publique du serveur](images/09-cle-publique-serveur.png)

### Envoi de la clé publique avec scp

On se place d'abord dans le dossier `.ssh`, puis on utilise `scp` :

```bash
cd .ssh
scp ~/.ssh/id_ed25519.pub pc@192.168.1.40
```

![scp de la clé publique](images/10-scp-cle-publique.png)

### Authentification par clé sans mot de passe (pc)

Pour que le client se connecte sans mot de passe, la paire de clés est générée **sur le client** :

```powershell
ssh-keygen -t ed25519
```

![ssh-keygen sur le client](images/11-keygen-client.png)

Puis la clé publique du client est installée dans le fichier `~/.ssh/authorized_keys` du serveur :

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh makhtxr@192.168.1.97 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

![Installation de la clé dans authorized_keys](images/12-installation-authorized-keys.png)

**Connexion sans mot de passe réussie :**

![Connexion sans mot de passe](images/13-connexion-sans-mot-de-passe.png)

## 1.4 Tunnel SSH

Un tunnel SSH (*port forwarding* local) fait passer le trafic d'un service à travers la connexion SSH chiffrée. Syntaxe utilisée :

```
ssh -L <port_local>:<hôte_distant>:<port_distant> utilisateur@serveur
```

### Tunnel vers un serveur Web (Apache)

**Côté serveur :**

```bash
sudo apt install apache2
sudo systemctl status apache2
```

Apache est **active (running)** :

![Statut d'Apache](images/14-apache-status.png)

**Côté client :**

```powershell
ssh -L 1024:127.0.0.1:80 makhtxr@192.168.1.97
```

Le port 1024 du client est redirigé vers le port 80 du serveur, à l'intérieur du tunnel SSH.

![Tunnel HTTP](images/15-tunnel-http.png)

Dans le navigateur du client, `http://localhost:1024` affiche bien la page du serveur Apache (`Apache/2.4.58 (Ubuntu) Server at localhost Port 1024`) :

![Navigateur sur localhost:1024](images/16-navigateur-localhost-1024.png)

### Tunnel vers la base de données MariaDB

**Côté serveur :** installation de MariaDB et vérification du service.

```bash
sudo apt install mariadb-server
sudo systemctl status mariadb
```

![Statut de MariaDB](images/17-mariadb-status.png)

Création de la base `tpssh` et d'un utilisateur de test `tpuser` :

```sql
CREATE DATABASE tpssh;
CREATE USER 'tpuser'@'localhost' IDENTIFIED BY '<mot_de_passe>';
GRANT ALL PRIVILEGES ON tpssh.* TO 'tpuser'@'localhost';
FLUSH PRIVILEGES;
SHOW DATABASES;
```

![Création de la base de données](images/18-mariadb-creation-bd.png)

**Côté client :** ouverture du tunnel puis connexion à la base.

```powershell
# Fenêtre 1 : tunnel (à laisser ouverte)
ssh -L 3307:127.0.0.1:3306 makhtxr@192.168.1.97

# Fenêtre 2 : connexion à MariaDB à travers le tunnel
& "C:\Program Files\MariaDB 13.0\bin\mysql.exe" -h 127.0.0.1 -P 3307 -u tpuser -p --skip-ssl
```

![Connexion à MariaDB via le tunnel](images/19-tunnel-mariadb-client.png)

La connexion réussit depuis Windows : la version affichée (`10.11.14-MariaDB-0ubuntu0.24.04.1 Ubuntu 24.04`) est celle du serveur Ubuntu, et la base `tpssh` est visible. L'utilisateur `'tpuser'@'localhost'` est accepté car, vu du serveur, la requête provient de la machine elle-même (sortie du tunnel).

**Commentaire :** le trafic HTTP et MySQL, normalement non chiffré, transite ici à l'intérieur du tunnel SSH chiffré, via le seul port 22.

---

# Partie 2 : VNC via tunnel SSH

VNC permet d'afficher le bureau graphique du serveur sur le client, mais son trafic n'est pas chiffré. Pour l'utiliser de façon sécurisée, on configure le serveur VNC pour qu'il n'écoute qu'en local (`localhost=yes`) et on y accède **uniquement à travers un tunnel SSH**.

**Prérequis :** le service SSH est actif sur le serveur.

![Statut du service SSH](images/20-statut-ssh-vnc.png)

### Installation du serveur TigerVNC (serveur)

```bash
sudo apt install tigervnc-standalone-server tigervnc-common -y
sudo apt install xfce4 dbus-x11
```

Le bureau léger **XFCE** est utilisé pour la session distante.

![Installation de TigerVNC](images/21-installation-tigervnc.png)

Version installée :

```bash
tigervncserver -version
```

![Version de TigerVNC](images/22-version-tigervnc.png)

### Configuration (serveur)

Création du dossier `~/.vnc` puis du fichier de configuration :

```bash
mkdir -p ~/.vnc
nano ~/.vnc/config
```

![Création du dossier .vnc](images/23-creation-dossier-vnc.png)

Contenu du fichier `~/.vnc/config` :

```
session=xfce
localhost=yes
geometry=1920x1080
depth=24
```

L'option `localhost=yes` est essentielle : le serveur VNC n'accepte que les connexions venant de la machine elle-même, donc uniquement via le tunnel SSH.

![Fichier de configuration VNC](images/24-fichier-config-vnc.png)

Un mot de passe VNC est ensuite défini avec la commande `vncpasswd`.

### Démarrage du serveur VNC (serveur)

```bash
vncserver :2
```

Le serveur démarre sur l'affichage `:2`, donc sur le port **5902** (5900 + numéro d'affichage). L'affichage `:1` était déjà utilisé.

![Démarrage de vncserver](images/25-demarrage-vncserver.png)

### Vérification

```bash
vncserver -list
sudo ss -tlnp | grep 5902
```

Le serveur écoute sur `127.0.0.1:5902` : il n'est donc pas accessible directement depuis le réseau.

![Vérification du serveur VNC](images/26-verification-vncserver.png)

### Création du tunnel (client Windows)

```powershell
ssh -L 5902:127.0.0.1:5902 makhtxr@192.168.1.97
```

Cette fenêtre doit rester ouverte pendant toute la session VNC.

![Tunnel SSH pour VNC](images/27-tunnel-vnc.png)

### Connexion avec TigerVNC Viewer (client)

On saisit `localhost:5902` comme serveur VNC.

![TigerVNC Viewer](images/28-client-tigervnc.png)

Le mot de passe VNC est demandé. L'avertissement rouge « This connection is not secure » vient de l'authentification VNC, qui ne chiffre pas le flux. Il est sans conséquence ici, car tout le trafic passe dans le tunnel SSH chiffré.

![Authentification VNC](images/29-authentification-vnc.png)

### Problème rencontré : écran noir

La connexion réussit (le titre indique `MyUbuntu:2 (makhtxr)`), mais l'affichage reste noir : seule la petite fenêtre grise du presse-papiers apparaît.

![Écran noir](images/30-ecran-noir.png)

Le journal `~/.vnc/MyUbuntu:2.log` montre la cause : les composants de XFCE (panneau, gestionnaire de fenêtres) essaient d'ouvrir l'affichage `wayland-0` au lieu de `:2`. Le bureau Ubuntu utilise Wayland, dont les variables d'environnement sont héritées par la session VNC, qui fonctionne uniquement avec X11.

**Solution :** arrêter la session, puis créer un fichier `~/.vnc/xstartup` qui force X11 et l'affichage `:2` :

```bash
vncserver -kill :2
pkill -u makhtxr -f xfce4-session

cat > ~/.vnc/xstartup <<'EOF'
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
unset WAYLAND_DISPLAY
export DISPLAY=:2
export GDK_BACKEND=x11
export XDG_SESSION_TYPE=x11
export XDG_CURRENT_DESKTOP=XFCE
export XDG_SESSION_DESKTOP=xfce
exec dbus-launch --exit-with-session startxfce4
EOF
chmod +x ~/.vnc/xstartup

vncserver :2 -xstartup ~/.vnc/xstartup
```

![Correction du fichier xstartup](images/31-correction-xstartup.png)

**Résultat :** après reconnexion, le bureau XFCE du serveur Ubuntu s'affiche dans TigerVNC Viewer sur Windows, à travers le tunnel SSH.

![Bureau XFCE affiché via le tunnel](images/32-bureau-xfce.png)

**Commentaire :** le flux VNC, normalement non chiffré, est protégé par le tunnel SSH : seul le port 22 du serveur est exposé.

---

# Partie 3 : RDP via tunnel SSH

RDP (Remote Desktop Protocol) est le protocole de bureau à distance de Windows. Sur Ubuntu, il est fourni par **xrdp**. Par défaut, xrdp écoute sur le port 3389 de toutes les interfaces : on le restreint à l'écoute locale et on y accède par un tunnel SSH.

### Installation et vérification du service (serveur)

```bash
sudo apt install xrdp -y
sudo systemctl enable --now xrdp
sudo systemctl status xrdp
sudo adduser xrdp ssl-cert
```

![Installation de xrdp](images/33-rdp-installation-xrdp.png)

Le service xrdp est **active (running)** :

![Statut de xrdp](images/34-rdp-statut-xrdp.png)

### Port d'écoute avant sécurisation

```bash
sudo ss -tlnp | grep 3389
```

Par défaut, xrdp écoute sur `*:3389`, donc sur toutes les interfaces : il est accessible depuis tout le réseau.

![xrdp écoute sur toutes les interfaces](images/35-rdp-port-avant.png)

### Restriction à l'écoute locale

Sauvegarde du fichier de configuration puis modification de la ligne `port` :

```bash
sudo cp /etc/xrdp/xrdp.ini /etc/xrdp/xrdp.ini.bak
sudo sed -i 's|^port=3389|port=tcp://127.0.0.1:3389|' /etc/xrdp/xrdp.ini
grep -n "^port=" /etc/xrdp/xrdp.ini
```

La ligne 23 contient maintenant `port=tcp://127.0.0.1:3389` :

![Configuration de xrdp.ini](images/36-rdp-config-port-local.png)

Après redémarrage du service, xrdp n'écoute plus que sur `127.0.0.1` :

```bash
sudo systemctl restart xrdp
sudo ss -tlnp | grep 3389
```

![xrdp écoute en local uniquement](images/37-rdp-port-apres.png)

### Choix du bureau pour la session RDP

```bash
echo "xfce4-session" > ~/.xsession
cat ~/.xsession
```

![Fichier .xsession](images/38-rdp-xsession.png)

L'utilisateur ne doit pas être déjà connecté dans la session graphique de la machine virtuelle, sinon la session xrdp échoue.

### Création du tunnel (client Windows)

```powershell
ssh -L 3390:127.0.0.1:3389 makhtxr@192.168.1.97
```

Le port local **3390** est utilisé pour ne pas entrer en conflit avec le port 3389 de Windows. La fenêtre reste ouverte pendant toute la session.

![Tunnel SSH pour RDP](images/39-rdp-tunnel.png)

### Connexion avec le client Bureau à distance

Avec `Win + R`, on lance :

```
mstsc /v:localhost:3390
```

![Commande mstsc](images/40-rdp-mstsc.png)

Windows affiche un avertissement de certificat : le nom `localhost` demandé ne correspond pas au nom `MyUbuntu` du certificat, et celui-ci n'est pas émis par une autorité de confiance. Cet avertissement est attendu avec un certificat auto-signé et un accès par tunnel ; on l'accepte.

![Avertissement de certificat](images/41-rdp-avertissement-certificat.png)

Écran de connexion xrdp, avec la session **Xorg** et l'utilisateur `makhtxr` :

![Écran de connexion xrdp](images/42-rdp-ecran-connexion-xrdp.png)

### Résultat

Le bureau XFCE du serveur s'affiche dans la fenêtre « Connexion Bureau à distance », avec `localhost:3390` dans la barre de titre.

![Bureau XFCE via RDP](images/43-rdp-bureau-xfce.png)

**Commentaire :** aucun port supplémentaire n'a été ouvert dans le pare-feu `ufw` : le trafic RDP voyage dans le tunnel SSH (port 22) et xrdp n'est joignable que depuis le serveur lui-même.

---

# Partie 4 : noVNC via tunnel SSH

noVNC est un client VNC écrit en HTML5/JavaScript : il permet d'accéder au bureau distant **depuis un navigateur**, sans installer de logiciel sur le client. Il s'appuie sur **websockify**, qui fait le lien entre le navigateur (WebSocket) et le serveur VNC (TCP).

L'architecture est la suivante :

```
Navigateur  ──(tunnel SSH, port 6080)──>  websockify  ──>  Serveur VNC (localhost:5902)
```

### Installation de noVNC (serveur)

```bash
sudo apt install git -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
cd /opt/noVNC
ls
```

![Clonage de noVNC](images/44-novnc-clonage.png)

### Installation de websockify

Sur Ubuntu 24.04, `pip3 install` refuse l'installation globale (environnement Python géré par le système) : on utilise donc le paquet `apt`.

```bash
sudo apt install websockify -y
which websockify
dpkg -l websockify | tail -n 1
```

websockify est installé en version 0.10.0 :

![Installation de websockify](images/45-novnc-websockify.png)

### Session VNC utilisée

noVNC se connecte à la session VNC `:2` créée dans la partie 2 (port 5902) :

```bash
vncserver -list
```

![Session VNC active](images/46-novnc-session-vnc.png)

Le fichier `~/.vnc/xstartup` corrigé de la partie 2 est conservé (il force X11 et évite l'écran noir). La session est lancée avec lui, puis noVNC est démarré :

```bash
cat ~/.vnc/xstartup
vncserver :2 -xstartup ~/.vnc/xstartup
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```

noVNC écoute sur le port **6080** et redirige le trafic vers `localhost:5902` :

![xstartup et lancement de noVNC](images/47-novnc-xstartup-proxy.png)

### Test d'accès direct (non sécurisé)

Le pare-feu `ufw` du serveur n'autorise que le port 22 et Nginx : le port 6080 est bloqué, ce qui empêche le client de joindre noVNC directement. Pour le test, on l'ouvre **temporairement** :

```bash
sudo ufw allow 6080/tcp
sudo ufw status
```

![Ouverture du port 6080](images/48-novnc-ufw-ouverture.png)

La page noVNC est alors accessible depuis Windows à l'adresse `http://192.168.1.97:6080/vnc.html`. Le navigateur affiche « Non sécurisé » et un bandeau d'avertissement : le flux est en HTTP, donc non chiffré. On ne se connecte pas dans cette configuration.

![Accès direct en HTTP](images/49-novnc-acces-direct.png)

Le port est ensuite refermé :

```bash
sudo ufw delete allow 6080/tcp
sudo ufw status
```

![Fermeture du port 6080](images/50-novnc-ufw-fermeture.png)

### Sécurisation : noVNC en écoute locale et tunnel SSH

noVNC est relancé en arrière-plan, en écoute locale uniquement (`127.0.0.1`). Avec `nohup`, il continue de tourner même si la session SSH est coupée :

```bash
pkill -f novnc_proxy
pkill -f websockify
nohup websockify --web /opt/noVNC 127.0.0.1:6080 localhost:5902 > ~/novnc.log 2>&1 &
sudo ss -tlnp | grep 6080
```

L'écoute se fait maintenant sur `127.0.0.1:6080` uniquement :

![Écoute locale de noVNC](images/51-novnc-ecoute-locale.png)

**Tunnel côté client Windows :**

```powershell
ssh -L 6080:127.0.0.1:6080 makhtxr@192.168.1.97
```

![Tunnel SSH pour noVNC](images/52-novnc-tunnel.png)

### Connexion depuis le navigateur

On ouvre `http://localhost:6080/vnc.html` : la page noVNC s'affiche, avec le bouton **Connecter**.

![Page noVNC via le tunnel](images/53-novnc-page-tunnel.png)

Après saisie du mot de passe VNC, le bureau XFCE de `MyUbuntu:2` apparaît dans le navigateur. Un terminal y est ouvert pour tester l'interaction (`ls /opt/noVNC`).

![Bureau XFCE dans le navigateur](images/54-novnc-bureau-navigateur.png)

### Stabilité du service

```bash
vncserver -list
sudo ss -tlnp | grep 6080
```

La session VNC `:2` et websockify sont actifs :

![État des services](images/55-novnc-etat-services.png)

VNC et noVNC ayant été lancés à la main, ils ne sont pas configurés pour redémarrer automatiquement avec la machine : il faudrait pour cela des unités `systemd`.


# Récapitulatif des tunnels

| Service | Port serveur | Tunnel (depuis Windows) | Accès côté client |
|---|---|---|---|
| HTTP (Apache) | 80 | `ssh -L 1024:127.0.0.1:80 makhtxr@192.168.1.97` | `http://localhost:1024` |
| MariaDB | 3306 | `ssh -L 3307:127.0.0.1:3306 makhtxr@192.168.1.97` | `mysql -h 127.0.0.1 -P 3307` |
| VNC | 5902 | `ssh -L 5902:127.0.0.1:5902 makhtxr@192.168.1.97` | TigerVNC Viewer : `localhost:5902` |
| RDP | 3389 | `ssh -L 3390:127.0.0.1:3389 makhtxr@192.168.1.97` | `mstsc /v:localhost:3390` |
| noVNC | 6080 | `ssh -L 6080:127.0.0.1:6080 makhtxr@192.168.1.97` | `http://localhost:6080/vnc.html` |

---

# Conclusion

Ce TP nous a permis de mettre en place un serveur SSH, de nous y connecter depuis un client Windows, de configurer une authentification par clés et d'utiliser des tunnels SSH pour sécuriser l'accès à plusieurs services : Web, base de données et bureau distant avec trois protocoles (VNC, RDP et noVNC).

Dans tous les cas, le même principe s'applique : le service est configuré pour n'écouter qu'en local (`127.0.0.1`), puis il est atteint à travers un tunnel SSH. Seul le port 22 est exposé sur le serveur, et le trafic, même pour des protocoles non chiffrés comme HTTP, MySQL ou VNC, est protégé sans rien modifier sur les services eux-mêmes.
