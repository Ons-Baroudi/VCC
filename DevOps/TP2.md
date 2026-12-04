## Etape 1

### 1. Pourquoi Jenkins doit-il communiquer avec VM-K8s et VM-Registry ?

Jenkins construit les images Docker sur VM-Jenkins. Il communique ensuite avec deux machines :

- **VM-Registry (192.168.20.134:5000)** : Jenkins y envoie les images construites (docker push). Sinon, les nœuds du cluster ne pourraient pas les télécharger.
- **VM-K8s (API server, https://192.168.20.215:6443)** : Jenkins y envoie les manifestes pour déployer l'application (kubectl apply). Il utilise un compte dédié, jenkins-deployer, avec des droits limités.

Jenkins n'envoie pas les images au cluster : ce sont les nœuds qui les téléchargent depuis le Registry.

### 2. Quel est le rôle de Jenkins dans la chaîne CI/CD ?

Jenkins automatise le pipeline CI/CD. À chaque nouveau commit, il :

1. récupère le code sur GitHub ;
2. construit les images Docker ;
3. lance les tests ;
4. publie les images dans le Registry ;
5. déploie sur Kubernetes.

Il remplace les opérations faites à la main au TP1. Il ne remplace pas Git, Docker, le Registry ou Kubernetes : il les utilise au bon moment.

### 2.1 Test d'un premier job Jenkins : les étapes réalisées

Nous avons lancé le build #1 du job public-git-checkout, puis ouvert la **Sortie de la console**. Le job a fait les étapes suivantes :

1. **Démarrage** : le build est lancé par l'utilisateur admin. Jenkins travaille dans le dossier du job, /var/lib/jenkins/workspace/public-git-checkout.
2. **Préparation de Git** : aucun identifiant n'est utilisé, car le dépôt est public.
3. **Récupération du code** : Jenkins crée un dépôt Git vide, puis télécharge les branches du dépôt Ons-Baroudi/Calculator-CICD.
4. **Choix de la version** : Jenkins prend le dernier commit de la branche main (713bf62, "Update README with additional information").
5. **Fin** : c'est le premier build, donc pas de liste de modifications. Le build se termine par Finished: SUCCESS.

## Etape 2

### 1. Quelles opérations réalisées manuellement dans le TP1 ont été automatisées par Jenkins ?

Au TP1, nous avons fait à la main :
1. le clonage du code ;
2. la construction des 5 images (calc, sum, sub, mul, div) ;
3. l'envoi des images vers le Registry ;
4. le déploiement sur le cluster.

À cette étape, Jenkins automatise :
- le clonage du dépôt GitHub ;
- la construction des 5 images Docker ;
- le lancement du build : Jenkins vérifie toutes les 5 minutes s'il y a un nouveau commit (polling H/5 * * * *). Le build #2 a démarré seul après notre commit sur le README.

L'installation de l'infrastructure (cluster, Registry, containerd) reste manuelle.

### 2. Votre pipeline comporte plusieurs étapes. Que se passe-t-il si la construction de l'image calculator-sub échoue ?

La commande docker build renvoie une erreur. Jenkins marque l'étape Build sub-service en échec et arrête le pipeline :
- les étapes suivantes (mul et div) ne sont pas exécutées ;
- le build est marqué FAILURE ;
- le bloc post failure affiche un message d'échec dans la console.

Aucune image n'est publiée et rien n'est déployé : la version en ligne reste l'ancienne.

### 3. Le Webhook GitHub est la méthode la plus utilisée en entreprise dans une chaîne CI. Quelles opérations devriez-vous faire pour la mettre en place dans votre architecture ?

Avec le polling, Jenkins interroge GitHub toutes les 5 minutes. Avec un webhook, c'est GitHub qui prévient Jenkins dès qu'un push est fait. Le build démarre tout de suite.

Pour cela, GitHub doit pouvoir joindre Jenkins depuis Internet. Or VM-Jenkins n'a qu'une IP privée (192.168.20.73). Il faut donc :

1. **Rendre Jenkins joignable** : lui donner une IP flottante dans OpenStack et ouvrir le port 8080.
2. **Configurer le webhook sur GitHub** : dans Settings > Webhooks du dépôt Calculator-CICD, ajouter l'URL http://IP-flottante:8080/github-webhook/ et choisir l'événement push.
3. **Configurer le job Jenkins** : cocher l'option GitHub hook trigger for GITScm polling, et retirer le polling.

## Etape 3

### 1. Pourquoi Jenkins doit-il disposer d'un accès à l'API Kubernetes ?

Pour déployer l'application, Jenkins doit lancer kubectl apply sur les manifestes. kubectl envoie ses demandes à l'API server, la seule porte d'entrée du cluster. Sans cet accès, le déploiement resterait manuel, comme au TP1.

### 2. Quelles étapes du job Jenkins correspondent à la CI, et lesquelles correspondent à la CD ?

**CI (intégration continue)** : le code est récupéré et construit à chaque commit.
- Checkout : le clonage du dépôt ;
- Build calc-service à Build div-service : la construction des 5 images.

**CD** :
- **Livraison continue** : l'étape Push images publie les images dans le Registry. La nouvelle version est prête à être déployée.
- **Déploiement continu** : l'étape Deploy to Kubernetes applique les manifestes sur le cluster. La nouvelle version est mise en ligne sans intervention humaine.

### 3. Quel est le parcours d'une modification du code source depuis le "git push" jusqu'à l'application Calculator ?

1. Le développeur pousse son code sur main (**Git**, **GitHub**).
2. Jenkins détecte le nouveau commit (**Jenkins**, polling).
3. Jenkins clone le dépôt et lit le Jenkinsfile (**Jenkins**, **Git**).
4. Les 5 images sont construites (**Docker**).
5. Les images sont publiées dans le Registry (**Docker**, **Registry**).
6. Les manifestes sont envoyés au cluster (**kubectl**, **API Kubernetes**).
7. Kubernetes remplace les anciens Pods par les nouveaux (**scheduler**, **controllers**).
8. Les nœuds téléchargent les images et lancent les conteneurs (**kubelet**, **containerd**).
9. Les Services relient les microservices entre eux (**Services**, **CoreDNS**, **Calico**).
10. L'utilisateur utilise la calculatrice sur le NodePort 32333.

Jenkins automatise les étapes 2 à 6. Kubernetes fait les étapes 7 à 10.

**Limite** : la version 2.0 est fixe. Après un nouveau commit, les manifestes ne changent pas, donc rien n'est redéployé. Il faudrait une version différente à chaque build (numéro de build ou hash du commit).
