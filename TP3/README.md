# TP3 : Déployer une application distribuée

Captures : https://docs.google.com/document/d/1F0MCeGktb7xBfGZKRa96oQKBc8OHuNXNcZGc2rfGssk/edit?tab=t.0

## Étape 1

Architecture prévue : [architecture-tp3.drawio.png](https://github.com/Ons-Baroudi/VCC/blob/main/TP3/architecture-tp3.drawio.png)

![Schéma de l'architecture distribuée](architecture-tp3.drawio.png)

## Étape 2

**1. Quels sont les différents rôles de la VM connectée à Internet dans votre architecture ?**

`vm-calc` distribue les opérations aux services de calcul et sert de point d'accès SSH aux VM privées. C'est la seule VM qui possède une IP flottante. Le frontal était publié avec `50000:80` et joignable sur le réseau privé.

**2. Quels avantages apporte ce déploiement par rapport à une exécution de tous les services sur une seule machine ?**

Chaque service dispose de sa propre VM : une panne ou une mise à jour touche moins les autres services, et leurs ressources peuvent être ajustées séparément. Seule `vm-calc` est exposée à Internet.

## Étape 3

**1. Quels flux réseau sont nécessaires au fonctionnement de votre application ?**

- Accès public au frontal : la publication Docker était `50000:80`. Depuis notre poste, l'IP flottante échouait sur le port `50000` et répondait sur le port `5000`.
- `calculator` vers les services : HTTP sur les ports 50001 à 50004. Ces ports ne sont pas publiés sur l'IP flottante ; la règle entrante limite ces flux au groupe distant `sec-grp-tp2`.
- Administration : SSH sur le port 22 ; les VM accèdent aussi à Internet pour installer Docker et cloner le dépôt.

**2. Pourquoi est-il préférable d'ouvrir uniquement les ports nécessaires plutôt que d'autoriser tout le trafic ?**

Cela réduit les services accessibles en cas d'attaque. Seuls les ports nécessaires sont ouverts, et les communications entre services sont limitées aux VM autorisées par le groupe distant `sec-grp-tp2`.

**3. Pouviez-vous utiliser Docker Compose pour déployer les services sur toutes les VM en simultané ? Pourquoi ?**

Non. Docker Compose lance les conteneurs sur un seul hôte ; nos services étant répartis sur plusieurs VM, nous les avons démarrés sur chaque machine. Un orchestrateur comme Kubernetes ou Docker Swarm peut gérer un déploiement multi-machine.
