# Database

**Retour :** [Accueil](Home.md)

Cette page décrit le schéma métier et les usages de base de données.

## Backends

### Développement local

- SQLite
- fichier : `db.sqlite3`

### Déploiement

- PostgreSQL lorsque `DATABASE_URL` est défini

## Modèles principaux

### `MealOption`

| Champ | Type | Notes |
|-------|------|-------|
| `name` | `CharField(100)` | unique |
| `is_active` | `BooleanField` | visible ou non dans le calendrier |
| `order` | `PositiveSmallIntegerField` | ordre d'affichage |
| `advance_days` | `PositiveSmallIntegerField` | délai minimal de réservation |

### `DailyMenu`

| Champ | Type | Notes |
|-------|------|-------|
| `date` | `DateField` | unique |
| `menu` | `CharField(200)` | libellé affiché dans le calendrier |

### `Lunch`

| Champ | Type | Notes |
|-------|------|-------|
| `user` | `ForeignKey(User)` | réservation liée à un utilisateur |
| `lunch_date` | `DateField` | date réservée |
| `lunch_choice` | `CharField(100)` | option choisie |

Contrainte :

- unicité sur `(user, lunch_date)`

### `MealRating`

| Champ | Type | Notes |
|-------|------|-------|
| `lunch` | `OneToOneField(Lunch)` | une note par réservation |
| `rating` | `PositiveSmallIntegerField` | valeur entre 1 et 5 |
| `created_at` | `DateTimeField` | création auto |
| `updated_at` | `DateTimeField` | mise à jour auto |

### `UserProfile`

| Champ | Type | Notes |
|-------|------|-------|
| `user` | `OneToOneField(User)` | profil étendu |
| `badge_number` | `CharField(50)` | numéro de badge |

### `Suggestion`

| Champ | Type | Notes |
|-------|------|-------|
| `user` | `ForeignKey(User)` | auteur |
| `text` | `TextField(500)` | contenu |
| `created_at` | `DateTimeField` | création auto |
| `is_read` | `BooleanField` | suivi de lecture |

## Migrations importantes

| Migration | Apporte |
|-----------|---------|
| `0001_initial` | modèle `Lunch` initial |
| `0002_dailymenu` | menus journaliers |
| `0003_meal_option` | options de repas |
| `0004_suggestion` | suggestions |
| `0005_userprofile` | profil utilisateur |
| `0006_mealrating` | notes de repas |
| `0007_mealoption_advance_days` | délai minimal par option |

## Patterns ORM utilisés

### Réservation utilisateur

```python
Lunch.objects.update_or_create(
    user=request.user,
    lunch_date=lunch_date,
    defaults={"lunch_choice": lunch},
)
```

### Menu hebdomadaire staff

```python
DailyMenu.objects.update_or_create(
    date=start + timedelta(days=index),
    defaults={"menu": weekly_form.cleaned_data[key]},
)
```

### Seed des options de repas

```python
MealOption.objects.update_or_create(
    name=name,
    defaults={"is_active": True, "order": order, "advance_days": advance_days},
)
```

## Requêtes utiles

### Réservations d'un mois

```python
Lunch.objects.filter(lunch_date__year=2026, lunch_date__month=6)
```

### Notes d'un jour

```python
MealRating.objects.filter(lunch__lunch_date=date(2026, 6, 15))
```

### Menus définis

```python
DailyMenu.objects.filter(date__year=2026, date__month=6)
```

## Compatibilité de schéma

Le code prévoit deux cas dégradés :

1. si `MealRating` n'existe pas encore, la notation est désactivée ;
2. si `MealOption.advance_days` est absent, l'application retombe sur un délai par défaut de 7 jours.

Ces gardes facilitent les déploiements progressifs, mais le comportement nominal reste d'appliquer toutes les migrations.
