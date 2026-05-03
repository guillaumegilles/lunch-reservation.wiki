# Lunch Reservation Wiki

Bienvenue dans la documentation du projet **Lunch Reservation**.

Le dossier `wiki/` est organise pour correspondre a une structure de **GitHub Wiki** :

- `Home.md` sert de page d'accueil
- `_Sidebar.md` fournit la navigation laterale
- les autres fichiers Markdown correspondent a des pages thematiques

## Vue d'ensemble

Lunch Reservation est une application Django pour gerer les reservations de repas du midi :

- les utilisateurs se connectent avec un identifiant au format `1 lettre + 6 chiffres`
- apres connexion, ils arrivent sur le **dashboard**
- le calendrier permet de choisir un repas pour chaque jour ouvrable du mois
- les membres du staff (`is_staff=True`) accedent a un recapitulatif mensuel et peuvent definir les menus de la semaine

## Pages disponibles

- [Getting Started](Getting-Started.md)
- [Configuration](Configuration.md)
- [User Guide](User-Guide.md)
- [Staff Guide](Staff-Guide.md)
- [Architecture](Architecture.md)
- [Database](Database.md)
- [Deployment](Deployment.md)
- [Vercel Deployment](Vercel-Deployment.md)
- [Troubleshooting](Troubleshooting.md)

## Points importants du comportement actuel

- redirection apres connexion : `/dashboard/`
- commande d'initialisation : `python manage.py init_db`
- compte admin par defaut : `Z999999 / password`
- base locale par defaut : SQLite (`db.sqlite3`)
- base de production recommandee sur Vercel : Postgres via `DATABASE_URL`

## Parcours principal

1. Un visiteur arrive sur `/`.
2. Il cree un compte ou se connecte.
3. Il est redirige vers `/dashboard/`.
4. Depuis le dashboard, il ouvre son calendrier et choisit un repas.
5. La reservation est enregistree via `POST /save-lunch/`.
6. Le staff peut ouvrir `/admin-summary/` pour piloter les menus et voir les reservations du mois.

## Structure rapide du projet

```text
lunch-reservation/
|- django_project/              # configuration Django
|- reservations/               # application metier
|  |- templates/               # pages HTML
|  |- management/commands/     # commandes Django
|  `- tests/                   # tests applicatifs
|- wiki/                       # documentation style GitHub Wiki
|- vercel.json                 # build Vercel
`- requirements.txt            # dependances Python
```

## Lecture recommande

- Pour lancer le projet localement : [Getting Started](Getting-Started.md)
- Pour comprendre les variables d'environnement : [Configuration](Configuration.md)
- Pour le deploiement cloud : [Vercel Deployment](Vercel-Deployment.md)
- Pour l'administration quotidienne : [Staff Guide](Staff-Guide.md)
