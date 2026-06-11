# Référence rapide

**Retour :** [Accueil](Home.md)

## Commandes essentielles

### Installation et initialisation
```bash
# Créer un environnement virtuel
python3 -m venv .venv
source .venv/bin/activate

# Installer les dépendances
pip install -r requirements.txt

# Initialiser la BD
python manage.py migrate
python manage.py init_db

# Lancer le serveur
python manage.py runserver
```

### Développement
```bash
# Lancer les tests
python manage.py test

# Shell Django
python manage.py shell

# Créer une migration
python manage.py makemigrations

# Appliquer les migrations
python manage.py migrate

# Créer un superuser
python manage.py createsuperuser

# Réinitialiser un mot de passe
python manage.py changepassword K123456

# Collecter les fichiers statiques
python manage.py collectstatic --no-input

# Vérifier la config production
python manage.py check --deploy
```

## Routes principales

| Route | Rôle | Description |
|-------|------|-------------|
| `/` | Public | Accueil |
| `/login/` | Public | Connexion |
| `/register/` | Public | Inscription |
| `/dashboard/` | User | Tableau de bord |
| `/calendar/` | User | Calendrier (GET) |
| `/save-lunch/` | User | Enregistrer repas (POST JSON) |
| `/suggest/` | User | Formulaire suggestion |
| `/meal-ratings/` | User | Noter les repas |
| `/admin-summary/` | Staff | Récapitulatif |
| `/weekly-menu/` | Staff | Gérer le menu |
| `/suggestions/` | Staff | Voir suggestions |
| `/django-admin/` | Superuser | Admin Django |

## Modèles de données (Django ORM)

### Créer/Modifier une réservation (Python)
```python
from reservations.models import Lunch
from django.contrib.auth.models import User
from datetime import date

user = User.objects.get(username="K123456")

# Créer ou modifier
lunch, created = Lunch.objects.update_or_create(
    user=user,
    lunch_date=date(2026, 6, 15),
    defaults={"lunch_choice": "Poisson"}
)
```

### Voir les réservations d'une date
```python
from reservations.models import Lunch
from datetime import date

lunches = Lunch.objects.filter(lunch_date=date(2026, 6, 15))
for lunch in lunches:
    print(f"{lunch.user.username}: {lunch.lunch_choice}")
```

### Compter les réservations par option
```python
from reservations.models import Lunch
from django.db.models import Count
from datetime import date

summary = Lunch.objects.filter(
    lunch_date=date(2026, 6, 15)
).values('lunch_choice').annotate(count=Count('id'))

for item in summary:
    print(f"{item['lunch_choice']}: {item['count']}")
```

### Ajouter une option de repas
```python
from reservations.models import MealOption

MealOption.objects.create(
    name="Poulet rôti",
    is_active=True,
    order=2
)
```

### Voir les notes (ratings)
```python
from reservations.models import MealRating

ratings = MealRating.objects.all().order_by('-rating')
for rating in ratings:
    print(f"{rating.lunch.user.username} - {rating.rating}/5")
```

## Variables d'environnement

### Développement (.env.local)
```
DEBUG=True
SECRET_KEY=dev-key-not-secure
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///./db.sqlite3
```

### Production (.env.production)
```
DEBUG=False
SECRET_KEY=votre_clé_très_longue_et_aléatoire
ALLOWED_HOSTS=example.com,www.example.com
DATABASE_URL=postgresql://user:pass@host:5432/lunch_db
SECURE_SSL_REDIRECT=True
SESSION_COOKIE_SECURE=True
CSRF_COOKIE_SECURE=True
SESSION_COOKIE_HTTPONLY=True
```

## Format des données

### Format de date
**Toujours ISO 8601 :** `YYYY-MM-DD`
- ✅ `2026-06-15`
- ❌ `15/06/2026` ou `06-15-2026`

### Format identifiant utilisateur
**Toujours :** 1 lettre + 6 chiffres
- ✅ `K589479`, `A123456`, `Z999999`
- ❌ `123456`, `ABCDEFG`, `K12345`

### Format JSON (API)
```json
{
  "date": "2026-06-15",
  "choice": "Poisson"
}
```

## Fichiers importants

| Fichier | Rôle |
|---------|------|
| `django_project/settings.py` | Configuration Django |
| `reservations/models.py` | Modèles de données |
| `reservations/views.py` | Vues et logique métier |
| `reservations/urls.py` | Routes de l'app |
| `reservations/forms.py` | Formulaires |
| `reservations/templates/` | Pages HTML (français) |
| `reservations/static/style.css` | Styles |
| `reservations/management/commands/init_db.py` | Initialisation |
| `wiki/` | Documentation complète |

## Comptes de test

| Identifiant | Mot de passe | Rôle |
|------------|-------------|------|
| `Z999999` | `password` | Superuser/Staff |
| `K123456` | `password` | User (à créer soi-même) |

Pour créer un compte : Aller sur `/register/` ou :
```bash
python manage.py createsuperuser
```

## Codes d'erreur HTTP

| Code | Sens |
|------|------|
| 200 | Succès ✅ |
| 400 | Erreur client (données manquantes/invalides) ❌ |
| 403 | Accès refusé (non authentifié) 🔒 |
| 404 | Non trouvé |
| 500 | Erreur serveur |

## Checklist déploiement

- [ ] `DEBUG=False` dans `.env.production`
- [ ] `SECRET_KEY` défini et unique
- [ ] `ALLOWED_HOSTS` avec domaines réels
- [ ] `DATABASE_URL` pointant vers PostgreSQL
- [ ] `SECURE_SSL_REDIRECT=True`
- [ ] Tests passent : `python manage.py test`
- [ ] Migrations appliquées : `python manage.py migrate`
- [ ] Admin créé : `python manage.py init_db`
- [ ] Fichiers statiques collectés : `python manage.py collectstatic --no-input`
- [ ] Config vérifée : `python manage.py check --deploy`

## Dépannage rapide

| Problème | Solution |
|----------|----------|
| Module Django introuvable | `pip install -r requirements.txt` |
| BD inaccessible | Vérifier `DATABASE_URL` |
| Fichiers statiques non servis | `python manage.py collectstatic --no-input` |
| Réservation non sauvegardée | Vérifier le CSRF token en header |
| Erreur ALLOWED_HOSTS | Ajouter domaine à `ALLOWED_HOSTS` |
| Identifiant invalide | Format doit être : 1 lettre + 6 chiffres |

## Liens utiles

- 📖 [Wiki complet](Home.md)
- 💻 [Developer Guide](02-Developer-Guide.md)
- 🚀 [Deployment](04-Deployment-Complete.md)
- 🐛 [Troubleshooting](Troubleshooting.md)
- 🔌 [API Reference](03-API-Reference.md)
- ⚙️ [Administration](05-Administration.md)

## Recherche dans la documentation

### Je veux...
| Besoin | Page |
|--------|------|
| Installer localement | [Getting-Started.md](Getting-Started.md) |
| Comprendre l'architecture | [Architecture.md](Architecture.md) |
| Configurer les variables | [Configuration.md](Configuration.md) |
| Déployer en production | [Deployment](04-Deployment-Complete.md) |
| Déployer sur Vercel | [Vercel-Deployment.md](Vercel-Deployment.md) |
| Réserver un repas | [User-Guide.md](User-Guide.md) |
| Gérer les réservations | [Staff-Guide.md](Staff-Guide.md) |
| Administrer le système | [Administration.md](05-Administration.md) |
| Appeler l'API | [API-Reference.md](03-API-Reference.md) |
| Déboguer un problème | [Troubleshooting.md](Troubleshooting.md) |

---

**Mise à jour :** Juin 2026  
**Status :** À jour ✅
