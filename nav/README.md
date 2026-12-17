# Couche ERP : solution Dataverse

Ce dossier remplace les objets Dynamics NAV prévus par le sujet. La couche ERP du projet est réalisée dans **Dataverse**, au sein de l'environnement d'essai Dynamics 365 Sales créé le 5 décembre 2026. Le choix et ses raisons sont expliqués dans la section 7 du [cahier des charges](../docs/02-cahier-des-charges.md).

## Contenu

| Fichier | Description |
|---|---|
| `Gestiondesachats_1_0_0_0.zip` | Version 1.0.0.0 de la solution Dataverse « Gestion des achats » (export non géré) : les six premières tables, leurs colonnes, relations et listes de choix |
| `Gestiondesachats_1_0_1_0.zip` | Version 1.0.1.0 : ajoute la table Utilisateur applicatif, les règles métier, les validations de colonnes et les trois rôles de sécurité |
| `Gestiondesachats_1_0_2_0.zip` | Version 1.0.2.0 : ajoute l'application Canvas Power Apps |
| `Gestiondesachats_1_0_3_0.zip` | Version 1.0.3.0 : ajoute les flux Power Automate (approbation, notification, relance quotidienne, confirmation) |
| `Gestiondesachats_1_0_4_0.zip` | **Version 1.0.4.0 (version finale)** : les deux règles métier sont **activées** (elles étaient à l'état brouillon dans les versions précédentes) et l'application appelle le flux 4 pour envoyer l'e-mail de confirmation à la soumission |

La version à importer est `Gestiondesachats_1_0_4_0.zip`. Les versions précédentes sont conservées pour montrer l'évolution de la solution.

## Contenu de la solution

| Table | Rôle |
|---|---|
| Fournisseur | Fournisseurs auprès desquels l'entreprise commande |
| Article | Catalogue des articles avec prix unitaire estimé |
| Demande d'achat | En-tête d'une demande, numérotation automatique DA-0001 |
| Ligne de demande | Articles et quantités d'une demande, avec montant de ligne calculé par formule |
| Commande d'achat | Commande passée à partir d'une demande approuvée, numérotation automatique CA-0001 |
| Configuration | Paramètres (délai de relance, adresses de test) |
| Utilisateur applicatif | Associe l'adresse e-mail d'une personne à son rôle métier (Employé, Responsable, Acheteur, Administrateur), lu par l'application pour afficher les bons écrans |

Le détail des colonnes et des relations figure dans la [modélisation](../docs/03-modelisation.md). Les données de test sont décrites dans le [jeu de données](../docs/04-jeu-de-donnees-test.md). Les rôles de sécurité, les règles métier et les validations sont décrits dans le document [sécurité et règles métier](../docs/05-securite-et-regles-metier.md).

## Autres éléments de la solution

| Élément | Description |
|---|---|
| Règles métier | Motif obligatoire en cas de refus, demande vide interdite à la soumission (actives à partir de la version 1.0.4.0) |
| Application Canvas | Application Power Apps « Gestion des achats » (7 écrans), voir [`powerapps/`](../powerapps/README.md) |
| Flux Power Automate | 4 flux : approbation, notification de la décision, relance quotidienne, confirmation de soumission, voir [`powerautomate/`](../powerautomate/README.md) |
| Validations de colonnes | Quantité minimale 1, prix et montants minimaux 0 |
| Rôles de sécurité | Achats - Employé, Achats - Responsable, Achats - Acheteur |

## Correspondance avec les objets NAV du sujet

| Objet NAV | Équivalent réalisé |
|---|---|
| Table | Tables Dataverse |
| Page | Formulaires et vues Dataverse, application Power Apps |
| Codeunit | Règles métier et flux Power Automate |
| Report | Rapport Power BI |
| Séries de numéros | Colonnes à numérotation automatique |
| Permissions | Rôles de sécurité Dataverse |
| Web Service OData | API web Dataverse |

## Importer la solution

1. Ouvrir <https://make.powerapps.com> et choisir l'environnement cible.
2. Menu **Solutions**, puis **Importer la solution**.
3. Sélectionner `Gestiondesachats_1_0_4_0.zip`, puis suivre l'assistant.
4. Renseigner les connexions demandées : *Microsoft Dataverse*, *Approbations* et *Office 365 Outlook*.
5. Publier toutes les personnalisations.
6. Vérifier que les règles métier et les flux sont à l'état **Activé**.
7. Ajouter dans la table **Utilisateur applicatif** une ligne avec l'adresse e-mail de la personne qui utilisera l'application et son rôle.

Remarques :
- La valeur de départ des colonnes à numérotation automatique n'est pas incluse dans l'export. Après un import, les numéros recommencent selon la configuration de l'environnement cible.
- Les rôles de sécurité doivent ensuite être attribués aux utilisateurs de l'environnement cible.
- Les données de test ne sont pas dans l'export : elles se saisissent à partir du document de jeu de données.