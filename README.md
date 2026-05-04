# BtsBlancApi

salutations Sofiane, voici mon API pour le bts blanc.

Authentification
Création de compte et connexion des utilisateurs
Génération d’un token JWT lors de la connexion, stocké dans le localStorage
Gestion des rôles : User (par défaut) et Admin
Possibilité de promouvoir un utilisateur en administrateur via l’endpoint /api/admin/promouvoir/{userId}

Inscriptions
Un utilisateur connecté peut s’inscrire ou se désinscrire d’un événement
Une seule inscription autorisée par utilisateur et par événement (contrainte en base de données et validation côté application)

Événements
Création d’événements réservée aux administrateurs
Chaque événement comprend : un titre, une description, une date, un lieu et un type (Salon professionnel, Conférence, Journées thématiques)
Consultation et suppression des événements disponibles

Endpoints principaux
Méthode	Route	Niveau d’accès
POST	/api/auth/register	Public
POST	/api/auth/login	Public
GET	/api/evenement	Authentifié
GET	/api/evenement/{id}	Authentifié
POST	/api/evenement	Administrateur
DELETE	/api/evenement/{id}	Administrateur
POST	/api/inscription/{evenementId}	Authentifié
DELETE	/api/inscription/{evenementId}	Authentifié
GET	/api/inscription/evenement/{evenementId}	Authentifié
POST	/api/admin/promouvoir/{userId}	Administrateur
POST	/api/admin/depromouvoir/{userId}	Administrateur
GET	/api/admin/users	Administrateur
