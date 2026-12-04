## ETAPE 1: checkpoint 1.7
 
### 1. Rôle de VM-K8s et différence avec les workers

VM-K8s (192.168.20.215) est le master du cluster : c'est le control plane. Il gère le cluster mais n'exécute pas les applications. Il fait tourner 4 composants :
- kube-apiserver : le point d'entrée du cluster, toutes les commandes passent par lui ;
- etcd : la base qui stocke l'état du cluster ;
- kube-scheduler : il choisit sur quel worker placer chaque Pod ;
- kube-controller-manager: il corrige les écarts entre l'état voulu et l'état réel.

Les workers (VM-1 à VM-5) exécutent les applications. Chacun fait tourner :
- kubelet : il lance les Pods et envoie leur état au master ;
- containerd : il lance les conteneurs ;
- kube-proxy : il dirige le trafic des Services vers les Pods.

Le cluster compte 6 nœuds : 1 master et 5 workers.
 
### 2. Pourquoi le Registry et le master sont sur deux VM différentes

Le Registry (VM-Registry, `192.168.20.134:5000`) stocke les images Docker. Ce n'est pas le master qui les récupère : c'est chaque nœud, via containerd, quand un Pod y est placé.

On sépare les deux VM pour trois raisons :
- Pannes indépendantes : si le master tombe, les images restent disponibles. Si le Registry tombe, les Pods déjà lancés continuent de tourner.
- Ressources adaptées : le master a besoin d'une VM medium (4 CPU, 4 Go) pour etcd et l'API server. Le Registry stocke seulement des fichiers : une VM tiny (1 CPU, 1 Go) suffit.
- Service partagé: le master y pousse les images, les nœuds les téléchargent et, au TP2, Jenkins y poussera les siennes. Le Registry ne doit donc pas dépendre du cluster.
 
### 3. Opérations réalisées par le script master (`install_k8s_master.sh`)

Nous avons exécuté le script install_k8s_master.sh sur VM-K8s. Le terminal affiche ses 7 étapes :

1. Désactivation du swap : le kubelet a besoin de connaître la RAM réelle pour placer les Pods. Avec du swap, il refuse de démarrer.
2. Configuration du réseau : elle charge les modules du noyau utilisés par les conteneurs et permet à la VM de faire passer le trafic des Pods vers les autres nœuds.
3. Installation de containerd : c'est lui qui télécharge les images et lance les conteneurs.
4. Installation de Kubernetes : kubeadm crée le cluster, kubelet  est l'agent du nœud, kubectl pilote le cluster.
5. Initialisation du cluster Kubernetes : kubeadm init crée le control plane (etcd, API server, scheduler, controller-manager).
6. Configuration de kubectl : elle donne à kubectl l'adresse du cluster et les accès administrateur. Comme le script avait été lancé avec sudo, la configuration était partie dans /root/.kube/, et on a dû refaire cette étape à la main.
7. Génération de la commande pour les workers: le script affiche la commande kubeadm join à lancer sur chaque worker pour rejoindre le cluster.
 ## Etape 2

### 1. Quel est le rôle d'un Deployment dans Kubernetes ? Pourquoi ne déploie-t-on pas directement un Pod ?

Un Deployment décrit l'application à lancer : l'image à utiliser et le nombre de Pods voulus (replicas). Kubernetes maintient ensuite ce nombre de Pods en permanence. Le Deployment permet aussi de mettre à jour l'application sans coupure et de revenir à une version précédente.

On ne déploie pas un Pod seul, car s'il est supprimé ou s'il plante, personne ne le recrée. Dans le TP, quand nous avons supprimé le Pod calculator-calc avec kubectl delete pod, le Deployment en a recréé un automatiquement.

### 2. Quelle est la différence entre une image Docker, un Pod et un Deployment ? Comment les 3 sont-ils liés ?

- **Image Docker** : le modèle de l'application (code et dépendances), stocké dans le Registry. Ici, calculator-calc:1.0.
- **Pod** : la plus petite unité de Kubernetes. Il fait tourner un ou plusieurs conteneurs lancés à partir d'une image.
- **Deployment** : il crée et surveille les Pods, à partir de l'image et du nombre de replicas indiqués dans calc_deployment.yaml.

Le lien : le Deployment crée des Pods, et chaque Pod lance un conteneur à partir de l'image.

### 3. Expliquez le principe de réconciliation. Quelle composante Kubernetes est responsable de ce comportement ?

Kubernetes compare en permanence l'état voulu (ce qui est écrit dans le YAML) et l'état réel du cluster. S'il y a un écart, il le corrige.

Dans le TP, l'état voulu était 1 Pod calculator-calc. Après kubectl delete pod, il y avait 0 Pod : Kubernetes en a recréé un, avec un nouveau nom et une nouvelle IP, parfois sur un autre nœud.

Le composant responsable est le **kube-controller-manager**, sur le master.
## Etape 3

### 1. Pourquoi ne pas utiliser directement l'adresse IP du Pod calculator-calc ?

Un Pod est éphémère : s'il est supprimé ou s'il plante, Kubernetes le remplace par un nouveau Pod, avec une nouvelle IP. À l'étape 2, après chaque suppression, le Pod calculator-calc est revenu avec une IP différente (192.168.227.2, puis 192.168.13.195, puis 192.168.227.3).

De plus, les IP des Pods sont internes au cluster et ne sont pas joignables depuis l'extérieur.

Le Service règle ces problèmes : il donne une adresse stable (NodePort 32333) qui ne change pas quand les Pods sont recréés.
 
### 2. Comment Kubernetes sait-il que le Service calculator-calc doit transmettre les requêtes au Pod de calculator-calc ?

Grâce aux labels. Le Deployment met le label app: calculator-calc sur ses Pods, et le Service a le selector app: calculator-calc. Le Service envoie donc les requêtes à tous les Pods qui portent ce label.

Kubernetes tient à jour la liste des IP de ces Pods, même quand ils sont recréés. On la voit avec :

```bash
kubectl get endpoints calculator-calc
# calculator-calc   192.168.227.3:80
```
### 3. Différence entre le port exposé, le port cible et le NodePort

```bash
kubectl get service calculator-calc
# calculator-calc   NodePort   10.111.165.1   80:32333/TCP
```

- **NodePort (32333)** : le port ouvert sur chaque VM du cluster pour accéder au Service depuis l'extérieur.
- **Port exposé (80)** : le port du Service à l'intérieur du cluster.
- **Port cible (80)** : le port sur lequel l'application écoute dans le conteneur.

Une requête suit donc ce chemin : 194.199.106.29:32333 (NodePort), puis le Service sur le port 80, puis le Pod sur le port 80.
## Etape 4

### 1. Pourquoi les quatre microservices utilisent-ils un port de type ClusterIP, tandis que calc-service utilise un port de type NodePort ?

Les quatre microservices (sum, sub, mul, div) sont appelés uniquement par calc, à l'intérieur du cluster. Un ClusterIP suffit : ils restent inaccessibles depuis l'extérieur, ce qui est plus sûr.

calc-service est le point d'entrée de l'application : l'utilisateur doit pouvoir l'appeler depuis l'extérieur du cluster. Il utilise donc un NodePort (`32333`).

### 2. Comment Kubernetes permet-il au frontend de contacter le backend sans connaître l'adresse IP du Pod ?

calc appelle chaque backend par le nom de son Service, par exemple `http://calculator-sum:50001`. CoreDNS, le DNS du cluster, traduit ce nom en l'IP du Service, puis le Service envoie la requête à un Pod.

Nous l'avons vu dans le TP : avant la création des Services, calc renvoyait `ENOTFOUND calculator-mul`, car ce nom n'existait pas encore dans le DNS.

### 3. On propose de configurer le frontend avec l'adresse IP actuelle des Pods backend. Pourquoi cette solution n'est-elle pas adaptée à Kubernetes ?

L'IP d'un Pod change à chaque recréation : nous l'avons vu à l'étape 2. Une IP écrite dans la configuration deviendrait fausse dès le premier redémarrage d'un Pod, et calc ne pourrait plus joindre le backend. De plus, avec plusieurs replicas, il y a plusieurs IP : on ne pourrait pas répartir les requêtes. Le nom du Service, lui, ne change jamais.


