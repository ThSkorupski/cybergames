# Cahier des charges – CyberGames, Mission 2

12 novembre 2026

## Contexte et objectif

La Mission 2 livre une application web de gestion du cybercafé de CyberGames Arras, développée avec un framework web et hébergée en local.

Fondée en 1998 à Arras, CyberGames propose des sessions de jeu en réseau et organise des tournois e-sport. L'application permet au personnel du cybercafé de gérer les comptes clients et le parc de machines, de définir des forfaits de jeu et d'attribuer des vouchers aux clients.

## Périmètre

Ce document décrit ce qui est prévu pour la Mission 2, qui ne couvre qu'une partie du projet global de CyberGames. La Mission 1 (gestion des tournois e-sport) est une application distincte : les deux applications ne partagent ni base ni comptes.

| Inclus | Hors périmètre de la Mission 2 |
| --- | --- |
| Connexion et déconnexion du personnel | Espace client en ligne (les clients ne se connectent pas) |
| Gestion des comptes clients | Ouverture de sessions sur les postes et décompte automatique du temps |
| Gestion des machines, de leur type et de leur disponibilité | Réservation de postes à l'avance |
| Gestion des forfaits de jeu | Paiement en ligne, caisse et facturation |
| Attribution de vouchers aux clients et suivi de leur temps restant | Gestion des comptes du personnel depuis l'interface |
| Hébergement local | Déploiement sur serveur, HTTPS et supervision |

## Acteurs et droits

L'application ne compte qu'un seul profil connecté, le personnel du cybercafé. Les droits sont vérifiés côté serveur à chaque requête.

| Profil | Droits |
| --- | --- |
| Visiteur | Accéder à la page de connexion uniquement |
| Personnel | Gérer les clients, les machines, les forfaits et les vouchers, se déconnecter |
| Client | Aucun accès : il existe seulement comme donnée gérée par le personnel |

Les comptes du personnel sont créés par un *seeder* (script d'initialisation de la base), documenté dans le `README.md`.

## Besoins fonctionnels

Les dix fonctions ci-dessous couvrent les besoins demandés par la Mission 2.

| Réf. | Fonction | Profil | Réalisation prévue |
| --- | --- | --- | --- |
| F1 | Se connecter et se déconnecter | Personnel | Connexion par email et mot de passe, déconnexion depuis le menu |
| F2 | Consulter les clients | Personnel | Liste avec recherche par nom ou email |
| F3 | Créer, modifier et supprimer un compte client | Personnel | Nom, prénom, email et téléphone |
| F4 | Consulter les machines | Personnel | Liste avec filtre par type et par disponibilité |
| F5 | Créer, modifier et supprimer une machine | Personnel | Nom du poste, type, machine dédiée aux jeux ou non, description |
| F6 | Changer la disponibilité d'une machine | Personnel | Liste de statuts dans le formulaire de modification |
| F7 | Créer, modifier et supprimer un forfait | Personnel | Nom, durée d'accès, prix indicatif, machines accessibles, forfait actif ou non |
| F8 | Attribuer un ou des vouchers à un client | Personnel | Choix du client, du forfait et du nombre de vouchers, avec un code unique par voucher |
| F9 | Consulter et gérer les vouchers d'un client | Personnel | Fiche client avec ses vouchers, leur temps restant et leur statut, annulation possible |
| F10 | Ajuster le temps restant d'un voucher | Personnel | Saisie des minutes utilisées par le client |

## Règles de gestion

Le sujet de la Mission 2 ne fixe pas ces valeurs : ce sont des choix de réalisation, tous contrôlés côté serveur.

| Sujet | Règle |
| --- | --- |
| Client | Nom et prénom obligatoires, 50 caractères maximum. Email valide et unique. Téléphone facultatif. |
| Machine | Nom du poste obligatoire et unique, 50 caractères maximum. Type choisi dans une liste. |
| Forfait | Nom obligatoire et unique, 100 caractères maximum. Durée de 15 à 1 440 minutes. Au moins une machine accessible. |
| Attribution | Seul un forfait actif peut être attribué. De 1 à 10 vouchers par attribution. |
| Code | Chaque voucher reçoit un code unique généré par l'application. |
| Temps | À l'attribution, le voucher reçoit la durée du forfait. Modifier le forfait ensuite ne change pas les vouchers déjà attribués. |
| Ajustement | Le temps retiré ne peut pas dépasser le temps restant. À 0 minute, le voucher passe au statut « épuisé ». |
| Validité | Un voucher est valable 6 mois après son attribution, puis passe au statut « expiré ». |
| Suppression d'un forfait | Impossible si des vouchers y sont liés : le forfait est alors désactivé. |
| Suppression d'un client | Impossible tant qu'il a un voucher actif. Sinon, ses vouchers sont supprimés avec lui. |
| Suppression d'une machine | Elle est retirée des forfaits qui la proposaient. |

Une machine a l'un de ces quatre statuts :

| Statut | Signification |
| --- | --- |
| `disponible` | Libre, utilisable par un client |
| `occupee` | En cours d'utilisation |
| `maintenance` | Temporairement indisponible |
| `hors_service` | Retirée du service |

Un voucher a l'un de ces quatre statuts :

| Statut | Signification |
| --- | --- |
| `actif` | Utilisable, avec du temps restant |
| `epuise` | Plus de temps restant |
| `expire` | Date de validité dépassée |
| `annule` | Annulé par le personnel |

## Données

La base MySQL `cybergames_cafe` contient six tables, créées par les migrations du framework et détaillées dans le schéma de la base du dépôt.

| Table | Rôle | Informations principales |
| --- | --- | --- |
| `users` | Comptes du personnel | Nom, email, mot de passe haché, date de création |
| `clients` | Clients du cybercafé | Nom, prénom, email, téléphone, date de création |
| `machines` | Parc de machines | Nom du poste, type, dédiée aux jeux, statut, description |
| `forfaits` | Catalogue des forfaits | Nom, durée en minutes, prix indicatif, actif |
| `forfait_machine` | Machines accessibles par forfait | Forfait, machine |
| `vouchers` | Forfaits attribués | Code, client, forfait, minutes restantes, statut, date d'attribution, date d'expiration, membre du personnel qui l'a attribué |

Un forfait donne accès à plusieurs machines et une machine peut faire partie de plusieurs forfaits, d'où la table `forfait_machine`. Un client peut recevoir plusieurs vouchers, et chaque voucher provient d'un seul forfait. Si le compte du membre du personnel qui a attribué un voucher est supprimé, le voucher est conservé sans auteur.

## Contraintes techniques et sécurité

L'application fonctionne en local avec PHP 8.3, MySQL et Apache via UniServer, avec le framework Laravel.

| Élément | Choix |
| --- | --- |
| Framework | Laravel, architecture MVC |
| Interface | Vues Blade, HTML et CSS, JavaScript limité aux confirmations de suppression |
| Traitements | Contrôleurs Laravel, validation par *Form Requests* |
| Données | MySQL, encodage `utf8mb4`, accès par l'ORM Eloquent |
| Base | Migrations et *seeders* pour recréer la base, extraction SQL fournie |
| Hébergement | Racine web d'Apache pointée sur le dossier `public/` |
| Tests | Tests fonctionnels automatisés des règles de gestion (PHPUnit) |
| Versions | Git et GitHub, avec une branche par fonctionnalité ou correction |

Les mesures de sécurité suivantes sont prévues :

| Risque | Mesure |
| --- | --- |
| Vol de mots de passe | Stockage haché par le système d'authentification de Laravel |
| Accès non autorisé | Middleware d'authentification sur toutes les routes sauf la connexion |
| Injection SQL | Requêtes passées par Eloquent et le *query builder*, avec paramètres liés |
| XSS | Échappement automatique des vues Blade (`{{ }}`) |
| Requêtes forgées (CSRF) | Jeton `@csrf` vérifié par le middleware sur tous les formulaires, déconnexion en POST |
| Vol ou fixation de session | Session régénérée à la connexion, cookie `HttpOnly` et `SameSite=Lax` |
| Essais répétés de mots de passe | Limitation à 5 essais par minute pour une même adresse IP et un même email |
| Fichiers exposés | Seul le dossier `public/` est servi par Apache |
| Identifiants publiés | Fichier `.env` exclu du dépôt, `.env.example` fourni |
| Erreurs techniques visibles | `APP_DEBUG=false`, messages clairs pour l'utilisateur, détail écrit dans le journal de Laravel |

## Livrables et limites connues

Les livrables techniques seront disponibles dans le dépôt GitHub de la Mission 2 (lien à ajouter).

| Livrable | Emplacement |
| --- | --- |
| Code source | Racine du dépôt, structure Laravel (`app/`, `routes/`, `resources/`, `database/`) |
| Migrations et *seeders* | `database/migrations/`, `database/seeders/` |
| Extraction de la base | `database/cybergames-cafe-db_AAAA-MM-JJ.sql` |
| Schéma de la base | `docs/schema-bdd.drawio`, `docs/schema-bdd.png`, `README.md` |
| Schéma du site | `docs/schema-site.drawio`, `docs/schema-site.png`, `README.md` |
| Tests | `tests/Feature/` |
| Cahier des charges | `docs/cahier-des-charges.md` |
| Installation et documentation | `README.md` |

Ces limites sont connues dès la conception :

- **Temps de jeu :** le temps restant est mis à jour à la main par le personnel, faute de logiciel sur les postes.
- **Disponibilité :** le statut d'une machine est changé à la main, il ne reflète pas l'état réel du poste.
- **Comptes du personnel :** ils se créent par *seeder*, sans écran d'administration.
- **Lien avec la Mission 1 :** les clients du cybercafé et les joueurs des tournois restent dans deux bases séparées.
