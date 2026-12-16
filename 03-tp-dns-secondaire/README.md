# TP DNS : serveur secondaire `ns2` pour `groupe3.lab`

**Université Cheikh Anta Diop – École Supérieure Polytechnique**
Département Génie Informatique – Licence 3 GLSI A – Module : Service réseau avancé
Enseignant : Dr. KEBA GUEYE – Année 2026-2027

**Binôme :**

* Aissata AMETTI : serveur primaire `ns1` (192.168.3.10), DHCP Kea, zones
* El Hadji Makhtar DRAMÉ : serveur secondaire `ns2` (192.168.3.11), objet de ce compte rendu

> Ce compte rendu décrit uniquement la partie `ns2`. Les captures prises sur la machine d'Aissata (`aissata@machineAmetti`, `client1`) sont indiquées comme telles. Aucune clé ni mot de passe n'apparaît dans ce dépôt.

---

## Sommaire

1. [Mon rôle dans le binôme](#1-mon-rôle-dans-le-binôme)
2. [Réseau ZeroTier](#2-réseau-zerotier)
3. [Configuration de named.conf.options](#3-configuration-de-namedconfoptions)
4. [Zones secondaires](#4-zones-secondaires)
5. [Transfert et propagation](#5-transfert-et-propagation)
6. [Pare-feu (ufw)](#6-pare-feu-ufw)
7. [Sécurité : TSIG](#7-sécurité--tsig)
8. [Test de haute disponibilité](#8-test-de-haute-disponibilité)
9. [Difficultés rencontrées](#9-difficultés-rencontrées)
10. [Conclusion](#10-conclusion)

---

## 1. Mon rôle dans le binôme

Le domaine du TP est `groupe3.lab`, sur le réseau `192.168.3.0/24`. Aissata a configuré le serveur primaire `ns1`. Mon rôle était de déployer le serveur **secondaire** `ns2` : j'ai installé **BIND9** sur ma VM Ubuntu (VirtualBox), qui a l'adresse **192.168.3.11**.

Un serveur secondaire ne contient pas de fichiers de zone écrits à la main. Il les **copie depuis le primaire** par transfert de zone. Si `ns1` tombe en panne, `ns2` continue de répondre aux clients.

| Machine | Adresse IP | Rôle |
|---|---|---|
| ns1 | 192.168.3.10 | serveur DNS primaire (Aissata) |
| ns2 | 192.168.3.11 | serveur DNS secondaire (moi) |

---

## 2. Réseau ZeroTier

Aissata et moi ne sommes pas sur le même réseau physique. Nous avons donc relié nos machines avec **ZeroTier**, un réseau virtuel qui se comporte comme un réseau local. J'ai rejoint le réseau `groupe3-lab` avec :

```bash
sudo zerotier-cli join 743993800fce97ee
sudo zerotier-cli listnetworks
```

Juste après le `join`, le statut est `ACCESS_DENIED`. C'est normal : Aissata doit d'abord autoriser ma machine dans l'interface de gestion du réseau, avec l'adresse `192.168.3.11`.

![Rejoindre le réseau ZeroTier](images/01-ns2-zerotier-join.png)

Une fois autorisée, l'interface `zt6q3f2f7b` reçoit l'adresse `192.168.3.11/24`. Un `ping` vers `ns1` donne 4 paquets reçus sur 4, avec un temps moyen d'environ 23 ms.

```bash
ip -br a
ping -c 4 192.168.3.10
```

![Adresse de ns2 et ping vers ns1](images/02-ns2-ip-ping-ns1.png)

---

## 3. Configuration de named.conf.options

Le fichier `/etc/bind/named.conf.options` règle le comportement général du serveur. Voici le rôle des directives importantes pour `ns2` :

| Directive | Rôle |
|---|---|
| `listen-on` | adresses sur lesquelles `named` écoute (ici l'adresse ZeroTier `192.168.3.11` et le local) |
| `allow-query` | machines autorisées à poser des questions DNS |
| `recursion` | autorise ou non le serveur à résoudre à la place du client les noms hors de ses zones |
| `forwarders` | serveurs vers lesquels sont envoyées les questions inconnues (par exemple `8.8.8.8`) |
| `allow-transfer { none; };` | **personne** ne peut copier les zones depuis `ns2` |
| `version "Non disponible";` | masque la version de BIND, pour ne pas aider un attaquant |

<!-- À COMPLÉTER : vérifier ces valeurs avec `sudo cat /etc/bind/named.conf.options` sur ns2 et ajuster le tableau si besoin. -->

La ligne la plus importante pour la sécurité de `ns2` est `allow-transfer { none; };`. Un serveur secondaire n'a pas à servir de source de transfert. Nous l'avons ajoutée après avoir constaté que `ns2` acceptait le transfert de zone pour n'importe qui (voir la [partie 5](#test-de-sécurité-axfr)).

```bash
sudo grep -n "allow-transfer" /etc/bind/named.conf.options
```

![allow-transfer { none; } sur ns2](images/03-ns2-allow-transfer-none.png)

Le service `named` est actif et activé au démarrage :

```bash
sudo systemctl status named --no-pager
```

![Statut de named sur ns2](images/04-ns2-named-status.png)

---

## 4. Zones secondaires

Dans `/etc/bind/named.conf.local`, je déclare deux zones de type `secondary` : la zone directe `groupe3.lab` et la zone inverse `3.168.192.in-addr.arpa`. Pour chacune, `primaries` indique le serveur d'où ns2 copie les données : `ns1` (`192.168.3.10`).

```
zone "groupe3.lab" {
        type secondary;
        primaries { 192.168.3.10; };
        file "db.groupe3.lab";
};

zone "3.168.192.in-addr.arpa" {
        type secondary;
        primaries { 192.168.3.10; };
        file "db.192.168.3";
};
```

![named.conf.local de ns2](images/05-ns2-named-conf-local.png)

Je vérifie la syntaxe avec `named-checkconf`, puis je redémarre le service :

```bash
sudo named-checkconf
sudo systemctl restart named
systemctl status named --no-pager
```

![named-checkconf et redémarrage](images/06-ns2-checkconf-restart.png)

### Où sont stockés les fichiers de zone reçus ?

Dans `/var/cache/bind`. J'utilise des noms de fichier relatifs (`db.groupe3.lab`), et BIND les place dans son répertoire de travail (`directory`), qui est `/var/cache/bind` sur Debian et Ubuntu. Ce répertoire appartient à l'utilisateur `bind`, avec les droits d'écriture. C'est important : `named` doit pouvoir **écrire** les zones reçues. Le dossier `/etc/bind`, lui, sert aux fichiers de configuration, et `named` n'y écrit pas.

```bash
sudo ls -l /var/cache/bind
```

![Fichiers de zone reçus dans /var/cache/bind](images/07-ns2-zones-recues.png)

On y voit `db.groupe3.lab` et `db.192.168.3`, créés au moment du transfert. Les fichiers `db.glsi.ns2` et `db.inv.ns2` semblent venir d'un TP précédent.

---

## 5. Transfert et propagation

### Comment `ns2` reçoit la zone

1. Au démarrage de `ns2`, il contacte `ns1` (le `primaries`) et lui demande la zone par un transfert complet (**AXFR**).
2. Quand la zone change sur `ns1`, celui-ci envoie une notification (`notify`) à `ns2`.
3. `ns2` compare le **numéro de série** du SOA de `ns1` avec le sien. Si celui de `ns1` est plus grand, il redemande la zone.

Le numéro de série est donc essentiel : **il faut l'augmenter à chaque modification** de la zone sur `ns1`, sinon `ns2` ne recopie rien.

### `ns2` répond

Le SOA de `ns2` correspond à celui de `ns1` (série `2026121601`), et `ns2` résout `srv-web.groupe3.lab` en `192.168.3.20` :

```bash
dig @192.168.3.11 groupe3.lab SOA +short
dig @192.168.3.11 srv-web.groupe3.lab +short
```

![ns2 répond aux requêtes](images/08-ns2-dig-soa.png)

### Test de propagation

Le test s'est fait avec Aissata :

1. **Avant** : `ns2` est au serial `2026121601` et ne connaît pas encore `test.groupe3.lab` (la réponse est vide). *(Capture prise sur la machine d'Aissata.)*

   ![Avant : ns2 ne connaît pas test.groupe3.lab](images/09-propagation-avant.png)

2. Aissata ajoute l'enregistrement `test` sur `ns1`, passe le serial à `2026121604` et recharge la zone avec `rndc reload`. `ns1` et `ns2` répondent alors avec le **même serial**. *(Capture prise sur la machine d'Aissata.)*

   ![ns1 et ns2 au même serial](images/10-propagation-serial.png)

3. De mon côté, je peux aussi **forcer** le transfert sur `ns2`, puis vérifier le serial :

   ```bash
   sudo rndc retransfer groupe3.lab
   sleep 3
   dig @192.168.3.11 groupe3.lab SOA +short
   ```

   ![Transfert forcé sur ns2](images/11-propagation-retransfer.png)

Résultat : le serial `2026121604` arrive bien sur `ns2`.

### Test de sécurité AXFR

Un test `dig @... groupe3.lab AXFR` depuis la machine d'Aissata a révélé un défaut : `ns1` refuse le transfert (`Transfer failed`), mais **`ns2` donnait toute la zone** (13 enregistrements) à n'importe quelle machine du réseau. Un attaquant pourrait ainsi dresser la carte complète du domaine. *(Capture prise sur la machine d'Aissata.)*

![ns2 acceptait l'AXFR (défaut)](images/12-axfr-ns2-ouvert.png)

Correction : ajout de `allow-transfer { none; };` dans les options de `ns2` (voir [partie 3](#3-configuration-de-namedconfoptions)).

---

## 6. Pare-feu (ufw)

Pendant les tests, `dig @192.168.3.11` depuis la machine d'Aissata restait sans réponse (`communications error ... timed out`), alors que `ping 192.168.3.11` fonctionnait et que le chemin ZeroTier était direct. Le réseau n'était donc pas en cause.

Le diagnostic était côté `ns2` :

* `ss -ltnp | grep :53` : `named` écoute bien sur `192.168.3.11:53`.
* `ufw status` : le port **53 n'était ouvert que pour `192.168.1.0/24`**, l'ancien réseau de la VM. Les requêtes venant de `192.168.3.0/24` étaient bloquées.

![ufw de ns2 avant la correction](images/13-ufw-ns2-avant.png)

Correction : ouvrir le port 53 (UDP pour les requêtes, TCP pour les gros paquets et les transferts) pour le réseau du TP.

```bash
sudo ufw allow from 192.168.3.0/24 to any port 53 proto udp
sudo ufw allow from 192.168.3.0/24 to any port 53 proto tcp
sudo ufw status
```

![ufw de ns2 après la correction](images/14-ufw-ns2-apres.png)

---

## 7. Sécurité : TSIG

### À quoi sert la clé

Une clé **TSIG** (*Transaction SIGnature*) permet à deux serveurs DNS de s'authentifier avec un secret partagé. Les transferts de zone entre `ns1` et `ns2` sont signés avec cette clé. Seul celui qui la possède peut copier la zone. Sans elle, le transfert est refusé.

La clé `transfert-ns1-ns2` (algorithme `hmac-sha256`) a été générée par Aissata avec `tsig-keygen`. Je l'ai reçue et placée dans `/etc/bind/transfert.key` **sans jamais afficher son contenu** (pas de `cat`, pas de capture d'écran du fichier).

### Vérifier la clé sans l'afficher

Pour savoir que nos deux copies de la clé sont identiques, nous comparons une **empreinte** du secret, jamais le secret lui-même :

```bash
sudo grep -oP 'secret "\K[^"]+' /etc/bind/transfert.key | sha256sum
```

Aissata exécute la même commande sur `ns1`. Si les deux empreintes sont égales, les clés sont identiques.

![Empreinte du secret sur ns2](images/15-tsig-hash-ns2.png)

> La clé reste privée : aucune copie n'est publiée dans ce dépôt.

### Configuration sur `ns2`

Dans `named.conf.local`, j'inclus le fichier de clé et je déclare que les échanges avec `ns1` utilisent cette clé (`server ... keys`) :

```
include "/etc/bind/transfert.key";

server 192.168.3.10 {
        keys { transfert-ns1-ns2; };
};
```

Les zones secondaires restent les mêmes. Je vérifie, je redémarre et je force un transfert :

```bash
sudo named-checkconf
sudo systemctl restart named
sudo rndc retransfer groupe3.lab
```

![Configuration TSIG sur ns2](images/16-tsig-conf-ns2.png)

### Résultat

* **Sans la clé**, un `dig @192.168.3.10 groupe3.lab AXFR` échoue (`Transfer failed`). *(Capture prise sur la machine d'Aissata.)*

  ![AXFR sans clé](images/17-tsig-sans-cle.png)

* **Avec la clé**, le transfert fonctionne. La propagation continue : après un nouveau changement, `ns1` et `ns2` affichent le même serial `2026121605`. *(Capture prise sur la machine d'Aissata.)*

  ![Propagation avec TSIG](images/18-tsig-propagation.png)

---

## 8. Test de haute disponibilité

Le but d'un serveur secondaire est de continuer à répondre quand le primaire est arrêté. Test réalisé avec Aissata :

1. Sur `ns1`, arrêt du service :

   ```bash
   sudo systemctl stop named
   systemctl is-active named      # inactive
   ```

   ![ns1 arrêté](images/19-arret-ns1.png)

2. Sur `client1` (qui utilise `ns1` puis `ns2` comme serveurs DNS) :

   ```bash
   dig @192.168.3.10 groupe3.lab SOA +time=2 +tries=1   # connection refused
   dig srv-web.groupe3.lab +short
   ping -c 2 srv-web
   ```

   La requête vers `ns1` est refusée (`connection refused`). Pourtant `dig srv-web.groupe3.lab` renvoie `192.168.3.20` et le `ping srv-web` fonctionne : après les échecs avec `ns1`, le client a interrogé **`ns2`**, qui a pris le relais.

   ![client1 résout via ns2](images/20-client1-resout-via-ns2.png)

3. `ns1` a ensuite été redémarré.

Le serveur secondaire remplit son rôle : le service DNS reste disponible malgré la panne du primaire.

---

## 9. Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| `dig` vers `ns2` sans réponse (timeout), alors que `ping` fonctionne | Le port 53 n'était ouvert dans `ufw` que pour `192.168.1.0/24` | Ouvrir le port 53 (UDP et TCP) pour `192.168.3.0/24` |
| `ns2` donnait la zone entière à n'importe qui (AXFR) | Aucune restriction de transfert sur `ns2` | `allow-transfer { none; };` dans les options de `ns2` |
| Après `join`, ZeroTier affiche `ACCESS_DENIED` | Ma machine n'était pas encore autorisée | Aissata autorise la machine dans l'interface ZeroTier |
| Un secret TSIG est apparu sur une capture d'Aissata | Le fichier de clé avait été affiché dans le terminal | Nouvelle clé, transmise sans l'afficher. La capture n'est pas dans le dépôt. |

---

## 10. Conclusion

J'ai déployé `ns2` comme serveur DNS secondaire de `groupe3.lab` : installation de BIND9, rattachement au réseau ZeroTier, zones directe et inverse de type `secondary`, transferts depuis `ns1`, propagation vérifiée par le numéro de série. Les tests ont aussi mis en évidence trois points : le pare-feu doit autoriser le port 53 du bon réseau, il faut interdire les transferts de zone sur le secondaire, et une clé TSIG protège les échanges entre les deux serveurs. Enfin, l'arrêt de `ns1` a montré que `ns2` assure la continuité du service.

Le compte rendu complet de la partie `ns1` (zones, DHCP Kea, ACL, cache, ufw) est le travail d'Aissata AMETTI.
