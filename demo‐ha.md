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


# TP9 : High Throughput sur WoodyToys

## 1. Préparation de l'environnement

### 1.1 Récupération du code source

```bash
# Créer un répertoire pour le projet
mkdir -p ~/high-throughput && cd ~/high-throughput

# Cloner le dépôt GitHub
git clone https://github.com/xavier-dubruille/woodytoys .
```

## 2. Adaptation pour Docker Swarm

### 2.1 Création du script de build

```bash
cd ~/high-throughput

# Créer un script de build personnalisé
cat > build_push.sh << 'EOF'
#!/bin/bash

set -e

username="ttranthi"
version="1.0"

docker build -t $username/woody_api:$version services/api
docker build -t $username/woody_rp:$version services/reverse-proxy
docker build -t $username/woody_database:$version services/database
docker build -t $username/woody_front:$version services/front

docker tag $username/woody_api:$version $username/woody_api:latest
docker tag $username/woody_rp:$version $username/woody_rp:latest
docker tag $username/woody_database:$version $username/woody_database:latest
docker tag $username/woody_front:$version $username/woody_front:latest

docker login

docker push $username/woody_api:$version
docker push $username/woody_api:latest
docker push $username/woody_rp:$version
docker push $username/woody_rp:latest
docker push $username/woody_database:$version
docker push $username/woody_database:latest
docker push $username/woody_front:$version
docker push $username/woody_front:latest
EOF

chmod +x build_push.sh

# Exécuter le script
./build_push.sh
```

### 2.2 Création du fichier stack.yml

```bash
cat > stack.yml << 'EOF'
version: "3.9"

services:
  db:
    image: ttranthi/woody_database:latest
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    volumes:
      - db-data:/var/lib/mysql
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager
      restart_policy:
        condition: on-failure

  api:
    image: ttranthi/woody_api:latest
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/api/ping"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure

  front:
    image: ttranthi/woody_front:latest
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure

  reverse:
    image: ttranthi/woody_rp:latest
    ports:
      - "8080:8080"
    deploy:
      replicas: 2
      restart_policy:
        condition: on-failure
    depends_on:
      - front
      - api

networks:
  default:
    driver: overlay

volumes:
  db-data:
EOF
```

## 3. Déploiement sur Swarm

### 3.1 Déploiement de la stack

```bash
# Sur le nœud manager
cd ~/high-throughput
docker stack deploy -c stack.yml woodytoys

# Vérifier le déploiement
docker stack services woodytoys
docker stack ps woodytoys

```

### 3.2 Mesure des performances initiales

```bash
# Mesurer les temps de réponse
time wget -O - http://swarm.l1-6.tonyephec.cloud:8080 > /dev/null
time curl http://swarm.l1-6.tonyephec.cloud:8080/api/misc/heavy?name=test
time curl http://swarm.l1-6.tonyephec.cloud:8080/api/products/last

# Mesurer le temps de chargement récursif
time wget -r -np -nH --cut-dirs=1 http://swarm.l1-6.tonyephec.cloud:8080
```
<img width="427" height="149" alt="image" src="https://github.com/user-attachments/assets/4a23c48a-9455-4781-bbab-cefdd0551761" />
(avec replicas)



## 4. Mise en Cache avec Redis

### 4.1 Modification de l'API pour utiliser Redis

```bash
# Créer un dossier pour la version avec Redis
mkdir -p ~/high-throughput/api-redis && cd ~/high-throughput/api-redis

# Copier les fichiers de l'API originale
cp -r ~/high-throughput/services/api/* .

# Créer le wrapper Redis
cat > redis_wrapper.py << 'EOF'
import redis
import json
from functools import wraps

redis_client = redis.Redis(host='redis', port=6379, db=0)

def cache_result(ttl=60):
    """
    Décorateur pour mettre en cache les résultats d'une fonction
    """
    def decorator(f):
        @wraps(f)
        def decorated_function(*args, **kwargs):
            # Générer une clé unique basée sur le nom de la fonction et ses arguments
            key = f"{f.__name__}:{str(args)}:{str(kwargs)}"
            
            # Vérifier si le résultat est en cache
            cached_value = redis_client.get(key)
            if cached_value:
                print(f"Cache hit for {key}")
                return cached_value.decode('utf-8')
            
            # Si non, exécuter la fonction et mettre en cache le résultat
            print(f"Cache miss for {key}")
            result = f(*args, **kwargs)
            redis_client.setex(key, ttl, result)
            return result
        return decorated_function
    return decorator
EOF

# Modifier le fichier main.py pour utiliser Redis
cat > main.py << 'EOF'
import uuid
from datetime import datetime

from flask import Flask, request
from flask_cors import CORS

import woody
from redis_wrapper import cache_result
import redis

app = Flask('my_api')
cors = CORS(app)

redis_client = redis.Redis(host='redis', port=6379, db=0)

@app.get('/api/ping')
def ping():
    return 'ping'

@app.route('/api/misc/time', methods=['GET'])
def get_time():
    return f'misc: {datetime.now()}'

@app.route('/api/misc/heavy', methods=['GET'])
@cache_result(ttl=30)
def get_heavy():
    name = request.args.get('name')
    r = woody.make_some_heavy_computation(name)
    return f'{datetime.now()}: {r}'

@app.route('/api/products', methods=['GET'])
def add_product():
    product = request.args.get('product')
    woody.add_product(str(product))
    redis_client.delete('get_last_product:():{}')
    return str(product) or "none"

@app.route('/api/products/<int:product_id>', methods=['GET'])
def get_product(product_id):
    return "not yet implemented"

@app.route('/api/products/last', methods=['GET'])
@cache_result(ttl=15)
def get_last_product():
    last_product = woody.get_last_product()
    return f'db: {datetime.now()} - {last_product}'

@app.route('/api/orders/do', methods=['GET'])
def create_order():
    product = request.args.get('order')
    order_id = str(uuid.uuid4())
    process_order(order_id, product)
    return f"Your process {order_id} has been created with this product : {product}"

@app.route('/api/orders/', methods=['GET'])
def get_order():
    order_id = request.args.get('order_id')
    status = woody.get_order(order_id)
    return f'order "{order_id}": {status}'

def process_order(order_id, order):
    status = woody.make_heavy_validation(order)
    woody.save_order(order_id, status, order)

if __name__ == "__main__":
    woody.launch_server(app, host='0.0.0.0', port=5000)
EOF
```

### 4.2 Build et déploiement de l'image avec Redis

```bash
# Construire et pousser l'image
docker build -t ttranthi/woody_api:redis .
docker push ttranthi/woody_api:redis

# Créer le fichier stack_redis.yml
cd ~/high-throughput
cat > stack_redis.yml << 'EOF'
version: "3.9"

services:
  db:
    image: ttranthi/woody_database:latest
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    volumes:
      - db-data:/var/lib/mysql
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager
      restart_policy:
        condition: on-failure

  redis:
    image: redis:alpine
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure

  api:
    image: ttranthi/woody_api:redis
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/api/ping"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
    deploy:
      replicas: 5
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure

  front:
    image: ttranthi/woody_front:latest
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure

  reverse:
    image: ttranthi/woody_rp:latest
    ports:
      - "8080:8080"
    deploy:
      replicas: 2
      restart_policy:
        condition: on-failure
    depends_on:
      - front
      - api

networks:
  default:
    driver: overlay

volumes:
  db-data:
EOF

# Déployer la stack avec Redis
docker stack deploy -c stack_redis.yml woodytoys
```
### 4.3 Mesure des performances avec Redis

```bash
# Premier appel (cache miss)
time curl http://swarm.l1-6.tonyephec.cloud:8080/api/misc/heavy?name=test

# Deuxième appel (cache hit)
time curl http://swarm.l1-6.tonyephec.cloud:8080/api/misc/heavy?name=test

# Premier appel à l'API produit (cache miss)
time curl http://swarm.l1-6.tonyephec.cloud:8080/api/products/last

# Deuxième appel à l'API produit (cache hit)
time curl http://swarm.l1-6.tonyephec.cloud:8080/api/products/last
```
<img width="989" height="502" alt="image" src="https://github.com/user-attachments/assets/1f57f9b0-f54b-46a6-82e5-dbcd9bb3bc11" />

---

## 6. Mise en place d'un CDN

### 6.1 Création d'un compte Gcore et configuration du CDN

Allez sur [https://gcore.com/](https://gcore.com/) et créez une nouvelle ressource : 

<img width="1551" height="394" alt="image" src="https://github.com/user-attachments/assets/9b0cb499-085f-42f7-9568-d8944973be61" />


### 6.2 Configuration DNS pour le CDN

```bash

# Modifier le fichier de zone pour ajouter le CNAME
echo "cdn   IN   CNAME   XXXXX.cdn.gcore.com." >> zone/l1-6.zone

# Incrémenter le serial dans le SOA

# Redémarrer le service DNS
docker restart dns
```

### 6.3 Modification du frontend pour utiliser le CDN

```bash
mkdir -p ~/high-throughput/front-cdn && cd ~/high-throughput/front-cdn

# Copier les fichiers du frontend
cp -r ~/high-throughput/services/front/* .

# Modifier l'index.html pour utiliser le CDN
# Changer l'URL de l'image dans index.html pour utiliser le CDN
# Remplacer /5mo.jpg par https://cdn.l1-6.tonyephec.cloud/5mo.jpg

# Construire et pousser l'image
docker build -t ttranthi/woody_front:cdn .
docker push ttranthi/woody_front:cdn
```

### 6.4 Déploiement de la version avec CDN

```bash
cd ~/high-throughput
cat > stack_redis_cdn.yml << 'EOF'
version: "3.9"

services:
  db:
    image: ttranthi/woody_database:latest
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    volumes:
      - db-data:/var/lib/mysql
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager
      restart_policy:
        condition: on-failure

  redis:
    image: redis:alpine
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure

  api:
    image: ttranthi/woody_api:redis
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/api/ping"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
    deploy:
      replicas: 5
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure

  front:
    image: ttranthi/woody_front:cdn
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure

  reverse:
    image: ttranthi/woody_rp:latest
    ports:
      - "8080:8080"
    deploy:
      replicas: 2
      restart_policy:
        condition: on-failure
    depends_on:
      - front
      - api

networks:
  default:
    driver: overlay

volumes:
  db-data:
EOF

# Déployer la stack avec CDN
docker stack deploy -c stack_redis_cdn.yml woodytoys
```

### 6.5 Mesure des performances avec CDN

```bash
# Mesurer le temps de chargement de la page
time wget -O - http://swarm.l1-6.tonyephec.cloud > /dev/null

# Mesurer le temps de chargement récursif
time wget -r -np -nH --cut-dirs=1 http://swarm.l1-6.tonyephec.cloud
```

<img width="1041" height="730" alt="Capture d'écran 2025-08-27 173134" src="https://github.com/user-attachments/assets/c3b74633-1a32-419b-905d-999bd2deb199" />

---

## 7. Résultats

| Configuration | Temps de chargement récursif | API lente | API DB |
|---------------|----------------------|-----------|--------|
| Initial       | 16.193 s               | 5.038 s    | 15.170 s |
| + Replicas    | 16.079 s               | 5.052 s    | 15.155 s |
| + Redis       | 16.099 s               | 5.043 s (miss) 0.031 S (hit) | 15.132 s (miss) 0.032 s (hit) |
| + CDN         | 0.015 s               | //    | // |
