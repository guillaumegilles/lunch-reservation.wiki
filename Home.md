# Lunch Reservation Wiki

Documentation de référence du projet **Lunch Reservation**, une application Django de réservation de repas d'entreprise.

## Vue d'ensemble

L'application permet :

- aux employés de créer un compte, réserver un repas et noter un repas passé ;
- au staff de définir les menus hebdomadaires et consulter le récapitulatif mensuel ;
- aux administrateurs de gérer les données depuis l'admin Django.

L'interface métier est en **français**, l'authentification repose sur les **sessions Django**, et la logique métier vit dans une seule application Django : `reservations`.

## Parcours recommandés

| Profil | Commencer par | Continuer avec |
|--------|----------------|----------------|
| Employé | [Introduction](01-Introduction.md) | [Guide utilisateur](User-Guide.md) |
| Staff / CSE | [Introduction](01-Introduction.md) | [Guide staff](Staff-Guide.md), [Administration](05-Administration.md) |
| Développeur | [Getting Started](Getting-Started.md) | [Guide du développeur](02-Developer-Guide.md), [API Reference](03-API-Reference.md), [Architecture](Architecture.md) |
| Exploitant / déploiement | [Configuration](Configuration.md) | [Deployment](04-Deployment-Complete.md), [Vercel Deployment](Vercel-Deployment.md), [Troubleshooting](Troubleshooting.md) |

## Sommaire complet

### Démarrage

- [Introduction](01-Introduction.md)
- [Getting Started](Getting-Started.md)
- [Référence rapide](06-Quick-Reference.md)
- [Configuration](Configuration.md)

### Utilisation

- [Guide utilisateur](User-Guide.md)
- [Guide staff](Staff-Guide.md)

### Administration et exploitation

- [Administration](05-Administration.md)
- [Deployment](04-Deployment-Complete.md)
- [Vercel Deployment](Vercel-Deployment.md)
- [Troubleshooting](Troubleshooting.md)

### Développement

- [Guide du développeur](02-Developer-Guide.md)
- [API Reference](03-API-Reference.md)
- [Architecture](Architecture.md)
- [Database](Database.md)

## Fonctionnalités réellement présentes

- inscription avec identifiant au format `1 lettre + 6 chiffres` ;
- connexion par session Django ;
- calendrier mensuel utilisateur sur **jours ouvrés uniquement** ;
- réservation avec contrôle serveur du délai minimal selon l'option choisie ;
- annulation d'une réservation ;
- notation des repas passés sur **5 étoiles** ;
- récapitulatif mensuel staff avec notes moyennes par jour ;
- saisie du menu hebdomadaire du lundi au vendredi ;
- suggestions stockées en base et envoyées par e-mail si la configuration mail est disponible ;
- administration via `/django-admin/`.

## Démarrage express

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py init_db
python manage.py runserver
```

Puis ouvrir `http://127.0.0.1:8000/`.

Compte d'administration initial après `init_db` :

- identifiant : `Z999999`
- mot de passe : `password`

## Points d'attention

- Le calendrier n'affiche pas les week-ends.
- Une option de repas n'est proposée que si son délai minimal (`advance_days`) est respecté.
- La notation n'est disponible que pour un repas passé déjà réservé.
- Si la migration `0006_mealrating` n'a pas été appliquée, l'interface masque la notation et affiche un avertissement.
- La configuration actuelle accepte `ALLOWED_HOSTS = ["*"]` ; voir [Configuration](Configuration.md) et [Deployment](04-Deployment-Complete.md) pour les implications.
