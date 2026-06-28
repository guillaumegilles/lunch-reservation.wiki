# Troubleshooting

**Retour :** [Accueil](Home.md)

Cette page recense les incidents les plus probables sur ce projet.

## Installation et démarrage

### `ModuleNotFoundError: No module named 'django'`

Cause probable :

- environnement virtuel non activé ;
- dépendances non installées.

Correctif :

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### La page ne démarre pas après un pull

Cause probable :

- migrations non appliquées.

Correctif :

```bash
python manage.py migrate
```

## Réservations

### `Option de repas invalide.`

Cause probable :

- l'option n'est pas active ;
- le nom envoyé ne correspond à aucune `MealOption`.

Vérifier dans `/django-admin/` la table `MealOption`.

### `Cette option doit être réservée au moins X jours à l'avance.`

Cause probable :

- le champ `advance_days` de l'option est supérieur au délai restant avant le repas.

Solutions :

- choisir une date plus lointaine ;
- choisir une autre option avec un délai plus court ;
- ajuster `advance_days` dans l'admin si la règle métier change.

### Un jour n'est pas cliquable dans le calendrier

Cause probable :

- la date est trop proche pour toute réservation ;
- la date est passée et il n'y a rien à noter ;
- le jour est un week-end, donc il n'est pas affiché.

## Notation

### La section de notation n'apparaît pas

Cause probable :

- aucune réservation n'existe pour ce jour ;
- le jour n'est pas passé ;
- la table `MealRating` est absente.

Correctif :

```bash
python manage.py migrate
```

### `La notation n'est pas encore disponible.`

Cause probable :

- migration `0006_mealrating` non appliquée sur la base en cours.

### `Aucune réservation trouvée pour cette date.`

Cause probable :

- tentative de noter un jour sans réservation.

## Staff et administration

### Accès refusé à `/admin-summary/`

Cause probable :

- l'utilisateur n'a pas `is_staff=True`.

Correctif :

```bash
python manage.py shell -c "from django.contrib.auth.models import User; User.objects.filter(username='alice').update(is_staff=True)"
```

### `Veuillez choisir un lundi.`

Cause probable :

- le champ `week_start` du formulaire staff n'est pas un lundi.

## Suggestions

### La suggestion est enregistrée mais aucun e-mail n'arrive

Cause probable :

- backend mail non configuré ;
- serveur SMTP inaccessible ;
- destinataire `SUGGESTION_RECIPIENT_EMAIL` absent ou incorrect.

À vérifier :

- `EMAIL_BACKEND`
- `EMAIL_HOST`
- `EMAIL_PORT`
- `EMAIL_USE_TLS`
- `EMAIL_HOST_USER`
- `EMAIL_HOST_PASSWORD`
- `DEFAULT_FROM_EMAIL`
- `SUGGESTION_RECIPIENT_EMAIL`

## Déploiement

### Build Vercel en échec avec le message sur `DATABASE_URL`

Cause probable :

- la variable n'est pas disponible au build.

Correctif :

- définir `DATABASE_URL` dans les variables d'environnement Vercel ;
- relancer le déploiement.

### L'application utilise SQLite en prod par erreur

Cause probable :

- `DATABASE_URL` absent ou incorrect.

Conséquence :

- Django retombe automatiquement sur `db.sqlite3`.

## Fichiers statiques

### Les styles n'apparaissent pas

Cause probable :

- `collectstatic` n'a pas été exécuté dans l'environnement cible ;
- WhiteNoise n'est pas servi correctement.

Correctif :

```bash
python manage.py collectstatic --no-input
```

## Vérifications générales

```bash
python manage.py check
python manage.py test
python manage.py showmigrations
```

Si le problème persiste, relire :

- [Configuration](Configuration.md)
- [Deployment](04-Deployment-Complete.md)
- [Guide du développeur](02-Developer-Guide.md)
