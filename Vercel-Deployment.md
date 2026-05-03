# Vercel Deployment

Retour : [Home](Home.md)

Cette page documente le deploiement de l'application sur **Vercel** tel qu'il est actuellement configure dans le repository.

## Prerequis

- un projet Vercel connecte au repository
- une base Postgres hebergee
- les variables d'environnement configurees dans Vercel

## Pourquoi il faut Postgres

Vercel ne convient pas a une base SQLite locale persistante pour cette application.

Pour une instance Vercel, il faut donc utiliser :

- Vercel Postgres
- Neon
- Supabase
- Railway Postgres
- ou toute autre URL Postgres compatible

## Variables d'environnement a definir

| Variable | Obligatoire | Commentaire |
| --- | --- | --- |
| `DATABASE_URL` | oui | URL Postgres complete |
| `SECRET_KEY` | oui | secret Django de production |
| `DEBUG` | oui | mettre `False` |
| `DEFAULT_FROM_EMAIL` | non | utile pour les suggestions |
| `SUGGESTION_RECIPIENT_EMAIL` | non | destinataire des suggestions |
| variables SMTP | selon besoin | si envoi email reel |

Exemple de `DATABASE_URL` :

```text
postgresql://USER:PASSWORD@HOST:5432/DBNAME?sslmode=require
```

Si votre integration Vercel fournit `POSTGRES_URL`, recopiez-la dans `DATABASE_URL` si l'application ne recoit pas deja cette variable.

## Build actuel

Le fichier `vercel.json` contient actuellement :

```json
{
  "buildCommand": "pip install -r requirements.txt && python manage.py migrate && python manage.py collectstatic --noinput",
  "functions": {
    "django_project/wsgi.py": {
      "runtime": "python3.12"
    }
  }
}
```

Concretement, le deploiement :

1. installe les dependances Python
2. execute les migrations
3. collecte les fichiers statiques

## Premiere mise en service

1. creer la base Postgres
2. definir `DATABASE_URL`, `SECRET_KEY` et `DEBUG=False`
3. lancer un redeploiement Vercel
4. executer `python manage.py init_db` contre la base de production pour creer le compte admin initial

## Initialiser la base de production depuis une machine locale

Dans un terminal local :

```bash
source .venv/bin/activate
export DATABASE_URL='postgresql://USER:PASSWORD@HOST:5432/DBNAME?sslmode=require'
export SECRET_KEY='same-secret-as-vercel'
export DEBUG=False

python manage.py migrate
python manage.py init_db
```

## Incidents frequents

### `ModuleNotFoundError: No module named 'dj_database_url'`

Le package n'est pas installe dans l'environnement local actif.

Solution :

```bash
python -m pip install -r requirements.txt
```

### `UnknownSchemeError: Scheme '://' is unknown`

`DATABASE_URL` est definie mais invalide.

Utiliser une vraie URL complete, par exemple :

```text
postgresql://USER:PASSWORD@HOST:5432/DBNAME?sslmode=require
```

### Les migrations ne trouvent pas la bonne base

Verifier que le terminal utilise bien :

- le bon environnement virtuel
- la bonne variable `DATABASE_URL`
- la meme `SECRET_KEY` de production si vous reproduisez l'environnement

## Recommandations

- ne pas deployer avec `DEBUG=True`
- ne pas utiliser SQLite sur Vercel
- changer le mot de passe de `Z999999` juste apres `init_db`

Voir aussi : [Troubleshooting](Troubleshooting.md)
