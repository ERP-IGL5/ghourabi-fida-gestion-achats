<div align="center">

<img src="docs/assets/banner.svg" alt="Gestion des achats : demandes d'achat avec validation, Atlas Mobilier SARL" width="100%">

<br>

![Dataverse](https://img.shields.io/badge/Dataverse-0F8B7A?style=for-the-badge)
![Power Apps](https://img.shields.io/badge/Power_Apps-742774?style=for-the-badge&logo=powerapps&logoColor=white)
![Power Automate](https://img.shields.io/badge/Power_Automate-0066FF?style=for-the-badge&logo=powerautomate&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![BPMN 2.0](https://img.shields.io/badge/BPMN-2.0-0E2433?style=for-the-badge)

![Solution](https://img.shields.io/badge/solution-v1.0.4.0-F2B134?style=flat-square)
![Tests](https://img.shields.io/badge/tests-45%2F45_OK-2EA44F?style=flat-square)
![Données](https://img.shields.io/badge/donn%C3%A9es-100%25_fictives-6E7781?style=flat-square)
![Module](https://img.shields.io/badge/module-ERP_%C2%B7_IGL5-0E2433?style=flat-square)

**Un cycle d'achat complet, traçable et automatisé : demande, validation, commande, réception, suivi.**

[▶ Vidéo de démo](video/README.md) &nbsp;·&nbsp; [🧭 Processus BPMN](#2-processus-métier-bpmn-20) &nbsp;·&nbsp; [🏗 Architecture](#3-architecture-de-la-solution) &nbsp;·&nbsp; [⚙ Installation](#5-installation-et-import) &nbsp;·&nbsp; [👥 Comptes de démo](#6-comptes-et-rôles-de-démonstration) &nbsp;·&nbsp; [🖼 Captures](#7-captures-décran) &nbsp;·&nbsp; [📄 Rapport PDF](rapport/Rapport_Projet_ERP_Gestion_Achats_Ghourabi_Fida.pdf)

</div>

---

## En 30 secondes

> **Atlas Mobilier SARL**, PME tunisienne de 85 personnes, gérait ses achats par e-mails et fichiers Excel : aucune traçabilité, validations oubliées, motifs de refus perdus. J'ai conçu et livré, seul, une **solution ERP de bout en bout** sur la **Microsoft Power Platform** : les données dans **Dataverse**, l'interface dans **Power Apps**, les automatisations dans **Power Automate** et le pilotage dans **Power BI**.

<table align="center">
<tr>
<td align="center"><b>7</b><br><sub>tables Dataverse</sub></td>
<td align="center"><b>7</b><br><sub>écrans Power Apps</sub></td>
<td align="center"><b>4</b><br><sub>flux Power Automate</sub></td>
<td align="center"><b>23</b><br><sub>mesures DAX</sub></td>
<td align="center"><b>3 + 1</b><br><sub>rôles métier + profil admin</sub></td>
<td align="center"><b>45</b><br><sub>tests, tous OK</sub></td>
</tr>
</table>

<div align="center">

<a href="video/Demo_Gestion_Achats.mp4">
  <img src="video/apercu.gif" alt="Aperçu animé de l'application : création d'une demande d'achat" width="720">
</a>

<sub>Aperçu animé · cliquer pour ouvrir la <a href="video/README.md">vidéo complète de 6 min 26 s</a> (chapitrée)</sub>

</div>

> Toutes les données du dépôt sont **fictives**. Aucune donnée réelle ou confidentielle n'est utilisée.

| | |
|---|---|
| **Auteur** | Fida Ghourabi, cycle d'ingénieur en génie logiciel, Faculté des Sciences de Tunis |
| **Module** | ERP, IGL5 · projet individuel, du 5 au 15 décembre 2026 |
| **Entreprise fictive** | Atlas Mobilier SARL, mobilier de bureau, environ 85 employés, Tunis |
| **Solution Dataverse** | `Gestiondesachats`, version **1.0.4.0** |
| **Rôles métier** | Employé · Responsable · Acheteur |

<details>
<summary><b>Table des matières</b></summary>

1. [Présentation du projet](#1-présentation-du-projet)
2. [Processus métier BPMN 2.0](#2-processus-métier-bpmn-20)
3. [Architecture de la solution](#3-architecture-de-la-solution)
4. [Choix technologique : Dataverse à la place de Dynamics NAV](#4-choix-technologique--dataverse-à-la-place-de-dynamics-nav)
5. [Installation et import](#5-installation-et-import)
6. [Comptes et rôles de démonstration](#6-comptes-et-rôles-de-démonstration)
7. [Captures d'écran](#7-captures-décran)
8. [Vidéo de démonstration](#8-vidéo-de-démonstration)
9. [Qualité : 45 tests](#9-qualité--45-tests)
10. [Compétences démontrées](#10-compétences-démontrées)
11. [Gestion de projet](#11-gestion-de-projet)
12. [Contenu du dépôt et livrables](#12-contenu-du-dépôt-et-livrables)
13. [Pistes d'évolution](#13-pistes-dévolution)
14. [Ressources externes](#14-ressources-externes)

</details>

---

## 1. Présentation du projet

### Le problème

Chez Atlas Mobilier, chaque département (Production, Maintenance, Administration, Commercial) achète régulièrement auprès de fournisseurs externes, **sans circuit de validation formalisé**.

| Avant | Après |
|---|---|
| Demandes perdues dans les boîtes mail, doublons | **Une seule application**, un numéro unique par demande (`DA-0001`) |
| Validation orale ou par mail, sans relance | **Circuit d'approbation** avec relance automatique après 3 jours |
| Refus sans explication écrite | **Motif de refus obligatoire**, conservé et notifié |
| Aucune vue globale pour la direction | **Rapport Power BI** de 4 pages : statuts, délais, montants, fournisseurs |
| Commande ressaisie à la main | Commande **créée depuis la demande approuvée**, numéro `CA-0001` |

Analyse complète : [`docs/01-analyse-des-besoins.md`](docs/01-analyse-des-besoins.md).

### Les trois rôles

| Rôle | Ce qu'il fait |
|---|---|
| **Employé** | Crée une demande à plusieurs lignes, la modifie ou la supprime tant qu'elle est en Brouillon, la soumet, suit son statut |
| **Responsable** | Examine les demandes en attente, approuve, ou refuse avec un motif obligatoire |
| **Acheteur** | Crée la commande depuis une demande approuvée, choisit le fournisseur, enregistre la réception |

### Cycle de vie d'une demande

```mermaid
stateDiagram-v2
    [*] --> Brouillon
    state "En attente" as EnAttente
    state "Approuvée" as Approuvee
    state "Refusée" as Refusee
    state "Commandée" as Commandee
    state "Reçue" as Recue

    Brouillon --> EnAttente : Soumettre (au moins une ligne)
    EnAttente --> Approuvee : Approuver
    EnAttente --> Refusee : Refuser avec motif
    Approuvee --> Commandee : Créer la commande
    Commandee --> Recue : Enregistrer la réception
    Refusee --> [*]
    Recue --> [*]
```

### Règles de gestion, et où elles sont appliquées

Les règles ne reposent jamais sur un seul mécanisme : celles qui protègent l'intégrité des données sont appliquées **côté serveur**, donc valables quel que soit l'outil d'écriture (application, flux, API).

| N° | Règle | Mécanisme principal |
|---|---|---|
| RG1 | Au moins une ligne pour soumettre | Règle métier Dataverse + contrôle dans l'application |
| RG2 | Seul le demandeur modifie ou supprime, uniquement en Brouillon | Rôle de sécurité (niveau Utilisateur) + boutons conditionnels |
| RG3 | Un refus exige un motif | Règle métier Dataverse (côté serveur) |
| RG4 | Une commande ne naît que d'une demande approuvée | Application + revérification du statut avant écriture |
| RG5 | Montant total = somme des lignes | Colonne formule + total calculé et enregistré |
| RG6 | Relance quotidienne après 3 jours d'attente | Flux planifié, délai lu dans la table Configuration |
| RG7 | Numérotation automatique `DA-xxxx` / `CA-xxxx` | Colonnes à numérotation automatique Dataverse |
| RG8 | Statuts toujours dans l'ordre du cycle | Application et flux (transitions contrôlées) |

Détail : [`docs/05-securite-et-regles-metier.md`](docs/05-securite-et-regles-metier.md).

---

## 2. Processus métier BPMN 2.0

Le processus est modélisé en **BPMN 2.0** dans un fichier standard, ouvrable et modifiable dans n'importe quel outil compatible. Il décrit **qui fait quoi, avec quel outil, et quelle règle s'applique**, du besoin d'achat à la réception, ainsi que la relance quotidienne.

### Phase 1 : de la demande à l'approbation

<p align="center">
  <a href="docs/diagrammes/processus-bpmn-1-demande-validation.png"><img src="docs/diagrammes/processus-bpmn-1-demande-validation.png" alt="BPMN, phase 1 : création, soumission, approbation et relance" width="100%"></a>
</p>

### Phase 2 : décision, commande et réception

<p align="center">
  <a href="docs/diagrammes/processus-bpmn-2-decision-commande.png"><img src="docs/diagrammes/processus-bpmn-2-decision-commande.png" alt="BPMN, phase 2 : décision, notification, commande et réception" width="80%"></a>
</p>

<p align="center"><sub>Cliquer sur une image pour l'agrandir · <a href="docs/diagrammes/processus-bpmn.png">diagramme complet (PNG)</a> · <a href="docs/diagrammes/processus-bpmn.svg">SVG vectoriel</a> · <a href="docs/diagrammes/processus-bpmn.bpmn">fichier .bpmn</a></sub></p>

### Du modèle à l'implémentation

| Étape BPMN | Acteur | Outil | Implémentation | Règle |
|---|---|---|---|---|
| Créer la demande et ses lignes | Employé | Power Apps | `scrDemande`, numéro `DA-xxxx` généré par Dataverse | RG1, RG5, RG7 |
| Passerelle « au moins 1 ligne ? » | Employé | Power Apps + Dataverse | Soumission refusée sans ligne ; règle métier serveur en filet de sécurité | RG1 |
| Soumettre la demande | Employé | Power Apps | Statut `En attente` + date de soumission | RG2, RG8 |
| Passerelle parallèle | Système | Power Automate | Deux chemins simultanés : approbation et confirmation | |
| Passer en attente et lancer l'approbation | Système | **Flux 1** | Déclenché par Dataverse quand le statut devient `En attente` | |
| Confirmer la soumission | Système | **Flux 4** | Appelé depuis Power Apps, e-mail au demandeur | |
| Répondre à l'approbation | Responsable | Approbations | Approuver, ou refuser avec le motif dans le commentaire | RG3 |
| Statut Approuvée ou Refusée | Système | **Flux 1** | Mise à jour du statut, de la date et du motif ; règle métier serveur | RG3, RG8 |
| E-mail de décision | Système | **Flux 2** | Message adapté, avec le motif en cas de refus | |
| Créer la commande d'achat | Acheteur | Power Apps | `scrCommandes`, numéro `CA-xxxx`, statut `Commandée` | RG4, RG7 |
| Enregistrer la réception | Acheteur | Power Apps | `scrReception`, statut `Reçue`, date de réception | RG8 |
| Relance quotidienne | Système | **Flux 3** | Chaque jour à 08:00, un seul e-mail récapitulatif | RG6 |

<details>
<summary><b>Lire le diagramme : notation utilisée</b></summary>

| Symbole | Signification dans ce processus |
|---|---|
| Tâche avec une silhouette | Tâche **utilisateur** : une personne agit dans Power Apps ou dans l'application Approbations |
| Tâche avec un engrenage | Tâche de **service** : un flux Power Automate ou une mise à jour Dataverse |
| Tâche avec une enveloppe | Tâche d'**envoi** : un e-mail est émis |
| Losange avec une croix | Passerelle **exclusive** : un seul chemin est suivi |
| Losange avec un plus | Passerelle **parallèle** : les chemins s'exécutent en même temps |
| Cercle avec une horloge | Début **planifié** (minuteur) |
| Cercle épais | Événement de **fin** ; avec une enveloppe, la fin émet un message |
| Flèche pointillée entre deux participants | **Flux de message** : la relance du flux 3 s'adresse au responsable |
| Crochet pointillé | **Annotation** : règle de gestion appliquée à cette étape |

</details>

<details>
<summary><b>Ouvrir et modifier le modèle BPMN</b></summary>

Le fichier [`processus-bpmn.bpmn`](docs/diagrammes/processus-bpmn.bpmn) respecte le standard OMG BPMN 2.0 (modèle sémantique et diagramme). Il a été validé avec la bibliothèque `bpmn-moddle`, sans aucun avertissement. Chaque tâche principale contient une **documentation** qui indique l'écran, le flux ou la règle correspondante.

- **En ligne** : ouvrir <https://demo.bpmn.io/> et glisser-déposer le fichier.
- **Poste de travail** : [Camunda Modeler](https://camunda.com/download/modeler/) ou tout éditeur BPMN 2.0.
- Les versions PNG et SVG ci-dessus sont générées à partir du même modèle, ce qui garantit leur cohérence.

Les autres diagrammes du projet (cas d'utilisation, statuts, modèle de données) sont dans [`docs/diagrammes/`](docs/diagrammes/) et décrits dans [`docs/03-modelisation.md`](docs/03-modelisation.md).

</details>

---

## 3. Architecture de la solution

### Vue d'ensemble

```mermaid
flowchart LR
    U["Utilisateurs<br/>Employé, Responsable, Acheteur"]
    subgraph PP["Microsoft Power Platform, environnement Dynamics 365 Sales"]
        direction LR
        PA["Power Apps<br/>application Canvas, 7 écrans"]
        DV[("Dataverse<br/>7 tables, rôles de sécurité,<br/>règles métier")]
        subgraph PAU["Power Automate"]
            direction TB
            F1["Flux 1<br/>Approbation"]
            F2["Flux 2<br/>Notification"]
            F3["Flux 3<br/>Relance 08:00"]
            F4["Flux 4<br/>Confirmation"]
        end
        PBI["Power BI<br/>rapport de 4 pages"]
    end
    M["E-mails et<br/>application Approbations"]
    D["Direction<br/>suivi des achats"]

    U --> PA
    PA <--> DV
    PA -- "bouton Soumettre" --> F4
    DV -- "statut En attente" --> F1
    F1 -- "décision" --> DV
    DV -- "décision enregistrée" --> F2
    F3 -- "lit les demandes en retard" --> DV
    F1 --> M
    F2 --> M
    F3 --> M
    F4 --> M
    DV -- "API web OData" --> PBI
    PBI --> D

    classDef data fill:#0F8B7A,stroke:#0E2433,color:#fff
    classDef app fill:#742774,stroke:#0E2433,color:#fff
    classDef flow fill:#0066FF,stroke:#0E2433,color:#fff
    classDef bi fill:#F2C811,stroke:#0E2433,color:#000
    class DV data
    class PA app
    class F1,F2,F3,F4 flow
    class PBI bi
```

| Couche | Rôle | Éléments clés |
|---|---|---|
| **Dataverse** | Données, règles métier, sécurité | 7 tables, listes de choix, colonnes formule, numérotation automatique, 2 règles métier serveur, API OData |
| **Power Apps** | Interface des trois rôles | 7 écrans, affichage selon le rôle, interface paysage adaptée à la tablette |
| **Power Automate** | Automatisation | 4 flux : approbation, notification, relance planifiée, confirmation ; gestion d'erreurs Try / Catch |
| **Power BI** | Pilotage | Modèle en étoile, 23 mesures DAX, sécurité par utilisateur (RLS) |

### Séquence : de la soumission à la décision

```mermaid
sequenceDiagram
    autonumber
    actor E as Employé
    participant PA as Power Apps
    participant DV as Dataverse
    participant F4 as Flux 4 (Confirmation)
    participant F1 as Flux 1 (Approbation)
    actor R as Responsable
    participant F2 as Flux 2 (Notification)

    E->>PA: Soumettre au responsable
    PA->>DV: Statut = En attente, date de soumission
    Note over DV: Règle métier serveur : au moins une ligne (RG1)
    PA->>F4: numero, email, montant
    F4-->>E: E-mail de confirmation
    DV->>F1: Déclencheur : statut En attente
    F1->>R: Demande d'approbation
    R-->>F1: Approuver, ou Refuser avec commentaire
    F1->>DV: Statut Approuvée ou Refusée, date, motif
    Note over DV: Règle métier serveur : motif obligatoire (RG3)
    DV->>F2: Déclencheur : Approuvée ou Refusée
    F2-->>E: E-mail de décision, avec le motif en cas de refus
```

### Modèle de données

```mermaid
erDiagram
    FOURNISSEUR ||--o{ COMMANDE_ACHAT : "reçoit"
    DEMANDE_ACHAT ||--o{ LIGNE_DEMANDE : "contient"
    ARTICLE ||--o{ LIGNE_DEMANDE : "est demandé dans"
    DEMANDE_ACHAT ||--o| COMMANDE_ACHAT : "donne lieu à"

    DEMANDE_ACHAT {
        string numero "DA-0001, automatique"
        string demandeur
        choice departement
        choice statut "6 valeurs"
        decimal montant_total
        datetime date_soumission
        string motif_decision
    }
    LIGNE_DEMANDE {
        int quantite "minimum 1"
        decimal prix_unitaire "minimum 0"
        decimal montant_ligne "formule"
    }
    COMMANDE_ACHAT {
        string numero "CA-0001, automatique"
        date date_commande
        date date_reception
        choice statut
    }
    ARTICLE {
        string code
        string designation
        decimal prix_estime
    }
    FOURNISSEUR {
        string nom
        string ville
    }
    CONFIGURATION {
        string parametre "délai de relance, e-mails"
        string valeur
    }
    UTILISATEUR_APPLICATIF {
        string email
        choice role "Employé, Responsable, Acheteur, Administrateur"
    }
```

`CONFIGURATION` et `UTILISATEUR_APPLICATIF` ne sont reliées à aucune autre table : la première paramètre les flux (modifier un délai sans toucher au flux), la seconde indique à l'application le rôle de la personne connectée. Détail : [`docs/03-modelisation.md`](docs/03-modelisation.md).

### Sécurité à trois niveaux

| Niveau | Où | Ce qu'il garantit |
|---|---|---|
| **Rôles de sécurité Dataverse** | Serveur, par table et par propriétaire | Un employé ne lit et ne modifie que ses propres demandes |
| **Règles métier et validations de colonnes** | Serveur, à chaque écriture | Données invalides refusées, même via un flux ou l'API (quantité ≥ 1, prix ≥ 0, motif de refus, demande non vide) |
| **Table Utilisateur applicatif** | Application | Écrans et boutons selon le rôle ; une personne absente de la table n'a **aucun accès** |

Côté reporting, un rôle **RLS** `Employe` dans Power BI limite chaque employé à ses propres demandes.

---

## 4. Choix technologique : Dataverse à la place de Dynamics NAV

Le sujet prévoyait **Microsoft Dynamics NAV**. J'ai d'abord installé NAV 2018 en local : SQL Server et la base de démonstration se sont installés, mais le **service NAV Server n'a jamais pu démarrer de façon stable** (erreurs 1920 puis 1068, puis refus de connexion à la base). Mon enseignant m'a indiqué que NAV n'était pas nécessaire et que l'essai gratuit de **Dynamics 365 Sales** avec son environnement **Dataverse** convenait. **Dataverse joue donc le rôle de couche de données de l'ERP.**

<details>
<summary><b>Correspondance avec les exigences NAV du sujet</b></summary>

| Exigence / objet NAV | Réalisation |
|---|---|
| Modélisation du processus | Cas d'utilisation, processus, statuts, données, **BPMN 2.0** ([`docs/03-modelisation.md`](docs/03-modelisation.md)) |
| Paramétrage, séries de numéros | Tables Fournisseur et Article, numérotation automatique `DA-0001` / `CA-0001`, table Configuration |
| Table, Page | Tables Dataverse ; formulaires, vues et application Power Apps |
| Codeunit | Règles métier Dataverse et flux Power Automate |
| Report | Rapport Power BI de 4 pages |
| Permissions | 3 rôles de sécurité Dataverse et table Utilisateur applicatif |
| Web Service OData | API web Dataverse, testée dans le navigateur |
| Au moins 3 objets personnalisés | 7 tables personnalisées, 2 règles métier, 4 flux, 1 application, 1 rapport |

Détail : [cahier des charges](docs/02-cahier-des-charges.md), sections 7 et 8, et [`nav/README.md`](nav/README.md).

</details>

---

## 5. Installation et import

> **Pas d'environnement Power Platform sous la main ?** Vous pouvez quand même explorer le projet : regarder la [vidéo](video/README.md), parcourir les [captures](#7-captures-décran), ouvrir le [rapport PDF](rapport/Rapport_Projet_ERP_Gestion_Achats_Ghourabi_Fida.pdf), ou ouvrir [`powerbi/Achats.pbix`](powerbi/) dans Power BI Desktop : il fonctionne **sans aucune connexion** grâce au mode `Test` (jeu de données CSV intégré).

### Prérequis

| Besoin | Détail |
|---|---|
| Environnement **Dataverse** | Essai **Dynamics 365 Sales** (ou tout environnement Power Platform de développement avec Dataverse), avec un compte **administrateur** |
| Licences | Power Apps, Power Automate, connexion **Office 365 Outlook** |
| **Power BI Desktop** | Windows, version de novembre 2026 ou plus récente |

### Étapes

**1. Importer la solution.** Sur <https://make.powerapps.com>, choisir l'environnement, puis *Solutions > Importer la solution* et sélectionner [`nav/Gestiondesachats_1_0_4_0.zip`](nav/). Renseigner les trois connexions demandées : *Microsoft Dataverse*, *Approbations*, *Office 365 Outlook*. La solution contient les tables, les règles métier, les rôles de sécurité, l'application et les 4 flux.

**2. Publier** toutes les personnalisations.

**3. Saisir le jeu de données** décrit dans [`docs/04-jeu-de-donnees-test.md`](docs/04-jeu-de-donnees-test.md) : 5 fournisseurs, 10 articles, 3 paramètres de configuration, 6 demandes couvrant les six statuts, 2 commandes. Les données ne sont pas incluses dans l'export de la solution.

**4. Renseigner la table Configuration** : l'e-mail du responsable et le délai de relance (3 jours). Pour recevoir les e-mails pendant les tests, y mettre l'adresse du compte de test.

**5. Ajouter les utilisateurs applicatifs** : une ligne par personne avec son e-mail et son rôle (voir la [section 6](#6-comptes-et-rôles-de-démonstration)).

**6. Attribuer les rôles de sécurité** *Achats - Employé*, *Achats - Responsable*, *Achats - Acheteur* aux utilisateurs de l'environnement.

**7. Activer les flux 1 à 3 après la saisie des données**, sinon la création de la demande `DA-0002` (statut En attente) déclenche une demande d'approbation inutile.

**8. Lancer l'application** : *Applications > Gestion des achats > Lire*.

**9. Ouvrir le rapport Power BI** : [`powerbi/Achats.pbix`](powerbi/). Pour les données réelles, renseigner `DataverseUrl` (URL de l'environnement) et passer `ModeDonnees` à `Dataverse`, puis actualiser. Voir [`powerbi/README.md`](powerbi/README.md).

<details>
<summary><b>Checklist de vérification après import</b></summary>

- [ ] Les 7 tables `ga_*` existent et sont publiées
- [ ] Les 2 règles métier sont à l'état **Activé**
- [ ] Les 4 flux sont à l'état **Activé** (le flux 4 est déjà relié à l'application)
- [ ] La table Configuration contient « E-mail du responsable » et « Délai de relance (jours) »
- [ ] Votre adresse figure dans *Utilisateur applicatif* avec un rôle
- [ ] `/api/data/v9.2/ga_fournisseurs` répond en JSON dans le navigateur
- [ ] Créer un brouillon puis le soumettre : e-mail de confirmation reçu, demande d'approbation visible dans *Approbations*

</details>

<details>
<summary><b>Dépannage : problèmes courants</b></summary>

| Symptôme | Cause probable et solution |
|---|---|
| L'application affiche **« Accès non autorisé »** | L'adresse e-mail n'est pas dans la table *Utilisateur applicatif* : ajouter une ligne avec le rôle voulu |
| Aucun e-mail reçu | Les adresses en `.example` ne reçoivent rien. Créer les demandes depuis l'application avec un compte à adresse réelle, et mettre cette adresse dans la table Configuration |
| Une demande d'approbation inattendue apparaît à la saisie des données | Les flux étaient activés avant la saisie : les désactiver, saisir les données, puis les réactiver |
| Les numéros `DA-` / `CA-` ne repartent pas de 1 | La valeur de départ de la numérotation n'est pas incluse dans l'export : elle suit la configuration de l'environnement cible |
| Un flux ne se déclenche pas | Vérifier qu'il est **Activé** et que les connexions (Dataverse, Approbations, Outlook) sont valides |
| Power BI signale des « données incomplètes » à l'ouverture | Normal à la première ouverture : cliquer sur **Actualiser** |
| Un rôle de sécurité n'a pas d'effet | Les rôles doivent être attribués aux utilisateurs de l'environnement cible après l'import |

Instructions détaillées par outil : [`nav/README.md`](nav/README.md), [`powerapps/README.md`](powerapps/README.md), [`powerautomate/README.md`](powerautomate/README.md), [`powerbi/README.md`](powerbi/README.md).

</details>

---

## 6. Comptes et rôles de démonstration

Les adresses ci-dessous sont **fictives** (domaine `.example`, réservé aux exemples). Elles sont enregistrées dans la table *Utilisateur applicatif*, que l'application lit à l'ouverture pour afficher les bons écrans.

| Nom | Adresse e-mail | Rôle | Ce que ce compte peut faire |
|---|---|---|---|
| Employé démo | `employe.production@atlas-mobilier.example` | **Employé** | Créer, modifier, supprimer (brouillon), soumettre ; voit **ses** demandes |
| Responsable démo | `responsable.production@atlas-mobilier.example` | **Responsable** | Voit **toutes** les demandes ; approuve ou refuse avec motif ; tableau de bord |
| Acheteur démo | `acheteur@atlas-mobilier.example` | **Acheteur** | Voit les demandes Approuvées, Commandées, Reçues ; crée les commandes ; enregistre les réceptions |
| Développeur | adresse du compte du développeur | **Administrateur** | Profil technique : **simule** chacun des trois rôles |

### Comment l'application choisit les écrans

```mermaid
flowchart LR
    A["Ouverture de l'application"] --> B{"E-mail présent dans<br/>Utilisateur applicatif ?"}
    B -- "Non" --> C["Accès non autorisé"]
    B -- "Oui" --> D{"Rôle ?"}
    D -- "Employé" --> E1["Création, suivi<br/>de ses demandes"]
    D -- "Responsable" --> E2["Validation,<br/>vue de toutes les demandes"]
    D -- "Acheteur" --> E3["Commandes<br/>et réceptions"]
    D -- "Administrateur" --> E4["Menu « Mode démonstration / Rôle »<br/>pour simuler les trois rôles"]
```

> **Un seul compte suffit pour tout tester.** Le profil **Administrateur** n'est pas un quatrième rôle métier : il affiche, sur l'écran d'accueil, un menu *Mode démonstration / Rôle* qui permet de basculer entre Employé, Responsable et Acheteur. Par défaut, l'administrateur démarre en tant qu'Employé.

### Parcours de démonstration guidé (5 minutes)

| # | Rôle simulé | Action | Résultat attendu |
|---|---|---|---|
| 1 | Employé | Nouvelle demande de 2 lignes, **Soumettre au responsable** | Statut *En attente*, e-mail de confirmation (flux 4) |
| 2 | Système | Ouvrir l'application **Approbations** | Demande d'approbation créée par le flux 1 |
| 3 | Responsable | **Refuser sans commentaire** puis avec un motif | Refus bloqué sans motif ; avec motif, statut *Refusée* et e-mail au demandeur |
| 4 | Responsable | Approuver une autre demande | Statut *Approuvée*, e-mail de décision (flux 2) |
| 5 | Acheteur | Créer la commande, puis enregistrer la réception | Numéro `CA-xxxx`, statuts *Commandée* puis *Reçue* |
| 6 | Direction | Actualiser le rapport Power BI | Les indicateurs ont changé |

<details>
<summary><b>Matrice complète des permissions</b></summary>

| Table | Employé | Responsable | Acheteur |
|---|---|---|---|
| Demande d'achat | Créer, lire, modifier, supprimer : **les siennes** | Lire toutes, modifier | Lire toutes, modifier |
| Ligne de demande | Créer, lire, modifier, supprimer : les siennes | Lire | Lire |
| Article | Lire | Lire | Créer, lire, modifier, supprimer |
| Fournisseur | Lire | Lire | Créer, lire, modifier, supprimer |
| Commande d'achat | Aucun accès | Lire | Créer, lire, modifier, supprimer |
| Configuration | Aucun accès | Lire | Lire |

Un rôle de sécurité agit par table et par propriétaire : les restrictions plus fines (par exemple « l'acheteur ne fait passer que le statut à Commandée ») sont appliquées par l'application, les règles métier et les flux. Voir [`docs/05-securite-et-regles-metier.md`](docs/05-securite-et-regles-metier.md).

</details>

Pour tester le **rapport Power BI** en tant qu'employé : *Modélisation > Afficher en tant que*, rôle `Employe`, avec l'e-mail d'un demandeur.

---

## 7. Captures d'écran

### Application Power Apps

<table>
<tr>
<td width="50%"><b>Centre de pilotage</b><br><img src="powerapps/Ecrans/ecran_accueil.png" alt="Centre de pilotage"></td>
<td width="50%"><b>Portefeuille des demandes</b><br><img src="powerapps/Ecrans/ecran_liste_des_demandes.png" alt="Liste des demandes"></td>
</tr>
<tr>
<td><b>Nouvelle demande en 3 étapes</b><br><img src="powerapps/Ecrans/ecran_demande_d_achat.png" alt="Nouvelle demande d'achat"></td>
<td><b>Validation par le responsable</b><br><img src="powerapps/Ecrans/ecran_validation_demande_d_achat.png" alt="Validation d'une demande"></td>
</tr>
<tr>
<td><b>Commande fournisseur (Acheteur)</b><br><img src="powerapps/Ecrans/ecran_commande_d_achat.png" alt="Création de commande"></td>
<td><b>Réception de la commande</b><br><img src="powerapps/Ecrans/ecran_reception_commande.png" alt="Réception"></td>
</tr>
</table>

<details>
<summary><b>La fiche d'une demande, selon le rôle et le statut (9 captures)</b></summary>

| Brouillon, vu par l'employé | Brouillon, vu par le responsable | En attente, vu par le responsable |
|---|---|---|
| <img src="powerapps/Ecrans/ecran_detail_demande_brouillon_pour_employe.png" alt="Brouillon employé"> | <img src="powerapps/Ecrans/ecran_detail_demande_brouillon_pour_responsable.png" alt="Brouillon responsable"> | <img src="powerapps/Ecrans/ecran_detail_demande_en_attente_pour_responsable.png" alt="En attente responsable"> |

| Approuvée, vue par le responsable | Approuvée, vue par l'acheteur | Refusée, vue par le responsable |
|---|---|---|
| <img src="powerapps/Ecrans/ecran_detail_demande_approuvee_pour_responsable.png" alt="Approuvée responsable"> | <img src="powerapps/Ecrans/ecran_detail_demande_approuvee_pour_acheteur.png" alt="Approuvée acheteur"> | <img src="powerapps/Ecrans/ecran_detail_demande_refusee_pour_responsable.png" alt="Refusée responsable"> |

| Commandée, vue par le responsable | Commandée, vue par l'acheteur | Reçue, vue par le responsable |
|---|---|---|
| <img src="powerapps/Ecrans/ecran_detail_demande_commandee_pour_responsable.png" alt="Commandée responsable"> | <img src="powerapps/Ecrans/ecran_detail_demande_commandee_pour_acheteur.png" alt="Commandée acheteur"> | <img src="powerapps/Ecrans/ecran_detail_demande_recue_pour_responsable.png" alt="Reçue responsable"> |

</details>

### Flux Power Automate

| Flux 1 : Approbation | Flux 2 : Notification | Flux 3 : Relance quotidienne | Flux 4 : Confirmation |
|---|---|---|---|
| <img src="powerautomate/Captures/Flux%201%20-%20Approbation%20demande.png" alt="Flux 1"> | <img src="powerautomate/Captures/Flux%202%20-%20Notification%20decision.png" alt="Flux 2"> | <img src="powerautomate/Captures/Flux%203%20-%20Relance%20quotidienne.png" alt="Flux 3"> | <img src="powerautomate/Captures/Flux4Confirmation.png" alt="Flux 4"> |

Les flux 1 à 3 suivent un modèle **Try / Catch** (« run after » sur `Failed` et `TimedOut`) : une erreur n'est jamais silencieuse, elle déclenche un e-mail d'échec et marque l'exécution en échec. Le flux 3 utilise des variables, une condition et une boucle, et lit son délai dans la table Configuration. Détail : [`powerautomate/README.md`](powerautomate/README.md).

### Rapport Power BI

<table>
<tr>
<td width="50%"><b>Vue d'ensemble</b><br><img src="powerbi/captures/Page1_Vue%20d%27ensemble.png" alt="Power BI, vue d'ensemble"></td>
<td width="50%"><b>Validations</b><br><img src="powerbi/captures/Page2_Validations.png" alt="Power BI, validations"></td>
</tr>
<tr>
<td><b>Commandes et fournisseurs</b><br><img src="powerbi/captures/Page3_Commandes%20et%20fournisseurs.png" alt="Power BI, commandes et fournisseurs"></td>
<td><b>Articles demandés</b><br><img src="powerbi/captures/Page4_Articles.png" alt="Power BI, articles"></td>
</tr>
</table>

### Dataverse : tables et API OData

<table>
<tr>
<td width="50%"><b>Les 7 tables de la solution</b><br><img src="docs/captures/tables.png" alt="Tables Dataverse"></td>
<td width="50%"><b>API web OData : fournisseurs en JSON</b><br><img src="docs/captures/tester%20l%27API%20web%20OData%28les%20fournisseurs%20en%20JSON%29.png" alt="API OData"></td>
</tr>
</table>

Les captures de preuve des 45 tests sont dans [`docs/captures/tests/`](docs/captures/tests/).

---

## 8. Vidéo de démonstration

<div align="center">

<a href="video/Demo_Gestion_Achats.mp4">
  <img src="video/miniature.png" alt="Miniature de la vidéo de démonstration" width="640">
</a>

**6 min 26 s · 1080p** · parcours complet Employé, Responsable, Acheteur, avec e-mails, approbation et Power BI

</div>

| Chapitre | Minute |
|---|---|
| Centre de pilotage et nouvelle demande | 0:05 |
| Brouillon, articles et soumission | 1:01 |
| Circuit d'approbation | 2:13 |
| Validation, motif obligatoire et refus | 3:28 |
| Commande et réception fournisseur | 4:30 |
| Relance automatique | 5:46 |
| Tableau de bord Power BI | 5:57 |

Les chapitres détaillés, avec les tests associés, sont dans [`video/README.md`](video/README.md).

---

## 9. Qualité : 45 tests

Chaque test est exécuté, marqué **OK** et accompagné d'une **capture de preuve**.

```mermaid
pie showData title Répartition des 45 tests (tous OK)
    "Règles métier Dataverse" : 8
    "Application Power Apps" : 17
    "Flux Power Automate" : 14
    "Rapport Power BI" : 6
```

| Famille | Tests | Exemples |
|---|---|---|
| Dataverse | D1 à D8 | Demande vide refusée, motif obligatoire, quantité ≥ 1, prix ≥ 0, numéros consécutifs, API OData |
| Power Apps | A1 à A17 | Écran Acheteur bloqué pour un employé, brouillon modifiable puis figé, refus sans motif bloqué, rendu téléphone et tablette |
| Power Automate | F1 à F14 | Confirmation, approbation, refus avec et sans motif, relance, **e-mail d'échec du bloc Catch**, historique des exécutions |
| Power BI | B1 à B6 | Chiffres des 4 pages, bascule Test / Dataverse, **sécurité par utilisateur (RLS)** |

Plan et résultats : [`docs/06-tests.md`](docs/06-tests.md).

---

## 10. Compétences démontrées

| Domaine | Ce que le projet prouve | Où le vérifier |
|---|---|---|
| **Analyse et conception** | Besoins (BF1 à BF14), règles de gestion, UML et **BPMN 2.0** | [`docs/`](docs/README.md), [section 2](#2-processus-métier-bpmn-20) |
| **Modélisation de données** | 7 tables relationnelles, colonnes formule, numérotation automatique | [`nav/`](nav/README.md), [`docs/03`](docs/03-modelisation.md) |
| **Sécurité** | Rôles Dataverse par niveau d'accès, règles métier serveur, RLS Power BI | [`docs/05`](docs/05-securite-et-regles-metier.md) |
| **Développement low-code** | Application Canvas de 7 écrans, formules Power Fx, appel de flux depuis l'application | [`powerapps/`](powerapps/README.md) |
| **Automatisation** | Approbation, déclencheurs Dataverse, planification, Try / Catch, variables, boucles | [`powerautomate/`](powerautomate/README.md) |
| **Business Intelligence** | Modèle en étoile, 23 mesures DAX, source OData, rapport en mode projet `.pbip` | [`powerbi/`](powerbi/README.md) |
| **Qualité** | 45 tests avec preuves, jeu de données couvrant tous les statuts | [`docs/06`](docs/06-tests.md) |
| **Méthode et outils** | Git par branches, Pull Requests, versions de solution, Kanban GitHub | [Section 11](#11-gestion-de-projet) |
| **Communication** | Rapport de 35 pages, soutenance de 38 diapositives, vidéo chapitrée, guide utilisateur | [Section 12](#12-contenu-du-dépôt-et-livrables) |
| **Résolution de problèmes** | Blocage de NAV constaté, diagnostiqué, puis remplacement argumenté par Dataverse | [Section 4](#4-choix-technologique--dataverse-à-la-place-de-dynamics-nav) |

---

## 11. Gestion de projet

- **Dépôt** de l'organisation du cours (ERP-IGL5), nommé selon la convention `nom-prenom-projet-erp`.
- **Une branche par fonctionnalité** (`feature/analyse-besoins`, `feature/dataverse-parametrage`, `feature/dataverse-securite`, `feature/powerapps`, `feature/power-automate`, `feature/powerbi`, `feature/tests` et des branches `docs/...`), **fusionnées par Pull Requests**.
- **Plus de 40 commits** depuis le 5 décembre 2026, aux messages explicites (`feat:`, `docs:`, `test:`).
- **Kanban GitHub** « Suivi du projet - Gestion des achats » (Backlog, À faire, En cours, En revue, Terminé), avec une Issue par tâche.
- **Solution versionnée** : un export à chaque évolution significative.

```mermaid
timeline
    title Versions de la solution Dataverse
    6 décembre : v1.0.0.0 - 6 tables, relations, listes de choix
    8 décembre : v1.0.1.0 - rôles de sécurité, règles métier, utilisateurs applicatifs
    13 décembre : v1.0.2.0 - application Canvas Power Apps
    14 décembre : v1.0.3.0 - 4 flux Power Automate
    17 décembre : v1.0.4.0 - règles métier activées, flux 4 relié à l'application
```

---

## 12. Contenu du dépôt et livrables

```
ghourabi-fida-gestion-achats/
├── README.md              Ce fichier
├── docs/                  Analyse, cahier des charges, modélisation, jeu de test, sécurité, tests, guide utilisateur
│   ├── diagrammes/        Cas d'utilisation, processus, statuts, données, et processus BPMN 2.0 (.bpmn, .svg, .png)
│   ├── captures/          Tables Dataverse, API OData, preuves des 45 tests
│   └── assets/            Bannière animée du README
├── nav/                   Solution Dataverse, versions 1.0.0.0 à 1.0.4.0
├── powerapps/             Application Canvas (.msapp, sources YAML, captures)
├── powerautomate/         Les 4 flux (JSON, captures, description)
├── powerbi/               Rapport (.pbix, projet .pbip, jeu de test CSV)
├── rapport/               Rapport final (PDF, 35 pages)
├── presentation/          Support de soutenance (38 diapositives)
└── video/                 Vidéo de démonstration (MP4), miniature, aperçu animé
```

| Livrable | Emplacement |
|---|---|
| Solution fonctionnelle (Dataverse, Power Apps, Power Automate, Power BI) | [`nav/`](nav/README.md), [`powerapps/`](powerapps/README.md), [`powerautomate/`](powerautomate/README.md), [`powerbi/`](powerbi/README.md) |
| Documentation technique | [`docs/`](docs/README.md) et les README de chaque dossier |
| Guide utilisateur | [`docs/07-guide-utilisateur.md`](docs/07-guide-utilisateur.md) |
| Modélisation, dont processus BPMN | [`docs/03-modelisation.md`](docs/03-modelisation.md), [`docs/diagrammes/`](docs/diagrammes/) |
| Rapport (PDF) | [`rapport/`](rapport/README.md) |
| Support de présentation | [`presentation/`](presentation/README.md) |
| Vidéo de démonstration | [`video/`](video/README.md) |
| Soutenance individuelle avec démonstration en direct | Scénario dans [`presentation/README.md`](presentation/README.md) |

<details>
<summary><b>Correspondance avec les exigences du sujet</b></summary>

| Exigence | Réalisation |
|---|---|
| Analyse et modélisation du processus | [`docs/01`](docs/01-analyse-des-besoins.md) à [`docs/03`](docs/03-modelisation.md), BPMN 2.0 |
| Paramétrage et développements ERP | [`nav/`](nav/README.md), [`docs/05`](docs/05-securite-et-regles-metier.md) |
| Application Power Apps, au moins 4 écrans | **7 écrans** |
| Au moins 3 flux Power Automate, gestion des erreurs | **4 flux**, Try / Catch |
| Un état utile au métier | Rapport Power BI de 4 pages |
| Intégration cohérente entre les outils | Dataverse partagé, flux déclenchés par les données et par l'application |
| Bonus | Power BI, Dataverse, flux lancé depuis Power Apps, jeu de test documenté, filtrage par utilisateur |

</details>

---

## 13. Pistes d'évolution

Le périmètre exclut volontairement la facturation, la comptabilité, les stocks et les appels d'offres. Les évolutions naturelles seraient :

- **Validation à plusieurs niveaux** selon le montant de la demande.
- **Notifications Teams** en complément des e-mails.
- **Rapprochement commande, réception et facture**, vers la comptabilité fournisseurs.
- **Alertes Power BI** sur les délais de décision et de livraison.
- **Déploiement ALM** : solutions gérées et pipelines entre environnements de développement, de test et de production.

---

## 14. Ressources externes

- [Power Apps Canvas](https://learn.microsoft.com/fr-fr/power-apps/maker/canvas-apps/) · [Connecteur Dataverse](https://learn.microsoft.com/fr-fr/power-apps/maker/canvas-apps/connections/connection-common-data-service)
- [Power Automate](https://learn.microsoft.com/fr-fr/power-automate/getting-started) · [Approbations](https://learn.microsoft.com/fr-fr/power-automate/get-started-approvals) · [Gestion des erreurs](https://learn.microsoft.com/fr-fr/power-automate/error-handling)
- [Power BI Desktop](https://learn.microsoft.com/fr-fr/power-bi/fundamentals/desktop-what-is-desktop) · [Connecter Power BI à Dataverse](https://learn.microsoft.com/fr-fr/power-apps/maker/data-platform/data-platform-powerbi-connector) · [Projets PBIP](https://learn.microsoft.com/fr-fr/power-bi/developer/projects/projects-overview)
- [API web Dataverse (OData)](https://learn.microsoft.com/fr-fr/power-apps/developer/data-platform/webapi/overview)
- [Schémas du format de rapport PBIR](https://github.com/microsoft/json-schemas)
- [BPMN 2.0, spécification OMG](https://www.omg.org/spec/BPMN/2.0/) · [bpmn.io](https://bpmn.io/)
- [Mermaid](https://mermaid.js.org/), les diagrammes du README sont affichés directement par GitHub.

---

<div align="center">

**Fida Ghourabi** · Cycle d'ingénieur en génie logiciel, FST · Module ERP, IGL5

<sub>Projet pédagogique réalisé pour une entreprise fictive. Toutes les données sont fictives.</sub>

</div>
