# Guide staff

**Retour :** [Accueil](Home.md)

Ce guide s'adresse aux responsables CSE ou aux membres du staff disposant de `is_staff=True`.

## Accès

Un compte staff peut :

- ouvrir `/admin-summary/` ;
- accéder au lien **Page Admin** depuis le calendrier ;
- éventuellement utiliser `/django-admin/` si les permissions Django associées sont accordées.

## Vue principale : `/admin-summary/`

Cette page combine :

1. un formulaire de saisie des menus de la semaine ;
2. un tableau mensuel des réservations ;
3. les notes moyennes par jour ;
4. le détail des notes par utilisateur.

## Saisir les menus hebdomadaires

### Procédure

1. choisir la date du lundi concerné ;
2. remplir les menus du lundi au vendredi ;
3. cliquer sur **Enregistrer la semaine**.

### Règles

- la date doit être un **lundi** ;
- cinq lignes `DailyMenu` sont créées ou mises à jour ;
- le week-end n'est pas saisi dans ce formulaire.

## Lire le tableau mensuel

### Ligne d'en-tête

Chaque colonne correspond à un jour ouvré du mois affiché.

### Ligne "Note moyenne"

Elle affiche :

- `★ X / 5` lorsqu'au moins une note existe ce jour-là ;
- `Non noté` sinon.

### Lignes par utilisateur

Chaque cellule contient :

- le choix du repas ;
- la note individuelle si elle existe ;
- `-` lorsqu'il n'y a pas d'information.

## Cas d'usage typiques

### Préparer la semaine suivante

1. ouvrir la page du mois voulu ;
2. renseigner le formulaire hebdomadaire ;
3. vérifier dans le calendrier utilisateur que le menu est visible.

### Analyser la satisfaction

1. repérer les jours avec une bonne ou mauvaise moyenne ;
2. lire les notes individuelles dans le tableau ;
3. compléter l'analyse dans l'admin Django via `MealRating`.

### Ajuster les volumes

1. observer les réservations déjà enregistrées ;
2. compter les choix dominants ;
3. modifier les futurs menus si nécessaire.

## Où gérer les autres sujets ?

### Options de repas

Les options (`MealOption`) se gèrent dans `/django-admin/` :

- activation / désactivation ;
- ordre ;
- délai `advance_days`.

### Suggestions utilisateurs

Les suggestions arrivent :

- dans la base via le modèle `Suggestion` ;
- par e-mail si la configuration SMTP est active.

La consultation détaillée se fait dans `/django-admin/`.

## Bonnes pratiques staff

### Hebdomadaire

1. saisir les menus du lundi au vendredi ;
2. vérifier les réservations déjà prises ;
3. relire les suggestions non lues.

### Mensuel

1. parcourir les notes moyennes ;
2. identifier les repas les moins bien reçus ;
3. ajuster les options disponibles si nécessaire.

## Erreurs courantes

| Situation | Cause probable |
|-----------|----------------|
| accès refusé à `/admin-summary/` | le compte n'est pas staff |
| message `Veuillez choisir un lundi.` | la date de début de semaine n'est pas un lundi |
| pas de notes visibles | aucun repas passé noté ou migration `MealRating` absente |
| suggestion non reçue par e-mail | configuration mail incomplète |
