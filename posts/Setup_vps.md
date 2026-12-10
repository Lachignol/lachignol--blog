+++ 
title = "Installation et sécurisation de mon premier serveur" 
description = "Installation d'un VPS Debian 12, sécurisation SSH, configuration des firewalls UFW et hébergeur, puis déploiement d'applications avec Coolify." 
date = 2025-04-19

[author] 
name = "La Chignol"

[footer] 
copyright = "© La Chignol" 

+++

Voici mon guide personnel pour installer et sécuriser un premier VPS avant d'y déployer mes applications avec Coolify.

L'objectif est de partir d'un serveur vierge et de mettre en place une configuration simple, fonctionnelle et relativement sécurisée.

Au programme :

- Installation et préparation du VPS.
- Configuration d'un nom de domaine.
- Création d'un utilisateur non-root.
- Sécurisation des connexions SSH.
- Configuration du firewall UFW.
- Configuration du firewall réseau de l'hébergeur.
- Installation de Docker et Coolify.
- Configuration du proxy et du domaine Coolify.
- Protection avec Fail2Ban.
- Mises à jour automatiques.
- Déploiements automatiques depuis GitHub.

Pour ce tutoriel, nous utilisons Debian 12 (Bookworm). Les commandes sont également applicables à Ubuntu récent, avec quelques différences selon les versions.

---

##### 1 - Acheter et préparer un VPS

Choisissez un VPS chez l'hébergeur de votre choix.

Pour ce tutoriel, j'utilise un VPS chez Netcup.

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

Vérifier que Fish est installé :


```sh
which fish
```

---

##### 2 - Acheter et configurer un nom de domaine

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

- `@` correspond au domaine racine (exemple : `mondomaine.com`).
- `*` correspond aux sous-domaines non définis (exemple : `app.mondomaine.com`).

Le wildcard est particulièrement pratique avec Coolify pour utiliser différents sous-domaines pour vos applications.

Attention : ne créez pas d'enregistrement AAAA si votre serveur ne dispose pas d'une connectivité IPv6 correctement configurée et protégée.

Vérifiez que vos enregistrements DNS pointent vers la bonne adresse IP avant de configurer Coolify.

---

##### 3 - Créer un utilisateur non-root

Il est déconseillé d'utiliser directement le compte root pour administrer quotidiennement son serveur.

Nous allons donc créer un utilisateur personnel avec les permissions sudo.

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

Vérifier les permissions sudo :


```sh
sudo whoami
```

Résultat attendu :


```text
root
```

À partir de maintenant, utilisez votre compte personnel pour administrer le serveur.

---

##### 4 - Configurer les clés SSH

Nous allons maintenant configurer une authentification par clé SSH.

L'objectif est de ne plus utiliser de mot de passe pour se connecter au serveur.

Sur votre ordinateur (et non sur le VPS), générez une clé :


```sh
ssh-keygen -t ed25519 -C "votre_email@domaine.com"
```

Je recommande de protéger la clé privée avec une passphrase.

Copiez ensuite la clé publique sur le serveur :


```sh
ssh-copy-id -i ~/.ssh/id_ed25519.pub votre_user@votre_ip
```

Tester la connexion :


```sh
ssh votre_user@votre_ip
```

Vous devriez pouvoir vous connecter sans saisir le mot de passe de votre compte Linux.

La passphrase de votre clé privée reste éventuellement demandée.

**Important :** conservez précieusement votre clé privée et ne la transmettez jamais à quelqu'un.

---

##### 5 - Durcir la configuration SSH

Maintenant que notre utilisateur possède une clé SSH et les permissions sudo, nous pouvons renforcer la configuration SSH.

Ouvrir le fichier de configuration :


```sh
sudo vim /etc/ssh/sshd_config
```

Vérifier également les fichiers de surcharge :


```sh
sudo grep -RniE '^(Include|Port|PubkeyAuthentication|PasswordAuthentication|KbdInteractiveAuthentication|PermitRootLogin)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```

OpenSSH peut charger plusieurs fichiers de configuration. Vérifiez les éventuelles valeurs contradictoires avant de modifier les paramètres.

Configurer les valeurs suivantes :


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

Si aucune erreur n'apparaît, recharger SSH :


```sh
sudo systemctl reload ssh
```

Vérifier les paramètres réellement appliqués :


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

Le port `2222` est uniquement un exemple. Vous pouvez choisir un autre port disponible.

Avant de recharger SSH, autorisez le nouveau port dans UFW :


```sh
sudo ufw allow 2222/tcp
```

Si votre hébergeur propose un firewall réseau, ajoutez également une règle entrante autorisant ce port en TCP.

Vérifier et recharger SSH :


```sh
sudo sshd -t
sudo systemctl reload ssh
```

Vérifier que le nouveau port est pris en compte :


```sh
sudo sshd -T | grep '^port'
```

Résultat attendu :


```text
port 2222
```

Tester une nouvelle connexion depuis votre ordinateur :


```sh
ssh -p 2222 votre_user@votre_ip
```

Si la connexion fonctionne correctement, vous pourrez supprimer l'ancienne règle du port 22 :


```sh
sudo ufw delete allow 22/tcp
```

Pensez également à adapter Fail2Ban et la configuration SSH du serveur dans Coolify.

**Attention :** gardez votre session SSH initiale ouverte pendant toute l'opération. En cas d'erreur, elle vous permettra de corriger la configuration sans perdre l'accès au serveur.

---

##### 6 - Configurer le pare-feu UFW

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

Autoriser les applications web :


```sh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Nous n'ouvrons volontairement pas les ports suivants :

- `8000` : accès direct au dashboard Coolify.
- `6001` : communication temps réel.
- `6002` : terminal web.

Nous utiliserons un domaine HTTPS pour accéder à Coolify plutôt que son adresse IP et son port 8000.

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

UFW conserve ses règles après un redémarrage du serveur.

**Important : Docker et UFW**

Il faut toutefois connaître une particularité importante de Docker.

Lorsqu'un conteneur publie directement un port sur le serveur avec une directive `ports:`, Docker configure ses propres règles réseau.

Ces règles peuvent contourner les règles classiques d'UFW.

Cela signifie qu'une règle `deny` dans UFW ne garantit pas nécessairement qu'un port publié par Docker soit inaccessible depuis Internet.

C'est pour cette raison que nous allons utiliser le firewall réseau de notre hébergeur comme protection principale contre les connexions entrantes, conformément aux recommandations de Coolify.

UFW reste une protection complémentaire pour les services de l'hôte.

---

##### 7 - Configurer le firewall réseau de l'hébergeur

Certains hébergeurs proposent un firewall réseau directement depuis leur interface d'administration.

Je recommande fortement de l'utiliser.

Contrairement à UFW, ce firewall filtre les connexions avant même qu'elles arrivent sur votre VPS.

Il constitue donc une protection particulièrement intéressante pour les ports publiés par Docker.

Dans les règles entrantes, nous allons uniquement autoriser les ports réellement nécessaires.

| Description | Direction | Protocole | Action | Port |
| --- | --- | --- | --- | --- |
| SSH | INCOMING | TCP | ACCEPT | 2222 |
| HTTP | INCOMING | TCP | ACCEPT | 80 |
| HTTPS | INCOMING | TCP | ACCEPT | 443 |
| Tout le reste | INCOMING | ANY | DROP | Tous |

La règle `DROP ALL` doit être placée après les règles d'autorisation.

Pour le trafic sortant, nous conservons :


```text
Accept all   ACCEPT   OUTGOING   ANY
```

Cela permet au serveur d'effectuer ses connexions sortantes : téléchargement des mises à jour, accès aux dépôts GitHub, récupération des images Docker, etc.

**Exemple spécifique : Netcup**

Dans mon cas, j'utilise un VPS chez Netcup.

Leur interface propose notamment des règles prédéfinies :

- Mail block : bloque certaines connexions SMTP sortantes.
- Ping allow : autorise ICMP et ICMPv6 pour les requêtes ping.

Chez Netcup, la configuration utilisée est :

- SSH : `2222/TCP`
- HTTP : `80/TCP`
- HTTPS : `443/TCP`
- Règle finale : `DROP ALL INCOMING`
- Trafic sortant : `ACCEPT ALL OUTGOING`

Ces règles sont spécifiques à l'interface Netcup. Les autres hébergeurs peuvent proposer des fonctionnalités différentes.

**Important :**

- Le firewall réseau de l'hébergeur constitue notre première protection contre les connexions entrantes.
- UFW reste activé en complément sur Debian.
- Les ports non nécessaires restent fermés.
- Les règles IPv4 et IPv6 doivent être vérifiées séparément.
- Si vous utilisez un serveur distant géré par Coolify, pensez à autoriser également les connexions SSH provenant du serveur Coolify.

La documentation Coolify recommande explicitement d'utiliser le firewall de l'hébergeur lorsqu'il est disponible et de ne pas compter uniquement sur UFW pour filtrer les ports Docker.

Documentation :

[https://coolify.io/docs/core/infrastructure/servers/firewall](<https://coolify.io/docs/core/infrastructure/servers/firewall>)

---

##### 8 - Installer Coolify

Nous allons maintenant installer Coolify.

Documentation officielle :

[https://coolify.io/docs](<https://coolify.io/docs>)

Lancer le script officiel d'installation :


```sh
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | sudo bash
```

Patientez pendant l'installation.

Le script installe les composants nécessaires, notamment Docker et Coolify.

Vérifier que Docker fonctionne :


```sh
sudo systemctl status docker
```

Vérifier les conteneurs :


```sh
sudo docker ps
```

**Premier accès à Coolify**

Par défaut, Coolify utilise notamment les ports suivants :

- `8000` : dashboard.
- `6001` : communication temps réel.
- `6002` : terminal web.

Ces ports sont nécessaires pour l'accès direct à certaines fonctionnalités de Coolify.

Cependant, nous ne souhaitons pas les laisser accessibles publiquement.

Pour accéder à l'interface sans ouvrir ces ports sur Internet, nous allons utiliser un tunnel SSH.

Sur votre ordinateur :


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

Vous n'avez donc pas besoin d'autoriser publiquement les ports 8000, 6001 et 6002.

Créez votre compte administrateur.

---

##### 9 - Configurer le domaine et le proxy Coolify

Maintenant que notre installation fonctionne, nous allons configurer le domaine d'administration.

**Configurer le domaine**

Dans les paramètres de Coolify, configurez le domaine de votre instance.

Par exemple :


```text
https://coolify.mondomaine.com
```

Vous pouvez choisir le sous-domaine que vous souhaitez pour votre interface d'administration.

**Configuration du proxy**

Dans la configuration des serveurs :

- Vérifiez que le serveur est correctement configuré.
- Vérifiez que le proxy est démarré.
- Vérifiez que le proxy utilise les ports 80 et 443.
- Configurez les domaines des applications.

Par exemple :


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

---

##### 10 - Fermer les ports d'administration Coolify

Maintenant que notre domaine est configuré et que le proxy fonctionne, nous pouvons fermer l'accès public direct aux ports d'administration.

L'objectif est d'éviter que l'on puisse accéder directement à :


```text
http://votre_ip:8000
```

Mais uniquement à :


```text
https://coolify.mondomaine.com
```

**Ports à fermer**

Dans le firewall réseau de votre hébergeur, vérifiez que les ports suivants ne sont pas autorisés :

| Port | Utilisation | Accès public |
| --- | --- | --- |
| 8000 | Dashboard Coolify | Non |
| 6001 | Temps réel | Non |
| 6002 | Terminal web | Non |

Le proxy Coolify permet de faire passer les fonctionnalités du dashboard, les mises à jour en temps réel et le terminal par les ports web habituels.

Nous conservons donc uniquement :

- SSH sur le port personnalisé.
- HTTP sur le port 80.
- HTTPS sur le port 443.

**Et Docker dans tout ça ?**

Il est important de comprendre que fermer un port dans UFW ne suffit pas toujours lorsqu'il est publié par Docker.

C'est justement l'intérêt du firewall réseau de l'hébergeur : les connexions sont bloquées avant d'atteindre les règles réseau de Docker.

Il n'est donc pas nécessaire d'installer un outil supplémentaire comme ufw-docker dans cette configuration.

**Faut-il modifier le Docker Compose de Coolify ?**

Il existe également une possibilité de limiter les bindings Docker à l'interface locale `127.0.0.1`.

Cela permet de rendre certains ports accessibles uniquement depuis le serveur lui-même, plutôt que sur toutes ses interfaces réseau.

Par exemple, une publication de port peut prendre cette forme :


```yaml
ports:
  - "127.0.0.1:8000:8080"
```

Pour les ports d'administration Coolify, la documentation officielle propose notamment des adaptations de ce type dans certaines configurations.

Cependant, je recommande de ne pas modifier manuellement le Docker Compose interne de Coolify sans suivre la procédure correspondant exactement à votre version.

Une mauvaise modification peut empêcher le dashboard, le temps réel ou le terminal de fonctionner.

Dans notre configuration, le firewall réseau de l'hébergeur suffit à bloquer l'accès public aux ports concernés.

**Quelques bonnes pratiques supplémentaires**

Je recommande également :

- D'activer la double authentification ou les passkeys sur Coolify si disponibles.
- D'utiliser un mot de passe administrateur unique et robuste.
- De limiter le nombre de comptes administrateurs.
- De ne jamais partager les accès API.
- De conserver les secrets GitHub dans les paramètres prévus à cet effet.

Vous pouvez également utiliser Cloudflare devant vos applications pour ajouter une protection WAF et une limitation des requêtes.

Attention : si vous mettez en place des restrictions supplémentaires sur le dashboard, veillez à laisser passer les requêtes webhook GitHub.

Documentation :

[https://coolify.io/docs/knowledge-base/how-to/secure-your-server](<https://coolify.io/docs/knowledge-base/how-to/secure-your-server>)

[https://coolify.io/docs/core/infrastructure/servers/firewall](<https://coolify.io/docs/core/infrastructure/servers/firewall>)

---

##### 11 - Configurer l'utilisateur SSH de Coolify

Coolify doit disposer de permissions suffisantes pour gérer les applications, les conteneurs et les services du serveur.

La documentation officielle propose une configuration avec un utilisateur non-root, mais cette fonctionnalité nécessite des permissions sudo sans mot de passe.

Pour une installation sur le même VPS, conservez la configuration du serveur local mise en place par l'installateur Coolify.

Si vous ajoutez un serveur distant, vous pouvez utiliser la procédure non-root documentée par Coolify.

**Principe de la configuration non-root**

Un utilisateur dédié est créé pour Coolify et reçoit les permissions nécessaires via sudo.

Sa clé SSH est générée depuis Coolify puis sa clé publique est ajoutée au serveur.

Dans Coolify :

1. Ouvrez Keys & Tokens.
2. Accédez à Private Keys.
3. Cliquez sur New private key.
4. Sélectionnez Generate ED25519.
5. Donnez un nom à la clé.
6. Copiez la clé publique.

Ajoutez ensuite cette clé publique au fichier `authorized_keys` de l'utilisateur dédié sur le serveur.

Dans la configuration du serveur Coolify, indiquez :

- User : utilisateur dédié.
- Port SSH : `2222` si vous avez modifié le port.
- Private Key : clé générée dans Coolify.
- IP : adresse IP du serveur.

Vérifiez la connexion depuis Coolify.

**Important :** même si cet utilisateur n'est pas root, des permissions sudo sans mot de passe lui donnent potentiellement un accès administrateur complet. Protégez donc sa clé privée comme un accès root.

Consultez la documentation officielle avant de mettre en place cette configuration :

[https://coolify.io/docs/core/infrastructure/servers/non-root-user](<https://coolify.io/docs/core/infrastructure/servers/non-root-user>)

---

##### 12 - Installer et configurer Fail2Ban

Même si SSH utilise maintenant une authentification par clé, Fail2Ban reste une protection supplémentaire intéressante.

Il permet notamment de bloquer automatiquement les adresses IP qui effectuent trop de tentatives de connexion échouées.

Installer Fail2Ban :


```sh
sudo apt install fail2ban -y
```

Créer un fichier de configuration dédié :


```sh
sudo vim /etc/fail2ban/jail.d/sshd.local
```

Ajouter :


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
- `port` : port SSH surveillé.
- `maxretry` : nombre de tentatives autorisées.
- `findtime` : période pendant laquelle les tentatives sont comptabilisées.
- `bantime` : durée du bannissement.

Vérifier la configuration :


```sh
sudo fail2ban-client -t
```

Activer et redémarrer Fail2Ban :


```sh
sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban
```

Vérifier le fonctionnement :


```sh
sudo fail2ban-client status
```

Puis :


```sh
sudo fail2ban-client status sshd
```

Vous pouvez également consulter les journaux :


```sh
sudo journalctl -u fail2ban --since "24 hours ago"
```

Si vous effectuez des tests de connexion échoués, vérifiez que Fail2Ban les comptabilise correctement.

Un compteur à zéro ne signifie pas nécessairement qu'il ne fonctionne pas.

---

##### 13 - Configurer les mises à jour automatiques de sécurité

Un serveur doit être régulièrement mis à jour.

Nous allons utiliser `unattended-upgrades` afin d'automatiser les mises à jour de sécurité.

Installer les paquets :


```sh
sudo apt install unattended-upgrades apt-listchanges -y
```

Activer les mises à jour automatiques :


```sh
sudo dpkg-reconfigure -plow unattended-upgrades
```

Vérifier le fonctionnement :


```sh
systemctl status unattended-upgrades
```

Vérifier les mises à jour disponibles :


```sh
sudo apt update
sudo apt list --upgradable
```

Attention : les mises à jour automatiques ne remplacent pas une maintenance régulière du serveur.

Vérifiez notamment les redémarrages nécessaires après certaines mises à jour.

---

##### 14 - Configurer les déploiements automatiques GitHub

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

[https://coolify.io/docs/applications/deployments/automatic-deployments](<https://coolify.io/docs/applications/deployments/automatic-deployments>)

---

##### 15 - Vérifier la configuration finale du serveur

Avant de considérer le serveur comme correctement configuré, vérifions les différents points.

**Vérification SSH**


```sh
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication|port'
```

Résultat attendu :


```text
port 2222
permitrootlogin no
passwordauthentication no
pubkeyauthentication yes
kbdinteractiveauthentication no
```

**Vérification UFW**


```sh
sudo ufw status verbose
```

Les ports entrants attendus sont :


```text
2222/tcp
80/tcp
443/tcp
```

**Vérification Fail2Ban**


```sh
sudo fail2ban-client status sshd
```

**Vérification des services**


```sh
sudo systemctl --failed
```

**Vérification des ports en écoute**


```sh
sudo ss -tulpn
```

**Vérification des ports publiés par Docker**


```sh
sudo docker ps --format "table {{.Names}}\t{{.Ports}}"
```

Cette commande permet notamment de visualiser les ports publiés par les conteneurs.

Vérifiez qu'aucun service d'administration ou base de données n'est exposé publiquement sans nécessité.

Attention : un port publié par Docker peut contourner les règles classiques d'UFW. C'est pourquoi il faut également vérifier les règles du firewall réseau de l'hébergeur.

**Vérification depuis l'extérieur**

Depuis une machine extérieure au serveur, vérifiez les ports publics.

Vous pouvez utiliser nmap :


```sh
nmap -Pn -p 22,2222,80,443,8000,6001,6002 votre_ip
```

Les ports TCP que nous souhaitons exposer sont :


```text
2222/tcp
80/tcp
443/tcp
```

Les ports suivants doivent être inaccessibles publiquement :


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


```sh
sudo reboot
```

Après le redémarrage, vérifiez :


```sh
sudo systemctl status docker
sudo systemctl status ufw
sudo systemctl status fail2ban
```

Vérifiez enfin que :

- SSH fonctionne sur le port 2222.
- Coolify est accessible via son domaine HTTPS.
- Le proxy est démarré.
- Les applications sont accessibles.
- Les ports d'administration ne sont toujours pas accessibles publiquement.
- Les règles du firewall réseau de l'hébergeur sont toujours actives.
- Aucun nouveau port inutile n'est exposé par Docker.

---

##### 16 - Quelques bonnes pratiques supplémentaires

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
- Ne publier un port Docker que lorsque cela est réellement nécessaire.
- Privilégier les réseaux Docker privés pour les communications entre services.
- Ne jamais stocker de clés privées ou de secrets dans un dépôt Git public.

---

##### Conclusion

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

1. Le firewall réseau de l'hébergeur, qui filtre les connexions avant qu'elles arrivent sur le VPS.
2. UFW sur Debian, comme protection complémentaire pour les services de l'hôte.
3. Fail2Ban pour limiter les tentatives de connexion SSH.
4. Le proxy Coolify pour centraliser l'accès HTTP et HTTPS aux applications.

Nous faisons également attention aux ports publiés par Docker afin d'éviter qu'un conteneur expose accidentellement un service sur Internet.

Il n'est donc pas nécessaire d'ajouter ufw-docker à cette configuration : nous privilégions le firewall réseau de l'hébergeur, conformément aux recommandations de Coolify.

L'objectif est de ne rendre public que ce qui doit réellement l'être.

Et surtout, on évite de laisser traîner des interfaces d'administration sur Internet sans protection.

Parce que bon... on a déjà assez de visiteurs avec les bots qui scannent Internet toutes les cinq minutes.


```sh
sudo laissez_mon_serveur_tranquille !!
```

