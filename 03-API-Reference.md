# API Reference

**Retour :** [Accueil](Home.md)

## Vue d'ensemble

L'application Lunch Reservation expose une **API JSON** pour les opérations de réservation. Tous les endpoints AJAX utilisent :
- Format **JSON** pour les requêtes et réponses
- **CSRF Token** obligatoire dans les headers
- Authentification par **session Django**

## Authentification

L'authentification se fait via sessions Django. Après une connexion réussie, un cookie de session est émis et automatiquement envoyé par le navigateur.

### Endpoints d'authentification

#### POST /login/
Connecte un utilisateur

**Paramètres (form-data) :**
```
identifier: string (1 lettre + 6 chiffres)
password:   string
```

**Réponse (HTML 200 / redirect) :**
Redirection automatique vers `/dashboard/` en cas de succès.

**Exemple curl :**
```bash
curl -X POST http://127.0.0.1:8000/login/ \
  -d "identifier=K123456&password=mypass" \
  -c cookies.txt
```

#### POST /logout/
Déconnecte l'utilisateur

**Réponse :**
Redirection vers `/`

#### POST /register/
Crée un nouvel utilisateur

**Paramètres (form-data) :**
```
identifier:        string (1 lettre + 6 chiffres)
badge_number:      string
last_name:         string
first_name:        string
password:          string
confirm_password:  string
```

**Réponse :**
- `HTTP 200` — Succès, redirection vers `/dashboard/`
- `HTTP 400` — Erreur de validation

## Endpoints de réservation

### POST /save-lunch/
Enregistre une réservation de repas

**Headers requis :**
```
X-CSRFToken: [csrf_token]
Content-Type: application/json
```

**Payload JSON :**
```json
{
  "date": "2026-06-15",
  "choice": "Végétarien"
}
```

**Réponse (JSON 200) — Succès :**
```json
{
  "success": true,
  "message": "Repas enregistré avec succès"
}
```

**Réponse (JSON 400) — Erreur :**
```json
{
  "error": "Cannot save past dates",
  "field": "lunch_date"
}
```

ou

```json
{
  "error": "Invalid date format",
  "field": "date"
}
```

**Codes d'erreur :**
| Code | Message | Raison |
|------|---------|--------|
| 400 | `Cannot save past dates` | Tentative de réservation pour une date passée |
| 400 | `Invalid date format` | Format de date incorrect (doit être YYYY-MM-DD) |
| 400 | `Missing required field` | Champ manquant dans la requête |
| 403 | Non authentifié | Pas de session active |

**Exemple curl :**
```bash
CSRF_TOKEN=$(curl -s http://127.0.0.1:8000/calendar/ | grep csrfmiddlewaretoken | awk '{print $NF}' | cut -d'"' -f2)

curl -X POST http://127.0.0.1:8000/save-lunch/ \
  -H "X-CSRFToken: $CSRF_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"date":"2026-06-15","choice":"Végétarien"}' \
  -b cookies.txt
```

**Exemple JavaScript :**
```javascript
function saveLunch(date, choice) {
  const csrfToken = document.querySelector("[name=csrfmiddlewaretoken]").value;
  
  fetch("/save-lunch/", {
    method: "POST",
    headers: {
      "X-CSRFToken": csrfToken,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      date: date,
      choice: choice
    })
  })
  .then(response => response.json())
  .then(data => {
    if (data.success) {
      console.log("Succès :", data.message);
    } else {
      console.error("Erreur :", data.error);
    }
  });
}
```

## Endpoints du calendrier

### GET /calendar/
Affiche le calendrier mensuel interactif

**Paramètres query (optionnels) :**
```
year:  int (défaut: année actuelle)
month: int 1-12 (défaut: mois actuel)
```

**Réponse :**
- HTML du calendrier

**Exemple :**
```
GET /calendar/?year=2026&month=6
```

### GET /admin-summary/
Récapitulatif des réservations pour le staff

**Paramètres query (optionnels) :**
```
year:  int
month: int
```

**Réponse :**
- HTML du tableau récapitulatif (staff only)

**Permissions :**
- Nécessite `is_staff=True`

## Endpoints de gestion des menus

### GET /weekly-menu/
Affiche et permet l'édition du menu hebdomadaire

**Paramètres query :**
```
week_start: date (YYYY-MM-DD, optional)
```

**Réponse :**
- HTML du formulaire

### POST /weekly-menu/
Enregistre les menus pour une semaine

**Paramètres (form-data) :**
```
week_start:      YYYY-MM-DD
monday_menu:     string
tuesday_menu:    string
wednesday_menu:  string
thursday_menu:   string
friday_menu:     string
```

**Réponse :**
- Redirection vers `/weekly-menu/` avec message de succès

**Permissions :**
- Nécessite `is_staff=True`

## Endpoints de suggestions

### GET /suggest/
Affiche le formulaire de suggestion

**Réponse :**
- HTML du formulaire

### POST /suggest/
Enregistre une suggestion

**Paramètres (form-data) :**
```
text: string (max 500 caractères)
```

**Réponse :**
- Redirection avec message de succès

### GET /suggestions/
Liste de toutes les suggestions (staff only)

**Réponse :**
- HTML de la liste

**Permissions :**
- Nécessite `is_staff=True`

## Endpoints de notation

### GET /meal-ratings/
Affiche les repas disponibles pour notation

**Réponse :**
- HTML de la liste des repas

### POST /meal-ratings/
Enregistre une note pour un repas

**Paramètres (form-data ou JSON) :**
```json
{
  "lunch_id": int,
  "rating": int (1-5)
}
```

**Réponse (JSON 200) — Succès :**
```json
{
  "success": true,
  "message": "Rating saved successfully"
}
```

## Endpoints d'administration

### GET /admin-summary/
Tableau de bord staff avec :
- Récapitulatif des réservations par jour
- Options disponibles
- Gestion du menu hebdomadaire

**Permissions :**
- Nécessite `is_staff=True`

### GET /django-admin/
Interface d'administration Django complète

**Permissions :**
- Nécessite `is_staff=True`

## Bonnes pratiques

### Inclure le CSRF Token

Tous les POST/PUT/DELETE doivent inclure le token CSRF. Dans les templates :
```html
<form method="POST">
  {% csrf_token %}
  <!-- formulaire -->
</form>
```

Dans les requêtes AJAX :
```javascript
const csrfToken = document.querySelector("[name=csrfmiddlewaretoken]").value;
fetch(url, {
  method: "POST",
  headers: {
    "X-CSRFToken": csrfToken,
    "Content-Type": "application/json"
  },
  body: JSON.stringify(data)
});
```

### Format des dates
Toujours utiliser le format **ISO 8601** : `YYYY-MM-DD`
- ✅ `2026-06-15`
- ❌ `15/06/2026`
- ❌ `06-15-2026`

### Gestion des erreurs
Toujours vérifier le code HTTP et le contenu JSON :
```javascript
fetch(url, {...})
  .then(response => {
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }
    return response.json();
  })
  .then(data => {
    if (data.error) {
      console.error("Erreur métier:", data.error);
    }
  })
  .catch(error => console.error("Erreur réseau:", error));
```

### Réseaux d'entreprise
Si l'application est derrière un proxy/firewall :
- Configurer `SECURE_PROXY_HEADER` dans `settings.py`
- Vérifier l'en-tête `X-Forwarded-For`

## Limitations et rate limiting

- **Aucun rate limiting** configuré par défaut (à envisager en production)
- **Sessions** : Expiration après inactivité (configurable dans `settings.py`)
- **Uploads** : Pas d'uploads de fichiers supportés

## Prochaines étapes

- [Configuration](Configuration.md) — Variables d'environnement
- [Developer Guide](02-Developer-Guide.md) — Architecture interne
