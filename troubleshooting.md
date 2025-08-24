# Rapport de troubleshooting : 

# Conflit entre Nginx principal et services Swarm

## 📌 Contexte
Lors du déploiement de notre stack WoodyToys (TP9), nous avons rencontré un problème : les services Swarm n’étaient pas accessibles via le domaine `swarm.l1-6.tonyephec.cloud`.  
À la place, les requêtes retournaient des **redirections 301** vers `https://www.l1-6.tonyephec.cloud`.  

Nous avons donc mené une investigation en utilisant **plusieurs outils** pour collecter les symptômes et remonter à l’origine du problème.

---

## 🔧 Outils utilisés
- **curl** → pour tester directement l’accès HTTP/HTTPS sur IP et sur domaine.  
- **wget** → pour mesurer les temps de chargement récursifs et observer les redirections.  
- **docker service logs** → pour analyser les erreurs dans les services `reverse` et `db`.  
- **Wireshark (mention)** → capture de trames pour confirmer les redirections HTTP 301 renvoyées par le Nginx système.

---

## 📊 Résultats des analyses

### 1. Test avec `curl` sur le domaine et des `wget`
```
bash
curl http://swarm.l1-6.tonyephec.cloud/api/misc/time

```
Résultats : 
```
<html>
<head><title>301 Moved Permanently</title></head>
<body>
<center><h1>301 Moved Permanently</h1></center>
<hr><center>nginx/1.24.0</center>
</body>
</html>
```
👉 Cela montre que c’est le Nginx système (port 80) qui répond.


- et avec `wget`
```
time wget -O - http://swarm.l1-6.tonyephec.cloud > /dev/null
time wget -r -np -nH --cut-dirs=1 http://swarm.l1-6.tonyephec.cloud
```
Avec retour : 
```
HTTP request sent, awaiting response... 301 Moved Permanently
Location: https://www.l1-6.tonyephec.cloud/ [following]
--2025-08-24 00:50:41--  https://www.l1-6.tonyephec.cloud/
Resolving www.l1-6.tonyephec.cloud... 51.75.141.167
Connecting to www.l1-6.tonyephec.cloud|51.75.141.167|:443... connected.
HTTP request sent, awaiting response... 200 OK
```

---
### 2. Analyse des logs `reverse`
```
docker service logs woodytoys_reverse
```
Erreurs relevées :
```
[emerg] 1#1: host not found in upstream "api" in /etc/nginx/conf.d/default.conf:5
nginx: [emerg] host not found in upstream "api"
```
👉 Le reverse proxy Swarm ne trouvait pas le service api, car celui-ci ne tournait pas correctement.


---
### 3. Analyse des logs db
```
docker service logs woodytoys_db
```
Erreurs relevées :
```
[ERROR] [InnoDB] Tablespace flags are invalid in datafile: ./ibdata1
[ERROR] Plugin initialization aborted with error Data structure corruption.
[ERROR] Data Dictionary initialization failed.
```
👉 Le volume MySQL était corrompu, empêchant l’API de démarrer et donc le reverse proxy de router.


---
### 4.Observation des ports
En inspectant les services avec docker ps, nous avons remarqué que :
```
woodytoys_reverse   ttranthi/woody_rp:latest   80/tcp
web                 secure-web                 0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp
```
➡️ Le service web (héritage de l’infra existante) publiait déjà les ports 80 et 443.
➡️ Mais le reverse proxy woodytoys_reverse n’exposait aucun port vers l’hôte : il écoutait uniquement sur 80/tcp en interne.


---
🧩 Problème identifié

* Conflit entre le Nginx global (port 80) et le reverse proxy de la stack Swarm.

* Le domaine `swarm.l1-6.tonyephec.cloud` pointait sur le port 80 → intercepté par Nginx global → redirection 301.

* En parallèle, la DB corrompue bloquait l’API, ce qui expliquait l’erreur `host not found in upstream "api"` côté reverse proxy Swarm.


---
🛠️ Résolution
```
1. Changement de port des stacks
Modification de stack.yml :

reverse:
  ports:
    - "8080:8080"

2. Redéploiement de la stack et du volume de la db

docker volume ls
docker volume rm <nom_volume_db>
docker stack deploy -c stack.yml woodytoys
docker stack services woodytoys

3. Vérification

curl http://51.75.141.167:8080/api/misc/time
```
✅ Fonctionnel → le service Swarm répond correctement.

---

Même si nous n’avons pas utilisé Wireshark directement dans cette investigation, il aurait pu servir comme outil complémentaire afin de confirmer les symptômes observés au niveau réseau.

En particulier, une capture de trafic HTTP lors de l’appel à :
```curl http://swarm.l1-6.ephec-ti.be/
```
aurait montré :

* Un paquet HTTP/1.1 301 Moved Permanently

* Avec l’en-tête `Location: https://www.l1-6.ephec-ti.be/`

Cela aurait permis de visualiser la redirection directement dans les trames réseau, confirmant ainsi le comportement observé avec `curl` et `wget`.

Dans ce cas précis, les outils en ligne de commande (curl, wget, docker service logs) ont été suffisants pour diagnostiquer le problème, mais Wireshark aurait pu apporter une preuve supplémentaire et indépendante.


## ✅ Conclusion

- Le problème était lié à un conflit de port (80) entre Nginx global et le Swarm.

- Outils utilisés : curl, wget, docker service logs.

- Symptômes analysés : redirections 301, erreurs Nginx upstream not found, corruption DB.

- Solution : publication sur 8080 dans le reverse de la stack.

- Les tests (curl et wget) montrent que l’accès au service Swarm est maintenant fonctionnel.