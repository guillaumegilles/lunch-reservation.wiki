# Database

Retour : [Home](Home.md)

## Technologies supportees

- **SQLite** en local par defaut
- **Postgres** si `DATABASE_URL` est defini

Le passage de l'un a l'autre est gere dans `django_project/settings.py`.

## Tables principales

### `auth_user`

Modele Django integre pour les comptes utilisateurs.

Champs importants pour le projet :

- `username`
- `first_name`
- `last_name`
- `password`
- `is_staff`
- `is_superuser`

## `reservations_mealoption`

Options de repas affichables dans le select du calendrier.

| Champ | Type | Role |
| --- | --- | --- |
| `name` | `CharField(unique=True)` | nom visible |
| `is_active` | `BooleanField` | active ou masque l'option |
| `order` | `PositiveSmallIntegerField` | ordre d'affichage |

La commande `init_db` garantit au moins deux options supplementaires.

## `reservations_dailymenu`

Menu defini pour une date precise.

| Champ | Type | Role |
| --- | --- | --- |
| `date` | `DateField(unique=True)` | date du menu |
| `menu` | `CharField` | texte affiche dans le calendrier |

Utilite :

- si une ligne existe pour la date, elle remplace le menu par defaut du jour de semaine
- sinon, le calendrier tombe en secours sur `WEEKDAY_MENUS`

## `reservations_lunch`

Reservation de repas d'un utilisateur pour une date.

| Champ | Type | Role |
| --- | --- | --- |
| `user_id` | `ForeignKey(auth_user)` | utilisateur concerne |
| `lunch_date` | `DateField` | date de reservation |
| `lunch_choice` | `CharField(blank=True)` | repas choisi |

Contraintes :

- unicite sur `(user, lunch_date)`
- tri par utilisateur puis date

Creation / mise a jour :

```python
Lunch.objects.update_or_create(
    user=request.user,
    lunch_date=lunch_date,
    defaults={"lunch_choice": lunch},
)
```

## `reservations_suggestion`

Modele disponible :

| Champ | Type |
| --- | --- |
| `user_id` | `ForeignKey(auth_user)` |
| `text` | `TextField(max_length=500)` |
| `created_at` | `DateTimeField(auto_now_add=True)` |
| `is_read` | `BooleanField(default=False)` |

Important :

- le modele existe et est visible dans l'admin Django
- la vue `submit_suggestion` n'ecrit pas actuellement dans cette table
- les suggestions envoyees depuis le dashboard partent uniquement par email

## Regles fonctionnelles liees aux donnees

- une reservation passee n'est pas modifiable via l'API
- seuls les jours ouvres apparaissent dans le calendrier
- les menus hebdomadaires staff creent cinq `DailyMenu` du lundi au vendredi

## Migrations

Appliquer les migrations :

```bash
python manage.py migrate
```

Voir aussi : [Vercel Deployment](Vercel-Deployment.md)
