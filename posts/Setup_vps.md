+++ 
title = "Installation et sécurisation de mon premier serveur" 
description = "Installation d'un VPS Debian, sécurisation SSH, configuration des firewalls UFW et réseau, et déploiement avec Coolify." 
date = 2025-04-19

[author] 
name = "La Chignol" 
email = "Pas d'email for you "

[footer] 
copyright = "©LaChignol" 

+++

# 🛒 1. Acheter un VPS

Choisissez un VPS chez l'hébergeur de votre choix.

Pour ce tutoriel, nous utiliserons Debian 12 (Bookworm). Les commandes sont également applicables à Ubuntu récent, avec quelques différences possibles selon les versions.

## Connexion initiale en SSH

La première connexion se fait avec le compte root fourni par l'hébergeur :



```sh
ssh root@votre_ip
```

## Mise à jour du serveur



```sh
apt update && apt upgrade -y
```

## Installation des paquets essentiels



```sh
apt install sudo ufw curl wget git jq openssl vim tmux fish fail2ban unattended-upgrades apt-listchanges -y
```

---

# 🌐 2. Acheter un nom de domaine

Dans la gestion DNS de votre nom de domaine, ajoutez les enregistrements suivants.

**1\. Domaine principal**

- Type : `A`
- Nom : `@`
- Contenu : IP publique de votre serveur

**2\. Wildcard**

- Type : `A`
- Nom : `*`
- Contenu : IP publique de votre serveur

**Explication :**

- `@` correspond au domaine racine (ex : votredomaine.com).
- `*` correspond aux sous-domaines non définis (ex : app.votredomaine.com).

Le wildcard est particulièrement pratique avec Coolify pour générer automatiquement des sous-domaines pour vos applications.

Attention : ne créez pas d'enregistrement AAAA si votre serveur ne dispose pas d'une connectivité IPv6 correctement configurée et protégée.

---

# 👤 3. Création d'un utilisateur non-root

Il est fortement déconseillé d'utiliser directement le compte root pour administrer quotidiennement son serveur.

Nous allons donc créer un utilisateur dédié disposant des permissions sudo.

## Création de l'utilisateur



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

## Vérification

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

---

# 🔑 4. Configuration des clés SSH

Nous allons maintenant configurer une authentification par clé SSH.

L'objectif est de ne plus utiliser de mot de passe pour se connecter au serveur.

## Génération de la clé SSH

Sur votre machine locale (pas sur le VPS) :



```sh
ssh-keygen -t ed25519 -C "votre_email@domaine.com"
```

Je recommande de protéger la clé privée avec une passphrase.

## Copie de la clé publique sur le serveur



```sh
ssh-copy-id -i ~/.ssh/id_ed25519.pub votre_user@votre_ip
```

Testez ensuite la connexion :



```sh
ssh votre_user@votre_ip
```

Vous devriez pouvoir vous connecter sans saisir le mot de passe de votre compte Linux (la passphrase de votre clé reste éventuellement demandée).

**Important :** conservez précieusement votre clé privée et ne la transmettez jamais à quelqu'un.

---

# 🛡️ 5. Durcissement de la configuration SSH

Maintenant que notre utilisateur possède une clé SSH et les permissions sudo, nous pouvons renforcer la configuration SSH.

Sur le serveur :



```sh
sudo vim /etc/ssh/sshd_config
```

Vérifiez ou ajoutez les paramètres suivants :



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
- `PermitRootLogin no` : interdit toute connexion SSH directe avec root.
- `PermitEmptyPasswords no` : interdit les comptes sans mot de passe.
- `MaxAuthTries 3` : limite les tentatives d'authentification.
- `LoginGraceTime 30` : limite le temps accordé pour s'authentifier.
- `X11Forwarding no` : désactive le transfert graphique X11.

## Désactivation de l'accès root

Une fois que votre utilisateur personnel a été créé, ajouté au groupe sudo et testé avec succès, vous devez désactiver la connexion SSH directe de root.

La directive :



```text
PermitRootLogin no
```

empêche toute connexion SSH directe avec le compte root, même si quelqu'un connaît son mot de passe.

Vous pourrez toujours effectuer les opérations administratives avec votre utilisateur :



```sh
sudo commande
```

**Attention :** ne désactivez jamais l'accès SSH root avant d'avoir vérifié que votre utilisateur sudo fonctionne correctement.

## Vérification de la configuration

Avant de redémarrer SSH, vérifiez la syntaxe :



```sh
sudo sshd -t
```

Si aucune erreur n'apparaît, rechargez le service :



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

**Attention :** Debian et Ubuntu peuvent utiliser des fichiers de surcharge dans `/etc/ssh/sshd_config.d/`. Vérifiez la configuration effective avec `sshd -T`, et pas uniquement le contenu du fichier principal.

## Changer le port SSH (facultatif, mais recommandé)

Par défaut, SSH utilise le port `22`.

Il est possible de modifier ce port afin de réduire le bruit généré par les scans automatisés qui ciblent systématiquement le port SSH par défaut.

Attention : changer le port ne constitue pas une véritable mesure de sécurité. L'authentification par clé et la désactivation de root restent bien plus importantes.

Dans le fichier `/etc/ssh/sshd_config`, recherchez :



```text
#Port 22
```

Remplacez par exemple par :



```text
Port 2222
```

**Important :** `2222` est uniquement un port de démonstration. Vous pouvez choisir un autre port disponible, compris entre 1 et 65535, en évitant les ports déjà utilisés par vos services.

Vérifiez également qu'aucune directive `Port` contradictoire n'est définie dans les fichiers de surcharge SSH.

### Configuration du firewall UFW

Avant de recharger SSH, autorisez le nouveau port :



```sh
sudo ufw allow 2222/tcp
```

Ne supprimez pas encore l'ancienne règle du port 22.

### Configuration du firewall de l'hébergeur

Si votre hébergeur propose un firewall réseau, ajoutez également une règle entrante autorisant le nouveau port SSH en TCP.

### Vérification et rechargement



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

Testez une nouvelle connexion depuis votre ordinateur, sans fermer votre session actuelle :



```sh
ssh -p 2222 votre_user@votre_ip
```

Si la connexion fonctionne correctement, vous pourrez supprimer l'ancienne règle du port 22 :



```sh
sudo ufw delete allow 22/tcp
```

Pensez également à adapter la configuration Fail2Ban.

**⚠️ Attention :** gardez votre session SSH initiale ouverte pendant toute l'opération. En cas d'erreur, elle vous permettra de corriger la configuration sans perdre l'accès au serveur.

---

# 🔥 6. Configuration du pare-feu UFW

Nous allons maintenant appliquer une politique restrictive.

Le principe est simple : tout ce qui n'est pas explicitement autorisé est bloqué en entrée.

## Configuration des règles par défaut



```sh
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

## Autoriser SSH

Nous utilisons dans cet exemple le port SSH `2222`.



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

## Autoriser les applications web

Coolify utilise les ports HTTP et HTTPS pour exposer les applications et son interface via son proxy.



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

## Activation du pare-feu



```sh
sudo ufw enable
```

Vérifiez les règles :



```sh
sudo ufw status verbose
```

La configuration attendue est :



```text
2222/tcp   ALLOW IN
80/tcp     ALLOW IN
443/tcp    ALLOW IN
```

UFW est persistant et ses règles sont restaurées automatiquement au démarrage.

---

# ☁️ 7. Configuration du firewall réseau de l'hébergeur (facultatif)

Certains hébergeurs proposent un firewall réseau directement depuis leur interface d'administration.

Je recommande fortement de l'utiliser en complément d'UFW lorsqu'il est disponible.

Ce firewall permet de filtrer les connexions avant même qu'elles arrivent sur votre VPS.

## Configuration des règles entrantes

Nous allons uniquement autoriser les ports réellement nécessaires.

| Description | Direction | Protocole | Action | Port destination |
| --- | --- | --- | --- | --- |
| SSH | INCOMING | TCP | ACCEPT | 2222 |
| HTTP | INCOMING | TCP | ACCEPT | 80 |
| HTTPS | INCOMING | TCP | ACCEPT | 443 |
| Tout le reste | INCOMING | ANY | DROP | Tous |

La règle `Drop all` doit être placée après les règles d'autorisation.

Il faut également vérifier les règles implicites du firewall.

La configuration finale doit notamment contenir :



```text
SSH       ACCEPT   INCOMING   TCP   2222
HTTP      ACCEPT   INCOMING   TCP   80
HTTPS     ACCEPT   INCOMING   TCP   443

Drop all  DROP     INCOMING   ANY   *
```

## Configuration du trafic sortant

Nous conservons :



```text
Accept all   ACCEPT   OUTGOING   ANY
```

Cela permet au serveur d'effectuer ses connexions sortantes : téléchargement des mises à jour, accès aux dépôts GitHub, récupération des images Docker, etc.

## Exemple spécifique : netcup

Dans mon cas, j'utilise un VPS chez netcup.

Leur interface propose notamment des règles prédéfinies :

- Mail block : bloque les connexions SMTP sortantes sur les ports 25, 465 et 587.
- Ping allow : autorise ICMP et ICMPv6 pour les requêtes ping.

Ces règles sont spécifiques à l'interface netcup. Les autres hébergeurs peuvent proposer des fonctionnalités et une présentation différentes.

Chez netcup, la configuration utilisée est :

- SSH : `2222/TCP`
- HTTP : `80/TCP`
- HTTPS : `443/TCP`
- Règle finale : `Drop all INCOMING`
- Trafic sortant : `Accept all OUTGOING`

**Important :** ne confondez pas les règles `ALLOW IN` d'UFW avec les règles `ALLOW FWD` de Docker. Les règles de forwarding permettent notamment de laisser passer le trafic transféré vers les conteneurs. Elles ne doivent pas être supprimées aveuglément : vérifiez leur utilité avant toute modification.

## Pourquoi cette configuration ?

L'objectif est de ne rendre accessibles publiquement que trois ports TCP :

- Le port SSH choisi : administration du serveur.
- `80/TCP` : HTTP et validation des certificats.
- `443/TCP` : HTTPS et accès aux applications.

Les ports d'administration de Coolify ne sont donc pas exposés directement à Internet.

**Attention :** le firewall réseau de l'hébergeur et UFW sont deux protections complémentaires. Il faut configurer les deux.

Autre point important : Docker peut contourner certaines règles classiques d'UFW lorsqu'il publie directement des ports de conteneurs. Le firewall réseau de l'hébergeur constitue donc une protection supplémentaire particulièrement intéressante.

Documentation Docker :

[https://docs.docker.com/engine/network/packet-filtering-firewalls/](<https://docs.docker.com/engine/network/packet-filtering-firewalls/>)

---

# ⚙️ 8. Installation de Coolify

Nous allons maintenant installer Coolify.

Documentation officielle :

[https://coolify.io/docs](<https://coolify.io/docs>)

## Installation

Lancez le script officiel d'installation :



```sh
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | sudo bash
```

Patientez pendant l'installation.

## Premier accès à Coolify

Par défaut, Coolify utilise le port `8000` pour son interface initiale.

Comme nous avons volontairement bloqué ce port au niveau du firewall réseau, nous allons utiliser un tunnel SSH pour accéder à l'interface sans ouvrir publiquement ce port.

Sur votre machine locale :



```sh
ssh -L 8000:127.0.0.1:8000 -p 2222 votre_user@votre_ip
```

Gardez cette connexion ouverte.

Dans votre navigateur, accédez à :



```text
http://127.0.0.1:8000
```

Le trafic passe alors par votre connexion SSH.

Vous n'avez donc pas besoin d'autoriser publiquement le port 8000, même temporairement.

Créez votre compte administrateur.

---

# 🧩 9. Paramétrage de Coolify

## Paramètres de l'instance

Dans les paramètres de Coolify :

- Instance name : `Coolify`
- Instance domain : `https://coolify.votredomaine.com`

Vous pouvez choisir le sous-domaine que vous souhaitez pour votre interface d'administration.

Par exemple :



```text
https://admin.mondomaine.com
```

Configurez également le proxy de Coolify pour qu'il utilise ce domaine.

## Configuration du proxy

Dans l'onglet Servers :

- Vérifiez que le serveur est correctement configuré.
- Vérifiez que le proxy est démarré.
- Configurez votre domaine wildcard pour les applications.

Par exemple :



```text
*.mondomaine.com
```

Les applications pourront ainsi être accessibles via leurs propres sous-domaines.

Pour les certificats wildcard, prévoyez une validation DNS adaptée si vous souhaitez obtenir un certificat couvrant tous les sous-domaines.

## Création d'un projet

1. Créez un projet.
2. Cliquez sur New GitHub App.
3. Donnez-lui un nom (ex : `GitHub-Ton-Nom-User-coolify`).
4. Suivez les instructions de GitHub pour terminer la configuration.

L'utilisation d'une GitHub App permet à Coolify de recevoir les événements GitHub et de déclencher automatiquement les déploiements.

---

# 🔒 10. Sécurisation de l'accès à Coolify

Maintenant que notre domaine est configuré et que le proxy fonctionne, nous pouvons conserver l'accès à Coolify uniquement via son domaine HTTPS.

L'objectif est d'éviter que l'on puisse accéder à :



```text
http://votre_ip:8000
```

Mais uniquement à :



```text
https://coolify.votredomaine.com
```

## Fermeture des ports d'administration

Les ports suivants ne sont pas autorisés dans le firewall réseau :

- `8000`
- `6001`
- `6002`

Ils ne sont donc pas accessibles publiquement.

Le proxy Coolify permet de faire passer les fonctionnalités de l'interface par les ports web habituels.

**Important :** vérifiez que le dashboard, les mises à jour en temps réel et le terminal fonctionnent correctement via le domaine HTTPS.

## Protection supplémentaire

Je recommande également :

- D'activer la double authentification ou les passkeys sur Coolify si disponibles.
- D'utiliser un mot de passe administrateur unique et robuste.
- De limiter le nombre de comptes administrateurs.
- De ne jamais partager les accès API.
- De conserver les secrets GitHub dans les paramètres prévus à cet effet.

Vous pouvez également utiliser Cloudflare devant vos applications pour ajouter une protection WAF et une limitation des requêtes.

Attention : si vous mettez en place des restrictions supplémentaires sur le dashboard, veillez à laisser passer les requêtes webhook GitHub.

Les adresses des serveurs GitHub ne sont pas nécessairement les mêmes que votre adresse IP personnelle.

---

# 🐳 11. Sécurisation de Docker et des conteneurs

Une erreur fréquente consiste à penser qu'UFW suffit à protéger les ports des conteneurs Docker.

Ce n'est pas le cas dans toutes les configurations.

Docker configure ses propres règles réseau et peut détourner le trafic avant son passage dans les chaînes utilisées par UFW.

## Notre stratégie

Nous avons choisi de :

- Bloquer publiquement les ports 8000, 6001 et 6002 via le firewall réseau de l'hébergeur lorsqu'il est disponible.
- Conserver les ports 80 et 443 accessibles publiquement.
- Ne pas exposer directement les bases de données.
- Ne pas ouvrir de ports supplémentaires sans nécessité.
- Vérifier régulièrement les ports publiés par Docker.

## Vérification des ports exposés

Sur le serveur :



```sh
sudo ss -tulpn
```

Pour inspecter les ports publiés par Docker :



```sh
docker ps --format "table {{.Names}}\t{{.Ports}}"
```

Vérifiez qu'aucun service d'administration ou base de données n'est accessible publiquement.

Il n'est pas nécessaire d'installer systématiquement `ufw-docker` si vous utilisez correctement le firewall réseau de votre hébergeur.

Attention toutefois : vérifiez toujours les ports exposés depuis une machine extérieure. Une configuration Docker mal maîtrisée peut rendre un service accessible malgré les règles UFW.

---

# 🛡️ 12. Installation et configuration de Fail2Ban

Même si SSH utilise maintenant une authentification par clé, Fail2Ban reste une protection supplémentaire intéressante.

Il permet notamment de bloquer automatiquement les adresses IP qui effectuent trop de tentatives de connexion échouées.

## Installation



```sh
sudo apt install fail2ban -y
```

## Configuration

Plutôt que de copier intégralement le fichier de configuration par défaut, nous allons créer un fichier dédié :



```sh
sudo vim /etc/fail2ban/jail.d/sshd.local
```

Ajoutez :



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

## Redémarrage

Vérifiez d'abord la configuration :



```sh
sudo fail2ban-client -t
```

Puis activez et redémarrez Fail2Ban :



```sh
sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban
```

## Vérification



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

Un compteur à zéro ne signifie pas nécessairement qu'il ne fonctionne pas : il faut que les événements soient bien détectés par le filtre SSH.

---

# 🔄 13. Mises à jour automatiques de sécurité

Un serveur doit être régulièrement mis à jour.

Nous allons utiliser `unattended-upgrades` afin d'automatiser les mises à jour de sécurité.

## Installation



```sh
sudo apt install unattended-upgrades apt-listchanges -y
```

## Activation



```sh
sudo dpkg-reconfigure -plow unattended-upgrades
```

Vérifiez ensuite son fonctionnement :



```sh
systemctl status unattended-upgrades
```

Je recommande également de vérifier régulièrement les mises à jour disponibles :



```sh
sudo apt update
sudo apt list --upgradable
```

Attention : les mises à jour automatiques ne remplacent pas une maintenance régulière du serveur. Vérifiez notamment les redémarrages nécessaires après certaines mises à jour.

---

# 🚀 14. Vérification des déploiements automatiques GitHub

Maintenant que Coolify est accessible via son domaine HTTPS, nous pouvons vérifier que les déploiements automatiques fonctionnent.

## Configuration de GitHub App

Dans Coolify, configurez votre GitHub App et associez-la à votre dépôt.

Les événements GitHub permettront à Coolify de détecter les modifications du dépôt.

## Activation des déploiements automatiques

Dans votre application Coolify :

1. Ouvrez Advanced.
2. Accédez à Deployment.
3. Vérifiez que l'option `Deploy on push (webhooks)` est activée.
4. Vérifiez que la branche configurée correspond à celle que vous souhaitez déployer.

## Test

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

# ✅ 15. Vérification finale de la sécurité

Avant de considérer le serveur comme correctement configuré, vérifions les différents points.

## Vérification SSH



```sh
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication|port'
```

Nous devons obtenir :



```text
port 2222
permitrootlogin no
passwordauthentication no
pubkeyauthentication yes
kbdinteractiveauthentication no
```

## Vérification UFW



```sh
sudo ufw status verbose
```

Les ports entrants attendus sont :



```text
2222/tcp
80/tcp
443/tcp
```

## Vérification Fail2Ban



```sh
sudo fail2ban-client status sshd
```

## Vérification des services



```sh
sudo systemctl --failed
```

## Vérification des ports en écoute



```sh
sudo ss -tulpn
```

## Vérification des ports publiés par Docker



```sh
docker ps --format "table {{.Names}}\t{{.Ports}}"
```

## Vérification depuis l'extérieur

Depuis une machine extérieure au serveur, vérifiez les ports publics.

Les seuls ports TCP que nous souhaitons exposer sont :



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

---

# 🧠 16. Quelques bonnes pratiques supplémentaires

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

---

# 🔐 Conclusion

Avec cette configuration, nous avons considérablement réduit la surface d'exposition de notre serveur.

Notre architecture est désormais la suivante :

| Service | Accès |
| --- | --- |
| SSH | Port personnalisé, clé SSH uniquement |
| Root | Connexion SSH interdite |
| Coolify | HTTPS via un domaine dédié |
| Webhooks GitHub | Public, via HTTPS |
| Applications | HTTP / HTTPS |
| Bases de données | Réseau privé uniquement |
| Ports d'administration | Non exposés publiquement |
| Autres services | Bloqués par défaut |

Notre stratégie repose sur deux niveaux de filtrage :

1. Le firewall local UFW sur Debian.
2. Le firewall réseau de l'hébergeur, lorsqu'il est disponible.

Docker est également surveillé pour éviter qu'un conteneur expose accidentellement un service.

L'objectif est de ne rendre public que ce qui doit réellement l'être.

Et surtout, on évite de laisser traîner des interfaces d'administration sur Internet sans protection.

Parce que bon... on a déjà assez de visiteurs avec les bots qui scannent Internet toutes les cinq minutes.


```sh
sudo laissez_mon_serveur_tranquile !!
```
