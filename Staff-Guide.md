# Staff Guide

Retour : [Home](Home.md)

## Qui est considere comme staff

L'application s'appuie sur le champ Django :

```python
user.is_staff
```

Un utilisateur staff :

- voit le lien **Recapitulatif Mensuel** sur le dashboard
- peut ouvrir `/admin-summary/`
- peut acceder a l'administration Django via `/django-admin/` s'il a aussi les permissions associees

## Promouvoir un utilisateur en staff

Commande utile :

```bash
python manage.py shell -c "from django.contrib.auth.models import User; User.objects.filter(username='alice').update(is_staff=True)"
```

## Recapitulatif mensuel

La page `/admin-summary/` permet :

- de naviguer entre les mois
- de voir, utilisateur par utilisateur, les choix de repas des jours ouvres
- de saisir les menus d'une semaine complete

## Saisie des menus hebdomadaires

Le formulaire staff demande :

- une date de debut de semaine
- un menu pour chaque jour du lundi au vendredi

Regles appliquees :

- la date choisie doit etre un lundi
- cinq lignes `DailyMenu` sont creees ou mises a jour
- les week-ends ne sont pas renseignes

## Administration Django

L'interface `/django-admin/` expose notamment :

- `MealOption`
- `DailyMenu`
- `Lunch`
- `Suggestion`

Utilisations courantes :

- activer ou desactiver des options de repas
- changer l'ordre d'affichage des options
- consulter les reservations

## A propos des suggestions

Le modele `Suggestion` est enregistre dans l'admin, mais le formulaire du dashboard :

- envoie un email
- ne cree pas actuellement de ligne `Suggestion`

Si une traçabilite en base est souhaitee plus tard, la vue `submit_suggestion` devra etre etendue.

## Compte admin par defaut

La commande `init_db` cree le compte :

- identifiant : `Z999999`
- mot de passe : `password`

Ce mot de passe doit etre change des la premiere utilisation.

Voir aussi : [Database](Database.md) et [Deployment](Deployment.md)
