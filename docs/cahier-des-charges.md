# Cahier des charges – CyberGames, Mission 1

5 novembre 2026

## Contexte et objectif

La Mission 1 livre une application web de gestion de tournois e-sport pour CyberGames Arras, hébergée en local.

Fondée en 1998 à Arras, CyberGames propose des sessions de jeu en réseau et organise des tournois e-sport. L'application permet aux administrateurs de gérer les comptes et les tournois, et aux utilisateurs de créer un compte et de s'inscrire aux tournois.

## Périmètre

Ce document décrit uniquement ce qui a été réalisé pour la Mission 1, qui ne couvre qu'une partie du projet global de CyberGames.

| Inclus | Hors périmètre de la Mission 1 |
| --- | --- |
| Création de compte, connexion et déconnexion | Réservation de postes |
| Consultation des tournois à venir, en cours et passés | Équipes, rencontres, résultats et classements |
| Inscription à un tournoi | Newsletter, photo de profil et récupération de compte |
| Administration des utilisateurs et des tournois | API REST, PostgreSQL et applications mobile ou poste client |
| Hébergement local | Déploiement sur serveur, HTTPS et supervision |

## Acteurs et droits

L'application distingue trois profils, et les droits sont vérifiés côté serveur à chaque requête.

| Profil | Valeur de `permission` | Droits |
| --- | --- | --- |
| Visiteur | Aucune (non connecté) | Consulter les tournois, créer un compte, se connecter |
| Utilisateur | 1 | Droits du visiteur, s'inscrire à un tournoi, consulter son tableau de bord, se déconnecter |
| Administrateur | 2 | Droits de l'utilisateur, gérer les utilisateurs et les tournois |

Un administrateur ne peut ni modifier ni supprimer le compte d'un autre administrateur. Il ne peut pas non plus supprimer son propre compte ni retirer ses propres droits.

## Besoins fonctionnels réalisés

Les dix fonctions ci-dessous couvrent les besoins demandés par la Mission 1 et sont présentes dans l'application.

| Réf. | Fonction | Profil | Réalisation |
| --- | --- | --- | --- |
| F1 | Créer un compte | Visiteur | Formulaire avec nom d'utilisateur, email et mot de passe confirmé |
| F2 | Se connecter et se déconnecter | Tous | Connexion par email et mot de passe, déconnexion depuis le menu |
| F3 | Consulter les tournois | Tous | Accueil en trois listes : à venir, en cours et passés |
| F4 | S'inscrire à un tournoi | Utilisateur | Bouton sur l'accueil, avec confirmation des conditions si le tournoi en a |
| F5 | Voir sa participation | Utilisateur | Mention sur chaque tournoi de l'accueil |
| F6 | Consulter son compte | Utilisateur | Tableau de bord avec identifiant, nom, email et rôle |
| F7 | Consulter les utilisateurs | Administrateur | Liste dans l'espace d'administration |
| F8 | Créer, modifier et supprimer un compte | Administrateur | Formulaires et actions dans l'espace d'administration |
| F9 | Créer, modifier et supprimer un tournoi | Administrateur | Nom, jeu, description, règles, dates, capacité et période d'inscription |
| F10 | Changer le statut d'un tournoi | Administrateur | Liste de statuts dans le formulaire de modification |

## Règles de gestion

La Mission 1 ne fixe pas ces valeurs : ce sont des choix de réalisation, tous contrôlés côté serveur.

| Sujet | Règle |
| --- | --- |
| Compte | Nom d'utilisateur de 3 à 50 caractères, unique. Email valide et unique. Mot de passe d'au moins 8 caractères. |
| Tournoi | Nom et jeu obligatoires, 100 caractères maximum. Capacité de 1 à 64 participants. |
| Dates | L'ouverture des inscriptions précède leur clôture, qui ne dépasse pas le début du tournoi. |
| Inscription | Possible pendant la période prévue, avant le début du tournoi, s'il reste une place et s'il n'est ni terminé ni annulé. |
| Conditions | Si le tournoi a des règles, le participant doit confirmer qu'il les respecte. |
| Unicité | Un utilisateur ne peut s'inscrire qu'une fois au même tournoi. |
| Modification | La capacité ne peut pas passer sous le nombre de participants déjà inscrits. |
| Suppression | Supprimer un compte ou un tournoi supprime aussi les inscriptions associées. |

Un tournoi a l'un de ces trois statuts :

| Statut | Affichage sur l'accueil |
| --- | --- |
| `a_venir` | « Prochains tournois » avant la date de début, puis « Tournois en cours » |
| `termine` | « Tournois passés » |
| `annule` | Non affiché |

Il n'existe pas de date de fin : un tournoi reste « en cours » jusqu'à ce qu'un administrateur le marque comme terminé.

## Données

La base MySQL `cybergames` contient trois tables, détaillées dans le schéma de la base du dépôt.

| Table | Rôle | Informations principales |
| --- | --- | --- |
| `users` | Comptes | Nom d'utilisateur, email, mot de passe haché, permission, date de création |
| `tournois` | Tournois | Nom, jeu, description, règles, date de début, capacité, période d'inscription, statut, créateur |
| `tournois_participants` | Inscriptions | Tournoi, utilisateur, date d'inscription |

Un utilisateur peut s'inscrire à plusieurs tournois et un tournoi reçoit plusieurs utilisateurs, d'où la table `tournois_participants`. Si le compte créateur d'un tournoi est supprimé, le tournoi est conservé sans créateur.

## Contraintes techniques et sécurité

L'application fonctionne en local avec PHP 8.3, MySQL et Apache via UniServer, sans framework.

| Élément | Choix |
| --- | --- |
| Interface | HTML et CSS, JavaScript pour les onglets et les confirmations de l'administration (autorisé par les enseignants) |
| Traitements | PHP avec PDO |
| Données | MySQL, encodage `utf8mb4` |
| Versions | Git et GitHub, avec une branche dédiée pour les corrections |

Les mesures de sécurité suivantes sont en place :

| Risque | Mesure |
| --- | --- |
| Vol de mots de passe | Stockage haché avec `password_hash` |
| Accès non autorisé | Rôle relu en base et vérifié côté serveur |
| Injection SQL | Requêtes préparées pour les données reçues |
| XSS | Échappement des données affichées avec `htmlspecialchars` |
| Requêtes forgées (CSRF) | Jeton vérifié sur les formulaires, déconnexion en POST |
| Vol ou fixation de session | Identifiant renouvelé à la connexion, mode strict, cookie `HttpOnly` et `SameSite=Lax` |
| Essais répétés de mots de passe | Blocage de 15 minutes après 5 échecs pour une même adresse IP et un même email |
| Fichiers exposés | Règles `.htaccess` sur les fichiers internes |
| Identifiants publiés | `config.PHP` exclu du dépôt |
| Erreurs techniques visibles | Messages clairs pour l'utilisateur, détail écrit dans le journal d'erreurs |

## Livrables et limites connues

Les livrables techniques sont disponibles dans le [dépôt GitHub du projet](https://github.com/ThSkorupski/cybergames).

| Livrable | Emplacement |
| --- | --- |
| Code source | Racine du dépôt, `actions/`, `includes/`, `assets/` |
| Extraction de la base | `database/cybergames-db_2026-10-15.sql` |
| Schéma de la base | `docs/schema-bdd.drawio`, `docs/schema-bdd.png`, `README.md` |
| Schéma du site | `docs/schema-site.drawio`, `docs/schema-site.png`, `README.md` |
| Cahier des charges | `docs/cahier-des-charges.md` |
| Installation et documentation | `README.md` |

Ces limites sont connues et restent ouvertes :

- **Fin de tournoi :** elle dépend d'une action de l'administrateur, faute de date de fin en base.
- **Suppression de compte :** elle efface aussi l'historique des inscriptions, sans archivage ni anonymisation.
- **Tests :** ils ne sont pas intégrés au dépôt sous forme automatisée.
- **Déploiement :** les noms de fichiers en `.PHP` devront être harmonisés avant un passage sur un serveur Linux.
