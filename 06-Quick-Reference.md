# Référence rapide

**Retour :** [Accueil](Home.md)

## Commandes essentielles

### Installation locale

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py init_db
python manage.py runserver
```

### Vérification

```bash
python manage.py check
python manage.py test
```

### Administration

```bash
python manage.py createsuperuser
python manage.py changepassword K123456
python manage.py collectstatic --no-input
python manage.py seed_june_menus --force
```

## URLs

| URL | Accès | Usage |
|-----|-------|-------|
| `/` | public | accueil |
| `/login/` | public | connexion |
| `/register/` | public | inscription |
| `/dashboard/` | connecté | tableau de bord |
| `/calendar/` | connecté | calendrier |
| `/save-lunch/` | connecté | POST JSON réservation |
| `/save-meal-rating/` | connecté | POST JSON notation |
| `/admin-summary/` | staff | vue mensuelle + menus |
| `/suggestion-submit/` | connecté | POST suggestion |
| `/django-admin/` | admin Django | administration complète |

## Règles métier express

- identifiant utilisateur : `1 lettre + 6 chiffres`
- calendrier : jours ouvrés uniquement
- réservation : une seule par utilisateur et par date
- annulation : envoyer `lunch=""`
- notation : seulement pour un repas passé
- délai minimal : contrôlé par `MealOption.advance_days`

## Modèles

| Modèle | Rôle |
|--------|------|
| `MealOption` | options de repas sélectionnables |
| `DailyMenu` | menu informatif associé à une date |
| `Lunch` | réservation utilisateur |
| `MealRating` | note d'une réservation passée |
| `Suggestion` | message libre envoyé depuis le dashboard |
| `UserProfile` | badge utilisateur |

## Compte initial

Après `python manage.py init_db` :

- `Z999999 / password`

## Extraits shell utiles

### Promouvoir un utilisateur en staff

```bash
python manage.py shell -c "from django.contrib.auth.models import User; User.objects.filter(username='alice').update(is_staff=True)"
```

### Voir les réservations d'un mois

```bash
python manage.py shell
```

```python
from reservations.models import Lunch

Lunch.objects.filter(lunch_date__year=2026, lunch_date__month=6)
```

### Rechercher les suggestions non lues

```python
from reservations.models import Suggestion

Suggestion.objects.filter(is_read=False)
```

## JSON utile

### Réserver

```json
{
  "day": 15,
  "month": 7,
  "year": 2026,
  "lunch": "🥗 Salade César"
}
```

### Annuler

```json
{
  "day": 15,
  "month": 7,
  "year": 2026,
  "lunch": ""
}
```

### Noter

```json
{
  "day": 3,
  "month": 6,
  "year": 2026,
  "rating": 5
}
```
