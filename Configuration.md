# Configuration

Retour : [Home](Home.md)

## Variables d'environnement

L'application lit principalement sa configuration dans `django_project/settings.py`.

| Variable | Usage | Valeur par defaut |
| --- | --- | --- |
| `SECRET_KEY` | Cle secrete Django | `dev-secret-for-local` |
| `DEBUG` | Active le mode debug | `True` |
| `DATABASE_URL` | Active une base distante via `dj-database-url` | non definie |
| `EMAIL_BACKEND` | Backend d'envoi des emails | `django.core.mail.backends.console.EmailBackend` |
| `EMAIL_HOST` | Serveur SMTP | `localhost` |
| `EMAIL_PORT` | Port SMTP | `587` |
| `EMAIL_USE_TLS` | Active TLS | `True` |
| `EMAIL_HOST_USER` | Utilisateur SMTP | chaine vide |
| `EMAIL_HOST_PASSWORD` | Mot de passe SMTP | chaine vide |
| `DEFAULT_FROM_EMAIL` | Expediteur des suggestions | `noreply@example.com` |
| `SUGGESTION_RECIPIENT_EMAIL` | Destinataire des suggestions | `admin@example.com` |

## Base de donnees

### En local

Sans `DATABASE_URL`, Django utilise :

```python
{
    "ENGINE": "django.db.backends.sqlite3",
    "NAME": BASE_DIR / "db.sqlite3",
}
```

### En environnement heberge

Si `DATABASE_URL` est defini, l'application bascule automatiquement sur la base distante via `dj-database-url`.

Exemple de valeur attendue :

```text
postgresql://USER:PASSWORD@HOST:5432/DBNAME?sslmode=require
```

## Authentification

- page de connexion : `/login/`
- redirection apres connexion : `/dashboard/`
- redirection apres deconnexion : `/`
- acces staff base sur `request.user.is_staff`

## Hotes et CSRF

La configuration actuelle contient :

- `ALLOWED_HOSTS = ["*"]`
- `CSRF_TRUSTED_ORIGINS` pour `*.app.github.dev` et `*.vercel.app`

Pour une production plus stricte hors Vercel, il faut restreindre `ALLOWED_HOSTS` et ajouter les domaines exacts dans `CSRF_TRUSTED_ORIGINS`.

## Email et suggestions

Le formulaire de suggestion du dashboard envoie un email avec `send_mail(...)`.

Points a noter :

- en local, le backend console affiche l'email dans le terminal
- en production, un vrai backend SMTP doit etre configure
- la soumission ne cree pas actuellement de ligne `Suggestion` dans la base ; elle envoie seulement un email

## Fichiers statiques

- URL statique : `/static/`
- dossier de collecte : `staticfiles/`
- `collectstatic` est execute pendant le build Vercel

## Conseils de configuration

- ne jamais conserver la `SECRET_KEY` par defaut en production
- mettre `DEBUG=False` sur tout environnement public
- utiliser Postgres pour tout deploiement Vercel

Suite recommandee : [Architecture](Architecture.md)
