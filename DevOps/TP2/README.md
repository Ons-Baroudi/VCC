## Etape 1

### 1. Pourquoi Jenkins doit-il communiquer avec VM-K8s et VM-Registry ?

Jenkins pousse les images vers le Registry (`192.168.20.134:5000`) et applique les manifestes via l’API Kubernetes de VM-K8s. Les nœuds téléchargent ensuite les images depuis le Registry. Jenkins utilise le kubeconfig du compte `jenkins-deployer`, dont les droits sont limités.

### 2. Quel est le rôle de Jenkins dans la chaîne CI/CD ?

Jenkins automatise la récupération du code, la construction et la publication des cinq images, puis le déploiement des manifestes Kubernetes. Le Jenkinsfile utilisé ne comporte pas d’étape de tests.

### Job de vérification initial

Le build `#1` de `public-git-checkout` a récupéré sans identifiants le dépôt public `Ons-Baroudi/Calculator-CICD`, sélectionné le dernier commit de `main`, puis terminé avec `Finished: SUCCESS`.

## Etape 2

### 1. Quelles opérations du TP1 Jenkins automatise-t-il ?

Jenkins automatise la récupération du code, la construction des cinq images, leur publication dans le Registry et l’application des manifestes Kubernetes. Le polling `H/5 * * * *` vérifie les changements Git environ toutes les cinq minutes. La création de l’infrastructure reste manuelle.

### 2. Que se passe-t-il si la construction de calculator-sub échoue ?

Le pipeline s’arrête en échec à l’étape `Build sub-service` : les étapes suivantes ne s’exécutent pas, aucune image n’est publiée et aucun nouveau déploiement n’est lancé. La version déjà en service reste disponible.

### 3. Que faut-il faire pour utiliser un webhook GitHub ?

VM-Jenkins est privée : il faut fournir à GitHub un endpoint Jenkins joignable en HTTPS, par exemple derrière un proxy inverse, et limiter l’accès réseau à cet endpoint. Il faut ensuite configurer l’événement `push` dans GitHub et activer le déclencheur webhook dans Jenkins à la place du polling.

## Etape 3

### 1. Pourquoi Jenkins doit-il accéder à l’API Kubernetes ?

Jenkins utilise `kubectl apply` pour créer ou mettre à jour les ressources du cluster. Le kubeconfig du compte `jenkins-deployer` lui fournit cet accès avec des droits limités.

### 2. Quelles étapes correspondent à la CI et à la CD ?

La CI comprend `Checkout` et les cinq étapes `Build`. La CD comprend `Push images`, qui publie les images dans le Registry, puis `Deploy to Kubernetes`, qui applique les manifestes.

### 3. Parcours d’une modification jusqu’à l’application Calculator

1. Un `git push` met à jour le dépôt GitHub.
2. Le polling Jenkins détecte le changement, puis Jenkins récupère le code.
3. Docker construit les cinq images et Jenkins les pousse dans le Registry.
4. Jenkins applique les manifestes avec `kubectl` via l’API Kubernetes.
5. Le contrôleur du Deployment crée les Pods requis, le scheduler les place sur des nœuds, puis kubelet et containerd lancent les conteneurs.
6. Les Services et CoreDNS permettent aux microservices de communiquer; l’utilisateur accède au frontend par le NodePort `32333`.

Le Jenkinsfile et les manifestes actuels utilisent le tag fixe `2.0`. Un nouveau commit peut reconstruire et pousser une image sous ce même tag sans modifier le modèle du Deployment ; Kubernetes ne lance alors pas nécessairement de nouveaux Pods. Un tag unique par build, reporté dans les manifestes, permet de déclencher et tracer le déploiement de chaque version.
