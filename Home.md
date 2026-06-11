# Lunch Reservation Wiki

Bienvenue dans la documentation complète du projet **Lunch Reservation** — une application Django pour gérer les réservations de repas du midi en entreprise.

## 📚 Documentation complète

### Pour commencer
- **[Introduction](01-Introduction.md)** — Vue d'ensemble et objectifs du projet
- **[Getting Started](Getting-Started.md)** — Installation et lancement en local

### Pour les utilisateurs
- **[User Guide](User-Guide.md)** — Comment réserver un repas

### Pour le personnel (CSE)
- **[Staff Guide](Staff-Guide.md)** — Accès au récapitulatif et gestion
- **[Administration](05-Administration.md)** — Gestion complète du système

### Pour les développeurs
- **[Developer Guide](02-Developer-Guide.md)** — Architecture, modèles, conventions de code
- **[API Reference](03-API-Reference.md)** — Endpoints et formats JSON
- **[Configuration](Configuration.md)** — Variables d'environnement

### Pour le déploiement
- **[Deployment](04-Deployment-Complete.md)** — Déploiement en production
- **[Vercel Deployment](Vercel-Deployment.md)** — Guide spécifique Vercel
- **[Database](Database.md)** — PostgreSQL et sauvegardes

### Référence technique
- **[Architecture](Architecture.md)** — Diagrammes et flux
- **[Troubleshooting](Troubleshooting.md)** — Dépannage des erreurs courantes

## 🎯 Parcours par profil

| Profil | Objectif | Pages recommandées |
|--------|----------|-------------------|
| **Employé** | Réserver un repas | User Guide, Getting Started |
| **Responsable CSE** | Gérer les réservations | Staff Guide, Administration |
| **Développeur** | Comprendre le code | Developer Guide, API Reference, Architecture |
| **Administrateur système** | Déployer et maintenir | Deployment, Administration, Troubleshooting |

## ⚡ Démarrage rapide

### Installation locale
```bash
git clone <repo-url>
cd lunch-reservation
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py init_db
python manage.py runserver
```

Puis ouvrir : http://127.0.0.1:8000/

**Comptes de test :**
- Admin : `Z999999 / password`
- Créer un utilisateur : Page d'inscription

### Déployer en production
Voir [Deployment](04-Deployment-Complete.md) pour Vercel ou serveur Linux.

## 📋 Points importants

| Aspect | Détail |
|--------|--------|
| **Format identifiant** | 1 lettre + 6 chiffres (ex: `K589479`) |
| **Connexion** | Redirection vers `/dashboard/` |
| **Base locale** | SQLite (`db.sqlite3`) |
| **Base production** | PostgreSQL via `DATABASE_URL` |
| **Admin Django** | `/django-admin/` (superuser only) |
| **Admin CSE** | `/admin-summary/` (staff only) |
| **Calendrier** | Jours passés verrouillés automatiquement |

## 🏗️ Structure du projet

```
lunch-reservation/
├── django_project/                    # Configuration Django
├── reservations/                      # Application principale
│   ├── models.py                      # Modèles de données
│   ├── views.py                       # Logique métier
│   ├── urls.py                        # Routes
│   ├── forms.py                       # Formulaires
│   ├── templates/                     # Pages HTML
│   ├── static/                        # CSS, JS
│   ├── management/commands/init_db.py # Initialisation
│   └── tests/                         # Tests
├── wiki/                              # Documentation (vous êtes ici)
├── specs/                             # Spécifications des features
├── manage.py                          # Exécutable Django
├── requirements.txt                   # Dépendances Python
└── README.md                          # Readme principal
```

## 🔗 Liens utiles

- **Repository** : [GitHub](https://github.com/skekcoon/lunch-reservation)
- **Issues** : Signaler un bug ou demander une feature
- **Wiki** : Vous lisez cette documentation
- **Déploiement** : Vercel (gratuit), serveur Linux (optionnel)

## 📞 Support

- **Bug ou problème technique** : Voir [Troubleshooting](Troubleshooting.md)
- **Question sur l'usage** : Voir [User Guide](User-Guide.md)
- **Question d'administration** : Voir [Administration](05-Administration.md)
- **Problème de déploiement** : Voir [Deployment](04-Deployment-Complete.md)

## 📝 Pages legacy

Les pages suivantes conservent l'historique du projet :
- [Database.md](Database.md) — Documentation BD originale
- [Architecture.md](Architecture.md) — Diagrammes d'architecture
- [Configuration.md](Configuration.md) — Variables d'environnement détaillées
- [Getting-Started.md](Getting-Started.md) — Installation détaillée
