
## Prérequis

- Ubuntu 22.04 LTS (ou autre distro Linux)
- Docker Engine ≥ 29.x
- Docker Compose Plugin ≥ 5.x

---

## Installation de Docker (Ubuntu 22.04)

```bash
# 1. Mise à jour du système
sudo apt update && sudo apt upgrade -y

# 2. Dépendances
sudo apt install apt-transport-https ca-certificates curl software-properties-common -y

# 3. Clé GPG officielle Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /usr/share/keyrings/docker.gpg

# 4. Dépôt Docker
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list

# 5. Installation
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin -y

# 6. Ajouter l'utilisateur courant au groupe docker
sudo usermod -aG docker $USER

# Vérification (après reconnexion ou dans un shell root)
docker --version
docker compose version
```



---

## Démarrage rapide

```bash
# Cloner le dépôt
git clone https://github.com/<votre-utilisateur>/wordpress-docker.git
cd wordpress-docker

# Télécharger les images
docker compose pull

# Lancer les conteneurs en arrière-plan
docker compose up -d

# Vérifier l'état des conteneurs
docker ps
```

Accéder à WordPress : **http://<IP-du-serveur>**

---

## Commandes utiles

```bash
# Voir les logs d'un service
docker logs wordpress
docker logs nginx
docker logs mariadb

# Arrêter les conteneurs
docker compose down

# Arrêter et supprimer les volumes
docker compose down -v

# Redémarrer un service
docker compose restart nginx

# Accéder au shell d'un conteneur
docker exec -it wordpress bash
docker exec -it mariadb bash
```

---

## Configuration

### Variables d'environnement (docker-compose.yml)

| Variable | Valeur par défaut | Description |
|----------|-------------------|-------------|
| `MYSQL_ROOT_PASSWORD` | `rootpassword` | Mot de passe root MariaDB |
| `MYSQL_DATABASE` | `wordpress` | Nom de la base de données |
| `MYSQL_USER` | `wordpress` | Utilisateur MariaDB |
| `MYSQL_PASSWORD` | `wordpress` | Mot de passe utilisateur |
| `WORDPRESS_DB_HOST` | `mariadb:3306` | Hôte de la base de données |

> ⚠️ **En production**, remplacer ces valeurs par des variables d'environnement via un fichier `.env` (non versionné).

### Nginx (nginx/default.conf)

- Écoute sur le port `80`
- Transmet les requêtes `.php` vers `wordpress:9000` (FastCGI)
- Applique les règles WordPress (`try_files` avec fallback sur `index.php`)
- Optimise le cache navigateur pour les assets statiques


---