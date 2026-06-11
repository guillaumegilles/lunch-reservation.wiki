# Guide d'administration

**Retour :** [Accueil](Home.md)

## Vue d'ensemble

Le guide d'administration couvre les tâches pour les responsables CSE et administrateurs système qui gèrent l'application Lunch Reservation.

## Rôles et permissions

### Administrateur Système
- Accès complet via `/django-admin/`
- Gestion des utilisateurs, comptes et permissions
- Maintenance du serveur et base de données
- Déploiement et mise à jour de l'application

### Responsable CSE (Staff)
- Accès à `/admin-summary/` — Récapitulatif des réservations
- Gestion du menu hebdomadaire
- Visualisation des suggestions d'utilisateurs
- Impossibilité de modifier ou supprimer des données d'autres utilisateurs

## Interface d'administration Django

Accès : `/django-admin/`

### Gestion des utilisateurs

**Ajouter un utilisateur :**
1. Admin → Users → Add User
2. Remplir : username (identifiant au format 1 lettre + 6 chiffres), password
3. Sauvegarder
4. Modifier le profil pour ajouter first_name, last_name

**Promouvoir un utilisateur en Staff :**
1. Admin → Users → Sélectionner l'utilisateur
2. Cocher "Staff status"
3. Sauvegarder

**Promouvoir un utilisateur en Superuser :**
1. Admin → Users → Sélectionner l'utilisateur
2. Cocher "Superuser status" (accorde toutes les permissions)
3. Sauvegarder

**Réinitialiser un mot de passe :**
```bash
python manage.py changepassword K123456
```

### Gestion des options de repas

**Ajouter une option :**
1. Admin → Meal Options → Add Meal Option
2. Remplir : name (ex: "Végétarien"), is_active (cocher), order (ordre d'affichage)
3. Sauvegarder

**Désactiver une option :**
1. Admin → Meal Options → Sélectionner l'option
2. Décocher "Is active"
3. Sauvegarder

Les options désactivées n'apparaissent plus dans le calendrier utilisateur mais restent visibles pour l'historique.

### Consultation des réservations

**Voir les réservations d'un utilisateur :**
1. Admin → Lunches → Filtrer par "User"
2. Cliquer sur un utilisateur
3. Voir toutes ses réservations

**Voir les réservations d'une date :**
1. Admin → Lunches → Filtrer par "Lunch date"
2. Sélectionner la date
3. Voir toutes les réservations du jour

**Export en CSV (optionnel) :**
Sélectionner les lignes → Actions → Export as CSV

### Gestion des notations

**Consulter les notes (ratings) :**
1. Admin → Meal Ratings
2. Voir toutes les notes (1-5 étoiles) avec dates et utilisateurs

**Analyser les repas les mieux notés :**
Filtrer par rating pour voir les tendances

## Interface d'administration Staff

Accès : `/admin-summary/` (nécessite `is_staff=True`)

### Récapitulatif mensuel

**Vue :**
- Tableau avec dates et comptes de réservations par option
- Navigation mois précédent/suivant
- Total des réservations par jour

**Utilité :**
- Vérifier les quantités à commander
- Anticiper les pics de demande

### Gestion du menu hebdomadaire

**Accès :** `/weekly-menu/`

**Éditer le menu :**
1. Sélectionner la semaine (lundi)
2. Remplir les menus pour chaque jour (lundi-vendredi)
3. Sauvegarder

**Affichage aux utilisateurs :**
Les menus définis apparaissent dans le calendrier sous le jour correspondant.

### Suggestions et feedback

**Accès :** `/suggestions/`

**Consulter les suggestions :**
1. Liste de toutes les suggestions avec date et auteur
2. Cliquer pour voir le détail
3. Marquer comme "lue"

**Actions recommandées :**
- Lire régulièrement pour recueillir du feedback
- Répondre aux suggestions pertinentes
- Intégrer les améliorations dans les futurs menus

## Commandes d'administration

### Gestion des utilisateurs

```bash
# Créer l'utilisateur admin par défaut
python manage.py init_db

# Créer un superuser supplémentaire
python manage.py createsuperuser

# Réinitialiser un mot de passe
python manage.py changepassword K123456

# Voir tous les utilisateurs (shell)
python manage.py shell
>>> from django.contrib.auth.models import User
>>> User.objects.all()
```

### Gestion des données

```bash
# Accéder au shell Django
python manage.py shell

# Exemples de requêtes
from reservations.models import Lunch, MealOption
from django.contrib.auth.models import User
from datetime import date

# Voir les réservations du 15 juin
lunches = Lunch.objects.filter(lunch_date=date(2026, 6, 15))

# Compter les réservations par option
from django.db.models import Count
summary = Lunch.objects.filter(lunch_date=date(2026, 6, 15)).values('lunch_choice').annotate(count=Count('id'))

# Ajouter une option
MealOption.objects.create(name="Poulet rôti", is_active=True, order=2)
```

### Maintenance

```bash
# Vérifier l'intégrité
python manage.py check

# Voir les migrations
python manage.py showmigrations

# Appliquer les migrations
python manage.py migrate

# Lancer les tests
python manage.py test

# Collecter les fichiers statiques
python manage.py collectstatic --no-input

# Vider le cache (si configuré)
python manage.py clear_cache
```

## Statistiques et rapports

### Vue d'ensemble mensuelle

Via `/admin-summary/`, vous pouvez :
- Voir le total des réservations par jour
- Identifier les pics (jours avec plus de réservations)
- Analyser les tendances (lundi-vendredi vs week-end)

### Export des données

**Via Django Admin :**
1. Sélectionner les lignes (Lunches ou Ratings)
2. Action → Export as CSV
3. Télécharger le fichier

**Via shell Django :**
```python
python manage.py shell
from reservations.models import Lunch
import csv
from datetime import date

# Exporter les réservations du mois en CSV
lunches = Lunch.objects.filter(lunch_date__month=6, lunch_date__year=2026)
with open('export.csv', 'w') as f:
    writer = csv.writer(f)
    writer.writerow(['Date', 'Utilisateur', 'Choix'])
    for lunch in lunches:
        writer.writerow([lunch.lunch_date, lunch.user.username, lunch.lunch_choice])
```

## Sécurité et bonnes pratiques

### Mots de passe
- Changer les mots de passe par défaut immédiatement
- Utiliser des mots de passe complexes (min 12 caractères)
- Ne pas partager les identifiants administrateur

### Sauvegardes
- Sauvegarder la BD quotidiennement
- Tester les restaurations mensuellement
- Conserver au moins 30 jours d'archives

### Monitoring
- Consulter les logs régulièrement
- Vérifier l'espace disque
- Surveiller le nombre d'utilisateurs actifs

### Mises à jour
- Garder Django à jour
- Mettre à jour les dépendances mensuellement
- Tester les mises à jour en staging avant production

## Dépannage administrateur

### Utilisateur oublié son mot de passe
```bash
python manage.py changepassword K123456
# Donner le nouveau mot de passe temporaire
```

### Réservation erronée à supprimer
1. Django Admin → Lunches
2. Sélectionner la réservation
3. Delete
4. Confirmer

### Base de données pleine
```bash
# Vérifier l'espace disque
df -h

# Archiver/supprimer les anciennes données si nécessaire
python manage.py shell
```

### Trop de connexions simultanées
- Augmenter les workers Gunicorn
- Vérifier les requêtes lentes
- Optimiser les requêtes à la BD

## Prochaines étapes

- [Configuration](Configuration.md) — Variables d'environnement
- [Deployment](04-Deployment-Complete.md) — Déploiement en production
- [Troubleshooting](Troubleshooting.md) — Dépannage avancé
