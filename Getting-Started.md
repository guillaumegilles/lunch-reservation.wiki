# Getting Started

**Retour :** [Accueil](Home.md)

Cette page décrit la mise en route locale la plus simple.

## Pré-requis

- Python 3.11 ou plus ;
- `pip` ;
- `git`.

## Installation

```bash
git clone https://github.com/skekcoon/lunch-reservation
cd lunch-reservation
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Initialiser la base

```bash
python manage.py migrate
python manage.py init_db
```

Effets de `init_db` :

- crée le compte `Z999999 / password` s'il n'existe pas ;
- crée ou met à jour les options de repas initiales ;
- garantit l'idempotence de ces données.

## Lancer l'application

```bash
python manage.py runserver
```

Ouvrir ensuite :

- application : `http://127.0.0.1:8000/`
- admin Django : `http://127.0.0.1:8000/django-admin/`

## Parcours de vérification rapide

### 1. Connexion admin

Utiliser :

- identifiant : `Z999999`
- mot de passe : `password`

### 2. Création d'un compte employé

Depuis l'application :

1. ouvrir `/register/` ;
2. saisir un identifiant au format `K123456` ;
3. saisir le numéro de badge ;
4. définir un mot de passe robuste ;
5. se connecter via `/login/`.

### 3. Première réservation

1. ouvrir `/calendar/` ;
2. naviguer si besoin vers un mois futur ;
3. cliquer sur un jour ouvré disponible ;
4. choisir une option ;
5. enregistrer.

## Contrôles utiles

```bash
python manage.py check
python manage.py test
```

## Données optionnelles

Pour remplir les menus de juin 2026 :

```bash
python manage.py seed_june_menus
```

Pour écraser des menus déjà présents :

```bash
python manage.py seed_june_menus --force
```

## Où trouver quoi ?

- usage métier : [Guide utilisateur](User-Guide.md)
- fonctionnement staff : [Guide staff](Staff-Guide.md)
- détails techniques : [Guide du développeur](02-Developer-Guide.md)
- configuration : [Configuration](Configuration.md)

## Problèmes fréquents

- `No module named django` : l'environnement virtuel n'est pas activé ou les dépendances ne sont pas installées ;
- notation absente : appliquer `python manage.py migrate` ;
- aucune option de repas : relancer `python manage.py init_db`.
