# Guide du développeur

**Retour :** [Accueil](Home.md)

## Stack technique

- **Python 3.11+**
- **Django 5.2**
- **SQLite** en local par défaut
- **PostgreSQL** si `DATABASE_URL` est défini
- **Bootstrap 5** via CDN
- **JavaScript vanilla** directement embarqué dans les templates
- **WhiteNoise** pour les fichiers statiques

## Structure du dépôt

```text
lunch-reservation/
├── django_project/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── reservations/
│   ├── admin.py
│   ├── db_compat.py
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   ├── views.py
│   ├── management/commands/
│   │   ├── init_db.py
│   │   └── seed_june_menus.py
│   ├── migrations/
│   ├── static/custom.css
│   ├── templates/
│   └── tests/
├── wiki/
├── requirements.txt
├── build.sh
└── vercel.json
```

## Architecture applicative

Le projet tient dans **une seule app Django** : `reservations`.

### Couche modèles

Définie dans `reservations/models.py` :

- `MealOption` : option sélectionnable et délai minimal ;
- `DailyMenu` : menu affiché pour une date donnée ;
- `Lunch` : réservation d'un utilisateur ;
- `MealRating` : note 1..5 attachée à un `Lunch` ;
- `UserProfile` : badge de l'utilisateur ;
- `Suggestion` : retour libre envoyé depuis le dashboard.

### Couche formulaires

Définie dans `reservations/forms.py` :

- `LoginForm`
- `RegisterForm`
- `WeeklyMenuForm`
- `SuggestionForm`

### Couche vues

Définie dans `reservations/views.py` :

| Vue | Rôle |
|-----|------|
| `index` | Page publique d'accueil |
| `login_view` | Authentification et redirection vers le calendrier |
| `register_view` | Création de compte + création du `UserProfile` |
| `logout_view` | Déconnexion |
| `dashboard_view` | Tableau de bord et formulaire de suggestion |
| `calendar_view` | Construction de la grille mensuelle utilisateur |
| `save_lunch` | Endpoint JSON de réservation / annulation |
| `save_meal_rating` | Endpoint JSON de notation |
| `admin_summary` | Vue staff du tableau mensuel + saisie des menus |
| `submit_suggestion` | Persistance de la suggestion + tentative d'e-mail |

## Logique métier notable

### Réservation selon le délai minimal

Le calendrier calcule les options disponibles à partir de `MealOption.advance_days`.

- une date trop proche peut rester visible ;
- mais seules les options respectant le délai s'affichent dans la liste déroulante ;
- la validation serveur refait le contrôle dans `save_lunch`.

### Pré-sélection du repas

Pour chaque jour affiché :

1. si `DailyMenu.menu` correspond exactement au nom d'une option active, cette option est présélectionnée ;
2. sinon, la première option active est utilisée ;
3. si l'utilisateur a déjà réservé, son choix actuel prime dans la liste.

### Notation résiliente aux migrations incomplètes

`views.py` contient une garde `_meal_rating_table_exists()` :

- si la table `MealRating` manque, les étoiles sont désactivées ;
- un avertissement est journalisé ;
- l'endpoint de notation renvoie `503`.

### Compatibilité de schéma pendant migration

`db_compat.py` aide à reconnaître les erreurs de colonne manquante.

Cas couverts :

- absence de `MealOption.advance_days` ;
- comportement de secours avec délai par défaut à `7` jours.

## Templates

| Template | Description |
|----------|-------------|
| `base.html` | layout Bootstrap, navbar, messages Django |
| `index.html` | accueil public |
| `login.html` | formulaire de connexion |
| `register.html` | formulaire de création de compte |
| `dashboard.html` | panneau principal et suggestions |
| `calendar.html` | calendrier mensuel, réservation et notation |
| `admin.html` | récapitulatif staff et formulaire hebdomadaire |

La logique JavaScript du calendrier est intégrée directement dans `calendar.html`.

## Configuration utile pour développer

### Installation

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py init_db
python manage.py runserver
```

### Validation

```bash
python manage.py check
python manage.py test
```

### Données de démonstration

- `init_db` crée le compte `Z999999 / password`
- `init_db` garantit les options de repas par défaut
- `seed_june_menus` remplit les menus de juin 2026

## Gestion des données

### Relations principales

```text
User 1---1 UserProfile
User 1---n Lunch
Lunch 1---1 MealRating
User 1---n Suggestion
DailyMenu est indépendant et indexé par date
MealOption est indépendant et sert à valider les choix
```

### Pattern ORM clé

Le projet utilise `update_or_create()` pour éviter les doublons :

- réservations utilisateur ;
- menus hebdomadaires ;
- options de repas seedées.

## Tests

Les tests se trouvent dans `reservations/tests/`.

### Ce qui est déjà couvert

- inscription, connexion et validation du mot de passe ;
- restrictions d'accès ;
- règles de réservation ;
- présélection du menu du jour ;
- notation des repas ;
- création des menus staff ;
- suggestions et e-mails ;
- commandes `init_db` et `seed_june_menus`.

### Lancer une zone ciblée

```bash
python manage.py test reservations.tests.test_views
python manage.py test reservations.tests.test_management_commands
```

## Conseils pour faire évoluer l'application

### Ajouter une nouvelle page

1. créer la vue dans `views.py` ;
2. exposer la route dans `reservations/urls.py` ;
3. ajouter le template dans `reservations/templates/` ;
4. protéger la vue avec `login_required` ou un contrôle staff si nécessaire ;
5. compléter les tests.

### Ajouter un champ modèle

1. modifier `models.py` ;
2. lancer `python manage.py makemigrations` ;
3. appliquer `python manage.py migrate` ;
4. adapter vues, templates et admin ;
5. ajouter des tests.

### Modifier une règle de réservation

Les points centraux sont :

- `MealOption.advance_days`
- `calendar_view`
- `save_lunch`
- les tests `CalendarAndLunchTests`

## Références complémentaires

- [API Reference](03-API-Reference.md)
- [Architecture](Architecture.md)
- [Database](Database.md)
- [Configuration](Configuration.md)
