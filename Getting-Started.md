# Getting Started

Retour : [Home](Home.md)

## Prerequis

- Python 3.11+
- `pip`
- `git`

Verification rapide :

```bash
python3 --version
pip3 --version
git --version
```

## Recuperer le projet

```bash
git clone <repo-url>
cd lunch-reservation
```

## Creer un environnement virtuel

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Initialiser la base locale

Par defaut, l'application utilise SQLite si `DATABASE_URL` n'est pas defini.

```bash
python manage.py migrate
python manage.py init_db
```

La commande `init_db` :

- cree le compte admin par defaut `Z999999 / password`
- garantit la presence des options de repas initiales

## Lancer le serveur de developpement

```bash
python manage.py runserver
```

Application disponible sur :

- `http://127.0.0.1:8000/`

## Lancer les tests

```bash
python manage.py test
```

## Premier parcours de verification

1. Ouvrir la page d'accueil.
2. Se connecter avec `Z999999 / password` ou creer un nouvel utilisateur.
3. Verifier la redirection vers le dashboard.
4. Ouvrir le calendrier et enregistrer un repas sur une date future.

## Identifiants et mot de passe

- identifiant utilisateur : `1 lettre + 6 chiffres`
- exemple valide : `K589479`
- les mots de passe passent par les validateurs Django par defaut

## Fichiers utiles pour commencer

- `django_project/settings.py`
- `reservations/views.py`
- `reservations/forms.py`
- `reservations/models.py`
- `reservations/tests/test_views.py`

Suite recommandee : [Configuration](Configuration.md)
