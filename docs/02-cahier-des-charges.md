# Cahier des charges

**Projet :** Gestion des demandes d'achat avec validation
**Auteur :** Fida Ghourabi
**Module :** ERP, IGL5
**Version :** 1.0, 5 décembre 2026

---

## 1. Présentation du projet

Ce projet consiste à concevoir une solution de gestion intégrée pour **Atlas Mobilier SARL**, une PME tunisienne de mobilier de bureau (environ 85 employés). La solution permet de gérer le **cycle d'achat complet** : demande d'achat, validation par un responsable, commande auprès d'un fournisseur, puis réception.

Elle repose sur trois outils de la Microsoft Power Platform :

- **Dataverse** pour stocker les données (rôle de l'ERP),
- **Power Apps** pour l'interface utilisateur,
- **Power Automate** pour les automatisations (approbation, notifications, relances).

Un rapport **Power BI** fournit l'état de suivi utile au métier.

**Objectif principal :** remplacer les demandes d'achat par e-mail et Excel par un processus unique, traçable et automatisé.

Le contexte détaillé, les problèmes constatés, les besoins (BF1 à BF14) et les règles de gestion (RG1 à RG8) sont décrits dans le document [01-analyse-des-besoins.md](01-analyse-des-besoins.md).

## 2. Périmètre

**Inclus :** création, modification, suppression et suivi des demandes ; validation ; commandes ; réceptions ; notifications ; relances ; tableau de bord.

**Exclu :** facturation, paiement, comptabilité, gestion des stocks, appels d'offres.

## 3. Fonctionnalités par rôle

### Employé
- Créer une demande d'achat avec plusieurs lignes d'articles
- Modifier ou supprimer sa demande tant qu'elle est en Brouillon
- Soumettre la demande pour validation
- Consulter la liste de ses demandes et leur statut
- Recevoir un e-mail de décision

### Responsable
- Consulter les demandes en attente de validation
- Approuver une demande
- Refuser une demande, avec un motif obligatoire
- Recevoir un e-mail à chaque nouvelle demande soumise, et une relance si elle reste en attente
- Consulter le tableau de bord (demandes par statut, montants par département)

### Acheteur
- Consulter les demandes approuvées
- Créer une commande d'achat à partir d'une demande approuvée, en choisissant un fournisseur
- Enregistrer la réception d'une commande

## 4. Cycle de vie d'une demande

```
Brouillon  →  En attente  →  Approuvée  →  Commandée  →  Reçue
                   │
                   └──────→  Refusée (motif obligatoire)
```

| Statut | Signification | Qui le déclenche |
|---|---|---|
| Brouillon | La demande est en cours de rédaction | Employé (création) |
| En attente | La demande attend la décision du responsable | Employé (soumission) |
| Approuvée | Le responsable a accepté | Responsable |
| Refusée | Le responsable a refusé, avec un motif | Responsable |
| Commandée | Une commande d'achat a été créée | Acheteur |
| Reçue | La marchandise a été reçue | Acheteur |

## 5. Modèle de données prévu

Toutes les tables sont créées dans **Dataverse**, au sein d'une même solution.

### Fournisseur
| Colonne | Type | Remarque |
|---|---|---|
| Nom | Texte | Colonne principale |
| E-mail | Texte | |
| Téléphone | Texte | |
| Ville | Texte | |

### Article
| Colonne | Type | Remarque |
|---|---|---|
| Désignation | Texte | Colonne principale |
| Code | Texte | Exemple : ART-001 |
| Prix unitaire estimé | Nombre décimal (DT) | |
| Unité | Choix | Pièce, kg, litre, mètre |

### Demande d'achat
| Colonne | Type | Remarque |
|---|---|---|
| Numéro | Numérotation automatique | Format DA-0001 (RG7) |
| Demandeur | Texte | Adresse e-mail de l'employé |
| Département | Choix | Production, Maintenance, Administration, Commercial |
| Date de demande | Date | |
| Statut | Choix | Brouillon, En attente, Approuvée, Refusée, Commandée, Reçue |
| Montant total | Nombre décimal (DT) | Somme des lignes (RG5) |
| Date de soumission | Date et heure | Sert au calcul du délai de relance (RG6) |
| Motif de décision | Texte | Obligatoire en cas de refus (RG3) |
| Date de décision | Date et heure | |

### Ligne de demande
| Colonne | Type | Remarque |
|---|---|---|
| Demande | Relation (plusieurs-à-un) | Vers Demande d'achat |
| Article | Relation (plusieurs-à-un) | Vers Article |
| Quantité | Nombre entier | |
| Prix unitaire | Nombre décimal (DT) | Repris de l'article, modifiable |
| Montant de ligne | Nombre décimal (DT), formule | Quantité × prix unitaire |

### Commande d'achat
| Colonne | Type | Remarque |
|---|---|---|
| Numéro | Numérotation automatique | Format CA-0001 (RG7) |
| Demande | Relation (plusieurs-à-un) | Vers Demande d'achat |
| Fournisseur | Relation (plusieurs-à-un) | Vers Fournisseur |
| Date de commande | Date | |
| Date de réception | Date | Renseignée à la réception |
| Statut | Choix | Commandée, Reçue |

### Configuration
| Colonne | Type | Remarque |
|---|---|---|
| Nom du paramètre | Texte | Colonne principale |
| Valeur | Texte | Exemple : délai de relance = 3 (jours) |

Cette table sert de **paramétrage** : le délai de relance se modifie sans toucher aux flux.

### Utilisateur applicatif
| Colonne | Type | Remarque |
|---|---|---|
| Nom | Texte | Colonne principale |
| E-mail | Texte, format e-mail | Adresse de la personne, obligatoire |
| Rôle | Choix | Employé, Responsable, Acheteur, Administrateur. Obligatoire |

Cette table associe l'adresse e-mail d'une personne à son rôle métier. L'application Power Apps la consulte à l'ouverture pour déterminer le rôle de l'utilisateur connecté et n'afficher que les écrans et les boutons qui lui sont autorisés. Une personne absente de la table n'a aucun accès. Le profil Administrateur est un profil technique réservé au développeur : il permet de simuler les trois rôles métier pendant la démonstration, puisqu'un seul compte de développement est disponible.
## 6. Architecture technique

```
Utilisateur (navigateur, tablette, téléphone)
        │
   Power Apps (application Canvas)
        │
   Dataverse (tables, rôles de sécurité, règles métier)  ──→  API web (OData)
        │                                                           │
   Power Automate (approbation, notification, relance)        Power BI (rapport)
```

| Composant | Rôle |
|---|---|
| Dataverse | Stockage des données, règles métier, sécurité par rôle |
| Power Apps | Interface : saisie, consultation, validation |
| Power Automate | Circuit d'approbation, e-mails, relances planifiées |
| Power BI | Tableau de bord utile au métier |
| API web Dataverse | Accès aux données au format OData |

## 7. Choix technologique : Dataverse à la place de Dynamics NAV

Le sujet prévoyait Microsoft Dynamics NAV comme composante ERP. J'ai d'abord tenté de l'installer en local (NAV 2018, version démo). SQL Server et la base de démonstration CRONUS se sont installés, mais le **service NAV Server n'a jamais pu démarrer** de façon stable :

- avec le compte de service par défaut, l'installateur échouait avec l'erreur Windows Installer 1920, puis le service échouait avec l'erreur 1068 ;
- après passage du service sur le compte « Système local », le serveur démarrait mais **SQL Server refusait sa connexion** à la base de démonstration, puis le serveur s'arrêtait.

Aucune indication d'installation n'avait été fournie, et ce produit est ancien (NAV 2018 précède Windows 11, sur lequel il n'est pas officiellement pris en charge).

Mon enseignant m'a indiqué que l'usage de NAV n'était pas nécessaire et que je pouvais utiliser l'essai gratuit de **Dynamics 365 Sales** avec son environnement **Dataverse**. J'ai donc créé un environnement d'essai le 5 décembre 2026. **Dataverse joue le rôle de couche de données de l'ERP**.

## 8. Équivalences avec les exigences du sujet

| Exigence du sujet (NAV) | Réalisation avec Dataverse |
|---|---|
| Modélisation du processus | Diagrammes : cas d'utilisation, processus, modèle de données |
| Paramétrage : données de base | Tables Fournisseur et Article avec données fictives |
| Séries de numéros | Colonnes à numérotation automatique (DA-0001, CA-0001) |
| Configuration | Table Configuration (délai de relance) |
| Journaux | Dates de soumission, de décision et de réception sur chaque enregistrement |
| Au moins 3 objets personnalisés (Table, Page, Codeunit, Report) | Tables personnalisées, formulaires et vues, règles métier, rapport Power BI |
| Rôles et permissions | Rôles de sécurité Dataverse (Employé, Responsable, Acheteur) et table Utilisateur applicatif pour le rôle dans l'application |
| Web Services OData | API web Dataverse (OData), testée dans le navigateur |
| Un état (Report) utile au métier | Rapport Power BI |

## 9. Exigences sur Power Apps et Power Automate

**Power Apps (application Canvas) :**
- au moins 4 écrans : accueil, liste des demandes, formulaire de demande, validation
- consultation, création, modification et suppression
- affichage conditionnel selon le rôle
- interface utilisable sur mobile ou tablette
- contrôles nommés clairement (galDemandes, btnApprouver, etc.)

**Power Automate (au moins 3 flux) :**
- flux d'**approbation** : circuit de validation par le responsable
- flux de **notification** : e-mail au demandeur après la décision
- flux **planifié** : relance quotidienne des demandes en attente depuis plus de 3 jours
- gestion des erreurs (Scope Try / Catch avec « run after »), conditions, boucle et variable

## 10. Bonus visés

- Rapport Power BI (tableau de bord)
- Dataverse comme source de données
- Déclenchement d'un flux depuis Power Apps (bouton « Soumettre »)
- Jeu de données de test documenté
- Filtrage des données par utilisateur (un employé ne voit que ses demandes)

## 11. Livrables et planning

| Date | Livrable |
|---|---|
| 6 déc. | Analyse des besoins et cahier des charges |
| 7 déc. | Diagrammes et modèle de données |
| 8 à 9 déc. | Solution Dataverse : tables, rôles, règles |
| 10 déc. | Application Power Apps |
| 11 déc. | Flux Power Automate et rapport Power BI |
| 12 déc. | Tests et documentation |
| 13 déc. | Rapport PDF |
| 14 déc. | Présentation et vidéo de démonstration (5 à 8 minutes) |
| 15 déc. | Soutenance individuelle avec démonstration en direct |

Le suivi est assuré par le tableau Kanban GitHub « Suivi du projet - Gestion des achats ».