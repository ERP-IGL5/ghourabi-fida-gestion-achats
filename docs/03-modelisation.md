# Modélisation du processus

**Projet :** Gestion des demandes d'achat avec validation
**Auteur :** Fida Ghourabi
**Module :** ERP, IGL5
**Date :** 5 décembre 2026

Ce document regroupe les quatre éléments de modélisation du projet :

1. le diagramme de cas d'utilisation,
2. le diagramme de processus (flux de la demande d'achat) et le cycle de vie des statuts,
3. le modèle de données,
4. la matrice des rôles et des permissions.

Les diagrammes sont écrits en **Mermaid**, un langage de description de schémas que GitHub affiche directement. Les versions dessinées avec draw.io (fichiers `.drawio` et images `.png`) sont dans le dossier [`diagrammes`](diagrammes/).

---

## 1. Diagramme de cas d'utilisation

Il montre **qui fait quoi** avec le système. Les acteurs humains sont l'Employé, le Responsable et l'Acheteur. Le Système représente les automatisations Power Automate.

```mermaid
flowchart LR
    EMP["Employé"]
    RESP["Responsable"]
    ACH["Acheteur"]
    SYS["Système (Power Automate)"]

    subgraph APP["Application de gestion des achats"]
        UC1(["Créer une demande<br/>d'achat"])
        UC2(["Modifier ou supprimer<br/>un brouillon"])
        UC3(["Soumettre une demande"])
        UC4(["Consulter mes<br/>demandes"])
        UC5(["Consulter les demandes<br/>en attente"])
        UC6(["Approuver une<br/>demande"])
        UC7(["Refuser une demande<br/>avec motif"])
        UC8(["Consulter les demandes<br/>approuvées"])
        UC9(["Créer une commande<br/>d'achat"])
        UC10(["Enregistrer la<br/>réception"])
        UC11(["Consulter le tableau<br/>de bord"])
        UC12(["Notifier le responsable<br/>et le demandeur"])
        UC13(["Relancer les demandes<br/>en attente"])
    end

    EMP --- UC1
    EMP --- UC2
    EMP --- UC3
    EMP --- UC4
    RESP --- UC5
    RESP --- UC6
    RESP --- UC7
    RESP --- UC11
    ACH --- UC8
    ACH --- UC9
    ACH --- UC10
    SYS --- UC12
    SYS --- UC13
    UC3 -.->|déclenche| UC12
    UC6 -.->|déclenche| UC12
    UC7 -.->|déclenche| UC12
```

**Description des cas d'utilisation**

| Code | Cas d'utilisation | Acteur | Besoins couverts |
|---|---|---|---|
| UC1 | Créer une demande d'achat avec ses lignes | Employé | BF1 |
| UC2 | Modifier ou supprimer un brouillon | Employé | BF2 |
| UC3 | Soumettre une demande pour validation | Employé | BF3 |
| UC4 | Consulter mes demandes et leur statut | Employé | BF4, BF5 |
| UC5 | Consulter les demandes en attente | Responsable | BF6 |
| UC6 | Approuver une demande | Responsable | BF7 |
| UC7 | Refuser une demande, avec motif obligatoire | Responsable | BF7 |
| UC8 | Consulter les demandes approuvées | Acheteur | BF9 |
| UC9 | Créer une commande à partir d'une demande approuvée | Acheteur | BF10 |
| UC10 | Enregistrer la réception d'une commande | Acheteur | BF11 |
| UC11 | Consulter le tableau de bord | Responsable | BF13 |
| UC12 | Envoyer les notifications (soumission, décision) | Système | BF5, BF8 |
| UC13 | Relancer les demandes en attente depuis plus de 3 jours | Système | BF12 |

---

## 2. Diagramme de processus

### 2.1 Flux d'une demande d'achat (par rôle)

Chaque bloc représente un acteur. Le flux va de la création de la demande à la réception de la marchandise.

```mermaid
flowchart TD
    subgraph EMP["Employé"]
        A(["Début"]) --> B["Créer la demande<br/>Statut : Brouillon"]
        B --> C["Ajouter les lignes<br/>d'articles"]
        C --> D["Soumettre la demande"]
    end

    subgraph SYS["Système (Power Automate)"]
        E["Statut :<br/>En attente"]
        F["Notifier le<br/>responsable"]
        R["Relance quotidienne<br/>si attente supérieure<br/>à 3 jours"]
        N1["Notifier l'employé<br/>Demande approuvée"]
        N2["Notifier l'employé<br/>Demande refusée<br/>avec motif"]
    end

    subgraph RESP["Responsable"]
        G{"Décision ?"}
        H["Approuver"]
        I["Refuser et saisir<br/>le motif"]
    end

    subgraph ACH["Acheteur"]
        K["Créer la commande d'achat<br/>Choisir le fournisseur"]
        L["Statut :<br/>Commandée"]
        M["Enregistrer<br/>la réception"]
        O["Statut :<br/>Reçue"]
    end

    D --> E --> F --> G
    R -.-> G
    G -->|Approuvée| H --> N1 --> K --> L --> M --> O --> Z(["Fin"])
    G -->|Refusée| I --> N2 --> Y(["Fin"])
```

### 2.2 Cycle de vie des statuts d'une demande

```mermaid
stateDiagram-v2
    [*] --> Brouillon
    state "En attente" as EnAttente
    state "Approuvée" as Approuvee
    state "Refusée" as Refusee
    state "Commandée" as Commandee
    state "Reçue" as Recue

    Brouillon --> EnAttente : Soumettre
    EnAttente --> Approuvee : Approuver
    EnAttente --> Refusee : Refuser avec motif
    Approuvee --> Commandee : Créer la commande
    Commandee --> Recue : Enregistrer la réception
    Refusee --> [*]
    Recue --> [*]
```

| Statut | Transition vers | Déclencheur | Règle |
|---|---|---|---|
| Brouillon | En attente | L'employé soumet | RG1 : au moins une ligne |
| En attente | Approuvée | Le responsable approuve | |
| En attente | Refusée | Le responsable refuse | RG3 : motif obligatoire |
| Approuvée | Commandée | L'acheteur crée la commande | RG4 : uniquement depuis une demande approuvée |
| Commandée | Reçue | L'acheteur enregistre la réception | |

---

## 3. Modèle de données

### 3.1 Diagramme entité-relation

```mermaid
erDiagram
    FOURNISSEUR ||--o{ COMMANDE_ACHAT : "reçoit"
    DEMANDE_ACHAT ||--o{ LIGNE_DEMANDE : "contient"
    ARTICLE ||--o{ LIGNE_DEMANDE : "est demandé dans"
    DEMANDE_ACHAT ||--o| COMMANDE_ACHAT : "donne lieu à"

    FOURNISSEUR {
        string nom PK
        string email
        string telephone
        string ville
    }
    ARTICLE {
        string designation PK
        string code
        decimal prix_unitaire_estime
        string unite
    }
    DEMANDE_ACHAT {
        string numero PK "DA-0001"
        string demandeur
        string departement
        date date_demande
        string statut
        decimal montant_total
        datetime date_soumission
        string motif_decision
        datetime date_decision
    }
    LIGNE_DEMANDE {
        string demande FK
        string article FK
        int quantite
        decimal prix_unitaire
        decimal montant_ligne
    }
    COMMANDE_ACHAT {
        string numero PK "CA-0001"
        string demande FK
        string fournisseur FK
        date date_commande
        date date_reception
        string statut
    }
    CONFIGURATION {
        string nom_parametre PK
        string valeur
    }
```

La table **Configuration** n'est liée à aucune autre : elle stocke des paramètres (par exemple le délai de relance, fixé à 3 jours) que les flux lisent.

### 3.2 Relations

| Relation | Cardinalité | Explication |
|---|---|---|
| Demande d'achat vers Ligne de demande | 1 à plusieurs | Une demande contient une ou plusieurs lignes |
| Article vers Ligne de demande | 1 à plusieurs | Un article peut apparaître dans plusieurs demandes |
| Demande d'achat vers Commande d'achat | 1 à 0 ou 1 | Une demande approuvée donne lieu à une seule commande |
| Fournisseur vers Commande d'achat | 1 à plusieurs | Un fournisseur peut recevoir plusieurs commandes |

### 3.3 Valeurs des colonnes de type Choix

| Colonne | Valeurs |
|---|---|
| Demande d'achat, Statut | Brouillon, En attente, Approuvée, Refusée, Commandée, Reçue |
| Demande d'achat, Département | Production, Maintenance, Administration, Commercial |
| Commande d'achat, Statut | Commandée, Reçue |
| Article, Unité | Pièce, kg, litre, mètre |

---

## 4. Matrice des rôles et des permissions

**Légende :** C = Créer, L = Lire, M = Modifier, S = Supprimer, « aucun » = pas d'accès.
La mention « les siennes » signifie que l'utilisateur ne voit que les enregistrements qu'il a créés.

### 4.1 Permissions sur les tables Dataverse

| Table | Employé | Responsable | Acheteur |
|---|---|---|---|
| Demande d'achat | C, L (les siennes), M et S (les siennes, en Brouillon) | L (toutes), M (statut, motif et date de décision uniquement) | L (approuvées et suivantes), M (statut Commandée uniquement) |
| Ligne de demande | C, L, M, S (celles de ses brouillons) | L | L |
| Article | L | L | C, L, M, S |
| Fournisseur | L | L | C, L, M, S |
| Commande d'achat | aucun | L | C, L, M, S |
| Configuration | aucun | L | L |

### 4.2 Fonctions de l'application Power Apps par rôle

| Écran ou fonction | Employé | Responsable | Acheteur |
|---|---|---|---|
| Écran d'accueil | oui | oui | oui |
| Liste de mes demandes | oui | oui | oui |
| Formulaire de demande (création, modification) | oui | non | non |
| Bouton Soumettre | oui | non | non |
| Bouton Supprimer (brouillon) | oui | non | non |
| Écran de validation | non | oui | non |
| Boutons Approuver et Refuser | non | oui | non |
| Écran des commandes | non | non | oui |
| Bouton Créer une commande | non | non | oui |
| Bouton Enregistrer la réception | non | non | oui |
| Tableau de bord | non | oui | non |

### 4.3 Rôles de sécurité Dataverse à créer

| Rôle de sécurité | Description |
|---|---|
| Achats - Employé | Droits de l'employé du tableau 4.1, niveau d'accès « Utilisateur » (ses propres enregistrements) |
| Achats - Responsable | Droits du responsable, niveau d'accès « Organisation » en lecture |
| Achats - Acheteur | Droits de l'acheteur, niveau d'accès « Organisation » |

---

## 5. Correspondance entre besoins, cas d'utilisation et tables

| Besoin | Cas d'utilisation | Tables concernées |
|---|---|---|
| BF1 à BF4 | UC1 à UC4 | Demande d'achat, Ligne de demande, Article |
| BF5, BF8 | UC12 | Demande d'achat |
| BF6, BF7 | UC5 à UC7 | Demande d'achat |
| BF9 à BF11 | UC8 à UC10 | Demande d'achat, Commande d'achat, Fournisseur |
| BF12 | UC13 | Demande d'achat, Configuration |
| BF13 | UC11 | Demande d'achat |
| BF14 | (toute l'application) | Rôles de sécurité |