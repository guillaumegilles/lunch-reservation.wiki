# Guide complet de déploiement

**Retour :** [Accueil](Home.md)

Cette page décrit le déploiement réel du projet et les points à vérifier avant une mise en production.

## Environnements supportés

| Environnement | Base de données | Usage |
|--------------|-----------------|-------|
| Local | SQLite (`db.sqlite3`) | développement rapide |
| Hébergé | PostgreSQL via `DATABASE_URL` | staging / production |

## Pré-requis

- Python 3.11+ ;
- accès à une base PostgreSQL pour la prod ;
- variables d'environnement configurées ;
- dépendances installées via `requirements.txt`.

## Checklist avant déploiement

```bash
python manage.py check
python manage.py test
python manage.py migrate
python manage.py init_db
python manage.py collectstatic --no-input
```

Vérifier aussi :

- `SECRET_KEY` défini ;
- `DEBUG=False` ;
- `DATABASE_URL` pointe vers PostgreSQL ;
- la configuration mail est en place si vous voulez les notifications de suggestion ;
- les migrations `0006` et `0007` sont appliquées.

## Variables d'environnement utilisées par le code

| Variable | Rôle | Exemple |
|----------|------|---------|
| `SECRET_KEY` | clé Django | valeur longue et unique |
| `DEBUG` | active ou désactive le mode debug | `False` |
| `DATABASE_URL` | active PostgreSQL | `postgresql://user:pass@host/dbname` |
| `EMAIL_BACKEND` | backend d'envoi de mail | backend SMTP ou console |
| `EMAIL_HOST` | serveur SMTP | `smtp.example.com` |
| `EMAIL_PORT` | port SMTP | `587` |
| `EMAIL_USE_TLS` | TLS SMTP | `True` |
| `EMAIL_HOST_USER` | identifiant SMTP | `mailer@example.com` |
| `EMAIL_HOST_PASSWORD` | mot de passe SMTP | `...` |
| `DEFAULT_FROM_EMAIL` | expéditeur des mails | `noreply@example.com` |
| `SUGGESTION_RECIPIENT_EMAIL` | destinataire des suggestions | `cse@example.com` |

## Points de configuration à connaître

### Hôtes

Le code actuel fixe :

```python
ALLOWED_HOSTS = ["*"]
```

Cela simplifie les déploiements mais n'est pas une configuration de durcissement. Si vous voulez restreindre les hôtes autorisés, il faut adapter `django_project/settings.py`.

### HTTPS et cookies sécurisés

Le projet n'active pas automatiquement :

- `SECURE_SSL_REDIRECT`
- `SESSION_COOKIE_SECURE`
- `CSRF_COOKIE_SECURE`

Si votre environnement l'exige, ajoutez ces réglages dans `settings.py` ou via un mécanisme de settings séparés.

## Déploiement sur un serveur Linux

### 1. Préparer l'application

```bash
git clone <repo>
cd lunch-reservation
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Configurer l'environnement

```bash
export SECRET_KEY="<secret>"
export DEBUG=False
export DATABASE_URL="postgresql://user:pass@host:5432/lunch"
export EMAIL_BACKEND="django.core.mail.backends.smtp.EmailBackend"
export EMAIL_HOST="smtp.example.com"
export EMAIL_PORT=587
export EMAIL_USE_TLS=True
export EMAIL_HOST_USER="mailer@example.com"
export EMAIL_HOST_PASSWORD="<smtp-password>"
export DEFAULT_FROM_EMAIL="noreply@example.com"
export SUGGESTION_RECIPIENT_EMAIL="cse@example.com"
```

### 3. Initialiser

```bash
python manage.py migrate
python manage.py init_db
python manage.py collectstatic --no-input
```

### 4. Lancer avec Gunicorn

```bash
pip install gunicorn
gunicorn django_project.wsgi:application --bind 0.0.0.0:8000 --workers 3
```

Un reverse proxy Nginx peut ensuite servir HTTPS et les fichiers statiques.

## Déploiement Vercel

Le dépôt contient déjà :

- `vercel.json`
- `build.sh`

### Ce que fait `build.sh`

1. vérifie que `DATABASE_URL` est défini au moment du build ;
2. installe les dépendances ;
3. applique les migrations ;
4. exécute `init_db` ;
5. lance `collectstatic`.

### Implication importante

Sur Vercel, `DATABASE_URL` doit être disponible **au build**, sinon le build échoue volontairement pour éviter l'usage accidentel de SQLite.

Voir aussi [Vercel Deployment](Vercel-Deployment.md).

## Vérifications après déploiement

1. ouvrir `/` ;
2. se connecter avec un compte de test ;
3. ouvrir `/calendar/` ;
4. vérifier la sauvegarde d'une réservation future ;
5. vérifier `/admin-summary/` avec un compte staff ;
6. vérifier `/django-admin/` avec le superuser ;
7. vérifier l'envoi de suggestion si l'e-mail est configuré.

## Opérations courantes

### Nouvelle version

```bash
git pull
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py collectstatic --no-input
python manage.py check
python manage.py test
```

### Créer un superuser supplémentaire

```bash
python manage.py createsuperuser
```

### Forcer le seed des menus de juin

```bash
python manage.py seed_june_menus --force
```

## Dépannage rapide

- build Vercel en échec sur `DATABASE_URL` : variable absente au build ;
- notation absente : migration `0006_mealrating` non appliquée ;
- certaines options de repas manquent : délai `advance_days` trop court pour la date choisie ;
- suggestions non reçues par e-mail : vérifier `EMAIL_*` et `SUGGESTION_RECIPIENT_EMAIL`.

Pour plus de cas, voir [Troubleshooting](Troubleshooting.md).
