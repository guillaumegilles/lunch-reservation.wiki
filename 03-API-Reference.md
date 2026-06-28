# API Reference

**Retour :** [Accueil](Home.md)

Cette page documente les routes HTTP réellement exposées par l'application.

## Principes généraux

- authentification par **session Django** ;
- protection CSRF pour tous les `POST` ;
- pas d'API publique par jeton ;
- deux endpoints JSON métiers : `/save-lunch/` et `/save-meal-rating/`.

## Résumé des routes

| Route | Méthodes | Auth requise | Type | Description |
|-------|----------|--------------|------|-------------|
| `/` | GET | Non | HTML | Accueil public |
| `/login/` | GET, POST | Non | HTML | Connexion |
| `/register/` | GET, POST | Non | HTML | Inscription |
| `/logout/` | GET, POST | Oui | Redirection | Déconnexion |
| `/dashboard/` | GET | Oui | HTML | Tableau de bord |
| `/calendar/` | GET | Oui | HTML | Calendrier utilisateur |
| `/save-lunch/` | POST | Oui | JSON | Réserver ou annuler un repas |
| `/save-meal-rating/` | POST | Oui | JSON | Noter un repas passé |
| `/admin-summary/` | GET, POST | Oui + staff | HTML | Récapitulatif mensuel et menus hebdomadaires |
| `/suggestion-submit/` | POST | Oui | Redirection | Envoi d'une suggestion |
| `/django-admin/` | GET, POST | Oui + permissions Django | HTML | Admin Django |

## Authentification

### POST `/login/`

Authentifie un utilisateur puis le redirige vers le calendrier.

**Payload form-data**

| Champ | Type | Règle |
|------|------|-------|
| `identifier` | string | `1 lettre + 6 chiffres` |
| `password` | string | mot de passe Django |

**Réponses**

- succès : redirection vers `/calendar/`
- échec : `200` avec réaffichage du formulaire et message d'erreur

### POST `/register/`

Crée un compte Django et un `UserProfile`.

**Payload form-data**

| Champ | Type | Règle |
|------|------|-------|
| `identifier` | string | format badge utilisateur |
| `badge_number` | string | obligatoire |
| `last_name` | string | obligatoire |
| `first_name` | string | obligatoire |
| `password` | string | validé par les validateurs Django |
| `confirm_password` | string | doit correspondre à `password` |

**Réponses**

- succès : redirection vers `/login/`
- erreur de validation : `200` avec message dans le template

### GET ou POST `/logout/`

Déconnecte l'utilisateur connecté puis redirige vers `/`.

## Calendrier utilisateur

### GET `/calendar/`

Affiche le calendrier d'un mois.

**Query params**

| Paramètre | Type | Défaut |
|----------|------|--------|
| `year` | int | année courante |
| `month` | int | mois courant |

**Comportement**

- ne montre que les jours ouvrés ;
- injecte les options de repas actives ;
- expose les réservations déjà existantes ;
- expose les notes existantes si `MealRating` est disponible ;
- calcule `can_reserve` et `can_rate` pour chaque jour.

## Réservations JSON

### POST `/save-lunch/`

Crée, met à jour ou supprime une réservation.

**Headers**

```http
Content-Type: application/json
X-CSRFToken: <csrftoken>
```

**Payload JSON**

```json
{
  "day": 15,
  "month": 7,
  "year": 2026,
  "lunch": "🥙 Salade Niçoise"
}
```

**Cas spécial : annulation**

```json
{
  "day": 15,
  "month": 7,
  "year": 2026,
  "lunch": ""
}
```

**Réponses de succès**

```json
{
  "status": "success",
  "message": "Déjeuner enregistré."
}
```

ou

```json
{
  "status": "success",
  "message": "Réservation annulée."
}
```

**Erreurs fréquentes**

| HTTP | Message | Cause |
|------|---------|-------|
| 400 | `Requête JSON invalide.` | corps non JSON |
| 400 | `Option de repas invalide.` | option absente ou inactive |
| 400 | `Cette option doit être réservée au moins X jours à l'avance.` | délai minimal non respecté |

### POST `/save-meal-rating/`

Crée ou met à jour la note d'un repas passé.

**Headers**

```http
Content-Type: application/json
X-CSRFToken: <csrftoken>
```

**Payload JSON**

```json
{
  "day": 3,
  "month": 6,
  "year": 2026,
  "rating": 4
}
```

**Réponse de succès**

```json
{
  "status": "success",
  "message": "Note enregistrée."
}
```

**Erreurs fréquentes**

| HTTP | Message | Cause |
|------|---------|-------|
| 400 | `Requête JSON invalide.` | JSON mal formé |
| 400 | `Note invalide.` | note absente, non numérique ou hors 1..5 |
| 400 | `La notation est réservée aux repas passés.` | date du jour ou future |
| 400 | `Aucune réservation trouvée pour cette date.` | rien à noter |
| 503 | `La notation n'est pas encore disponible.` | migration `MealRating` absente |

## Staff et menus

### GET `/admin-summary/`

Affiche le tableau mensuel pour le staff.

**Query params**

| Paramètre | Type | Défaut |
|----------|------|--------|
| `year` | int | année courante |
| `month` | int | mois courant |

**Permissions**

- nécessite `request.user.is_staff == True`
- sinon redirection vers `/calendar/` avec message d'erreur

**Données affichées**

- utilisateurs ayant réservé dans le mois ;
- un tableau par jour ouvré ;
- la note moyenne de chaque jour ;
- le détail choix + note par utilisateur.

### POST `/admin-summary/`

Enregistre les menus d'une semaine.

**Payload form-data**

| Champ | Type | Règle |
|------|------|-------|
| `week_start` | date | doit être un lundi |
| `monday_menu` | string | obligatoire |
| `tuesday_menu` | string | obligatoire |
| `wednesday_menu` | string | obligatoire |
| `thursday_menu` | string | obligatoire |
| `friday_menu` | string | obligatoire |
| `summary_year` | int | utilisé pour rediriger après sauvegarde |
| `summary_month` | int | utilisé pour rediriger après sauvegarde |

**Réponse**

- succès : redirection vers `/admin-summary/?year=...&month=...`
- erreur métier : `200` avec erreur `Veuillez choisir un lundi.`

## Suggestions

### POST `/suggestion-submit/`

Stocke une suggestion et tente un envoi d'e-mail.

**Payload form-data**

| Champ | Type | Règle |
|------|------|-------|
| `text` | string | max 500 caractères |

**Réponse**

- redirection vers `/dashboard/`
- message de succès si l'e-mail part ;
- message d'erreur si l'e-mail échoue ou si le formulaire est invalide.

## Exemples côté navigateur

### Réserver

```javascript
fetch("/save-lunch/", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "X-CSRFToken": getCookie("csrftoken")
  },
  body: JSON.stringify({
    day: 15,
    month: 7,
    year: 2026,
    lunch: "🥗 Salade César"
  })
});
```

### Noter

```javascript
fetch("/save-meal-rating/", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "X-CSRFToken": getCookie("csrftoken")
  },
  body: JSON.stringify({
    day: 10,
    month: 6,
    year: 2026,
    rating: 5
  })
});
```

## Voir aussi

- [Guide utilisateur](User-Guide.md)
- [Guide staff](Staff-Guide.md)
- [Guide du développeur](02-Developer-Guide.md)
