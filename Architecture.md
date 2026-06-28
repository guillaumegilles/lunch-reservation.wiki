# Architecture

**Retour :** [Accueil](Home.md)

Cette page décrit l'architecture fonctionnelle et technique actuelle.

## Vue d'ensemble

```text
Navigateur
  ├── Pages HTML Django
  ├── Bootstrap 5 (CDN)
  └── JavaScript vanilla (calendar.html)
        |
        v
Django project (django_project)
  └── App unique: reservations
        ├── views.py
        ├── forms.py
        ├── models.py
        ├── admin.py
        ├── templates/
        └── management/commands/
        |
        v
Base de données
  ├── SQLite en local
  └── PostgreSQL si DATABASE_URL
```

## Organisation logique

### 1. Authentification

- formulaires HTML ;
- validation côté Django ;
- session cookie Django après connexion.

### 2. Réservation

- le calendrier prépare le contexte mensuel ;
- le JavaScript embarqué appelle `/save-lunch/` ;
- le serveur valide l'option et le délai minimal ;
- `Lunch.objects.update_or_create()` persiste le résultat.

### 3. Notation

- les jours passés avec réservation sont marqués `can_rate` ;
- le JavaScript appelle `/save-meal-rating/` ;
- `MealRating` est créé ou mis à jour ;
- le staff voit les notes dans `/admin-summary/`.

### 4. Menus

- `DailyMenu` fournit le libellé affiché pour une date ;
- le staff le renseigne semaine par semaine ;
- le calendrier l'utilise aussi pour présélectionner une option quand c'est possible.

### 5. Suggestions

- formulaire sur `/dashboard/` ;
- stockage en base dans `Suggestion` ;
- tentative d'envoi d'un e-mail.

## Flux principaux

### Flux de réservation

```text
Utilisateur connecté
  -> GET /calendar/
  -> sélection d'un jour
  -> JS filtre les options visibles
  -> POST /save-lunch/
  -> validation serveur (option + advance_days)
  -> insert/update Lunch
  -> message JSON de succès
```

### Flux de notation

```text
Utilisateur connecté
  -> GET /calendar/
  -> sélection d'un jour passé avec réservation
  -> clic sur une étoile
  -> POST /save-meal-rating/
  -> validation serveur (1..5, repas passé, réservation existante)
  -> insert/update MealRating
```

### Flux staff

```text
Staff connecté
  -> GET /admin-summary/
  -> lecture du tableau mensuel
  -> POST /admin-summary/ avec un lundi + 5 menus
  -> update_or_create DailyMenu sur 5 jours
```

## Modèles et dépendances

```text
User
 ├── 1---1 UserProfile
 ├── 1---n Lunch
 └── 1---n Suggestion

Lunch
 └── 1---1 MealRating

DailyMenu
 └── indépendant, indexé par date

MealOption
 └── indépendant, utilisé comme référentiel de validation
```

## Choix structurants

### Une seule app métier

Le projet privilégie la simplicité :

- code concentré ;
- faible coût de navigation ;
- peu d'abstraction.

### Logique JS inline

Le calendrier porte le seul comportement front notable.

Avantages :

- pas de build front ;
- maintenance simple ;
- faible surface technique.

### Résilience aux migrations incomplètes

Deux gardes existent :

- absence de `MealRating` ;
- absence de `MealOption.advance_days`.

Cela évite une panne complète sur un schéma intermédiaire.

## Extensibilité

Les points naturels d'évolution sont :

- nouveaux rôles ou permissions ;
- nouveaux types de rapports staff ;
- export CSV natif ;
- menus par site ou par restaurant ;
- notifications supplémentaires.
