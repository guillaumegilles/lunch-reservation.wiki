# Guide complet de déploiement

**Retour :** [Accueil](Home.md)

## Environnements supportés

L'application peut être déployée sur :
1. **Développement local** — SQLite, Django runserver
2. **Staging** — PostgreSQL, serveur de test
3. **Production** — PostgreSQL, Vercel, ou autre PaaS

## Checklist de déploiement

Avant tout déploiement, vérifier :

- [ ] Toutes les migrations appliquées (`python manage.py migrate`)
- [ ] Les tests passent (`python manage.py test`)
- [ ] Variables d'environnement configurées
- [ ] Base de données créée et initialisée
- [ ] Utilisateur admin créé (`python manage.py init_db`)
- [ ] Collecte des fichiers statiques (`python manage.py collectstatic`)
- [ ] HTTPS forcé en production (`SECURE_SSL_REDIRECT=True`)
- [ ] DEBUG désactivé (`DEBUG=False`)

## Préparation de la production

### 1. Variables d'environnement

Créer un fichier `.env.production` à la racine :

```bash
# Base de données
DATABASE_URL=postgresql://user:password@host:5432/lunch_db

# Django
SECRET_KEY=votre_clé_secrète_très_longue_et_aléatoire
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1,example.com,www.example.com

# Sécurité
SECURE_SSL_REDIRECT=True
SESSION_COOKIE_SECURE=True
CSRF_COOKIE_SECURE=True
SESSION_COOKIE_HTTPONLY=True

# Email (optionnel)
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=votre_email@gmail.com
EMAIL_HOST_PASSWORD=mot_de_passe_app
```

**Générer une SECRET_KEY sécurisée :**
```bash
python3 -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

### 2. Collecte des fichiers statiques

```bash
python manage.py collectstatic --no-input
```

### 3. Vérification finale

```bash
python manage.py check --deploy
python manage.py test
python manage.py showmigrations
```

## Déploiement sur Vercel

Vercel offre déploiement gratuit avec PostgreSQL.

**Étapes :**

1. Créer compte Vercel : https://vercel.com
2. Connecter le repo GitHub
3. Ajouter variables d'environnement dans Vercel Dashboard
4. Vercel crée automatiquement PostgreSQL et fournit `DATABASE_URL`
5. Push sur main pour déployer

## Déploiement avec Gunicorn + Nginx

```bash
pip install gunicorn
gunicorn django_project.wsgi:application --bind 0.0.0.0:8000 --workers 4
```

## Base de données PostgreSQL

**Sauvegarder :**
```bash
pg_dump lunch_db > backup_$(date +%Y%m%d).sql
```

**Restaurer :**
```bash
psql lunch_db < backup_20260611.sql
```

## Monitoring

- Consulter les logs : `vercel logs app-name` (Vercel)
- Configurer Sentry pour les erreurs
- Surveiller CPU/RAM et espace disque
- Vérifier les requêtes lentes à la BD

## Rollback

**Sur Vercel :** Promouvoir le déploiement précédent depuis le Dashboard

**Sur serveur Linux :**
```bash
git checkout HEAD~1
python manage.py migrate
sudo systemctl restart gunicorn nginx
```

## Troubleshooting courant

| Problème | Solution |
|----------|----------|
| "No module named django" | Installer les dépendances : `pip install -r requirements.txt` |
| "Allowed host not valid" | Ajouter le domaine à `ALLOWED_HOSTS` |
| "Static files not served" | Collecter : `python manage.py collectstatic --no-input` |
| "Database not accessible" | Vérifier `DATABASE_URL` et permissions PostgreSQL |

Voir [Troubleshooting](Troubleshooting.md) pour plus de détails.

**Retour :** [Accueil](Home.md)
