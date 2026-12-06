# Couche ERP : solution Dataverse

Ce dossier remplace les objets Dynamics NAV prévus par le sujet. La couche ERP du projet est réalisée dans **Dataverse**, au sein de l'environnement d'essai Dynamics 365 Sales créé le 5 décembre 2026. Le choix et ses raisons sont expliqués dans la section 7 du [cahier des charges](../docs/02-cahier-des-charges.md).

## Contenu

| Fichier | Description |
|---|---|
| `GestionAchats_1_0_0_0.zip` | Export (non géré) de la solution Dataverse « Gestion des achats » : tables, colonnes, relations, listes de choix |

## Contenu de la solution

| Table | Rôle |
|---|---|
| Fournisseur | Fournisseurs auprès desquels l'entreprise commande |
| Article | Catalogue des articles avec prix unitaire estimé |
| Demande d'achat | En-tête d'une demande, numérotation automatique DA-0001 |
| Ligne de demande | Articles et quantités d'une demande |
| Commande d'achat | Commande passée à partir d'une demande approuvée, numérotation automatique CA-0001 |
| Configuration | Paramètres (délai de relance, adresses de test) |

Le détail des colonnes et des relations figure dans la [modélisation](../docs/03-modelisation.md). Les données de test sont décrites dans le [jeu de données](../docs/04-jeu-de-donnees-test.md).

## Correspondance avec les objets NAV du sujet

| Objet NAV | Équivalent réalisé |
|---|---|
| Table | Tables Dataverse |
| Page | Formulaires et vues Dataverse, application Power Apps |
| Codeunit | Règles métier et flux Power Automate |
| Report | Rapport Power BI |
| Séries de numéros | Colonnes à numérotation automatique |
| Web Service OData | API web Dataverse |

## Importer la solution

1. Ouvrir <https://make.powerapps.com> et choisir l'environnement cible.
2. Menu **Solutions**, puis **Importer la solution**.
3. Sélectionner `GestionAchats_1_0_0_0.zip`, puis suivre l'assistant.
4. Publier toutes les personnalisations.

Remarque : la valeur de départ des colonnes à numérotation automatique n'est pas incluse dans l'export. Après un import, les numéros recommencent selon la configuration de l'environnement cible.