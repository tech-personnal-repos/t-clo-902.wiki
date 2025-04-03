# Kubernetes

Il s'agit d'un orchestrateur de services d'applications containerisés, donnant une flexibilité et évolutivité à toute épreuve.
Kubernetes, ou K8s, offre plusieurs fonctionnalités clés comme des rollouts/rollbacks automatisés (mise à jour et régression de version), un load-balancer inclut, une évolution horizontale, et bien d'autres. [Plus d'infos ici](https://kubernetes.io/)

## Installation kubectl

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

Installer une version spécifique, par exemple 1.32.0:

```bash
curl -LO https://dl.k8s.io/release/v1.32.0/bin/linux/amd64/kubectl
```

Valider le bon téléchargement:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
```

Si une erreur survient, re-téléchargez et vérifiez que vous avez la bonne version (kubectl + checksum)

Ensuite, installez kubectl, soit avec des permissions élevées:
```bash
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

Soit, si vous n'avez pas les permissions nécessaires:
```bash
chmod +x kubectl
mkdir -p ~/.local/bin
mv ./kubectl ~/.local/bin/kubectl
```

Puis pensez à ajouter `~/.local/bin` à votre `$PATH`

Vérifiez la version installée:
```bash
kubectl version --client
```

## Installation de minikube

> Précision: choix personnel car déjà entendu parler. Sinon il existe [kind](https://kind.sigs.k8s.io/) et [kubeadm](https://kubernetes.io/docs/reference/setup-tools/kubeadm/) comme solutions. minikube est accessible sur Windows, MacOS et Linux

L'outil se prouvera utile pour avoir un environnement de test, en local, sans nécessiter énormément de ressources. Il est destiné à des fins de développement et non de production

### Prérequis

Installez [Docker](https://docs.docker.com/desktop/) !

---

Installation sous Linux:
```bash
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
```

Pour les utilisateurs [MacOS](https://minikube.sigs.k8s.io/docs/start/?arch=%2Fmacos%2Fx86-64%2Fstable%2Fbinary+download) et [Windows](https://minikube.sigs.k8s.io/docs/start/?arch=%2Fwindows%2Fx86-64%2Fstable%2F.exe+download) je vous laisse vérifier par vous même les différentes étapes :)

## Utilisation minikube

Avant tout, assurez-vous d'avoir des permissions élevées, sans pour autant être root.

Démarrer le cluster:
```bash
minikube start
```

minikube peut télécharger la bonne version de kubectl au besoin, on va donc favoriser son utilisation lors des commandes kubectl et allons appliquer un alias:
```bash
alias kubectl="minikube kubectl --"
```
Cela permet d'utiliser correctement minikube tout en ayant kubectl à jour sans se prendre la tête sur la commande utilisée

Accéder aux clusters:
```bash
kubectl get po -A
```

Accéder à un dashboard minikube:
```bash
minikube dashboard
```

### Déployer un service

Créer un déploiement de type `NodePort` et l'exposer sur le port 8080:
```bash
kubectl create deployment hello-minikube --image=kicbase/echo-server:1.0
kubectl expose deployment hello-minikube --type=NodePort --port=8080
```

Une fois déployer, on peut afficher ses informations:
```bash
kubectl get services hello-minikube
```

Pour y accéder plus simplement:
```bash
minikube service hello-minikube
```

Si besoin de faire du port-forwarding:
```bash
kubectl port-forward service/hello-minikube 7080:8080
```
Vous pouvez y accéder [en localhost](htpp://localhost:7080/).

### Déployer un LoadBalancer

Créer un déploiement de type `LoadBalancer` et l'exposer sur le port 8080:
```bash
kubectl create deployment balanced --image=kicbase/echo-server:1.0
kubectl expose deployment balanced --type=LoadBalancer --port=8080
```

Il faut ensuite démarrer un tunnel pour que cela fonctionne:
```bash
minikube tunnel
```

Et enfin, pour avoir l'IP avec laquelle on peut accéder à notre loadbalancer:
```bash
kubectl get services balanced
```

Vous pouvez maintenant y accéder avec <EXTERNAL_IP>:8080


