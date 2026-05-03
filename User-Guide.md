# User Guide

Retour : [Home](Home.md)

## Objectif

Le parcours utilisateur standard permet de :

- creer un compte
- se connecter
- consulter le dashboard
- enregistrer un repas par jour ouvrable

## Creation de compte

Depuis `/register/`, l'utilisateur renseigne :

- un identifiant au format `1 lettre + 6 chiffres`
- son nom
- son prenom
- son mot de passe
- la confirmation du mot de passe

Regles appliquees :

- l'identifiant est normalise en majuscules
- l'identifiant doit etre unique
- le mot de passe passe les validateurs Django

## Connexion

Depuis `/login/`, l'utilisateur entre :

- son identifiant
- son mot de passe

Si la connexion reussit :

- la session Django est ouverte
- un message flash de succes est affiche
- l'utilisateur est redirige vers `/dashboard/`

## Dashboard

Le dashboard est la page d'arrivee apres connexion.

Il affiche :

- un message de bienvenue
- un acces vers **Mon Calendrier**
- un formulaire de suggestions
- pour le staff, un acces vers **Recapitulatif Mensuel**

## Calendrier

Le calendrier (`/calendar/`) affiche uniquement les jours ouvrables du mois selectionne.

Pour chaque jour :

- le menu du jour est affiche
- la reservation existante est visible si elle existe
- un clic selectionne le jour
- l'utilisateur choisit un repas dans une liste

## Enregistrement d'un repas

Le front envoie une requete AJAX vers :

```text
POST /save-lunch/
Content-Type: application/json
X-CSRFToken: <token>
```

Payload :

```json
{
  "day": 12,
  "month": 5,
  "year": 2026,
  "lunch": "🥩 Steak hache"
}
```

Comportement serveur :

- si la date est passee, la requete est refusee avec un code `400`
- sinon, la reservation est creee ou mise a jour avec `update_or_create`

## Regles fonctionnelles

- seules les dates futures ou le jour courant peuvent etre modifiees
- les week-ends ne sont pas presentes dans le calendrier
- le menu par defaut vient de `WEEKDAY_MENUS`
- un `DailyMenu` defini par le staff remplace le menu par defaut pour une date donnee

## Deconnexion

Le bouton deconnexion termine la session et redirige vers la page d'accueil.

Voir aussi : [Staff Guide](Staff-Guide.md)
