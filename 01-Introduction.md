# Introduction à Lunch Reservation

**Retour :** [Accueil](Home.md)

## Qu'est-ce que Lunch Reservation ?

**Lunch Reservation** est une application web Django conçue pour gérer les réservations de repas du midi dans une entreprise. Elle permet aux employés de consulter le calendrier mensuel, de sélectionner leur repas pour chaque jour, et aux membres du personnel de visualiser l'ensemble des réservations.

## Objectifs principaux

1. **Simplifier les réservations** — Les employés peuvent réserver leur repas en quelques clics
2. **Optimiser la gestion** — Le personnel visualise les besoins quotidiens et peut ajuster les quantités
3. **Offrir du feedback** — Les utilisateurs peuvent noter les repas et suggérer des améliorations
4. **Faciliter l'accès** — Interface intuitive et responsive, compatible avec tous les appareils

## Public cible

### Pour les employés
- Consulter le calendrier mensuel
- Choisir un repas parmi les options disponibles
- Modifier leur réservation jusqu'au jour même
- Noter les repas et suggérer des améliorations

### Pour le personnel (CSE)
- Accéder au récapitulatif mensuel complet
- Définir le menu de la semaine
- Analyser les réservations pour optimiser les commandes
- Accéder à l'administration Django pour gérer les utilisateurs et les options de repas

## Architecture globale

L'application est construite sur :
- **Django** — Framework web Python
- **SQLite** — Base de données (développement local)
- **PostgreSQL** — Base de données recommandée en production (Vercel)
- **HTML/CSS/JavaScript** — Interface utilisateur responsive

## Navigation en une minute

1. **Je suis employé** → [Guide utilisateur](User-Guide.md)
2. **Je suis responsable CSE** → [Guide staff](Staff-Guide.md)
3. **Je veux déployer en production** → [Déploiement Vercel](Vercel-Deployment.md)
4. **Je dois comprendre l'architecture** → [Architecture](Architecture.md)
5. **Je rencontre un problème** → [Dépannage](Troubleshooting.md)

## Conventions importantes

### Format des identifiants utilisateur
- Format : **1 lettre + 6 chiffres**
- Exemples valides : `K589479`, `A123456`, `Z999999`
- Ces identifiants correspondent aux badges d'entreprise

### Rôles et permissions

| Rôle | Description | Permissions |
|------|-------------|-------------|
| Utilisateur standard | Employé régulier | Consulter et modifier son propre calendrier |
| Staff (`is_staff=True`) | Responsable CSE | Accéder au récapitulatif et à l'administration Django |
| Superuser (optionnel) | Administrateur système | Accès complet à l'interface d'administration Django |

### Jours ouvrables
- L'application gère **lundi à dimanche**
- Les jours passés sont automatiquement verrouillés (pas de modification possible)
- Les réservations se font 1 mois calendaire à l'avance

## Données personnelles

L'application stocke minimalement :
- Identifiant utilisateur (badge)
- Nom et prénom
- Historique des réservations
- Notes et suggestions optionnelles

Aucune donnée n'est partagée avec des tiers. Les données sont hébergées sur les serveurs de l'entreprise.

## Prochaines étapes

- **Installer et lancer l'app** : [Getting Started](Getting-Started.md)
- **Configurer l'environnement** : [Configuration](Configuration.md)
- **Déployer en production** : [Deployment](Deployment.md)
