# Gestion des achats : demandes d'achat avec validation

Projet individuel du module **ERP** (IGL5, Faculté des Sciences de Tunis), réalisé pour l'entreprise fictive **Atlas Mobilier SARL**.

La solution gère le **cycle d'achat complet** : demande d'achat, validation par un responsable, commande auprès d'un fournisseur, puis réception. Elle repose sur **Dataverse** (Dynamics 365 Sales), **Power Apps**, **Power Automate** et **Power BI**.

> Toutes les données du dépôt sont **fictives**. Aucune donnée réelle ou confidentielle n'est utilisée.

| | |
|---|---|
| **Auteur** | Fida Ghourabi, cycle d'ingénieur en génie logiciel, FST |
| **Module** | ERP, IGL5 |
| **Entreprise fictive** | Atlas Mobilier SARL, PME tunisienne de mobilier de bureau (environ 85 employés) |
| **Solution Dataverse** | `Gestiondesachats`, version **1.0.4.0** |
| **Rôles métier** | Employé, Responsable, Acheteur |

---

## 1. Présentation du projet

### Contexte et problème

Chez Atlas Mobilier, les demandes d'achat circulent par e-mail et par fichiers Excel : elles sont difficiles à suivre, sans circuit de validation clair ni historique. Le détail de l'analyse est dans [`docs/01-analyse-des-besoins.md`](docs/01-analyse-des-besoins.md).

### Objectif

Remplacer ces échanges par un **processus unique, traçable et automatisé**, avec trois rôles et une logique de validation.

### Cycle de vie d'une demande

```mermaid
flowchart LR
    B[Brouillon] --> A[En attente]
    A --> OK[Approuvée]
    A --> KO[Refusée]
    OK --> C[Commandée]
    C --> R[Reçue]
```

### Rôles

| Rôle | Ce qu'il fait |
|---|---|
| **Employé** | Crée une demande avec plusieurs lignes, la modifie tant qu'elle est en Brouillon, la soumet, suit son statut |
| **Responsable** | Examine les demandes en attente, les approuve, ou les refuse avec un motif obligatoire |
| **Acheteur** | Crée une commande à partir d'une demande approuvée, enregistre la réception |

### Règles de gestion

| N° | Règle |
|---|---|
| RG1 | Une demande doit contenir au moins une ligne pour être soumise |
| RG2 | Seul le demandeur modifie ou supprime sa demande, et uniquement en Brouillon |
| RG3 | Un refus doit être accompagné d'un motif |
| RG4 | Une commande ne se crée que depuis une demande approuvée |
| RG5 | Le montant total d'une demande est la somme des montants de ses lignes |
| RG6 | Une demande en attente depuis plus de 3 jours est relancée chaque jour auprès du responsable |
| RG7 | Les numéros de demande (DA-0001) et de commande (CA-0001) sont générés automatiquement |
| RG8 | Le statut suit toujours le cycle : Brouillon, En attente, puis Approuvée ou Refusée ; si approuvée, Commandée puis Reçue |

---

## 2. Choix technologique : Dataverse à la place de Dynamics NAV

Le sujet prévoyait **Microsoft Dynamics NAV**. J'ai d'abord tenté de l'installer en local (NAV 2018, version démo) : SQL Server et la base de démonstration se sont installés, mais le **service NAV Server n'a jamais pu démarrer** de façon stable (erreurs 1920 puis 1068, puis refus de connexion de SQL Server à la base).

Mon enseignant m'a indiqué que NAV n'était pas nécessaire et que je pouvais utiliser l'essai gratuit de **Dynamics 365 Sales** avec son environnement **Dataverse**. J'ai créé cet environnement le 5 décembre 2026. **Dataverse joue le rôle de couche de données de l'ERP.**

| Exigence NAV du sujet | Réalisation |
|---|---|
| Modélisation du processus | Diagrammes de cas d'utilisation, de processus et de données ([`docs/03-modelisation.md`](docs/03-modelisation.md)) |
| Paramétrage, séries de numéros | Tables Fournisseur et Article, colonnes à numérotation automatique (DA-0001, CA-0001), table Configuration |
| Au moins 3 objets personnalisés | 7 tables personnalisées, règles métier, rapport Power BI |
| Rôles et permissions | 3 rôles de sécurité Dataverse et table Utilisateur applicatif |
| Web Services OData | API web Dataverse, testée dans le navigateur |
| Un état (Report) utile au métier | Rapport Power BI de 4 pages |

Le détail se trouve dans le [cahier des charges](docs/02-cahier-des-charges.md), sections 7 et 8, et dans [`nav/README.md`](nav/README.md).

---

## 3. Architecture de la solution

```mermaid
flowchart LR
    U["Utilisateurs<br/>Employé, Responsable, Acheteur"] --> PA["Power Apps<br/>application Canvas, 7 écrans"]
    PA <--> DV[("Dataverse<br/>7 tables, rôles, règles métier")]
    PA -- "bouton Soumettre" --> F4["Flux 4<br/>Confirmation"]
    DV -- "demande En attente" --> F1["Flux 1<br/>Approbation"]
    F1 -- "décision" --> DV
    DV -- "décision enregistrée" --> F2["Flux 2<br/>Notification"]
    S["Chaque jour 08:00"] --> F3["Flux 3<br/>Relance"]
    F3 -- "lit les demandes en retard" --> DV
    F1 --> M["E-mails et Approbations"]
    F2 --> M
    F3 --> M
    F4 --> M
    DV -- "API web OData" --> PBI["Power BI<br/>rapport 4 pages"]
    PBI --> D["Direction<br/>suivi des achats"]
```

| Composant | Rôle |
|---|---|
| **Dataverse** | Stockage des données, règles métier, sécurité par rôle |
| **Power Apps** | Interface : saisie, consultation, validation, commande, réception |
| **Power Automate** | Circuit d'approbation, notifications, relance planifiée, confirmation |
| **Power BI** | Tableau de bord de suivi (état utile au métier) |

### Tables Dataverse

Fournisseur, Article, Demande d'achat, Ligne de demande, Commande d'achat, Configuration, Utilisateur applicatif. Le modèle de données est détaillé dans [`docs/03-modelisation.md`](docs/03-modelisation.md).

---

## 4. Contenu du dépôt

```
ghourabi-fida-gestion-achats/
├── README.md                Ce fichier
├── docs/                    Analyse, cahier des charges, modélisation, jeu de test, sécurité, tests, guide utilisateur
├── nav/                     Solution Dataverse (remplace les objets NAV), versions 1.0.0.0 à 1.0.4.0
├── powerapps/               Application Canvas (.msapp, sources YAML, captures)
├── powerautomate/           Les 4 flux (JSON, captures, description)
├── powerbi/                 Rapport Power BI (.pbix, projet .pbip, jeu de test CSV)
├── rapport/                 Rapport final (PDF)
├── presentation/            Support de la soutenance
└── video/                   Vidéo de démonstration (lien)
```

| Dossier | Description |
|---|---|
| [`docs/`](docs/README.md) | Documentation du projet |
| [`nav/`](nav/README.md) | Solution Dataverse et import |
| [`powerapps/`](powerapps/README.md) | Application, écrans, rôles |
| [`powerautomate/`](powerautomate/README.md) | Flux, gestion des erreurs, import |
| [`powerbi/`](powerbi/README.md) | Rapport, modèle, sécurité par utilisateur |
| [`rapport/`](rapport/README.md) | Rapport PDF |
| [`presentation/`](presentation/README.md) | Support de présentation |
| [`video/`](video/README.md) | Vidéo de démonstration |

---

## 5. Installation et import

### Prérequis

- Un environnement **Dataverse** avec l'essai **Dynamics 365 Sales** (ou tout environnement Power Platform de développement avec Dataverse), et un compte avec droits d'administrateur sur cet environnement.
- Une licence permettant Power Apps, Power Automate et la connexion **Office 365 Outlook**.
- **Power BI Desktop** (Windows) pour ouvrir le rapport.

### Étapes

1. **Importer la solution.** Sur <https://make.powerapps.com>, choisir l'environnement, puis *Solutions > Importer la solution* et sélectionner [`nav/Gestiondesachats_1_0_4_0.zip`](nav/). Renseigner les connexions demandées : *Microsoft Dataverse*, *Approbations* et *Office 365 Outlook*. Elle contient les tables, les règles métier, les rôles de sécurité, l'application et les 4 flux.
2. **Publier** toutes les personnalisations.
3. **Vérifier** que les deux règles métier et les 4 flux sont à l'état **Activé**.
4. **Saisir le jeu de données** décrit dans [`docs/04-jeu-de-donnees-test.md`](docs/04-jeu-de-donnees-test.md) (fournisseurs, articles, configuration, demandes, commandes). Les données ne sont pas incluses dans l'export de la solution.
5. **Renseigner la table Configuration** : l'adresse e-mail du responsable et le délai de relance (3 jours). Pour recevoir les e-mails pendant les tests, y mettre l'adresse du compte de test.
6. **Ajouter la table Utilisateur applicatif** : une ligne par personne, avec son adresse e-mail et son rôle (voir la section 6).
7. **Attribuer les rôles de sécurité** (Achats - Employé, Achats - Responsable, Achats - Acheteur) aux utilisateurs de l'environnement.
8. **Lancer l'application** : *Applications > Gestion des achats > Lire*.
9. **Rapport Power BI** : ouvrir [`powerbi/Achats.pbix`](powerbi/), renseigner le paramètre `DataverseUrl`, choisir `ModeDonnees` = `Dataverse` (ou `Test` pour le jeu CSV), puis actualiser. Voir [`powerbi/README.md`](powerbi/README.md).

Les instructions détaillées de chaque outil sont dans [`nav/README.md`](nav/README.md), [`powerapps/README.md`](powerapps/README.md) et [`powerautomate/README.md`](powerautomate/README.md).

---

## 6. Comptes et rôles de démonstration

Les adresses ci-dessous sont **fictives** (`.example`). Elles sont enregistrées dans la table *Utilisateur applicatif*, que l'application lit pour afficher les bons écrans.

| Nom | Adresse e-mail | Rôle |
|---|---|---|
| Employé démo | employe.production@atlas-mobilier.example | Employé |
| Responsable démo | responsable.production@atlas-mobilier.example | Responsable |
| Acheteur démo | acheteur@atlas-mobilier.example | Acheteur |
| Développeur | adresse du compte du développeur | Administrateur |

Le profil **Administrateur** n'est pas un quatrième rôle métier : c'est un profil technique qui permet de **simuler** chaque rôle avec un seul compte, grâce à la zone « Mode démonstration / Rôle » du menu de l'application.

Pour recevoir les e-mails des flux pendant une démonstration, créer les demandes depuis l'application avec un compte dont l'adresse est réelle : les adresses `.example` ne reçoivent rien.

Les permissions de chaque rôle sont décrites dans [`docs/05-securite-et-regles-metier.md`](docs/05-securite-et-regles-metier.md).

---

## 7. Ce que contient chaque outil

### Dataverse ([`nav/`](nav/README.md))
- 7 tables, listes de choix, relations, colonnes calculées (montant de ligne) et numérotation automatique.
- 2 règles métier côté serveur : demande vide interdite à la soumission, motif obligatoire en cas de refus.
- Validations de colonnes (quantité minimale 1, prix et montants minimaux 0).
- 3 rôles de sécurité et la table *Utilisateur applicatif*.
- API web OData, testée dans le navigateur.

### Power Apps ([`powerapps/`](powerapps/README.md))
- Application Canvas de **7 écrans** : accueil, liste, demande, fiche détaillée, validation, commandes, réception.
- Opérations complètes : consultation, création, modification, suppression.
- Affichage conditionnel selon le rôle, interface paysage utilisable sur tablette.
- À la soumission, appel du **flux 4** depuis l'application.

### Power Automate ([`powerautomate/`](powerautomate/README.md))

| Flux | Type | Rôle |
|---|---|---|
| Flux 1 : Approbation demande | Approbation | Demande la décision du responsable, enregistre le résultat |
| Flux 2 : Notification décision | Notification | Prévient le demandeur par e-mail, avec le motif en cas de refus |
| Flux 3 : Relance quotidienne | Planifié | Relance le responsable pour les demandes en attente depuis plus de 3 jours |
| Flux 4 : Confirmation | Appelé depuis Power Apps | Confirme la soumission au demandeur |

Les flux 1 à 3 gèrent les erreurs avec un bloc Try / Catch (« run after » sur Failed et TimedOut) et un e-mail d'échec. Le flux 3 utilise des variables, une condition et une boucle.

### Power BI ([`powerbi/`](powerbi/README.md))
- Rapport de 4 pages : vue d'ensemble, validations, commandes et fournisseurs, articles demandés.
- Source Dataverse ou jeu de test CSV, au choix.
- Sécurité par utilisateur (rôle `Employe`) : un employé ne voit que ses demandes.

### Correspondance avec les exigences du sujet

| Exigence | Réalisation |
|---|---|
| Analyse et modélisation du processus | [`docs/01`](docs/01-analyse-des-besoins.md) à [`docs/03`](docs/03-modelisation.md) |
| Paramétrage et développements ERP | [`nav/`](nav/README.md), [`docs/05`](docs/05-securite-et-regles-metier.md) |
| Application Power Apps, au moins 4 écrans | 7 écrans, [`powerapps/`](powerapps/README.md) |
| Au moins 3 flux Power Automate, gestion des erreurs | 4 flux, [`powerautomate/`](powerautomate/README.md) |
| Un état utile au métier | Rapport Power BI |
| Intégration cohérente entre les outils | Dataverse partagé, flux déclenchés par les données et par l'application |
| Bonus | Power BI, Dataverse, flux lancé depuis Power Apps, jeu de test documenté, filtrage par utilisateur |

---

## 8. Captures d'écran

### Application Power Apps

| Tableau de bord | Liste des demandes |
|---|---|
| ![Accueil](powerapps/Ecrans/ecran_accueil.png) | ![Liste des demandes](powerapps/Ecrans/ecran_liste_des_demandes.png) |

| Nouvelle demande | Validation par le responsable |
|---|---|
| ![Demande d'achat](powerapps/Ecrans/ecran_demande_d_achat.png) | ![Validation](powerapps/Ecrans/ecran_validation_demande_d_achat.png) |

| Commande fournisseur | Réception |
|---|---|
| ![Commande](powerapps/Ecrans/ecran_commande_d_achat.png) | ![Réception](powerapps/Ecrans/ecran_reception_commande.png) |

### Flux Power Automate

| Flux 1 | Flux 2 | Flux 3 | Flux 4 |
|---|---|---|---|
| ![Flux 1](powerautomate/Captures/flux1-approbation-demande.png) | ![Flux 2](powerautomate/Captures/flux2-notification-decision.png) | ![Flux 3](powerautomate/Captures/flux3-relance-quotidienne.png) | ![Flux 4](powerautomate/Captures/flux4-confirmation.png) |

### Rapport Power BI

| Validations | Commandes et fournisseurs |
|---|---|
| ![Validations](powerbi/captures/Page2_Validations.png) | ![Commandes](powerbi/captures/Page3_Commandes%20et%20fournisseurs.png) |

![Articles demandés](powerbi/captures/Page4_Articles.png)

Les autres captures (fiches par rôle et par statut) sont dans [`powerapps/Ecrans/`](powerapps/Ecrans/).

---

## 9. Tests

**45 tests** ont été exécutés et sont tous marqués OK, avec une capture comme preuve pour chacun : règles métier Dataverse (8), application Power Apps (17), flux Power Automate (14), rapport Power BI (6).

Le plan, les résultats et les conditions d'exécution sont dans [`docs/06-tests.md`](docs/06-tests.md) ; les captures sont dans [`docs/captures/tests/`](docs/captures/tests/).

---

## 10. Gestion de projet

- **Dépôt** dans l'organisation du cours (ERP-IGL5), nommé selon la convention `nom-prenom-projet-erp`.
- **Une branche par fonctionnalité** (`feature/analyse-besoins`, `feature/dataverse-parametrage`, `feature/dataverse-securite`, `feature/powerapps`, `feature/power-automate`, `feature/powerbi`, et des branches `docs/...`), fusionnées par **Pull Requests**.
- **Commits réguliers** depuis le 5 décembre 2026, avec des messages explicites et un export de la solution à chaque évolution significative (versions 1.0.0.0 à 1.0.4.0).
- **Kanban GitHub** « Suivi du projet - Gestion des achats » (Backlog, À faire, En cours, En revue, Terminé), avec une Issue par tâche.

---

## 11. Livrables

| Livrable | Emplacement |
|---|---|
| Dépôt GitHub | Ce dépôt |
| Solution fonctionnelle (Dataverse, Power Apps, Power Automate, Power BI) | [`nav/`](nav/), [`powerapps/`](powerapps/), [`powerautomate/`](powerautomate/), [`powerbi/`](powerbi/) |
| Guide utilisateur | [`docs/07-guide-utilisateur.md`](docs/07-guide-utilisateur.md) |
| Documentation technique | [`docs/`](docs/README.md) et les README de chaque dossier |
| Rapport (PDF) | [`rapport/`](rapport/README.md) |
| Support de présentation | [`presentation/`](presentation/README.md) |
| Vidéo de démonstration (5 à 8 minutes) | [`video/`](video/README.md) |
| Soutenance individuelle avec démonstration en direct | Scénario dans [`presentation/README.md`](presentation/README.md) |

---

## 12. Ressources externes citées

- Documentation Microsoft : [Power Apps Canvas](https://learn.microsoft.com/fr-fr/power-apps/maker/canvas-apps/)
- Documentation Microsoft : [Connecteur Dataverse pour Power Apps](https://learn.microsoft.com/fr-fr/power-apps/maker/canvas-apps/connections/connection-common-data-service)
- Documentation Microsoft : [Power Automate](https://learn.microsoft.com/fr-fr/power-automate/getting-started)
- Documentation Microsoft : [Approbations dans Power Automate](https://learn.microsoft.com/fr-fr/power-automate/get-started-approvals)
- Documentation Microsoft : [Gestion des erreurs avec les étendues et « configurer l'exécution après »](https://learn.microsoft.com/fr-fr/power-automate/error-handling)
- Documentation Microsoft : [Power BI Desktop](https://learn.microsoft.com/fr-fr/power-bi/fundamentals/desktop-what-is-desktop)
- Documentation Microsoft : [Connecter Power BI à Dataverse](https://learn.microsoft.com/fr-fr/power-apps/maker/data-platform/data-platform-powerbi-connector)
- Documentation Microsoft : [API web Dataverse (OData)](https://learn.microsoft.com/fr-fr/power-apps/developer/data-platform/webapi/overview)
- Documentation Microsoft : [Projets Power BI (PBIP)](https://learn.microsoft.com/fr-fr/power-bi/developer/projects/projects-overview)
- Schémas du format de rapport PBIR : dépôt [microsoft/json-schemas](https://github.com/microsoft/json-schemas)

Les diagrammes sont écrits en [Mermaid](https://mermaid.js.org/), affiché directement par GitHub.

---

**Auteur :** Fida Ghourabi, IGL5, module ERP.
