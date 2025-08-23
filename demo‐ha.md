# Démo partie "haute disponibilité"

[lien de la vidéo](https://www.youtube.com/watch?v=3gNOT9swaEU)

c'est la vidéo de florian car nous avons fait le tp8 ensemble mais pour les tp 9 et 10, on était séparé.

## Wiki : 

# TP8 : Docker Swarm & High Availability

## Introduction
Nous avons déjà sécurisé et conteneurisé l’infrastructure WoodyToys.  
Ici, nous allons la rendre **hautement disponible** grâce à **Docker Swarm**.  
Cela permet :
- de répliquer les services,
- de tolérer la panne d’un node,
- de mettre à jour sans interruption.

---

## 1. Publier une image sur DockerHub

### 1.1 Construire l’image
Dans `~/woodytoys/` créez un `Dockerfile` minimal :

```
dockerfile
FROM nginx:1.25.4
COPY ./index.html /usr/share/nginx/html/
```

Construisez et taggez avec votre identifiant DockerHub :

```
docker build -t ttranthi/woody_web:1.0 .
```
Testez localement : 
```
docker run -d -p 8080:80 --name test-web ttranthi/woody_web:1.0
curl http://localhost:8080
docker stop test-web
```
## 1.2 Pousser l’image

```
docker login
docker push ttranthi/woody_web:1.0
```
Vérifiez depuis un autre VPS :

```
docker run -d -p 8080:80 ttranthi/woody_web:1.0
curl http://<IP_VPS>:8080
```

## 2. Mise en place du Swarm
### 2.1 Initialisation
Sur le manager : 
```
docker swarm init
```
Notez la commande docker `swarm join ...` et exécutez-la sur vos workers.

Vérifiez:
```
docker node ls
```
### 2.2 Gestion des nodes
Promouvoir et rétrograder un worker en manager : 

```
docker node promote <nom_du_node>

docker node demote <nom_du_node>
```

### 2.3 Déploiement d’un service
Créez un service répliqué : 
```
docker service create --name web \
  -p 8080:80 --replicas 2 \
  ttranthi/woody_web:1.0


docker service ls
docker service ps web


curl http://<IP_NODE>:8080

```

### 2.4 Scaling et mise à jour
Scaler le service :

```
docker service scale web=5


docker service update --image ttranthi/woody_web:2.0 web


sudo systemctl stop docker
```
## 3. DNS Round-Robin

Pour répartir la charge entre plusieurs entrées du cluster, ajoutez plusieurs enregistrements `A` dans votre zone DNS :

```
swarm   IN A  51.75.141.167   ; Node 1
swarm   IN A  51.75.141.200   ; Node 2
swarm   IN A  51.75.141.210   ; Node 3


dig swarm.l1-6.tonyephec.cloud @1.1.1.1

```

Le DNS retournera aléatoirement une des IP → distribution simple du trafic.


Commande | Description
-- | --
`docker swarm init` | Initialiser un cluster Swarm
`docker swarm join` | Joindre un worker au cluster
`docker node ls` | Lister les nodes du cluster
`docker node promote/demote` | Changer le rôle d’un node
`docker service create` | Déployer un service répliqué
`docker service ls` | Lister les services
`docker service ps <service>` | Voir où tournent les containers
`docker service scale` | Modifier le nombre de réplicas
`docker service update` | Mettre à jour une image en continu

Avec cette configuration, `swarm.l1-6.tonyephec.cloud` reste accessible même si un node tombe.
Docker Swarm + DNS round robin assurent une tolérance aux pannes et une haute disponibilité.