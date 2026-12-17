# Rapport final

Rapport de projet du module **ERP** (IGL5, Faculté des Sciences de Tunis) : *Gestion des achats, demandes d'achat avec validation*, réalisé pour l'entreprise fictive **Atlas Mobilier SARL**.

> Toutes les données du projet sont **fictives**. Aucune donnée réelle ou confidentielle n'est utilisée.

## Document

| Fichier | Description |
|---|---|
| [`Rapport_Projet_ERP_Gestion_Achats_Ghourabi_Fida.pdf`](Rapport_Projet_ERP_Gestion_Achats_Ghourabi_Fida.pdf) | Rapport complet, format A4, 35 pages |

| | |
|---|---|
| **Auteur** | Fida Ghourabi, cycle d'ingénieur en génie logiciel, FST |
| **Module** | ERP, IGL5 |
| **Solution décrite** | Dataverse `Gestiondesachats`, version 1.0.4.0 |
| **Période du projet** | 5 au 15 décembre 2026 |

## Contenu du rapport

| Partie | Sujet |
|---|---|
| Résumé | Vue d'ensemble de la solution et de ses composants |
| 1. Introduction et contexte | Entreprise, problèmes constatés, objectifs, contraintes, périmètre |
| 2. Analyse des besoins | Acteurs, besoins fonctionnels BF1 à BF14, besoins non fonctionnels, règles de gestion RG1 à RG8 |
| 3. Choix technologique | Pourquoi Dataverse à la place de Dynamics NAV, équivalences avec les exigences du sujet |
| 4. Modélisation | Cas d'utilisation, processus, cycle de vie des statuts, modèle de données |
| 5. Architecture | Liens entre Dataverse, Power Apps, Power Automate et Power BI ; niveaux de sécurité |
| 6. Dataverse | 7 tables, règles métier, validations, rôles de sécurité, API OData |
| 7. Power Apps | 7 écrans, gestion des rôles, séquence de soumission, captures |
| 8. Power Automate | 4 flux, gestion des erreurs Try / Catch |
| 9. Power BI | Modèle, 23 mesures DAX, 4 pages, sécurité par utilisateur |
| 10. Jeu de données | Données fictives et résultats attendus |
| 11. Tests | 45 tests (Dataverse, Power Apps, Power Automate, Power BI) avec résultats |
| 12. Gestion de projet | Dépôt, branches, versions de la solution, planning prévu et réalisé |
| 13. Bilan | Conformité au sujet, points forts, limites, pistes d'amélioration |
| Annexes | Guide d'utilisation résumé, installation, structure du dépôt |

## Documents liés

- [`../README.md`](../README.md) : vue d'ensemble du projet et installation
- [`../docs/`](../docs/README.md) : documentation détaillée (analyse, cahier des charges, modélisation, tests, guide utilisateur)
- [`../nav/`](../nav/README.md), [`../powerapps/`](../powerapps/README.md), [`../powerautomate/`](../powerautomate/README.md), [`../powerbi/`](../powerbi/README.md) : détail de chaque composant
- [`../presentation/`](../presentation/README.md) et [`../video/`](../video/README.md) : support de soutenance et vidéo de démonstration

## Remarque

Les résultats des 45 tests et les captures de preuve cités dans le rapport proviennent de [`../docs/06-tests.md`](../docs/06-tests.md) et de [`../docs/captures/tests/`](../docs/captures/tests/).

---

**Auteur :** Fida Ghourabi, IGL5, module ERP.