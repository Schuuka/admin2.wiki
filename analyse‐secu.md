# Analyse de sécurité : 

## 1. Introduction

Ce document présente une analyse de sécurité de l’infrastructure mise en place dans le cadre du projet Woodytoys.
L’objectif est d’identifier les biens critiques, les vulnérabilités et menaces associées, puis de proposer des contre-mesures adaptées.
L’analyse se base à la fois sur l’observation pratique (tests de performance, analyse de logs) et sur une réflexion théorique de sécurisation des services.

---

## 2. Contexte et périmètre

L’infrastructure repose sur un VPS unique hébergé chez OVH. Elle est organisée de la manière suivante :

* Docker Swarm installé sur le VPS, permettant de déployer plusieurs services de manière orchestrée.

* Services déployés :

  * Reverse Proxy (Nginx) : point d’entrée unique, exposé sur Internet via les ports 80 et 443.

  * API Woodytoys (Flask) : service applicatif gérant les produits et commandes.

  * Base de données (MariaDB) : stockage persistant des données de l’application.

  * Redis (cache) : optimisation des performances en réduisant la charge sur la DB.

  * DNS primaire (Bind9) avec DNSSEC activé pour garantir l’intégrité des réponses DNS.

* Sécurité hôte (VPS) :

  * Accès SSH uniquement par clé publique (désactivation du mot de passe).

  * Firewall configuré via UFW, seuls les ports nécessaires sont ouverts :

    * 22xx (SSH personnalisé)

    * 53 (DNS TCP/UDP)

    * 80/443 (HTTP/HTTPS)

    * 8080 (reverse proxy de test Swarm)

    * 3306 (DB, accessible seulement depuis le réseau interne Docker)

* Limites de périmètre :

  * Pas de DNS secondaire.

  * Pas de service mail.

  * Pas de haute disponibilité multi-VPS (Swarm limité à un seul nœud).

---

Schéma réseau : 

<img width="768" height="432" alt="infra_docker_swarm" src="https://github.com/user-attachments/assets/e37e0c2c-f35f-4978-8ea4-09f4b3b88106" />


---

## 3. Biens à protéger

Bien | Description | Importance | Risque en cas d’indisponibilité
-- | -- | -- | --
Base de données (MariaDB) | Stockage central des produits, utilisateurs, commandes | Critique | Perte de toutes les données métiers (arrêt du service complet)
API (Flask) | Interface applicative entre front et DB | Élevée | L’application devient inutilisable
Reverse Proxy (Nginx) | Point d’entrée unique exposé sur Internet | Élevée | Les utilisateurs ne peuvent plus accéder au service
Cache (Redis) | Optimisation des requêtes répétitives | Moyenne | Dégradation des performances, mais pas d’arrêt total
DNS primaire (Bind9 + DNSSEC) | Résolution des noms du domaine woodytoys | Élevée | Les services deviennent inaccessibles via leur FQDN
VPS (hôte) | Support physique et logique de tous les services | Critique | Tous les services deviennent inaccessibles

### 3.1 Analyse des risques

| #  | Menace / Vulnérabilité              | Probabilité | Impact  | Estimation du risque | Contre-mesures mises en place / prévues |
|----|-------------------------------------|-------------|---------|-----------------------|-----------------------------------------|
| 1  | Accès SSH non autorisé (brute-force) | Élevée      | Élevé   | Élevé                | Port SSH personnalisé (22021), authentification par clé uniquement, Fail2Ban, firewall (UFW) |
| 2  | Exploitation de failles système (VPS non patché, services inutiles) | Moyenne     | Élevé   | Élevé                | Mises à jour régulières, durcissement du VPS, désactivation des services inutiles |
| 3  | Attaques DDoS / saturation réseau   | Moyenne     | Élevé   | Élevé                | Pare-feu (UFW), Fail2Ban, mitigation OVH incluse, possibilité de scaling via Swarm |
| 4  | Panne matérielle chez l’hébergeur   | Faible      | Élevé   | Modéré               | Sauvegardes régulières (backups locaux / SCP), hébergeur OVH redondant |
| 5  | Service DNS indisponible / corruption (cache poisoning, spoofing) | Moyenne     | Moyen   | Moyen                | DNSSEC activé, transfert limité, firewall, mise à jour régulière de Bind9 |
| 6  | Fuite ou interception de données (non chiffrées) | Moyenne     | Élevé   | Élevé                | HTTPS obligatoire (certificat Let’s Encrypt wildcard), TLS 1.3 activé, headers de sécurité |
| 7  | Injection SQL via le site web / API | Faible      | Élevé   | Modéré               | Utilisation d’un utilisateur DB non privilégié, validation des entrées PHP, séparation réseaux (`secure_db_net`) |
| 8  | Vulnérabilités applicatives (PHP, Nginx, images Docker) | Moyenne     | Moyen   | Moyen                | Utilisation d’images officielles, mises à jour régulières, scans de vulnérabilités |
| 9  | Service web indisponible (crash, surcharge applicative) | Moyenne     | Moyen   | Moyen                | Swarm avec plusieurs replicas (API/Front), healthchecks, logs/monitoring |
| 10 | Vol ou corruption de certificats TLS | Faible      | Élevé   | Modéré               | Certificats stockés dans `/etc/letsencrypt/`, renouvellement automatisé via Certbot, permissions strictes |
| 11 | Spam / phishing (mail non sécurisé) | Moyenne     | Moyen   | Moyen                | SPF, DKIM et DMARC configurés, SpamAssassin, monitoring mail |


---

## 4. Vulnérabilités et menaces

### 4.1 VPS et Docker
#### 4.1.1 Confidentialité
- Accès SSH encore basé sur un mot de passe simple (`user/securepwd123`) → vulnérable aux attaques par force brute.  
- Variables d’environnement sensibles (mots de passe DB) stockées en clair dans les fichiers `stack.yml`.  
- Docker expose certains sockets de gestion qui, mal protégés, pourraient permettre une compromission complète.  

#### 4.1.2 Intégrité
- Système d’exploitation et images Docker non systématiquement mis à jour → exposition aux CVE connues.  
- Risque d’utilisation d’images Docker non vérifiées (provenant de DockerHub public).  
- Configuration système et fichiers `nginx.conf` non versionnés ni protégés → risque de modification non autorisée.  

#### 4.1.3 Disponibilité
- Ressources limitées du VPS (CPU/RAM/disque) → risque de saturation si plusieurs services sont sollicités.  
- Attaques DDoS possibles directement sur l’IP publique OVH.  
- Dépendance au réseau Docker overlay : une mauvaise configuration peut isoler les containers.  
- Conflit de ports (80, 443, 8080) entre plusieurs stacks → services inaccessibles.  

---

### 4.2 Service DNS
#### 4.2.1 Confidentialité
- Pas de restrictions sur les transferts de zone → risque de fuite d’informations.  
- Exposition publique des enregistrements internes (par ex. sous-domaines techniques).  

#### 4.2.2 Intégrité
- Risque de cache poisoning si les requêtes sortantes ne sont pas sécurisées.  
- DNSSEC partiellement configuré (RRSIG présents mais pas de DS dans la zone parente) → perte de confiance si compromis.  
- Modification non autorisée des zones possible sans authentification forte.  

#### 4.2.3 Disponibilité
- Présence d’un seul serveur DNS faisant autorité (pas de secondaire).  
- En cas de panne ou attaque DoS, aucun fallback → toute résolution de noms échoue.  
- Signatures DNSSEC expirées → blocage potentiel de la résolution.  

---

### 4.3 Service Web (Nginx + Front)
#### 4.3.1 Confidentialité
- Certificat TLS valide, mais configuration HSTS absente → exposition aux attaques de downgrade.  
- Fuites d’informations possibles via les en-têtes par défaut (`nginx/1.24.0` visible).  
- Accès potentiels à la DB si le code PHP/Flask n’est pas protégé contre les injections.  

#### 4.3.2 Intégrité
- Risques d’injections SQL depuis l’API Flask si les entrées ne sont pas filtrées.  
- Vulnérabilités XSS/CSRF possibles dans le front si l’authentification utilisateur est ajoutée.  
- Certificats TLS nécessitent un renouvellement automatique (sinon service interrompu).  

#### 4.3.3 Disponibilité
- Reverse proxy plantant sur `host not found in upstream "api"` → coupure complète du service.  
- Services exposés en clair sur 8080 avant TLS → possible attaque MITM.  
- Pas de mécanisme de **rate limiting** → vulnérable aux attaques DoS.  
- Pas de load balancing intelligent → saturation possible en cas de pic de trafic.  

---

### 4.4 Base de données (MariaDB)
#### 4.4.1 Confidentialité
- Mot de passe utilisateur en clair dans `stack.yml`.  
- Connexions internes non chiffrées (plain TCP 3306).  
- Risque si un container compromis peut sniffer le trafic interne.  

#### 4.4.2 Intégrité
- Logs montrent des corruptions InnoDB (`ibdata1`) → risque de perte ou altération des données.  
- Absence de validation côté applicatif → possibilité d’injections SQL si code vulnérable.  

#### 4.4.3 Disponibilité
- Un seul replica → SPOF (Single Point of Failure).  
- Pas de sauvegarde automatique ni réplication → perte définitive en cas de crash.  
- Dépendance critique : toute panne DB rend les services web et API inaccessibles.  

---

### 4.5 Docker Swarm
#### 4.5.1 Risques principaux
- Perte du quorum si le seul manager tombe (puisque pas de cluster multi-manager).  
- Échec de déploiement des services sur certains workers (`no suitable node`) → indisponibilité API.  
- Risque si les tokens Swarm sont exposés (permettent de rejoindre ou compromettre le cluster).  
- Pas de mécanisme de placement avancé (la DB tourne sur le même VPS que le reverse proxy).  

---

## 5. Contre-mesures mises en place

Déjà en place :

**Hardening** : Mises à jour régulières du VPS et des services/conteneurs, suppression des services inutiles, vérification des ports ouverts.

**SSH** : Authentification par clé uniquement, désactivation du login root.

**Fail2Ban** : Actif pour bannir automatiquement les IP suspectes.

**Pare-feu (IpTable/UFW)** : Ports restreints, filtrage des flux entrants et sortants.

**Docker/Docker Swarm** : Conteneurisation des services, segmentation réseau pour isoler les flux critiques.

**Variables d’environnement** : Utilisées pour protéger les données sensibles dans la configuration applicative.

**DNSSEC **: Activé via Bind9 pour authentifier les enregistrements DNS et désactiver la récursion publique.

**Formation du personnel** : Sensibilisation réalisée sur le phishing et la gestion des accès.

SpamAssassin, DMARC, DKIM, SPF : Déployés et configurés pour la sécurité des mails, alignement MX-PTR-A vérifié.

**Isolation des services** : Chaque service fonctionne dans son propre conteneur et sous-réseau Docker pour limiter les risques de compromission latérale.

**Automatisation du renouvellement Let's Encrypt** : Le certificat TLS Let's Encrypt est renouvelé automatiquement.

**Sauvegardes automatiques** : Pour des sauvegardes régulières et horodatées (par exemple via SCP), avec stockage local ou externe pour la résilience.

---

## 6. Contre-mesures à faire

DNS secondaire : garantir disponibilité de la zone même si le primaire tombe.

Sauvegardes automatiques de la DB : résoudre le problème des corruptions (mysqldump + restauration).

Monitoring (Prometheus/Grafana) : supervision des conteneurs, CPU/RAM, disponibilité.

Healthchecks Docker : relancer automatiquement les conteneurs défaillants.

---

## 7. Validation et suivi des contre-mesures

Afin de garantir l’efficacité des contre-mesures mises en place, nous avons procédé à une phase de validation au moment du déploiement, suivie d’un plan de vérification régulière.

- **Accès SSH**  
  Après la désactivation de l’authentification par mot de passe, nous avons confirmé qu’il n’était plus possible de se connecter aux VPS autrement qu’avec une clé SSH autorisée.

- **Fail2Ban**  
  Plusieurs tentatives de connexion volontairement erronées ont été réalisées. Comme prévu, Fail2Ban a bloqué l’adresse IP fautive, empêchant tout nouvel accès. Nous avons également vérifié que seuls les ports nécessaires étaient ouverts via le pare-feu.

- **Certificats SSL/TLS**  
  La validation s’est faite en testant l’accès HTTPS au site web, confirmant que les connexions ne passent plus en HTTP. La date d’expiration des certificats est également surveillée afin d’anticiper leur renouvellement automatique.

- **Backups**  
  Même si la mise en place reste partielle, une bonne pratique consiste à vérifier tous les 1 à 2 mois que les sauvegardes sont bien réalisées et restaurables.

Avec un outil de monitoring comme Prometheus, ce serait pratique de suivre régulièrement les tableaux et d’activer des alertes automatiques pour être avertis dès qu’un problème apparaît.

---

## 8. Risques résiduels

Malgré la mise en place des contre-mesures décrites dans ce document (sécurisation SSH, pare-feu, Fail2Ban, certificats TLS, etc.), certains risques subsistent. Ces risques résiduels sont inhérents au contexte de notre infrastructure et ne peuvent pas être totalement éliminés.

### 8.1 Vulnérabilités logicielles

Même si les systèmes sont mis à jour régulièrement, il reste toujours une période de vulnérabilité entre la découverte d’une faille et son correctif. Une attaque “zero-day” sur Docker, Nginx ou le noyau Linux pourrait compromettre l’intégrité de l’infrastructure avant qu’un patch ne soit disponible.

### 8.2 Disponibilité limitée

Notre infrastructure repose sur un seul VPS et ne bénéficie donc pas d’une haute disponibilité complète. En cas de panne matérielle chez l’hébergeur (OVH), d’interruption réseau ou d’attaque DDoS massive, nos services pourraient devenir indisponibles sans solution de basculement immédiat.

### 8.3 Risques humains

Les erreurs de configuration (par exemple une mauvaise règle de firewall ou un volume Docker supprimé accidentellement) restent possibles. Le facteur humain est une cause fréquente d’incidents et ne peut pas être totalement supprimé.

### 8.4 Sauvegardes

Même si les sauvegardes sont prévues, leur automatisation et leur vérification régulière ne sont pas encore mises en place. Le risque existe donc de découvrir trop tard qu’une sauvegarde est incomplète ou inutilisable.

### 8.5 Limites des contre-mesures

* Fail2Ban : efficace contre les tentatives basiques de brute-force, mais inutile face à des attaques distribuées depuis de nombreuses adresses IP.

* TLS/SSL : garantit la confidentialité, mais n’empêche pas les attaques applicatives (SQLi, XSS).

* Firewall : limite les services exposés, mais ne protège pas contre une faille exploitable sur un service légitime.