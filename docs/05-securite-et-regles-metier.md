# Sécurité, rôles et règles métier

**Projet :** Gestion des demandes d'achat avec validation
**Auteur :** Fida Ghourabi
**Date :** 6 décembre 2026

Ce document décrit comment les règles de gestion (RG1 à RG8) et les rôles (Employé, Responsable, Acheteur) sont appliqués dans la couche Dataverse. La sécurité repose sur **trois mécanismes complémentaires** :

| Mécanisme | Où il agit | Ce qu'il garantit |
|---|---|---|
| **Rôles de sécurité Dataverse** | Côté serveur, par table et par propriétaire | Qui peut créer, lire, modifier, supprimer quelles tables |
| **Table « Utilisateur applicatif »** | Application Power Apps | Le rôle métier de la personne connectée, donc les écrans et boutons affichés |
| **Règles métier et validations de colonnes** | Côté serveur, à l'enregistrement | Les données invalides sont refusées, quel que soit l'outil utilisé (application, flux, API) |

---

## 1. Table « Utilisateur applicatif »

### 1.1 Pourquoi cette table

Dans ce projet, un seul compte de développement est disponible, ce qui ne permet pas de tester trois rôles avec trois connexions différentes. L'application détermine donc le rôle métier de l'utilisateur connecté en cherchant son adresse e-mail dans cette table. Un profil **Administrateur** permet en plus de simuler les trois rôles pendant la démonstration.

C'est aussi un point de sécurité : une personne qui n'est pas dans la table n'a **aucun accès** aux écrans de l'application.

### 1.2 Colonnes

| Colonne | Type de données | Obligatoire |
|---|---|---|
| Nom (colonne principale) | Texte | oui |
| E-mail | Texte, format e-mail | oui |
| Rôle | Option (liste « Rôle applicatif ») : Employé, Responsable, Acheteur, Administrateur | oui |

### 1.3 Lignes de démonstration

| Nom | E-mail | Rôle |
|---|---|---|
| Fida Ghourabi (développeur) | adresse du compte scolaire du développeur | Administrateur |
| Employé démo | employe.production@atlas-mobilier.example | Employé |
| Responsable démo | responsable.production@atlas-mobilier.example | Responsable |
| Acheteur démo | acheteur@atlas-mobilier.example | Acheteur |

Le profil **Administrateur** n'est pas un quatrième rôle métier : c'est un profil technique réservé au développeur, qui peut choisir le rôle simulé dans l'application.

---

## 2. Rôles de sécurité Dataverse

Trois rôles personnalisés sont créés dans l'environnement :

- **Achats - Employé**
- **Achats - Responsable**
- **Achats - Acheteur**

### 2.1 Légende

- **U** : niveau d'accès **Utilisateur** (l'utilisateur ne voit que les enregistrements dont il est propriétaire).
- **O** : niveau d'accès **Organisation** (tous les enregistrements).
- **-** : aucun accès.
- **Ajouter** et **Ajouter à** sont les privilèges nécessaires pour relier deux enregistrements par une colonne de type Recherche (par exemple, une ligne de demande vers sa demande).

### 2.2 Rôle « Achats - Employé »

| Table | Créer | Lire | Écrire | Supprimer | Ajouter | Ajouter à |
|---|---|---|---|---|---|---|
| Demande d'achat | U | U | U | U | U | U |
| Ligne de demande | U | U | U | U | U | U |
| Article | - | O | - | - | - | O |
| Fournisseur | - | O | - | - | - | - |
| Commande d'achat | - | - | - | - | - | - |
| Configuration | - | - | - | - | - | - |
| Utilisateur applicatif | - | O | - | - | - | - |

### 2.3 Rôle « Achats - Responsable »

| Table | Créer | Lire | Écrire | Supprimer | Ajouter | Ajouter à |
|---|---|---|---|---|---|---|
| Demande d'achat | - | O | O | - | - | - |
| Ligne de demande | - | O | - | - | - | - |
| Article | - | O | - | - | - | - |
| Fournisseur | - | O | - | - | - | - |
| Commande d'achat | - | O | - | - | - | - |
| Configuration | - | O | - | - | - | - |
| Utilisateur applicatif | - | O | - | - | - | - |

### 2.4 Rôle « Achats - Acheteur »

| Table | Créer | Lire | Écrire | Supprimer | Ajouter | Ajouter à |
|---|---|---|---|---|---|---|
| Demande d'achat | - | O | O | - | - | O |
| Ligne de demande | - | O | - | - | - | - |
| Article | O | O | O | O | - | O |
| Fournisseur | O | O | O | O | - | O |
| Commande d'achat | O | O | O | O | O | O |
| Configuration | - | O | - | - | - | - |
| Utilisateur applicatif | - | O | - | - | - | - |

### 2.5 Limites des rôles de sécurité

Un rôle de sécurité agit **par table et par propriétaire**. Il ne sait pas restreindre l'accès selon la valeur d'une colonne (par exemple « l'acheteur ne modifie que le statut »). Ces restrictions plus fines sont donc appliquées par :

- l'**application Power Apps** (boutons et écrans selon le rôle),
- les **règles métier** (section 3),
- les **flux Power Automate** (vérification du statut avant chaque transition).

Le filtrage « un employé ne voit que ses demandes » est assuré à deux niveaux : par le niveau d'accès **Utilisateur** du rôle Employé (côté serveur), et par un filtre sur la colonne Demandeur dans l'application.

---

## 3. Règles métier et validations

### 3.1 Règles métier Dataverse (étendue : Table, donc appliquées côté serveur)

Une règle métier dont l'étendue est « Table » s'applique à toutes les écritures : application Canvas, flux Power Automate et API.

| Règle | Condition | Action | Règle de gestion couverte |
|---|---|---|---|
| **Motif obligatoire en cas de refus** | Statut = Refusée **et** Motif de décision ne contient pas de données | Afficher le message d'erreur « Le motif est obligatoire en cas de refus. » sur Motif de décision | RG3 |
| **Demande vide interdite** | Statut = En attente **et** Montant total inférieur ou égal à 0 | Afficher le message d'erreur « Une demande doit contenir au moins une ligne pour être soumise. » sur Montant total | RG1 |

Une règle métier qui affiche un message d'erreur empêche l'enregistrement : la transaction est annulée.

### 3.2 Validations de colonnes

| Table | Colonne | Validation |
|---|---|---|
| Ligne de demande | Quantité | Valeur minimale 1 |
| Ligne de demande | Prix unitaire | Valeur minimale 0 |
| Article | Prix unitaire estimé | Valeur minimale 0 |
| Demande d'achat | Montant total | Valeur minimale 0 |

### 3.3 Où chaque règle de gestion est appliquée

| Règle | Mécanisme principal |
|---|---|
| RG1 : au moins une ligne pour soumettre | Règle métier « Demande vide interdite » et vérification dans l'application |
| RG2 : modification et suppression réservées au demandeur, en Brouillon | Rôle Employé (niveau Utilisateur) et boutons de l'application affichés seulement en Brouillon |
| RG3 : motif obligatoire pour un refus | Règle métier « Motif obligatoire en cas de refus » |
| RG4 : commande uniquement depuis une demande approuvée | Application (le bouton n'existe que sur les demandes Approuvées) et flux |
| RG5 : montant total égal à la somme des lignes | Colonne formule « Montant de ligne », total calculé dans l'application à chaque modification des lignes |
| RG6 : relance après 3 jours | Flux planifié Power Automate, qui lit le délai dans la table Configuration |
| RG7 : numérotation automatique | Colonnes à numérotation automatique DA-xxxx et CA-xxxx |
| RG8 : cycle de vie du statut | Application et flux (transitions autorisées uniquement) |