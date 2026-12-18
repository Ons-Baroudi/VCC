# TP1 : De la machine au conteneur

Captures : https://docs.google.com/document/d/1Jvm56ogrtR1mQz4dkxgp0znOaA7kIPNqKMFpy4Wn0lI/edit?tab=t.0

Fichiers créés pour ce TP : `hello-api/Dockerfile` et `calculator/docker-compose.yml`. Les sources de `hello-api`, les cinq microservices Calculator et leurs Dockerfiles sont fournis, inchangés, dans le [dépôt du cours à la révision `22653b6c948b9157d05353e3856aabaaf93cfae3`](https://github.com/eakopyan/insa-labs/tree/22653b6c948b9157d05353e3856aabaaf93cfae3). Pour reproduire le TP, placez le Dockerfile dans `hello-api/` et le fichier Compose dans `calculator/` de cette révision.

## Étape 1 : Découverte de la virtualisation

**1. Qu'est-ce qu'une VM ?**

Une machine virtuelle est un ordinateur logiciel créé par un hyperviseur. VirtualBox fournit à Ubuntu des ressources virtuelles (CPU, mémoire, disque et réseau) à partir du PC hôte. Pendant le TP, `nproc` a confirmé que la VM disposait d'un seul CPU virtuel.

**2. Deux avantages de la virtualisation en environnement professionnel**

- Mutualiser les ressources : plusieurs VM partagent un serveur physique, ce qui réduit le nombre de machines à acheter et à maintenir.
- Gérer les environnements plus facilement : on peut créer une VM depuis une image, la cloner ou la restaurer depuis un snapshot.

**3. Différence entre travailler sur son ordinateur et dans une VM**

- La VM n'utilise que les ressources qui lui sont allouées et son système consomme une partie de celles-ci.
- En NAT, la VM a une adresse privée (10.0.2.15) ; la redirection du port 5555 de l'hôte vers le port 22 permet la connexion SSH.
- Une panne de la VM n'arrête pas l'hôte, mais une panne de l'hôte arrête ses VM.

## Étape 2 : Conteneurs

**1. Qu'est-ce qu'un conteneur Docker ?**

Un conteneur exécute une application avec ses dépendances dans un environnement isolé, tout en partageant le noyau de la VM hôte. Il possède ses propres processus, système de fichiers et interface réseau. Dans le TP, `cnt1` avait l'adresse `172.17.0.2` ; `hello-world` s'est arrêté à la fin de son processus.

**2. Quelle différence fondamentale entre une machine virtuelle et un conteneur ?**

- Une VM exécute un système d'exploitation complet avec son propre noyau.
- Un conteneur partage le noyau de l'hôte et ne contient que l'application et ses dépendances ; il est donc généralement plus léger et démarre plus vite. Par exemple, l'image Ubuntu utilisée dans le TP occupait 45,6 Mo, contre un disque virtuel de 25 Gio pour la VM.

**3. Pourquoi les conteneurs sont-ils adaptés au déploiement dans le Cloud ?**

Ils sont légers et rapides à démarrer. On peut donc les déployer, les remplacer ou les multiplier rapidement quand la charge change.

## Étape 3 : Dockerfile

**1. Pourquoi un Dockerfile est-il préférable à la configuration manuelle d'un conteneur ?**

Dans `cnt1`, nous avons installé `net-tools` et `iputils-ping` à la main. Un Dockerfile décrit une seule fois l'image de base, les fichiers, les dépendances, le port et la commande de démarrage ; `docker build` peut ensuite reconstruire la même image sans répéter ces étapes manuellement.

**2. Quelle différence existe entre une image Docker et un conteneur Docker ?**

`hello-api:1.0` est l'image, le modèle qui contient l'application et sa configuration. Un conteneur est une instance créée depuis cette image ; une même image peut créer plusieurs conteneurs, et les changements faits dans un conteneur ne modifient pas l'image.

## Étape 4 : Déployer une application multi-conteneurs

**1. Pourquoi Docker Compose est-il préférable au lancement manuel de plusieurs conteneurs ?**

Compose décrit les cinq services dans un fichier et lance ensemble leur construction, leur réseau et leur démarrage. Dans le TP, une commande a créé les cinq images et le réseau `calculator_default`, puis `docker compose down` a arrêté et supprimé les conteneurs et ce réseau.

**2. Quel est le rôle du fichier docker-compose.yml ?**

Il décrit les cinq services de la calculatrice, leur construction et leurs ports. Seul `calculator` publie le port `50000:80` ; les services de calcul restent internes. `soustraction` a aussi l'alias réseau `substraction`, utilisé par le code du frontend.

**3. Dans quels cas Docker Compose pourrait-il atteindre ses limites ?**

Compose déploie les conteneurs sur un seul hôte. Il ne répartit pas les services sur plusieurs VM et ne maintient pas l'application si cet hôte tombe.
