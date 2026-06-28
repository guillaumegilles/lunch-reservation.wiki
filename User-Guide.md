# Guide utilisateur

**Retour :** [Accueil](Home.md)

Ce guide explique l'usage quotidien côté employé.

## 1. Créer un compte

Ouvrir `/register/` puis remplir :

- **Identifiant** : 1 lettre + 6 chiffres, par exemple `K589479`
- **Numéro de badge**
- **Nom**
- **Prénom**
- **Mot de passe**
- **Confirmation du mot de passe**

Le mot de passe est validé par Django. Les mots de passe trop simples, trop courts ou trop proches de votre identité sont refusés.

## 2. Se connecter

Ouvrir `/login/`, saisir :

- votre identifiant ;
- votre mot de passe.

En cas de succès, l'application vous redirige vers le **calendrier**.

## 3. Comprendre les écrans

### Tableau de bord

Accessible sur `/dashboard/`, il contient :

- un lien vers le calendrier ;
- un lien vers le récapitulatif mensuel si vous êtes staff ;
- le formulaire de suggestion.

### Calendrier

Le calendrier :

- affiche un mois à la fois ;
- ne montre que les jours ouvrés ;
- permet d'aller au mois précédent et suivant ;
- affiche le repas déjà enregistré, s'il existe.

## 4. Réserver un repas

### Étapes

1. ouvrir `/calendar/` ;
2. cliquer sur un jour actif ;
3. choisir une option de repas dans la liste ;
4. cliquer sur **Enregistrer le repas**.

Le message **Déjeuner enregistré.** confirme la prise en compte.

## 5. Comprendre les délais de réservation

Toutes les options ne sont pas forcément disponibles pour toutes les dates.

Le système filtre selon le délai minimal de l'option :

- certaines options exigent **7 jours d'anticipation** ;
- d'autres, comme certaines salades seedées, n'exigent que **2 jours**.

Conséquences :

- un jour peut être sélectionnable ;
- mais la liste peut ne proposer qu'un sous-ensemble des repas ;
- si vous tentez malgré tout d'enregistrer une option non autorisée, le serveur refuse la demande.

## 6. Annuler une réservation

1. sélectionner le jour concerné ;
2. cliquer sur **Annuler la réservation**.

Le message **Réservation annulée.** confirme la suppression.

## 7. Noter un repas passé

Quand un jour passé contient déjà une réservation :

1. cliquer sur ce jour ;
2. utiliser les étoiles dans la section **Noter ce repas** ;
3. choisir une note de 1 à 5.

La note actuelle peut être changée plus tard : la nouvelle valeur remplace l'ancienne.

## 8. Envoyer une suggestion

Depuis `/dashboard/` :

1. saisir votre message dans la zone prévue ;
2. cliquer sur **Envoyer**.

La suggestion est enregistrée en base. Si la configuration e-mail est correcte, elle est aussi envoyée au destinataire configuré par l'administrateur.

## 9. Messages d'erreur courants

| Message | Signification |
|---------|---------------|
| `Identifiants invalides` | identifiant ou mot de passe incorrect |
| `Cet identifiant existe déjà` | le compte est déjà pris |
| `Les mots de passe ne correspondent pas` | confirmation différente du mot de passe |
| `Option de repas invalide.` | option inactive ou inexistante |
| `Cette option doit être réservée au moins X jours à l'avance.` | délai minimal non respecté |
| `La notation est réservée aux repas passés.` | impossible de noter aujourd'hui ou plus tard |
| `Aucune réservation trouvée pour cette date.` | rien n'a été réservé ce jour-là |

## 10. Bonnes pratiques

- créez votre compte avec le bon format d'identifiant ;
- réservez tôt si vous souhaitez conserver le plus grand choix possible ;
- utilisez la notation après le repas ;
- envoyez vos idées via le formulaire de suggestion.
