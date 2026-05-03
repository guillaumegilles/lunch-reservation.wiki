# Deployment

Retour : [Home](Home.md)

Cette page resume le deploiement classique sur un serveur Linux avec Gunicorn et Nginx.

## Vue d'ensemble

Pile cible :

- Ubuntu ou Debian
- Python 3
- environnement virtuel
- Gunicorn
- Nginx

## Etapes

### 1. Preparer le serveur

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install python3 python3-pip python3-venv nginx git -y
```

### 2. Recuperer le code

```bash
git clone <repo-url> /home/votreuser/lunch
cd /home/votreuser/lunch
```

### 3. Installer les dependances

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install gunicorn
```

### 4. Configurer les variables d'environnement

Exemple minimal :

```text
SECRET_KEY=<secret-fort>
DEBUG=False
```

Si vous configurez l'envoi d'emails :

```text
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=<smtp-host>
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=<smtp-user>
EMAIL_HOST_PASSWORD=<smtp-password>
DEFAULT_FROM_EMAIL=<expediteur>
SUGGESTION_RECIPIENT_EMAIL=<destinataire>
```

### 5. Initialiser la base

```bash
python manage.py migrate
python manage.py init_db
```

Compte admin initial :

- identifiant : `Z999999`
- mot de passe : `password`

### 6. Collecter les statiques

```bash
python manage.py collectstatic --noinput
```

### 7. Tester Gunicorn

```bash
gunicorn --bind 0.0.0.0:8000 django_project.wsgi:application
```

### 8. Mettre Gunicorn derriere systemd et Nginx

Elements a prevoir :

- un service `systemd` pour demarrer Gunicorn automatiquement
- une configuration Nginx qui reverse-proxy l'application
- une configuration HTTPS, par exemple avec Certbot

Exemple de structure de service `systemd` :

```ini
[Unit]
Description=Gunicorn pour Lunch Reservation
After=network.target

[Service]
User=votreuser
Group=www-data
WorkingDirectory=/home/votreuser/lunch
EnvironmentFile=/home/votreuser/lunch/.env
ExecStart=/home/votreuser/lunch/venv/bin/gunicorn \
          --workers 3 \
          --bind unix:/home/votreuser/lunch/lunch.sock \
          django_project.wsgi:application

[Install]
WantedBy=multi-user.target
```

Exemple de bloc Nginx :

```nginx
server {
    listen 80;
    server_name mondomaine.com www.mondomaine.com;

    location /static/ {
        root /home/votreuser/lunch/staticfiles;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/votreuser/lunch/lunch.sock;
    }
}
```

## Conseils de production

- changer immediatement le mot de passe du compte admin initialise
- limiter `ALLOWED_HOSTS`
- utiliser une vraie base de donnees geree si plusieurs processus ou plusieurs machines sont impliques
- activer HTTPS sur les environnements publics

Voir aussi : [Vercel Deployment](Vercel-Deployment.md)
