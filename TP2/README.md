# TP2 : Le Cloud Infrastructure (IaaS)

Captures : https://docs.google.com/document/d/1-fAFBAdrTyxHV4-PD41QzoJRgB7OnFo7N5ugK9kCj_8/edit?tab=t.0

## Étape 1 : Construire un réseau virtuel

**1. Quel est le rôle d'un réseau privé dans une infrastructure Cloud ? D'un routeur externe ?**

Le réseau privé `net-discovery` (`192.168.10.0/24`) isole les ressources du projet et permet aux VM de communiquer entre elles. `routerdefault` relie ce réseau à `vpn-external` ; sa passerelle `192.168.10.1` permet la sortie vers Internet et le routage des IP flottantes.

**2. Pourquoi un fournisseur Cloud propose-t-il autant de catégories de ressources différentes ?**

Les catégories (calcul, stockage, réseau et services) permettent au client de construire son infrastructure selon ses besoins et d'ajuster chaque ressource séparément. Les quotas et le suivi de consommation sont aussi gérés par catégorie.

**3. Chemin d'un paquet envoyé depuis l'extérieur vers une VM sur net-discovery**

Le paquet destiné à `194.199.106.216` arrive via `vpn-external`. `routerdefault` traduit l'IP flottante vers l'IP privée de la VM (`192.168.10.181`) et transmet le paquet sur `net-discovery`. Le groupe de sécurité filtre le port demandé avant que la VM le reçoive.

## Étape 2 : Création d'une VM

**1. Quelles sont les étapes nécessaires pour se connecter en SSH à une nouvelle VM OpenStack depuis la machine hôte ?**

1. Créer le réseau privé et son sous-réseau avec DHCP, puis relier le sous-réseau à `routerdefault`.
2. Créer un groupe de sécurité autorisant SSH (TCP 22) et ICMP en entrée.
3. Créer une paire de clés et protéger la clé privée téléchargée.
4. Créer la VM sur le réseau, avec le groupe de sécurité et la paire de clés.
5. Associer une IP flottante, puis se connecter : `ssh -i vm-discovery-key.pem ubuntu@194.199.106.216`.

**2. Rôle de l'adresse IP privée, de l'IP flottante et des groupes de sécurité dans cette connexion**

L'IP privée identifie la VM sur `net-discovery`. L'IP flottante est traduite par le routeur et permet de la joindre depuis l'extérieur. Le groupe de sécurité autorise SSH sur TCP 22 et bloque les autres connexions entrantes non autorisées.

**3. Pourquoi distinguer IP privée et IP flottante plutôt que donner une adresse publique à chaque VM ?**

Les adresses IPv4 publiques sont limitées : notre projet dispose de deux IP flottantes pour un quota de six VM. Les adresses privées sont réutilisables entre projets, et seules les VM qui doivent être accessibles depuis l'extérieur reçoivent une IP flottante.

## Étape 3 : Publier une application sur Internet

**1. Pourquoi les Security Groups sont-ils indispensables même lorsqu'une VM possède une adresse IP publique ?**

L'IP publique rend la VM joignable, mais le groupe de sécurité contrôle les connexions autorisées. Dans notre cas, l'application n'a été accessible qu'après l'ajout d'une règle TCP entrante sur le port 5000.

**2. Chemin d'une requête HTTP depuis notre ordinateur jusqu'à hello-api**

`curl.exe http://194.199.106.216:5000` envoie la requête à l'IP flottante. `routerdefault` traduit l'adresse de destination vers `192.168.10.181` en conservant le port 5000. `sec-grp-tp2` autorise ce flux TCP ; Flask, à l'écoute sur `0.0.0.0:5000`, renvoie la réponse JSON.

## Étape 4 : Gérer les ressources du Cloud

**1. Différences entre une image officielle et un snapshot**

L'image officielle `ubuntu-24.04` est fournie et maintenue par l'INSA. Le snapshot `ubuntu-tp2` est une image privée créée depuis le disque d'une VM ; il conserve les fichiers et logiciels installés, mais pas la RAM, le gabarit ni les adresses réseau. `vm-snapshot` contenait déjà le dépôt et l'environnement Python du disque d'origine.

**2. Avantages du redimensionnement dans un environnement Cloud**

Le redimensionnement adapte les ressources d'une VM sans la réinstaller. Nous avons fait passer `vm-discovery` de 1 à 2 vCPU en conservant son disque, ses fichiers et ses adresses.

**3. Quand créer une VM à partir d'un snapshot plutôt que d'une image vierge ?**

- Pour dupliquer un environnement déjà configuré, comme `vm-snapshot` avec `hello-api`.
- Pour lancer plusieurs VM identiques ou reconstruire rapidement une machine après une panne.
- Pour garder une copie avant une opération risquée ou préparer un environnement de test.
