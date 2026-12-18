## Etape 1

### 1. Rôle de VM-K8s et différence avec les workers

VM-K8s (`192.168.20.215`) héberge le control plane : l’API server reçoit les commandes, etcd stocke l’état du cluster, le scheduler place les Pods et le controller-manager maintient l’état demandé. VM-1 à VM-5 sont les workers qui exécutent les Pods ; kubelet y suit les Pods, containerd lance les conteneurs et kube-proxy dirige le trafic des Services.

### 2. Pourquoi séparer le Registry du master ?

Le Registry (`192.168.20.134:5000`) stocke les images. Les workers les téléchargent depuis ce service ; Jenkins y publie aussi les nouvelles images. Une VM séparée garde le Registry indépendant du control plane et permet de dimensionner chaque machine selon son rôle.

### 3. Opérations du script master

1. Désactiver le swap pour permettre le démarrage de kubelet.
2. Charger `overlay` et `br_netfilter`, puis activer le transfert et le filtrage réseau nécessaires aux Pods.
3. Installer et configurer containerd, le runtime des conteneurs.
4. Installer kubeadm, kubelet et kubectl.
5. Lancer `kubeadm init` pour créer le control plane.
6. Configurer `kubectl` avec le kubeconfig administrateur.
7. Générer la commande `kubeadm join` pour ajouter les workers.

Lors de notre installation avec `sudo`, le kubeconfig a d'abord été créé sous `/root/.kube/`; nous avons ensuite configuré l'accès de l'utilisateur.

## Etape 2

### 1. Rôle d’un Deployment

Un Deployment décrit l’image et le nombre de réplicas souhaité ; il maintient ce nombre de Pods et permet les mises à jour et retours arrière. Un Pod créé seul n’est pas automatiquement recréé. Lors du TP, supprimer le Pod `calculator-calc` a déclenché sa recréation avec une nouvelle adresse IP.

### 2. Image Docker, Pod et Deployment

Une image (ici `calculator-calc:1.0`) contient l’application et ses dépendances. Un Pod exécute un ou plusieurs conteneurs créés depuis cette image. Le Deployment gère les Pods et leur nombre de réplicas.

### 3. Réconciliation

Kubernetes compare l’état réel du cluster à l’état demandé et corrige les écarts. Le contrôleur de ReplicaSet, exécuté par le kube-controller-manager, a recréé le Pod calculator-calc après sa suppression.

## Etape 3

### 1. Pourquoi ne pas utiliser directement l’IP du Pod ?

L’IP d’un Pod change lorsqu’il est recréé et n’est pas accessible depuis l’extérieur du cluster. Le Service fournit un point d’accès stable, exposé ici sur le NodePort 32333.

### 2. Comment le Service trouve-t-il le Pod ?

Le Service sélectionne les Pods portant le label `app: calculator-calc`. Kubernetes met à jour ses endpoints lorsque les Pods changent.

### 3. Port, targetPort et NodePort

Le NodePort `32333` expose le Service sur les nœuds. Le Service reçoit sur son port `80` et relaie vers le `targetPort` `80`, où écoute le conteneur. Dans notre architecture, l'utilisateur rejoint ce NodePort via l'IP flottante de VM-K8s.

## Etape 4

### 1. Pourquoi ClusterIP pour les microservices et NodePort pour calc-service ?

Les quatre backends sont appelés uniquement dans le cluster, donc ClusterIP suffit. calc-service reçoit les requêtes des utilisateurs et est exposé par le NodePort `32333`.

### 2. Comment le frontend contacte-t-il un backend sans connaître son IP ?

Il utilise le nom stable du Service, par exemple `calculator-sum:50001`. CoreDNS résout ce nom vers l’IP du Service, qui transmet la requête à un Pod correspondant. Avant la création des Services, l'appel à `calculator-mul` échouait avec `ENOTFOUND`.

### 3. Pourquoi ne pas configurer l’IP d’un Pod backend ?

L’IP change quand le Pod est recréé et plusieurs réplicas peuvent avoir des IP différentes. Le nom du Service reste stable et répartit les requêtes entre les Pods disponibles.
