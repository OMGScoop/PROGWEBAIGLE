Séance 1 : Cadrage et Modélisation des Données (MCD / MLD)
Objectif : Poser les fondations de la base de données en traduisant les règles métier du sujet (rôles, équipes, convocations, cycle de vie des articles).

Tâches :

Analyser le cahier des charges et recenser les entités nécessaires.

Concevoir le diagramme de données (MCD / MLD) en respectant les contraintes strictes (ex. : une joueuse n'appartient qu'à une seule équipe, un utilisateur peut cumuler plusieurs rôles).

Organiser une validation croisée rapide avec les branches Front-end et Back-end pour s'assurer que le modèle de données convient à tout le monde.

Séance 2 : Infrastructure Supabase & Configuration de la BDD
Objectif : Mettre en place l'environnement de stockage et les structures relationnelles.

Tâches :

Créer et configurer le projet sur Supabase (instance PostgreSQL).

Traduire le MLD en scripts de création de tables (ou migrations) avec les clés étrangères, index et contraintes d'intégrité.

Centraliser les paramètres de connexion et documenter les variables d'environnement (.env) pour le reste de la promotion.

Séance 3 : Contrats d'API & Architecture n-tiers
Objectif : Définir la communication entre React (Front) et Symfony (Back).

Tâches :

Formaliser les spécifications des endpoints REST (routes, méthodes HTTP : GET, POST, PUT, DELETE, et structures des objets JSON échangés).

Documenter les flux de données pour que l'équipe Front-end sache exactement quoi appeler et ce que le Back-end doit renvoyer.

Valider la séparation des responsabilités entre les trois niveaux (Présentation, Métier/API, Données).

Séance 4 : Architecture de Sécurité & Matrice des Droits
Objectif : Verrouiller les accès conformément aux exigences de sécurité du sujet.

Tâches :

Rédiger la matrice des droits complète (Visiteur, Rédacteur, Éducateur, Joueuse, Administrateur).

Définir l'architecture d'authentification (gestion des tokens ou des sessions).

Spécifier et documenter les règles de contrôle d'accès côté serveur (dans Symfony) pour empêcher toute tentative de contournement par l'interface.

Séance 5 : Gestion des Médias & Script de Seeding (Jeu de données)
Objectif : Préparer le stockage des fichiers et alimenter l'application pour les tests et la démo.

Tâches :

Définir l'architecture de gestion des médias (stockage des images, limites de taille, formats autorisés et gestion des textes alternatifs).

Concevoir le script d'initialisation (seeding) pour injecter un jeu de données fictif propre et cohérent dans Supabase (comptes de test pour chaque rôle, équipes, articles, convocations).

Séance 6 : Audit d'Intégrité, Tests de Sécurité & Documentation
Objectif : Finaliser les livrables du dossier de conception et prouver la sécurité de l'application.

Tâches :

Effectuer des tests d'intrusion fonctionnels (tenter d'accéder aux données d'une équipe non autorisée pour valider que le serveur bloque bien la requête).

Finaliser la rédaction du dossier de conception (schémas, choix technologiques, description des couches, matrice des droits).

Rédiger le fichier README technique expliquant l'installation, le lancement et l'initialisation de Supabase pour le jury.
