# Documentation du projet

Documentation de la solution *Gestion des demandes d'achat avec validation* (module ERP, IGL5), pour l'entreprise fictive **Atlas Mobilier SARL**.

## Documents

| Document | Contenu |
|---|---|
| [01-analyse-des-besoins.md](01-analyse-des-besoins.md) | Contexte, problèmes constatés, objectifs, acteurs, besoins fonctionnels (BF1 à BF14), règles de gestion (RG1 à RG8) |
| [02-cahier-des-charges.md](02-cahier-des-charges.md) | Périmètre, fonctionnalités par rôle, cycle de vie, modèle de données prévu, architecture, **choix de Dataverse à la place de NAV**, planning |
| [03-modelisation.md](03-modelisation.md) | Diagrammes : cas d'utilisation, processus, statuts, modèle de données ; matrice des rôles et des permissions |
| [04-jeu-de-donnees-test.md](04-jeu-de-donnees-test.md) | Jeu de données fictives : fournisseurs, articles, demandes couvrant les six statuts, commandes |
| [05-securite-et-regles-metier.md](05-securite-et-regles-metier.md) | Table Utilisateur applicatif, comptes de démonstration, rôles de sécurité Dataverse, règles métier et validations |
| [06-tests.md](06-tests.md) | Plan de tests (45 tests), résultats, preuves et conditions d'exécution |
| [07-guide-utilisateur.md](07-guide-utilisateur.md) | Guide d'utilisation de l'application pour l'Employé, le Responsable et l'Acheteur |

## Dossiers

| Dossier | Contenu |
|---|---|
| [`diagrammes/`](diagrammes/) | Diagrammes en images (`.png`) et en vectoriel (`.svg`) : cas d'utilisation, processus, statuts, modèle de données |
| [`captures/`](captures/) | Captures des tables Dataverse, des écrans de l'application et du test de l'API OData |
| [`captures/tests/`](captures/tests/) | Captures de preuve des tests |

## Ordre de lecture conseillé

1. L'analyse des besoins, pour comprendre le problème.
2. Le cahier des charges, pour la solution retenue et le choix technologique.
3. La modélisation et la sécurité, pour le détail technique.
4. Le jeu de données et les tests, pour vérifier le fonctionnement.
5. Le guide utilisateur, pour utiliser l'application.

Le [README principal](../README.md) donne la vue d'ensemble et la procédure d'installation.
