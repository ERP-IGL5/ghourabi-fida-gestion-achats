# Présentation

Support de la soutenance du module **ERP** (IGL5, Faculté des Sciences de Tunis) : *Gestion des achats, demandes d'achat avec validation*, pour l'entreprise fictive **Atlas Mobilier SARL**.

> Toutes les données du projet sont **fictives**. Aucune donnée réelle ou confidentielle n'est utilisée.

## Document

| Fichier | Description |
|---|---|
| [`Presentation_Gestiondesachats_FidaGhourabi.pptx`](Presentation_Gestiondesachats_FidaGhourabi.pptx) | Présentation PowerPoint, 38 diapositives |

| | |
|---|---|
| **Auteur** | Fida Ghourabi, projet individuel |
| **Module** | ERP, IGL5 |
| **Date** | Décembre 2026 |
| **Solution présentée** | Dataverse `Gestiondesachats`, version 1.0.4.0 |

## Plan de la présentation

| Partie | Diapositives | Contenu |
|---|---|---|
| Ouverture | 1 à 2 | Page de titre et sommaire |
| 01 Contexte | 3 à 5 | Atlas Mobilier SARL et ses problèmes d'achats, objectifs et périmètre, les trois rôles métier |
| 02 Processus | 6 à 8 | Cycle de vie d'une demande, les huit règles de gestion (RG1 à RG8), choix de Dataverse à la place de Dynamics NAV |
| 03 Architecture | 9 à 12 | Vue d'ensemble, modèle de données (7 tables), sécurité à trois niveaux, permissions des rôles |
| 04 Power Apps | 13 à 22 | Application Canvas de 7 écrans : accueil, liste, nouvelle demande, validation, commande, réception, fiche détaillée, gestion des rôles, opérations sur Dataverse |
| 05 Power Automate | 23 à 27 | Les 4 flux (approbation, notification, relance quotidienne, confirmation) et la gestion des erreurs Try / Catch |
| 06 Power BI | 28 à 32 | Modèle en étoile, 23 mesures DAX, sécurité au niveau des lignes, les 4 pages du rapport |
| 07 Qualité | 33 à 35 | Bilan des 45 tests, scénario de démonstration de bout en bout, gestion de projet et versions de la solution |
| 08 Bilan | 36 à 37 | Exigences du sujet couvertes, conclusion et pistes d'évolution |
| Clôture | 38 | Remerciements et démonstration en direct |

## Scénario de démonstration

La diapositive 34 résume le parcours présenté en direct :

1. **Employé** : crée une demande de 2 lignes et la soumet.
2. **Flux 4 et 1** : e-mail de confirmation et demande d'approbation.
3. **Responsable** : approuve dans l'application Approbations ; le demandeur reçoit l'e-mail de décision.
4. **Acheteur** : crée la commande, puis enregistre la réception.
5. **Power BI** : actualisation, les chiffres ont changé.
6. **Cas d'erreur** : refus sans motif bloqué, ou e-mail d'échec d'un flux.

Le détail de ce scénario figure dans [`../docs/06-tests.md`](../docs/06-tests.md).

## Documents liés

- [`../rapport/`](../rapport/README.md) : rapport complet de 35 pages
- [`../README.md`](../README.md) : vue d'ensemble du projet et installation
- [`../docs/`](../docs/README.md) : analyse, cahier des charges, modélisation, tests, guide utilisateur
- [`../nav/`](../nav/README.md), [`../powerapps/`](../powerapps/README.md), [`../powerautomate/`](../powerautomate/README.md), [`../powerbi/`](../powerbi/README.md) : détail de chaque composant
- [`../video/`](../video/README.md) : vidéo de démonstration

---

**Auteur :** Fida Ghourabi, IGL5, module ERP.