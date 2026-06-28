# Vercel Deployment

**Retour :** [Accueil](Home.md)

Cette page détaille le chemin Vercel déjà prévu dans le dépôt.

## Fichiers utilisés

- `vercel.json`
- `build.sh`

## Configuration embarquée

### `vercel.json`

Le projet :

- utilise `@vercel/python` ;
- pointe vers `django_project/wsgi.py` ;
- envoie toutes les routes vers l'application Django.

### `build.sh`

Le script :

1. refuse le build si `DATABASE_URL` est absent ;
2. installe `requirements.txt` ;
3. exécute `python manage.py migrate` ;
4. exécute `python manage.py init_db` ;
5. exécute `python manage.py collectstatic --noinput`.

## Variables à définir dans Vercel

Au minimum :

- `DATABASE_URL`
- `SECRET_KEY`
- `DEBUG=False`

Si vous voulez les e-mails de suggestion :

- `EMAIL_BACKEND`
- `EMAIL_HOST`
- `EMAIL_PORT`
- `EMAIL_USE_TLS`
- `EMAIL_HOST_USER`
- `EMAIL_HOST_PASSWORD`
- `DEFAULT_FROM_EMAIL`
- `SUGGESTION_RECIPIENT_EMAIL`

## Procédure recommandée

1. connecter le dépôt GitHub à Vercel ;
2. créer ou brancher une base PostgreSQL ;
3. définir les variables d'environnement ;
4. lancer le premier déploiement ;
5. tester `/`, `/login/`, `/calendar/` et `/django-admin/`.

## Pourquoi `DATABASE_URL` doit exister au build ?

Sans cette variable, Django retombe sur SQLite local.

Le script refuse donc explicitement ce cas pour éviter :

- un build qui semble réussi ;
- mais des migrations appliquées sur le mauvais backend ;
- puis une application en prod incohérente.

## Vérifications après déploiement

### Réservation

1. se connecter ;
2. enregistrer un repas futur ;
3. vérifier que la donnée persiste après rechargement.

### Staff

1. ouvrir `/admin-summary/` ;
2. enregistrer une semaine de menus ;
3. vérifier que `DailyMenu` est bien rempli.

### Suggestions

1. envoyer une suggestion depuis `/dashboard/` ;
2. vérifier l'e-mail reçu ou le backend configuré.

## Problèmes fréquents

| Problème | Cause probable |
|----------|----------------|
| build interrompu dès le début | `DATABASE_URL` absent |
| notation indisponible | migration `MealRating` non appliquée |
| suggestions non envoyées | variables SMTP absentes |
| erreurs CSRF sur domaine Vercel | origine non couverte ou domaine personnalisé à ajouter |

Pour les cas généraux, voir [Troubleshooting](Troubleshooting.md).
