# Introduction à Lunch Reservation

**Retour :** [Accueil](Home.md)

## Objectif du projet

**Lunch Reservation** est une application web Django qui centralise la réservation des repas du midi dans un contexte d'entreprise.

Le produit couvre trois besoins principaux :

1. permettre aux employés de réserver simplement un repas futur ;
2. permettre au staff de préparer les menus et suivre les volumes ;
3. recueillir un retour qualitatif via la notation des repas et les suggestions.

## À qui s'adresse l'application ?

| Profil | Ce que la personne peut faire |
|--------|-------------------------------|
| Employé | S'inscrire, se connecter, réserver, annuler, noter un repas passé, envoyer une suggestion |
| Staff (`is_staff=True`) | Accéder au récapitulatif mensuel, enregistrer les menus hebdomadaires |
| Superuser | Utiliser l'admin Django complet sur `/django-admin/` |

## Parcours principal employé

1. créer un compte avec un identifiant de type `K589479` ;
2. se connecter ;
3. ouvrir le calendrier ;
4. choisir un jour ouvré autorisé ;
5. sélectionner une option de repas disponible à cette date ;
6. enregistrer ou annuler la réservation ;
7. après le repas, attribuer une note de 1 à 5 étoiles.

## Parcours principal staff

1. se connecter avec un compte staff ;
2. consulter `/admin-summary/` ;
3. saisir le menu d'une semaine à partir d'un lundi ;
4. lire le tableau mensuel des réservations ;
5. surveiller les moyennes de notes par jour ;
6. utiliser l'admin Django pour les opérations plus fines.

## Règles métier importantes

### Identifiant utilisateur

- Format obligatoire : **1 lettre suivie de 6 chiffres**
- Exemple : `Z999999`

### Jours affichés

- le calendrier utilisateur ne montre que les **jours ouvrés** du mois ;
- les week-ends n'apparaissent pas dans la grille.

### Réservation

- une réservation est stockée dans `Lunch` ;
- il ne peut exister qu'une seule réservation par utilisateur et par date ;
- le choix enregistré peut être remplacé par un autre ;
- un enregistrement vide annule la réservation.

### Délai minimal selon l'option

Chaque option de repas possède un champ `advance_days` :

- si la date choisie est trop proche, l'option n'est pas proposée ;
- avec les données initiales, plusieurs plats demandent **7 jours d'anticipation** ;
- les salades ajoutées par `init_db` demandent **2 jours**.

### Notation

- la notation est réservée aux repas passés ;
- une note va de **1 à 5** ;
- une seule note existe par réservation ;
- modifier la note remplace la précédente.

### Suggestions

- une suggestion est enregistrée en base ;
- l'application tente ensuite un envoi mail vers `SUGGESTION_RECIPIENT_EMAIL`.

## Concepts du domaine

| Concept | Description |
|--------|-------------|
| `MealOption` | Option de repas sélectionnable par l'utilisateur |
| `DailyMenu` | Intitulé informatif du menu du jour affiché dans le calendrier |
| `Lunch` | Réservation effective pour un utilisateur et une date |
| `MealRating` | Note liée à une réservation passée |
| `Suggestion` | Retour libre saisi depuis le tableau de bord |
| `UserProfile` | Profil complémentaire contenant le numéro de badge |

## Ce que l'application ne fait pas

- pas de paiement ;
- pas de gestion multi-sites ou multi-restaurants ;
- pas de planning de week-end dans l'interface utilisateur ;
- pas d'API publique tokenisée : seules les sessions web Django sont utilisées.

## Lire ensuite

- [Getting Started](Getting-Started.md) pour lancer le projet ;
- [Guide utilisateur](User-Guide.md) pour l'usage quotidien ;
- [Guide du développeur](02-Developer-Guide.md) pour comprendre le code.
