# Troubleshooting

Retour : [Home](Home.md)

## `No module named 'django'`

Cause probable :

- dependances non installees dans l'environnement Python actif

Solution :

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## `No module named 'dj_database_url'`

Cause probable :

- `DATABASE_URL` est definie
- mais `dj-database-url` n'est pas installe localement

Solution :

```bash
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## `dj_database_url.UnknownSchemeError`

Cause probable :

- `DATABASE_URL` commence par `://` ou ne contient pas de schema valide

Verifier la variable :

```bash
python - <<'PY'
import os
url = os.environ.get("DATABASE_URL", "")
print(url.split("://", 1)[0] if "://" in url else "INVALID")
PY
```

Valeur attendue :

- `postgres`
- ou `postgresql`

## Le compte admin ne peut pas ouvrir la page staff

Verifier :

- que l'utilisateur a bien `is_staff=True`
- que vous utilisez le bon identifiant

Commande de correction :

```bash
python manage.py shell -c "from django.contrib.auth.models import User; User.objects.filter(username='Z999999').update(is_staff=True, is_superuser=True)"
```

## Un repas ne s'enregistre pas

Points a verifier :

- la date n'est pas deja passee
- un jour a bien ete selectionne
- un repas a bien ete choisi
- le token CSRF est bien present dans la requete AJAX

## Le calendrier n'affiche pas les week-ends

C'est normal :

- l'application ne montre que les jours ouvrables
- le recapitulatif staff suit la meme logique

## Les suggestions n'arrivent pas

Verifier :

- `EMAIL_BACKEND`
- `EMAIL_HOST`
- `EMAIL_PORT`
- `EMAIL_HOST_USER`
- `EMAIL_HOST_PASSWORD`
- `DEFAULT_FROM_EMAIL`
- `SUGGESTION_RECIPIENT_EMAIL`

En local, avec le backend console, les emails apparaissent dans le terminal et ne partent pas reellement.

## Les fichiers statiques ne s'affichent pas

Verifier :

- que `collectstatic` a bien ete execute
- que `STATIC_ROOT` pointe vers `staticfiles/`
- que le serveur de production sert bien `/static/`

## Le compte admin par defaut n'existe pas

Relancer :

```bash
python manage.py init_db
```

Le compte cree par defaut est :

- `Z999999`
- `password`

Le mot de passe doit etre change ensuite.
