# Démo de la config et de la sécurisation du DNS et du Web

[Lien de la vidéo](https://youtu.be/soRQMqpiJE8)

## Wiki des tps : 

# TP4

## 1. Initialisation de l'environnement

```bash
mkdir -p ~/dns/{config,zone}
cd ~/dns
```

## 2. Installation et configuration de Bind9


> ```bash
> sudo netstat -tulnp | grep :53
> sudo systemctl stop systemd-resolved
> sudo systemctl disable systemd-resolved
> ```


Créez le fichier de zone:

```bash
# Création du fichier de zone
cat > ~/dns/zone/l1-6.zone << 'EOF'
; Zone file for l1-6.tonyephec.cloud
$TTL 86400      ; 1 day
@       IN      SOA     ns.l1-6.tonyephec.cloud. admin.l1-6.tonyephec.cloud. (
                        2025022801      ; serial (YYYYMMDDNN)
                        21600           ; refresh (6 hours)
                        3600            ; retry (1 hour)
                        604800          ; expire (1 week)
                        86400           ; minimum TTL (1 day)
                        )
; Serveurs de noms
@       IN      NS      ns.l1-6.tonyephec.cloud.

; Enregistrements A
@       IN      A       51.75.141.167    ; Adresse IP du domaine racine
ns      IN      A       51.75.141.167    ; Serveur DNS
www     IN      A       51.75.141.167    ; Site web

EOF
```

### 2.1 Validation de la configuration

```bash
# Lancement du container avec les fichiers montés
docker run -d --name=dns \
  -p 53:53/udp -p 53:53/tcp \
  --mount type=bind,source=$(pwd)/config/named.conf,target=/etc/bind/named.conf \
  --mount type=bind,source=$(pwd)/zone/l1-6.zone,target=/etc/bind/l1-6.zone \
  internetsystemsconsortium/bind9:9.18

# Vérification de la syntaxe et du contenu
docker exec dns named-checkconf /etc/bind/named.conf
docker exec dns named-checkzone l1-6.tonyephec.cloud /etc/bind/l1-6.zone

# Vérification du fonctionnement
dig @localhost ns.l1-6.tonyephec.cloud
dig @localhost www.l1-6.tonyephec.cloud
```

### 2.2 Création de l'image personnalisée

```bash
# Création du Dockerfile
cat > ~/dns/Dockerfile << 'EOF'
FROM internetsystemsconsortium/bind9:9.18

COPY config/named.conf /etc/bind/named.conf
COPY zone/l1-6.zone    /etc/bind/l1-6.zone

RUN chown -R bind:bind /etc/bind/

EXPOSE 53/udp 53/tcp

ENTRYPOINT ["/usr/sbin/named"]
CMD ["-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
EOF
```

```bash
# Construction et déploiement
docker build -t dns-woodytoys .
docker stop dns && docker rm dns
docker run -d --name=dns -p 53:53/udp -p 53:53/tcp --restart=unless-stopped dns-woodytoys
```

### 2.3 Configuration pour faciliter les mises à jour

```bash
docker stop dns && docker rm dns
docker run -d --name=dns \
  -p 53:53/udp -p 53:53/tcp \
  --restart=unless-stopped \
  --mount type=bind,source=$(pwd)/zone/l1-6.zone,target=/etc/bind/l1-6.zone \
  dns-woodytoys
```

## 3. Délégation de la zone DNS

### 3.1 Resource Records pour la délégation

Créez un fichier avec les informations de délégation:

```bash
# Création du fichier de délégation
cat > ~/dns/delegation_records.txt << 'EOF'
l1-6    IN    NS    ns.l1-6.tonyephec.cloud.
ns.l1-6 IN    A     51.75.141.167
EOF
```
à mettre dans la zone DNS de OVH manager

### 3.2 Vérification de la délégation

```bash
# Vérification que la délégation a été correctement configurée
dig @ns110.ovh.net l1-6.tonyephec.cloud NS

# Vérification du fonctionnement complet
ping www.l1-6.tonyephec.cloud
```

### 3.3 Validation avec Zonemaster

Testez votre domaine sur [Zonemaster](https://www.zonemaster.net/) pour s'assurer qu'il respecte les bonnes pratiques DNS.

Résultats: <https://www.zonemaster.net/fr/result/fc4ffb1f665e000a>

## 4. Sécurisation avec DNSSEC

### 4.1 Activation de DNSSEC

```bash
# Mise à jour du fichier named.conf pour activer DNSSEC
cat > ~/dns/config/named.conf << 'EOF'
options {
  directory "/var/cache/bind";
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l1-6.tonyephec.cloud." {
  type master;
  inline-signing yes;
  dnssec-policy default;
  file "/etc/bind/l1-6.zone";
  allow-transfer {
    none;
  };
};
EOF
```

### 4.2 Déploiement de la configuration DNSSEC

```bash
# Reconstruction de l'image avec DNSSEC
docker build -t dns-woodytoys:dnssec .

# Création d'un volume pour les données DNSSEC
docker volume create dns-data

# Déploiement avec persistance des données DNSSEC
docker stop dns && docker rm dns
docker run -d --name=dns \
  -p 53:53/udp -p 53:53/tcp \
  --restart=unless-stopped \
  --mount type=bind,source=$(pwd)/zone/l1-6.zone,target=/etc/bind/l1-6.zone \
  --mount type=volume,source=dns-data,target=/var/cache/bind \
  dns-woodytoys:dnssec
```

### 4.3 Vérification des signatures DNSSEC

```bash
# Vérification des signatures sur les enregistrements
dig @localhost www.l1-6.tonyephec.cloud +dnssec

# Récupération des clés DNSSEC
dig @localhost l1-6.tonyephec.cloud DNSKEY
```

### 4.4 Génération du Record DS

```bash
# Accéder au container avec /bin/sh
docker exec -it dns /bin/sh

# Localiser et générer le DS record à partir de la clé KSK
ls -la /var/cache/bind/K*.key
dnssec-dsfromkey /var/cache/bind/Kl1-6.tonyephec.cloud.+013+22999.key
```

Résultat:

```bash
l1-6.tonyephec.cloud. IN DS 22999 13 2 E834D9367436128951FA410D30025FD4DD3CB8967544B6FBD3722F482C986F9A
```

# TP5-6

# Service web public WoodyToys

## 1. Structure de travail
```bash
mkdir -p ~/woodytoys/{html/{www,blog},config}
cd ~/woodytoys
```

## 2. Pages statiques

```
cat > ~/woodytoys/html/www/index.html << 'EOF'
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>WoodyToys</title>
</head>
<body>
  <h1>Bienvenue sur le site de WoodyToys</h1>
  <p>Groupe L1-6</p>
</body>
</html>
EOF

cat > ~/woodytoys/html/blog/index.html << 'EOF'
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Blog WoodyToys</title>
</head>
<body>
  <h1>Blog de WoodyToys</h1>
  <p>Groupe L1-6</p>
</body>
</html>
EOF
```

## 3. Configuration Nginx

```cat > ~/woodytoys/config/nginx.conf << 'EOF'
events {}

http {
  include /etc/nginx/mime.types;
  default_type application/octet-stream;

  log_format vhost '[$host] $remote_addr [$time_local] $status "$request" $body_bytes_sent';
  access_log /dev/stdout vhost;
  error_log /dev/stderr;

  server {
    listen 80;
    server_name www.l1-6.tonyephec.cloud;
    root /var/www/html/www;
    index index.html;
  }

  server {
    listen 80;
    server_name blog.l1-6.tonyephec.cloud;
    root /var/www/html/blog;
    index index.html;
  }
}
EOF
```

## 4. Dockerfile et lancement

```cat > ~/woodytoys/Dockerfile << 'EOF'
FROM nginx:latest
COPY config/nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
EOF

docker build -t woody-web .
docker run -d --name web -p 80:80 \
  -v $(pwd)/html:/var/www/html \
  woody-web
```

## 5. Vérifications

```# Vérifier que DNS renvoie bien l’IP du VPS
dig www.l1-6.tonyephec.cloud @1.1.1.1

# Vérifier les réponses locales
curl -H "Host: www.l1-6.tonyephec.cloud" http://localhost
curl -H "Host: blog.l1-6.tonyephec.cloud" http://localhost

# Voir les logs Nginx
docker logs -f web
```

# Sécurisation du service web, woodytoys

## 1. Recopier l'environnement de travail

```
mkdir -p ~/secure
cd ~/secure

cp -r ~/woodytoys/* ./
```

## 2. Sécuriser les données

Créer 2 réseaux Docker pour isoler la base de données

```
cat > docker-compose.yaml << 'EOF'
services:
  web:
    container_name: web
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./html:/var/www/html
      - ./config/nginx.conf:/etc/nginx/nginx.conf
      - letsencrypt:/etc/letsencrypt
    depends_on:
      - php
    restart: unless-stopped
    networks:
      - dmz

  php:
    container_name: php
    build:
      context: ./php
      dockerfile: Dockerfile
    volumes:
      - ./html/www:/var/www/html/www
    restart: unless-stopped
    networks:
      - dmz
      - db_net
    env_file: 
      - db.env

  db:
    container_name: db
    image: mariadb:11.1
    volumes:
      - db-data:/var/lib/mysql
      - ./woodytoys.sql:/docker-entrypoint-initdb.d/woodytoys.sql
      - ./db/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
    env_file:
      - db/root.env
      - db.env
    restart: unless-stopped
    networks:
      - db_net

networks:
  dmz:
    driver: bridge
  db_net:
    driver: bridge

volumes:
  db-data:
  letsencrypt:
EOF
```

> Création d'un utilisateur avec privilèges limités pour l'accès à la DB

```
cat > db/root.env << 'EOF'
MARIADB_ROOT_PASSWORD=MySecureRootPassword123
EOF

cat > db.env << 'EOF'
MARIADB_HOST=db
MARIADB_DATABASE=woodytoys
MARIADB_USER=user
MARIADB_PASSWORD=securepwd123
EOF

cat > woodytoys.sql << 'EOF'
USE woodytoys;

CREATE TABLE products (
  id mediumint(8) unsigned NOT NULL auto_increment,
  product_name varchar(255) default NULL,
  product_price varchar(255) default NULL,
  PRIMARY KEY (id)
) AUTO_INCREMENT=1;

INSERT INTO products (product_name,product_price) VALUES 
  ("Set de 100 cubes multicolores","50"),
  ("Yoyo","10"),
  ("Circuit de billes","75"),
  ("Arc à flèches","20"),
  ("Maison de poupées","150");

-- Création d'un utilisateur avec privilèges limités
CREATE USER 'user'@'php' IDENTIFIED BY 'ecurepwd123';
GRANT SELECT ON `woodytoys`.* TO 'user'@'php';
FLUSH PRIVILEGES;
EOF
```


***
Mise à jour du script PHP pour utiliser l'utilisateur non-privilégié

```
mkdir -p html/www
cat > html/www/products.php << 'EOF'
<html>
<style>
      table,
      th,
      td {
        padding: 10px;
        border: 1px solid black;
        border-collapse: collapse;
      }
</style>

<head>
<title>Catalogue WoodyToys</title>
</head>

<body>
<h1>Catalogue WoodyToys</h1>

<?php
$dbname = getenv('MARIADB_DATABASE');
$dbuser = getenv('MARIADB_USER');
$dbpass = getenv('MARIADB_PASSWORD');
$dbhost = getenv('MARIADB_HOST');
$connect = mysqli_connect($dbhost, $dbuser, $dbpass) or die("Unable to connect to '$dbhost'");
mysqli_select_db($connect,$dbname) or die("Could not open the database '$dbname'");
$result = mysqli_query($connect,"SELECT id, product_name, product_price FROM products");
?>

<table>
<tr>
    <th>Numéro de produit</th>
    <th>Descriptif</th> 
    <th>Prix</th>
</tr>

<?php
while ($row = mysqli_fetch_array($result)) {
    printf("<tr><th>%s</th> <th>%s</th> <th>%s</th></tr>", $row[0], $row[1],$row[2]);
}
?>

</table>
</body>
</html>
EOF
```

## 3. HTTPS

```
cat > Dockerfile << 'EOF'
FROM nginx:1.24

# Installation de certbot pour Let's Encrypt
RUN apt-get update && apt-get install -y certbot python3-certbot-nginx && apt-get clean

COPY config/nginx.conf /etc/nginx/nginx.conf
EXPOSE 80 443
EOF
```

certificat auto-signé pour https

```
mkdir -p certificate

# Génération d'un certificat auto-signé
sudo openssl req -nodes -newkey rsa:4096 -keyout certificate/nginx-selfsigned.key -out certificate/nginx-selfsigned.csr -subj "/C=BE/ST=Brabant-Wallon/L=Louvain-la-Neuve/O=WoodyToys/OU=IT/CN=www.l1-6.tonyephec.cloud"

# Auto-signature du certificat
sudo openssl x509 -signkey certificate/nginx-selfsigned.key -in certificate/nginx-selfsigned.csr -req -days 365 -out certificate/nginx-selfsigned.crt


cat > config/nginx.conf << 'EOF'
events {
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status '
                                   '"$request" $body_bytes_sent';
    access_log /dev/stdout log_per_virtualhost;
    error_log /dev/stderr;

    server {
        listen 80;
        server_name www.l1-6.tonyephec.cloud;
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl;
        server_name www.l1-6.tonyephec.cloud;
        index index.html;
        root /var/www/html/www/;
        
        ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
        ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;
        
        location ~ \.php$ {
            fastcgi_pass php:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }

    server {
        listen 80;
        server_name blog.l1-6.tonyephec.cloud;
        index index.html;
        root /var/www/html/blog/;
    }
}
EOF
```

construction et lancement des containers

```
docker compose down
docker compose build
docker compose up -d
```
## 3.1 certificat Let's Encrypt

```
sudo docker run --rm -it \
  -v /etc/letsencrypt:/etc/letsencrypt \
  certbot/certbot certonly --manual --preferred-challenges dns \
  --email admin@l1-6.tonyephec.cloud --agree-tos \
  -d l1-6.tonyephec.cloud -d *.l1-6.tonyephec.cloud

# pendant le process ils demanderont d'ajouter ca dans la zone
_acme-challenge IN TXT "cyo4Bbxz0muHs2WE01ew5LUKge4fbcg8j53MMBRgn_I"
_acme-challenge IN TXT "_9W1oXMtidngQHeplNMfv50mcC9l9FxHqplJcibfU1o"

```

on reçoie ça : 
```
Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/l1-6.tonyephec.cloud/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/l1-6.tonyephec.cloud/privkey.pem
```
qu'on rajoute dans le nginx.conf
et pour vérifier : 

```
# Redémarrage du service web pour appliquer la nouvelle configuration
docker compose exec web nginx -t
docker compose restart web

curl -vkI https://www.l1-6.tonyephec.cloud
curl -vkI https://blog.l1-6.tonyephec.cloud
```
