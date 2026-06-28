# Guide d'administration

**Retour :** [Accueil](Home.md)

Ce guide couvre la gestion applicative avec les outils réellement présents : **page staff**, **admin Django** et **commandes de management**.

## Rôles

| Rôle | Capacités principales |
|------|-----------------------|
| Utilisateur standard | utiliser le calendrier et envoyer une suggestion |
| Staff (`is_staff=True`) | accéder à `/admin-summary/` et à l'admin Django si autorisé |
| Superuser | accès complet à `/django-admin/` |

## Compte initial

La commande suivante crée le compte administrateur par défaut s'il n'existe pas déjà :

```bash
python manage.py init_db
```

Compte créé :

- identifiant : `Z999999`
- mot de passe : `password`

## Page staff : `/admin-summary/`

### À quoi sert-elle ?

- consulter les réservations du mois ;
- voir les notes moyennes par jour ;
- voir les notes par utilisateur ;
- définir les menus d'une semaine.

### Prérequis

Le compte doit avoir `is_staff=True`.

### Saisie des menus hebdomadaires

Le formulaire demande :

- une date de début de semaine ;
- un menu pour chaque jour du lundi au vendredi.

Règle importante :

- `week_start` doit être un **lundi** ;
- sinon la page affiche `Veuillez choisir un lundi.`

Les enregistrements sont stockés dans `DailyMenu`.

## Administration Django : `/django-admin/`

## Utilisateurs

### Promouvoir un utilisateur en staff

#### Depuis l'interface

1. ouvrir `Users` ;
2. choisir l'utilisateur ;
3. cocher **Staff status** ;
4. enregistrer.

#### Depuis le shell

```bash
python manage.py shell -c "from django.contrib.auth.models import User; User.objects.filter(username='alice').update(is_staff=True)"
```

### Réinitialiser un mot de passe

```bash
python manage.py changepassword K123456
```

## Modèles administrables

### `MealOption`

Usage :

- activer ou désactiver une option ;
- définir l'ordre d'affichage ;
- régler `advance_days`.

Effet métier :

- une option inactive disparaît du calendrier ;
- `advance_days` pilote le délai minimal de réservation ;
- l'ordre influence la liste et l'option de secours présélectionnée.

### `DailyMenu`

Usage :

- enregistrer un intitulé de menu par date ;
- corriger un menu saisi depuis la page staff ;
- préparer des menus à l'avance.

### `Lunch`

Usage :

- consulter les réservations par utilisateur ou par date ;
- rechercher un choix de repas ;
- vérifier ce qui a été enregistré.

### `MealRating`

Usage :

- consulter les notes individuelles ;
- filtrer les notes faibles ou élevées ;
- analyser la satisfaction par repas réservé.

### `Suggestion`

Usage :

- lire les suggestions envoyées depuis le dashboard ;
- marquer `is_read` ;
- suivre l'historique des retours utilisateurs.

### `UserProfile`

Le profil utilisateur est attaché à `User` via un inline dans l'admin.

Il permet de conserver le `badge_number`.

## Commandes utiles

### Base applicative

```bash
python manage.py migrate
python manage.py check
python manage.py test
python manage.py collectstatic --no-input
```

### Comptes

```bash
python manage.py init_db
python manage.py createsuperuser
python manage.py changepassword K123456
```

### Données de menus

```bash
python manage.py seed_june_menus
python manage.py seed_june_menus --force
```

## Requêtes shell utiles

### Réservations d'un jour

```bash
python manage.py shell
```

```python
from datetime import date
from reservations.models import Lunch

Lunch.objects.filter(lunch_date=date(2026, 6, 15))
```

### Comptage par choix

```python
from django.db.models import Count
from reservations.models import Lunch

Lunch.objects.filter(lunch_date__year=2026, lunch_date__month=6).values("lunch_choice").annotate(total=Count("id"))
```

### Suggestions non lues

```python
from reservations.models import Suggestion

Suggestion.objects.filter(is_read=False)
```

## Routine d'exploitation recommandée

### Quotidien

1. consulter les nouvelles suggestions ;
2. vérifier les réservations à venir ;
3. ajuster les menus si nécessaire.

### Hebdomadaire

1. saisir le menu du lundi au vendredi depuis `/admin-summary/` ;
2. vérifier les notes des repas passés ;
3. corriger les options de repas si besoin dans l'admin Django.

### Ponctuel

1. créer un nouveau staff ;
2. corriger une donnée ;
3. lancer les commandes de maintenance après déploiement.

## Limites à connaître

- il n'existe pas de page staff dédiée aux suggestions : elles sont consultables via l'admin Django et arrivent aussi par e-mail ;
- la page `/admin-summary/` ne remplace pas l'admin Django pour l'édition détaillée des données ;
- seuls les jours ouvrés figurent dans les vues mensuelles.
