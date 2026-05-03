# Architecture

Retour : [Home](Home.md)

## Stack technique

- Django 5.2
- SQLite en local
- Postgres possible via `DATABASE_URL`
- templates Django server-side
- JavaScript leger pour la sauvegarde AJAX du calendrier
- Bootstrap 5 pour le rendu visuel

## Arborescence du projet

```text
django_project/
|- settings.py
|- urls.py
|- wsgi.py
`- asgi.py

reservations/
|- admin.py
|- forms.py
|- models.py
|- urls.py
|- views.py
|- management/commands/init_db.py
|- templates/
`- tests/
```

## Composants principaux

### `django_project/settings.py`

- charge la configuration generale
- choisit SQLite ou `DATABASE_URL`
- configure les emails, le login et les fichiers statiques

### `reservations/views.py`

Contient les flux metier :

- page d'accueil
- connexion / inscription / deconnexion
- dashboard
- calendrier
- enregistrement des repas
- recapitulatif staff
- envoi des suggestions

### `reservations/forms.py`

Definit :

- `LoginForm`
- `RegisterForm`
- `WeeklyMenuForm`
- `SuggestionForm`

### `reservations/models.py`

Modeles principaux :

- `MealOption`
- `DailyMenu`
- `Lunch`
- `Suggestion`

### `reservations/management/commands/init_db.py`

Commande d'initialisation qui :

- cree le compte admin `Z999999`
- garantit quelques options de repas initiales

## Routes HTTP

| Route | Methode | Description |
| --- | --- | --- |
| `/` | GET | page d'accueil ou redirection dashboard si connecte |
| `/login/` | GET, POST | connexion |
| `/register/` | GET, POST | creation de compte |
| `/logout/` | GET | deconnexion |
| `/dashboard/` | GET | tableau de bord authentifie |
| `/calendar/` | GET | calendrier utilisateur |
| `/save-lunch/` | POST JSON | enregistrement d'un repas |
| `/admin-summary/` | GET, POST | recapitulatif et menus staff |
| `/suggestion-submit/` | POST | envoi d'une suggestion |
| `/django-admin/` | GET, POST | admin Django |

## Flux metier simplifie

### Authentification

1. Le formulaire envoie l'identifiant et le mot de passe.
2. L'identifiant est normalise en majuscules.
3. `authenticate(...)` verifie les identifiants.
4. `login(...)` ouvre la session.
5. La reponse redirige vers le dashboard.

### Reservation d'un repas

1. Le calendrier charge les reservations du mois et les menus visibles.
2. Le navigateur envoie une requete JSON a `/save-lunch/`.
3. La vue verifie que la date n'est pas dans le passe.
4. `Lunch.objects.update_or_create(...)` applique la reservation.

### Gestion staff des menus

1. Le staff ouvre `/admin-summary/`.
2. Il choisit un lundi.
3. Le serveur cree ou met a jour les cinq `DailyMenu` de la semaine.

## Templates

- `index.html` : entree anonyme
- `login.html` : connexion
- `register.html` : inscription
- `dashboard.html` : hub utilisateur
- `calendar.html` : choix du repas
- `admin.html` : recapitulatif staff
- `base.html` : layout commun et messages flash

Voir aussi : [Database](Database.md)
