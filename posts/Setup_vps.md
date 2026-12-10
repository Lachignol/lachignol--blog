+++ 
title = "Installation et sécurisation de mon premier serveur" 
description = "Installation d'un VPS Debian, sécurisation SSH, configuration des firewalls UFW et réseau, intégration de ufw-docker et déploiement avec Coolify." 
date = 2025-04-19

[author] name = "La Chignol" email = "Pas d'email for you "

[footer] copyright = "©LaChignol"

+++

#### Voici mon guide personnel pour installer et sécuriser un premier VPS Debian 12, avant d'y déployer mes applications avec Coolify.

L'objectif est de partir d'un serveur vierge et de mettre en place une configuration relativement sécurisée :

- Création d'un utilisateur non-root.
- Authentification SSH par clé uniquement.
- Désactivation de l'accès SSH root.
- Configuration des firewalls UFW et réseau de l'hébergeur.
- Intégration de ufw-docker pour sécuriser les conteneurs Docker.
- Installation et configuration de Coolify.
- Protection avec Fail2Ban et mises à jour automatiques.
- Déploiement automatique depuis GitHub.

Pour ce tutoriel, nous utilisons Debian 12 (Bookworm). Les commandes sont également applicables à Ubuntu récent, avec quelques différences possibles selon les versions.

##### 1-Acheter et préparer un VPS.

Choisissez un VPS chez l'hébergeur de votre choix.

Pour ce tutoriel, j'utilise un VPS chez netcup.

Connectez-vous une première fois avec le compte root fourni par votre hébergeur :



```sh
ssh root@votre_ip
```

Mettre à jour le système :



```sh
apt update && apt upgrade -y
```

Installer les paquets essentiels :



```sh
apt install sudo ufw curl wget git jq openssl vim tmux fish fail2ban unattended-upgrades apt-listchanges -y
```

Vérifier que Fish est bien installé :



```sh
which fish
```

##### 2-Acheter et configurer un nom de domaine.

Dans la gestion DNS de votre nom de domaine, ajoutez les enregistrements suivants.

**Domaine principal :**

- Type : `A`
- Nom : `@`
- Contenu : IP publique de votre serveur.

**Wildcard :**

- Type : `A`
- Nom : `*`
- Contenu : IP publique de votre serveur.

Explications :

- `@` correspond au domaine racine (ex : votredomaine.com).
- `*` correspond aux sous-domaines non définis (ex : app.votredomaine.com).

Le wildcard est particulièrement pratique avec Coolify pour générer automatiquement des sous-domaines pour vos applications.

Attention : ne créez pas d'enregistrement AAAA si votre serveur ne dispose pas d'une connectivité IPv6 correctement configurée et protégée.

Vérifiez également que les enregistrements DNS pointent vers la bonne adresse IP avant de configurer Coolify.

##### 3-Créer un utilisateur non-root.

Il est fortement déconseillé d'utiliser directement le compte root pour administrer quotidiennement son serveur.

Nous allons donc créer un utilisateur dédié avec les permissions sudo.

Créer l'utilisateur :



```sh
useradd -m -s /bin/fish votre_user
usermod -aG sudo votre_user
passwd votre_user
```

Explications :

- `useradd -m` crée l'utilisateur et son répertoire personnel.
- `-s /bin/fish` définit Fish comme shell.
- `usermod -aG sudo` ajoute l'utilisateur au groupe sudo.
- `passwd` définit son mot de passe.

Déconnectez-vous :



```sh
exit
```

Connectez-vous avec votre nouvel utilisateur :



```sh
ssh votre_user@votre_ip
```

Vérifiez les permissions sudo :



```sh
sudo whoami
```

Résultat attendu :



```text
root
```

À partir de maintenant, utilisez votre compte personnel pour administrer le serveur.

##### 4-Configurer les clés SSH.

Nous allons maintenant configurer une authentification par clé SSH.

L'objectif est de ne plus utiliser de mot de passe pour se connecter au serveur.

Sur votre machine locale (pas sur le VPS), générez une clé :



```sh
ssh-keygen -t ed25519 -C "votre_email@domaine.com"
```

Je recommande de protéger la clé privée avec une passphrase.

Copiez ensuite la clé publique sur le serveur :



```sh
ssh-copy-id -i ~/.ssh/id_ed25519.pub votre_user@votre_ip
```

Testez la connexion :



```sh
ssh votre_user@votre_ip
```

Vous devriez pouvoir vous connecter sans saisir le mot de passe de votre compte Linux (la passphrase de votre clé reste éventuellement demandée).

**Important :** conservez précieusement votre clé privée et ne la transmettez jamais à quelqu'un.

##### 5-Durcir la configuration SSH.

Maintenant que notre utilisateur possède une clé SSH et les permissions sudo, nous pouvons renforcer la configuration SSH.

Ouvrir le fichier de configuration :



```sh
sudo vim /etc/ssh/sshd_config
```

Avant de modifier les paramètres, vérifiez également les éventuels fichiers de surcharge :



```sh
sudo grep -RniE '^(Include|Port|PubkeyAuthentication|PasswordAuthentication|KbdInteractiveAuthentication|PermitRootLogin|PermitEmptyPasswords|MaxAuthTries|LoginGraceTime|X11Forwarding)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```

Attention : OpenSSH peut charger des fichiers dans `/etc/ssh/sshd_config.d/` grâce à la directive `Include`. Pour certains paramètres, la première valeur rencontrée est celle qui est retenue. Il faut donc corriger les éventuelles valeurs contradictoires dans les fichiers réellement chargés.

Vérifiez ou configurez les paramètres suivants :



```text
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
```

Explications :

- `PubkeyAuthentication yes` : autorise l'authentification par clé.
- `PasswordAuthentication no` : désactive l'authentification par mot de passe.
- `KbdInteractiveAuthentication no` : désactive l'authentification interactive.
- `PermitRootLogin no` : interdit les connexions SSH directes avec root.
- `PermitEmptyPasswords no` : interdit les comptes sans mot de passe.
- `MaxAuthTries 3` : limite les tentatives d'authentification.
- `LoginGraceTime 30` : limite le temps accordé pour s'authentifier.
- `X11Forwarding no` : désactive le transfert graphique X11.

**Important :** ne désactivez jamais l'accès SSH root avant d'avoir vérifié que votre utilisateur personnel fonctionne correctement avec une clé SSH et sudo.

Vérifier la syntaxe :



```sh
sudo sshd -t
```

Si aucune erreur n'apparaît, rechargez SSH :



```sh
sudo systemctl reload ssh
```

Vérifiez les paramètres réellement appliqués :



```sh
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication'
```

Résultat attendu :



```text
permitrootlogin no
passwordauthentication no
pubkeyauthentication yes
kbdinteractiveauthentication no
```

Gardez votre session actuelle ouverte et testez une nouvelle connexion SSH avant de continuer.

**Changer le port SSH (facultatif)**

Par défaut, SSH utilise le port `22`.

Il est possible de modifier ce port afin de réduire le bruit généré par les scans automatisés.

Dans `/etc/ssh/sshd_config`, recherchez :



```text
#Port 22
```

Remplacez par exemple par :



```text
Port 2222
```

Le port `2222` est uniquement un exemple. Vous pouvez choisir un autre port disponible, compris entre 1 et 65535.

Vérifiez également qu'aucune directive `Port` contradictoire n'est définie dans les fichiers de surcharge SSH.

Avant de recharger SSH, autorisez le nouveau port dans UFW :



```sh
sudo ufw allow 2222/tcp
```

Si votre hébergeur propose un firewall réseau, ajoutez également une règle entrante autorisant ce port en TCP.

Vérifiez et rechargez SSH :



```sh
sudo sshd -t
sudo systemctl reload ssh
```

Vérifiez que le nouveau port est pris en compte :



```sh
sudo sshd -T | grep '^port'
```

Résultat attendu :



```text
port 2222
```

Testez une nouvelle connexion depuis votre ordinateur :


```sh
ssh -p 2222 votre_user@votre_ip
```

Si la connexion fonctionne correctement, vous pourrez supprimer l'ancienne règle du port 22 :


```sh
sudo ufw delete allow 22/tcp
```

Pensez également à adapter Fail2Ban et la configuration SSH du serveur dans Coolify.

**Attention :** gardez votre session SSH initiale ouverte pendant toute l'opération. En cas d'erreur, elle vous permettra de corriger la configuration sans perdre l'accès au serveur.

##### 6-Configurer le pare-feu UFW.

Nous allons maintenant appliquer une politique restrictive.

Le principe est simple : tout ce qui n'est pas explicitement autorisé est bloqué en entrée.

Définir les règles par défaut :



```sh
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Autoriser SSH :


```sh
sudo ufw allow 2222/tcp
```

Si vous disposez d'une adresse IP publique fixe, vous pouvez renforcer cette règle en autorisant uniquement votre IP :


```sh
sudo ufw delete allow 2222/tcp
sudo ufw allow from votre_ip_publique to any port 2222 proto tcp
```

Attention : si votre IP change, vous risquez de perdre votre accès SSH.

Si votre fournisseur d'accès ne vous attribue pas d'adresse IP fixe, conservez l'accès SSH public, mais protégez-le avec les clés SSH, la désactivation de root et Fail2Ban.

Autoriser les applications web :



```sh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Nous n'ouvrons volontairement pas les ports suivants :

- `8000` : accès direct au dashboard Coolify.
- `6001` : service de communication temps réel.
- `6002` : terminal web.
- `53` : inutile si le serveur ne fait pas office de serveur DNS.

Nous allons utiliser un domaine HTTPS pour accéder à Coolify plutôt que son adresse IP et son port 8000.

Activer UFW :



```sh
sudo ufw enable
```

Vérifier les règles :



```sh
sudo ufw status verbose
```

Configuration attendue :


```text
2222/tcp   ALLOW IN
80/tcp     ALLOW IN
443/tcp    ALLOW IN
```

UFW est persistant et ses règles sont restaurées automatiquement au démarrage.

##### 7-Configurer le firewall réseau de l'hébergeur.

Certains hébergeurs proposent un firewall réseau directement depuis leur interface d'administration.

Je recommande fortement de l'utiliser en complément d'UFW lorsqu'il est disponible.

Ce firewall permet de filtrer les connexions avant même qu'elles arrivent sur votre VPS.

Dans les règles entrantes, nous allons uniquement autoriser les ports réellement nécessaires.

| Description | Direction | Protocole | Action | Port |
| --- | --- | --- | --- | --- |
| SSH | INCOMING | TCP | ACCEPT | 2222 |
| HTTP | INCOMING | TCP | ACCEPT | 80 |
| HTTPS | INCOMING | TCP | ACCEPT | 443 |
| Tout le reste | INCOMING | ANY | DROP | Tous |

La règle `Drop all` doit être placée après les règles d'autorisation.

Pour le trafic sortant, nous conservons :

text

```text
Accept all   ACCEPT   OUTGOING   ANY
```

Cela permet au serveur d'effectuer ses connexions sortantes : téléchargement des mises à jour, accès aux dépôts GitHub, récupération des images Docker, etc.

**Exemple spécifique : netcup**

Dans mon cas, j'utilise un VPS chez netcup.

Leur interface propose notamment des règles prédéfinies :

- Mail block : bloque les connexions SMTP sortantes sur les ports 25, 465 et 587.
- Ping allow : autorise ICMP et ICMPv6 pour les requêtes ping.

Chez netcup, la configuration utilisée est :

- SSH : `2222/TCP`
- HTTP : `80/TCP`
- HTTPS : `443/TCP`
- Règle finale : `Drop all INCOMING`
- Trafic sortant : `Accept all OUTGOING`

Ces règles sont spécifiques à l'interface netcup. Les autres hébergeurs peuvent proposer des fonctionnalités différentes.

**Important :** le firewall réseau de l'hébergeur et UFW sont deux protections complémentaires.

Il faut également vérifier les règles IPv6 si votre serveur dispose d'une connectivité IPv6.

##### 8-Installer Coolify.

Nous allons maintenant installer Coolify.

Documentation officielle :

https://coolify.io/docs

Lancer le script officiel d'installation :



```sh
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | sudo bash
```

Patientez pendant l'installation.

Le script installe les composants nécessaires, notamment Docker et Coolify.

Vérifiez que Docker fonctionne :



```sh
sudo systemctl status docker
```

Vérifiez les conteneurs :



```sh
sudo docker ps
```

**Premier accès à Coolify**

Par défaut, Coolify utilise les ports suivants :

- `8000` : dashboard.
- `6001` : communication temps réel.
- `6002` : terminal web.

Comme nous avons volontairement bloqué ces ports au niveau du firewall réseau, nous allons utiliser un tunnel SSH pour accéder à l'interface sans les ouvrir publiquement.

Sur votre machine locale :



```sh
ssh -N \
-L 127.0.0.1:8000:127.0.0.1:8000 \
-L 127.0.0.1:6001:127.0.0.1:6001 \
-L 127.0.0.1:6002:127.0.0.1:6002 \
-p 2222 votre_user@votre_ip
```

Gardez cette connexion ouverte.

Dans votre navigateur, accédez à :


```text
http://127.0.0.1:8000
```

Le trafic passe alors par votre connexion SSH.

Vous n'avez donc pas besoin d'autoriser publiquement les ports 8000, 6001 et 6002, même temporairement.

Créez votre compte administrateur.

##### 9-Installer et configurer ufw-docker.

Une erreur fréquente consiste à penser qu'UFW suffit à protéger les ports des conteneurs Docker.

Ce n'est pas le cas dans toutes les configurations.

Docker configure ses propres règles réseau et peut contourner certaines règles classiques d'UFW lorsqu'il publie directement des ports de conteneurs.

Pour corriger ce problème, nous allons utiliser `ufw-docker`.

Cet utilitaire permet de faire passer le trafic destiné aux conteneurs par les règles de forwarding d'UFW.

**Installation**

Télécharger le script officiel :


```sh
sudo wget -O /usr/local/bin/ufw-docker \
https://github.com/chaifeng/ufw-docker/raw/master/ufw-docker
```

Rendre le script exécutable :


```sh
sudo chmod +x /usr/local/bin/ufw-docker
```

Installer les règles nécessaires :


```sh
sudo ufw-docker install
```

Cette commande :

- Sauvegarde le fichier `/etc/ufw/after.rules`.
- Ajoute les règles nécessaires à l'intégration entre UFW et Docker.
- Permet à UFW de filtrer les connexions destinées aux conteneurs.

Le script prend également en charge IPv6 et peut mettre à jour `/etc/ufw/after6.rules` lorsque nécessaire.

Vérifier l'installation :


```sh
sudo ufw-docker check
```

Redémarrer UFW pour appliquer les règles :


```sh
sudo systemctl restart ufw
```

**Installer la persistance au redémarrage (sans cron)**

La version actuelle de ufw-docker propose une commande dédiée pour installer son service systemd.

Ce service permet de recharger les règles de firewall lorsque Docker redémarre.

Installer le service :

sh

```sh
sudo ufw-docker install-service
```

Activer le service :

sh

```sh
sudo systemctl enable --now ufw-docker
```

Vérifier son fonctionnement :

sh

```sh
sudo systemctl status ufw-docker
```

Vérifier son activation au démarrage :

sh

```sh
sudo systemctl is-enabled ufw-docker
```

Résultat attendu :

text

```text
enabled
```

Il n'est donc pas nécessaire de créer un cron ou un script personnel pour réappliquer les règles après chaque redémarrage de Docker.

**Important :** `install --system` et `install-service` sont deux commandes différentes.

- `install --system` installe le script et sa page de manuel.
- `install-service` installe le service systemd chargé de recharger les règles.

**Gestion des règles Docker**

Quelques commandes utiles :

Afficher les règles :

sh

```sh
sudo ufw-docker status
```

Afficher les règles d'un conteneur :

sh

```sh
sudo ufw-docker list nom_du_conteneur
```

Autoriser un port pour un conteneur :

sh

```sh
sudo ufw-docker allow nom_du_conteneur 80/tcp
```

Supprimer cette autorisation :

sh

```sh
sudo ufw-docker delete allow nom_du_conteneur 80/tcp
```

Si l'adresse IP d'un conteneur change après une recréation, vous pouvez recharger les règles :

sh

```sh
sudo ufw-docker reload
```

Le service systemd prend en charge le redémarrage de Docker. En revanche, si Coolify recrée uniquement un conteneur sans redémarrer le daemon Docker, pensez à vérifier et recharger les règles correspondantes.

Documentation :

https://github.com/chaifeng/ufw-docker

##### 10-Configurer les règles ufw-docker pour Coolify.

Maintenant que ufw-docker est installé, nous allons configurer les règles permettant aux conteneurs Coolify de recevoir le trafic nécessaire.

Avec Coolify, le trafic public des applications passe normalement par le conteneur proxy.

Par défaut, celui-ci porte généralement le nom :

text

```text
coolify-proxy
```

Vérifiez son existence :

sh

```sh
sudo docker ps --filter name=coolify-proxy
```

Vérifiez également ses ports :

sh

```sh
sudo docker ps --format "table {{.Names}}\t{{.Ports}}"
```

Si le proxy n'est pas encore démarré, démarrez-le depuis Coolify dans Servers \> votre serveur \> Proxy.

**Autoriser HTTP et HTTPS**

Si le conteneur proxy s'appelle bien `coolify-proxy`, ajoutez les règles suivantes :

sh

```sh
sudo ufw-docker allow coolify-proxy 80/tcp
sudo ufw-docker allow coolify-proxy 443/tcp
```

Attention : les ports indiqués correspondent aux ports internes du conteneur et non nécessairement aux ports publiés sur l'hôte.

Ces règles autorisent uniquement les ports 80 et 443 du conteneur proxy concerné.

Elles évitent d'autoriser indistinctement tous les conteneurs qui pourraient utiliser les mêmes ports.

**Vérifier les règles**

Afficher les règles ufw-docker :

sh

```sh
sudo ufw-docker status
```

Afficher les règles du proxy :

sh

```sh
sudo ufw-docker list coolify-proxy
```

Vérifier également les règles UFW :

sh

```sh
sudo ufw status numbered
```

**Gestion des changements de conteneurs**

Coolify peut recréer son proxy lors d'une mise à jour ou d'une modification de configuration.

Si le conteneur est recréé et que son adresse IP change, vérifiez les règles correspondantes :

sh

```sh
sudo ufw-docker reload
sudo ufw-docker list coolify-proxy
```

Le service systemd installé précédemment permet de recharger les règles lors du redémarrage de Docker. La commande `reload` permet de les actualiser manuellement après une recréation de conteneur.

**Important :** ne créez pas de règles pour les ports 8000, 6001 et 6002 sans nécessité.

L'objectif est de conserver l'accès à l'administration Coolify via le proxy HTTPS, sans exposer directement les ports d'administration.

Si votre proxy utilise d'autres ports internes, adaptez les règles à sa configuration réelle.

##### 11-Configurer le domaine et le proxy Coolify.

Maintenant que notre installation fonctionne, nous allons configurer le domaine d'administration.

**Paramètres de l'instance**

Dans les paramètres de Coolify :

- Instance name : `Coolify`
- Instance domain : `https://coolify.votredomaine.com`

Vous pouvez choisir le sous-domaine que vous souhaitez pour votre interface d'administration.

Par exemple :

text

```text
https://admin.mondomaine.com
```

Configurez également le proxy de Coolify pour qu'il utilise ce domaine.

**Configuration du proxy**

Dans l'onglet Servers :

- Vérifiez que le serveur est correctement configuré.
- Vérifiez que le proxy est démarré.
- Vérifiez que le proxy utilise les ports 80 et 443.
- Configurez votre domaine wildcard pour les applications.

Par exemple :

text

```text
*.mondomaine.com
```

Les applications pourront ainsi être accessibles via leurs propres sous-domaines.

Pour les certificats wildcard, prévoyez une validation DNS adaptée si vous souhaitez obtenir un certificat couvrant tous les sous-domaines.

**Vérifier l'accès HTTPS**

Une fois le domaine configuré, vérifiez que :

- Le domaine pointe vers votre VPS.
- Le proxy Coolify est démarré.
- Le certificat HTTPS est correctement généré.
- Le dashboard est accessible via son domaine.
- Les fonctionnalités temps réel et le terminal fonctionnent.

Documentation :

[https://coolify.io/docs/core/networking-in-coolify](<https://coolify.io/docs/core/networking-in-coolify>)

##### 12-Configurer l'utilisateur SSH de Coolify.

Un point important : même si nous utilisons un utilisateur personnel non-root pour administrer le serveur, Coolify doit également disposer d'un accès SSH pour gérer les applications et les services.

Je recommande de créer un utilisateur dédié à Coolify.

La documentation officielle propose une configuration non-root, qui nécessite néanmoins des permissions sudo sans mot de passe.

**Créer l'utilisateur dédié**

Sur le serveur :

sh

```sh
sudo useradd --create-home --user-group --shell /bin/bash --password 'NP' cooluser
```

Vérifier son état :

sh

```sh
sudo passwd -S cooluser
```

Le statut doit être `P` et non `L`.

**Configurer sudo sans mot de passe**

Créer le fichier sudoers :

sh

```sh
echo 'cooluser ALL=(ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/cooluser
```

Définir les permissions :

sh

```sh
sudo chmod 440 /etc/sudoers.d/cooluser
```

Vérifier :

sh

```sh
sudo visudo -cf /etc/sudoers.d/cooluser
```

Tester :

sh

```sh
sudo su - cooluser -c 'sudo -n whoami'
```

Résultat attendu :

text

```text
root
```

**Créer une clé SSH dédiée dans Coolify**

Dans le dashboard Coolify :

1. Ouvrez Keys & Tokens.
2. Accédez à Private Keys.
3. Cliquez sur New private key.
4. Sélectionnez Generate ED25519.
5. Donnez un nom à la clé.
6. Copiez la clé publique.

Ne mettez pas de passphrase sur cette clé : Coolify doit pouvoir l'utiliser automatiquement.

**Ajouter la clé publique au serveur**

Sur le serveur :

sh

```sh
sudo install -d -m 700 -o cooluser -g cooluser /home/cooluser/.ssh
```

Ouvrez le fichier :

sh

```sh
sudo vim /home/cooluser/.ssh/authorized_keys
```

Collez la clé publique générée dans Coolify.

Appliquez les permissions :

sh

```sh
sudo chown cooluser:cooluser /home/cooluser/.ssh/authorized_keys
sudo chmod 600 /home/cooluser/.ssh/authorized_keys
```

**Configurer le serveur dans Coolify**

Dans Servers, configurez la connexion avec :

- User : `cooluser`
- Port SSH : `2222`
- Private Key : la clé générée dans Coolify.
- IP : l'adresse de votre serveur.

Validez la connexion.

Coolify doit indiquer que le serveur est accessible et validé.

**Important :** cette fonctionnalité non-root de Coolify est documentée comme expérimentale. L'utilisateur dispose toujours de privilèges root via sudo. Il faut donc protéger sa clé privée comme un accès administrateur.

Ne modifiez pas arbitrairement les permissions de `/data/coolify` si le répertoire existe déjà. Coolify utilise des permissions spécifiques pour ses données et ses conteneurs.

Documentation :

[https://coolify.io/docs/core/infrastructure/servers/non-root-user](<https://coolify.io/docs/core/infrastructure/servers/non-root-user>)

##### 13-Sécuriser l'accès à Coolify.

Maintenant que notre domaine est configuré et que le proxy fonctionne, nous pouvons conserver l'accès à Coolify via son domaine HTTPS.

L'objectif est d'éviter que l'on puisse accéder à :

text

```text
http://votre_ip:8000
```

Mais uniquement à :

text

```text
https://coolify.votredomaine.com
```

**Fermeture des ports d'administration**

Les ports suivants ne sont pas autorisés dans le firewall réseau :

- `8000`
- `6001`
- `6002`

Ils ne sont donc pas accessibles publiquement.

Le proxy Coolify permet de faire passer les fonctionnalités du dashboard, les mises à jour en temps réel et le terminal par les ports web habituels.

**Important :** vérifiez que toutes les fonctionnalités fonctionnent correctement via le domaine HTTPS avant de considérer les ports d'administration comme définitivement fermés.

Je recommande également :

- D'activer la double authentification ou les passkeys sur Coolify si disponibles.
- D'utiliser un mot de passe administrateur unique et robuste.
- De limiter le nombre de comptes administrateurs.
- De ne jamais partager les accès API.
- De conserver les secrets GitHub dans les paramètres prévus à cet effet.

Vous pouvez également utiliser Cloudflare devant vos applications pour ajouter une protection WAF et une limitation des requêtes.

Attention : si vous mettez en place des restrictions supplémentaires sur le dashboard, veillez à laisser passer les requêtes webhook GitHub.

##### 14-Sécuriser Docker et les conteneurs.

Nous avons installé ufw-docker pour mieux gérer le filtrage du trafic destiné aux conteneurs Docker.

Notre stratégie est maintenant de :

- Bloquer publiquement les ports 8000, 6001 et 6002 via le firewall réseau de l'hébergeur lorsqu'il est disponible.
- Autoriser les ports 80 et 443 vers le proxy Coolify.
- Ne pas exposer directement les bases de données.
- Ne pas ouvrir de ports supplémentaires sans nécessité.
- Vérifier régulièrement les ports publiés par Docker.

**Vérifier les ports en écoute**

Sur le serveur :

sh

```sh
sudo ss -tulpn
```

Pour inspecter les ports publiés par Docker :

sh

```sh
sudo docker ps --format "table {{.Names}}\t{{.Ports}}"
```

Vérifiez qu'aucun service d'administration ou base de données n'est accessible publiquement.

**Important :** les ports publiés par Docker peuvent contourner les règles classiques d'UFW. C'est pour cette raison que nous utilisons ufw-docker et le firewall réseau de l'hébergeur.

Ne désactivez pas la gestion iptables de Docker pour contourner ce problème.

Documentation Docker :

https://docs.docker.com/engine/network/packet-filtering-firewalls/

##### 15-Installer et configurer Fail2Ban.

Même si SSH utilise maintenant une authentification par clé, Fail2Ban reste une protection supplémentaire intéressante.

Il permet notamment de bloquer automatiquement les adresses IP qui effectuent trop de tentatives de connexion échouées.

Installer Fail2Ban :

sh

```sh
sudo apt install fail2ban -y
```

Créer un fichier de configuration dédié :

sh

```sh
sudo vim /etc/fail2ban/jail.d/sshd.local
```

Ajouter :

ini

```ini
[sshd]
enabled = true
backend = systemd
port = 2222
maxretry = 5
findtime = 10m
bantime = 1h
```

Explications :

- `enabled` : active la protection SSH.
- `backend` : utilise les journaux systemd.
- `port` : port SSH surveillé. Il doit correspondre à celui configuré dans SSH.
- `maxretry` : nombre de tentatives autorisées.
- `findtime` : période pendant laquelle les tentatives sont comptabilisées.
- `bantime` : durée du bannissement.

Vérifier la configuration :

sh

```sh
sudo fail2ban-client -t
```

Activer et redémarrer Fail2Ban :

sh

```sh
sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban
```

Vérifier le fonctionnement :

sh

```sh
sudo fail2ban-client status
```

Puis :

sh

```sh
sudo fail2ban-client status sshd
```

Vous pouvez également consulter les journaux :

sh

```sh
sudo journalctl -u fail2ban --since "24 hours ago"
```

Si vous effectuez des tests de connexion échoués, vérifiez que Fail2Ban les comptabilise correctement.

Un compteur à zéro ne signifie pas nécessairement qu'il ne fonctionne pas : il faut que les événements soient bien détectés par le filtre SSH.

##### 16-Configurer les mises à jour automatiques de sécurité.

Un serveur doit être régulièrement mis à jour.

Nous allons utiliser `unattended-upgrades` afin d'automatiser les mises à jour de sécurité.

Installer les paquets :

sh

```sh
sudo apt install unattended-upgrades apt-listchanges -y
```

Activer les mises à jour automatiques :

sh

```sh
sudo dpkg-reconfigure -plow unattended-upgrades
```

Vérifier le fonctionnement :

sh

```sh
systemctl status unattended-upgrades
```

Je recommande également de vérifier régulièrement les mises à jour disponibles :

sh

```sh
sudo apt update
sudo apt list --upgradable
```

Attention : les mises à jour automatiques ne remplacent pas une maintenance régulière du serveur. Vérifiez notamment les redémarrages nécessaires après certaines mises à jour.

##### 17-Configurer les déploiements automatiques GitHub.

Maintenant que Coolify est accessible via son domaine HTTPS, nous pouvons vérifier que les déploiements automatiques fonctionnent.

**Configuration de GitHub App**

Dans Coolify, configurez votre GitHub App et associez-la à votre dépôt.

Les événements GitHub permettront à Coolify de détecter les modifications du dépôt.

**Activation des déploiements automatiques**

Dans votre application Coolify :

1. Ouvrez Advanced.
2. Accédez à Deployment.
3. Vérifiez que l'option `Deploy on push (webhooks)` est activée.
4. Vérifiez que la branche configurée correspond à celle que vous souhaitez déployer.

**Tester le déploiement**

Effectuez une modification sur votre dépôt GitHub et poussez-la :

sh

```sh
git add .
git commit -m "test deployment"
git push
```

Coolify doit recevoir l'événement et lancer automatiquement un nouveau déploiement.

Vous pouvez vérifier le résultat dans les Deployment Logs de votre application.

Si le déploiement ne démarre pas, vérifiez également les dernières livraisons de webhook dans les paramètres GitHub du dépôt.

**Important :** les webhooks GitHub doivent rester accessibles publiquement via HTTPS. C'est pour cette raison que nous conservons le port 443 ouvert.

Documentation :

https://coolify.io/docs/applications/deployments/automatic-deployments

##### 18-Vérifier la configuration finale du serveur.

Avant de considérer le serveur comme correctement configuré, vérifions les différents points.

**Vérification SSH**

sh

```sh
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication|port'
```

Résultat attendu :

text

```text
port 2222
permitrootlogin no
passwordauthentication no
pubkeyauthentication yes
kbdinteractiveauthentication no
```

**Vérification UFW**

sh

```sh
sudo ufw status verbose
```

Les ports entrants attendus sont :

text

```text
2222/tcp
80/tcp
443/tcp
```

**Vérification ufw-docker**

sh

```sh
sudo ufw-docker check
sudo ufw-docker status
sudo ufw-docker list coolify-proxy
```

Vérifier le service systemd :

sh

```sh
sudo systemctl status ufw-docker
sudo systemctl is-enabled ufw-docker
```

**Vérification Fail2Ban**

sh

```sh
sudo fail2ban-client status sshd
```

**Vérification des services**

sh

```sh
sudo systemctl --failed
```

**Vérification des ports en écoute**

sh

```sh
sudo ss -tulpn
```

**Vérification des ports publiés par Docker**

sh

```sh
sudo docker ps --format "table {{.Names}}\t{{.Ports}}"
```

**Vérification depuis l'extérieur**

Depuis une machine extérieure au serveur, vérifiez les ports publics.

Vous pouvez utiliser nmap :

sh

```sh
nmap -Pn -p 22,80,443,8000,6001,6002 votre_ip
```

Les seuls ports TCP que nous souhaitons exposer sont :

text

```text
2222/tcp
80/tcp
443/tcp
```

Les ports suivants doivent être inaccessibles publiquement :

text

```text
22/tcp
8000/tcp
6001/tcp
6002/tcp
```

Vérifiez également qu'aucun autre port publié par Docker n'est accessible.

Pensez à vérifier IPv4 et IPv6 si les deux sont configurés.

**Tester le fonctionnement après redémarrage**

Pour terminer, je recommande de tester le comportement après un redémarrage du serveur.

Avant cela, assurez-vous de disposer d'un accès console chez votre hébergeur et gardez une solution de récupération en cas de problème SSH.

Redémarrer :

sh

```sh
sudo reboot
```

Après le redémarrage, vérifiez :

sh

```sh
sudo systemctl status docker
sudo systemctl status ufw
sudo systemctl status ufw-docker
sudo systemctl status fail2ban
```

Puis :

sh

```sh
sudo ufw-docker check
sudo ufw-docker status
```

Vérifiez enfin que :

- SSH fonctionne sur le port 2222.
- Coolify est accessible via son domaine HTTPS.
- Le proxy est démarré.
- Les applications sont accessibles.
- Les règles ufw-docker sont toujours présentes.
- Les ports d'administration ne sont toujours pas accessibles publiquement.

Si le proxy a été recréé après le redémarrage, vérifiez également ses règles avec `ufw-docker list coolify-proxy`.

##### 19-Quelques bonnes pratiques supplémentaires.

Quelques recommandations pour aller encore plus loin :

- Activer la double authentification sur GitHub et Coolify.
- Ne jamais utiliser root pour les opérations quotidiennes.
- Supprimer les services inutilisés.
- Ne jamais exposer directement une base de données sur Internet.
- Effectuer des sauvegardes régulières et les stocker hors du VPS.
- Vérifier régulièrement les journaux système.
- Surveiller les ports exposés par Docker.
- Maintenir Coolify, Docker et le système à jour.
- Limiter les permissions des utilisateurs et des conteneurs.
- Tester régulièrement la restauration des sauvegardes.
- Utiliser un WAF pour protéger les applications accessibles publiquement.
- Vérifier régulièrement les règles des firewalls UFW et de l'hébergeur.
- Vérifier que le service ufw-docker est activé.
- Vérifier les règles après les mises à jour ou recréations de conteneurs.
- Ne jamais stocker de clés privées ou de secrets dans un dépôt Git public.

##### Conclusion.

Avec cette configuration, nous avons considérablement réduit la surface d'exposition de notre serveur.

Notre architecture est désormais la suivante :

| Service | Accès |
| --- | --- |
| SSH | Port personnalisé, clé SSH uniquement |
| Root | Connexion SSH interdite |
| Coolify | HTTPS via un domaine dédié |
| Webhooks GitHub | Public, via HTTPS |
| Applications | HTTP / HTTPS via le proxy |
| Bases de données | Réseau privé uniquement |
| Ports d'administration | Non exposés publiquement |
| Autres services | Bloqués par défaut |

Notre stratégie repose sur plusieurs niveaux de protection :

1. Le firewall local UFW sur Debian.
2. Le firewall réseau de l'hébergeur, lorsqu'il est disponible.
3. ufw-docker pour gérer correctement le trafic réseau des conteneurs Docker.
4. Fail2Ban pour limiter les tentatives de connexion SSH.

Docker est également surveillé pour éviter qu'un conteneur expose accidentellement un service.

L'objectif est de ne rendre public que ce qui doit réellement l'être.

Et surtout, on évite de laisser traîner des interfaces d'administration sur Internet sans protection.

Parce que bon... on a déjà assez de visiteurs avec les bots qui scannent Internet toutes les cinq minutes.

sh

```sh
sudo laissez_mon_serveur_tranquile !!
```
