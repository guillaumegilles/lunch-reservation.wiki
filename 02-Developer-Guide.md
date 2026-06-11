# Guide du développeur

**Retour :** [Accueil](Home.md)

## Organisation du code

### Structure générale

```
lunch-reservation/
├── django_project/                    # Configuration Django
│   ├── settings.py                    # Configuration du projet
│   ├── urls.py                        # URLs racine
│   ├── wsgi.py / asgi.py             # Points d'entrée serveur
│   └── __init__.py
│
├── reservations/                      # Application principale
│   ├── models.py                      # Modèles de données
│   ├── views.py                       # Logique métier et vues
│   ├── urls.py                        # Routes de l'application
│   ├── forms.py                       # Formulaires Django
│   ├── admin.py                       # Configuration admin Django
│   ├── apps.py                        # Configuration de l'app
│   │
│   ├── templates/                     # Fichiers HTML
│   │   ├── base.html                  # Layout de base
│   │   ├── index.html                 # Page d'accueil
│   │   ├── login.html                 # Formulaire connexion
│   │   ├── register.html              # Formulaire inscription
│   │   ├── dashboard.html             # Tableau de bord après connexion
│   │   ├── calendar.html              # Calendrier interactif
│   │   ├── admin.html                 # Récapitulatif staff
│   │   ├── weekly_menu.html           # Gestion du menu hebdomadaire
│   │   ├── suggestions.html           # Page des suggestions
│   │   └── user_profile.html          # Profil utilisateur
│   │
│   ├── static/
│   │   ├── style.css                  # Feuille de styles
│   │   ├── calendar.js                # Logique du calendrier (AJAX)
│   │   └── admin.js                   # Logique admin
│   │
│   ├── management/commands/
│   │   └── init_db.py                 # Commande d'initialisation
│   │
│   ├── migrations/                    # Migrations Django
│   └── tests/
│       ├── test_views.py              # Tests des vues
│       ├── test_models.py             # Tests des modèles
│       └── test_forms.py              # Tests des formulaires
│
├── wiki/                              # Documentation (ce dossier)
├── specs/                             # Spécifications des features
├── manage.py                          # Exécutable Django
├── requirements.txt                   # Dépendances Python
├── README.md                          # Readme principal
├── db.sqlite3                         # Base de données (à générer)
├── vercel.json                        # Configuration de déploiement Vercel
└── .env.local / .env.production      # Variables d'environnement
```

## Modèles de données

### User (Django built-in)
Le modèle Django `User` est utilisé avec ces champs :
- `username` — Identifiant (1 lettre + 6 chiffres)
- `first_name` — Prénom
- `last_name` — Nom
- `is_staff` — Flag pour accès administration

### MealOption
Options de repas disponibles
```python
- name (str)       # Nom de l'option (ex: "Poisson", "Végétarien")
- is_active (bool) # Active ou inactive
- order (int)      # Ordre d'affichage
```

### DailyMenu
Menu du jour défini par le staff
```python
- date (DateField)           # Date du jour
- menu (str)                 # Description du menu
```

### Lunch
Réservation d'un utilisateur pour un jour donné
```python
- user (FK User)             # Utilisateur
- lunch_date (DateField)     # Date de la réservation
- lunch_choice (str)         # Choix du repas
- unique_together: (user, lunch_date)
```

### MealRating
Note donnée par un utilisateur après un repas
```python
- lunch (OneToOneField)      # Référence au repas
- rating (int 1-5)           # Note de 1 à 5
- created_at / updated_at    # Dates de création et modification
```

### UserProfile
Profil étendu de l'utilisateur
```python
- user (OneToOneField)       # Référence utilisateur Django
- badge_number (str)         # Numéro de badge
```

### Suggestion
Suggestions d'améliorations des utilisateurs
```python
- user (FK User)             # Auteur de la suggestion
- text (str)                 # Contenu (max 500 caractères)
- created_at                 # Date de création
- is_read (bool)             # Marquée comme lue par le staff
```

## Routes principales

| Route | Méthode | Vue | Description |
|-------|---------|-----|-------------|
| `/` | GET | `index` | Page d'accueil |
| `/login/` | GET/POST | `login_view` | Connexion |
| `/register/` | GET/POST | `register_view` | Inscription |
| `/logout/` | POST | `logout_view` | Déconnexion |
| `/dashboard/` | GET | `dashboard` | Tableau de bord utilisateur |
| `/calendar/` | GET | `calendar` | Calendrier mensuel |
| `/save-lunch/` | POST | `save_lunch` | Enregistre une réservation (AJAX) |
| `/admin-summary/` | GET | `admin_summary` | Récapitulatif staff |
| `/weekly-menu/` | GET/POST | `weekly_menu` | Gestion du menu hebdomadaire |
| `/suggestions/` | GET | `suggestions_list` | Liste des suggestions |
| `/suggest/` | GET/POST | `suggest` | Formulaire de suggestion |
| `/profile/` | GET | `user_profile` | Profil utilisateur |
| `/meal-ratings/` | GET/POST | `meal_ratings` | Page d'évaluation des repas |

## Points clés du code

### Authentification
- Formulaire personnalisé `LoginForm` et `RegisterForm` avec validation du badge
- Redirection automatique vers `/dashboard/` après connexion
- Stockage des informations dans `UserProfile` via signal Django (OneToOne avec User)

### Sécurité des dates
La vue `save_lunch` effectue une **vérification côté serveur** :
```python
if lunch_date < localdate():
    return JsonResponse({"error": "Cannot save past dates"}, status=400)
```

### CSRF Protection
Les formulaires AJAX incluent le token CSRF dans les headers HTTP :
```javascript
headers: {
    "X-CSRFToken": getCookie("csrftoken"),
    "Content-Type": "application/json"
}
```

### Calendrier interactif
- Utilise JavaScript vanilla (pas de jQuery)
- AJAX pour l'enregistrement des repas sans rechargement
- Affichage des jours du mois avec navigation (mois précédent/suivant)
- Jours passés grisés et non cliquables

### Flash messages
Utilise le framework Django `messages` :
- Succès en vert
- Erreurs en rouge
- Affichage dans tous les templates via `{% for message in messages %}`

### Répliques françaises des jours/mois
Définis dans `views.py` :
```python
FRENCH_WEEKDAY_NAMES = {0: "Lundi", 1: "Mardi", ...}
FRENCH_MONTH_NAMES = {1: "janvier", ...}
WEEKDAY_MENUS = {0: "Lundi: 🥗 Plat du jour", ...}
```

## Commandes Django utiles

```bash
# Créer les tables
python manage.py migrate

# Initialiser la base (admin + options)
python manage.py init_db

# Lancer les tests
python manage.py test

# Lancer le serveur
python manage.py runserver

# Shell interactif
python manage.py shell

# Créer un superuser supplémentaire
python manage.py createsuperuser

# Vérifier l'intégrité du projet
python manage.py check
```

## Développement local

### Ajouter une feature
1. Créer le modèle dans `models.py`
2. Générer une migration : `python manage.py makemigrations`
3. Appliquer : `python manage.py migrate`
4. Implémenter la vue dans `views.py`
5. Ajouter la route dans `urls.py`
6. Créer le template HTML
7. Écrire des tests dans `tests/`

### Modifier un modèle existant
1. Éditer `models.py`
2. `python manage.py makemigrations`
3. `python manage.py migrate`
4. Tester localement

## Tests

Les tests se trouvent dans `reservations/tests/` :
```bash
# Lancer tous les tests
python manage.py test

# Lancer un fichier spécifique
python manage.py test reservations.tests.test_views

# Lancer une classe spécifique
python manage.py test reservations.tests.test_views.LoginViewTests

# Lancer avec verbosité
python manage.py test -v 2
```

## Débogage

### Logging
Activé dans `settings.py`, les logs s'affichent en console :
```python
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'console': {
            'class': 'logging.StreamHandler',
        },
    },
    'root': {
        'handlers': ['console'],
        'level': 'DEBUG',
    },
}
```

### Inspection de la base
```bash
# Accéder au shell Django
python manage.py shell

# Exemples de requêtes
from reservations.models import Lunch
from django.contrib.auth.models import User

user = User.objects.get(username="K123456")
lunches = Lunch.objects.filter(user=user)
```

## Conventions de code

- **Langues** — Code en anglais, commentaires et variables en anglais, templates en français
- **Nommage** — snake_case pour les variables/fonctions, PascalCase pour les classes
- **Formatage** — 4 espaces d'indentation, max 100 caractères par ligne (conventions Django)
- **Docstrings** — Documenter les fonctions complexes
- **Tests** — Couvrir au moins les cas principaux

## Performance

### Optimisations principales
- **select_related / prefetch_related** — Minimiser les requêtes N+1
- **Database indexing** — Indices sur `(user, lunch_date)` de Lunch
- **Caching** — Les options de repas sont cachées en session
- **Pagination** — Le calendrier affiche un mois à la fois

### Monitoring
En production (Vercel) :
- Utiliser les logs Vercel pour déboguer
- Surveiller l'utilisation de la base de données PostgreSQL
- Vérifier les requêtes lentes dans les logs Django

## Prochaines étapes

- [Configuration](Configuration.md) — Variables d'environnement
- [Architecture](Architecture.md) — Diagrammes et flux
- [Tests](../reservations/tests/) — Exemples de tests
