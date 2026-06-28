# Configuration

**Retour :** [Accueil](Home.md)

Cette page décrit la configuration réellement lue par `django_project/settings.py`.

## Variables d'environnement supportées

| Variable | Défaut | Usage |
|----------|--------|-------|
| `SECRET_KEY` | `dev-secret-for-local` | clé Django |
| `DEBUG` | `True` | active le mode debug |
| `DATABASE_URL` | absent | bascule vers PostgreSQL quand défini |
| `EMAIL_BACKEND` | console backend | envoi des suggestions |
| `EMAIL_HOST` | `localhost` | SMTP |
| `EMAIL_PORT` | `587` | SMTP |
| `EMAIL_USE_TLS` | `True` | TLS SMTP |
| `EMAIL_HOST_USER` | vide | identifiant SMTP |
| `EMAIL_HOST_PASSWORD` | vide | secret SMTP |
| `DEFAULT_FROM_EMAIL` | `noreply@example.com` | expéditeur |
| `SUGGESTION_RECIPIENT_EMAIL` | `admin@example.com` | destinataire des suggestions |

## Base de données

### Sans `DATABASE_URL`

Le projet utilise SQLite :

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}
```

### Avec `DATABASE_URL`

Le projet utilise `dj-database-url` pour configurer PostgreSQL ou un autre backend compatible.

## Paramètres fixes importants

| Paramètre | Valeur actuelle | Commentaire |
|-----------|-----------------|-------------|
| `LANGUAGE_CODE` | `fr-fr` | interface en français |
| `TIME_ZONE` | `Europe/Paris` | utilisé aussi par la logique métier |
| `USE_TZ` | `True` | datetimes timezone-aware |
| `LOGIN_URL` | `/login/` | redirection si non connecté |
| `LOGIN_REDIRECT_URL` | `/dashboard/` | réglage Django, mais la vue de connexion redirige elle-même vers `/calendar/` |
| `STATIC_URL` | `/static/` | URL des fichiers statiques |
| `STATIC_ROOT` | `staticfiles/` | cible de `collectstatic` |
| `CSRF_TRUSTED_ORIGINS` | GitHub Codespaces et `*.vercel.app` | utile pour les déploiements web |
| `ALLOWED_HOSTS` | `["*"]` | permissif, à durcir si nécessaire |

## E-mail

Le formulaire de suggestion utilise `send_mail()` avec :

- `DEFAULT_FROM_EMAIL` comme expéditeur ;
- `SUGGESTION_RECIPIENT_EMAIL` comme destinataire.

En développement, le backend console affiche les e-mails dans la sortie standard.

## Exemple de configuration locale

```bash
export SECRET_KEY="dev-secret"
export DEBUG=True
export EMAIL_BACKEND="django.core.mail.backends.console.EmailBackend"
```

SQLite reste utilisé tant que `DATABASE_URL` n'est pas défini.

## Exemple de configuration production

```bash
export SECRET_KEY="<cle-secrete-longue>"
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

## Points de sécurité à connaître

Le code actuel **n'active pas automatiquement** :

- `SECURE_SSL_REDIRECT`
- `SESSION_COOKIE_SECURE`
- `CSRF_COOKIE_SECURE`

Si votre politique de sécurité l'exige, ajoutez ces réglages côté code ou via un module de settings dédié.

## Fichiers impliqués

- `django_project/settings.py`
- `build.sh`
- `vercel.json`

## Voir aussi

- [Deployment](04-Deployment-Complete.md)
- [Vercel Deployment](Vercel-Deployment.md)
- [Troubleshooting](Troubleshooting.md)
