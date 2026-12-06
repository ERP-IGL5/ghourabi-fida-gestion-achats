# Jeu de données de test

**Projet :** Gestion des demandes d'achat avec validation
**Auteur :** Fida Ghourabi
**Date :** 5 décembre 2026

Toutes les données ci-dessous sont **fictives**. Les adresses e-mail utilisent le domaine `.example`, réservé aux exemples : elles ne correspondent à aucune personne ou entreprise réelle. Les montants sont en dinars tunisiens (DT).

Ce jeu de données couvre **les six statuts** d'une demande et les deux statuts d'une commande, afin de tester tous les écrans, les flux et le rapport Power BI.

---

## 1. Fournisseurs (5)

| Nom | E-mail | Téléphone | Ville |
|---|---|---|---|
| Tunis Bois SARL | contact@tunisbois.example | 71 000 001 | Tunis |
| Sfax Quincaillerie | ventes@sfaxquinc.example | 74 000 002 | Sfax |
| Sousse Peintures | info@soussepeintures.example | 73 000 003 | Sousse |
| Bureautique Plus | commandes@bureautiqueplus.example | 71 000 004 | Ariana |
| Méca Pièces Tunisie | achats@mecapieces.example | 71 000 005 | Ben Arous |

## 2. Articles (10)

| Code | Désignation | Prix unitaire estimé (DT) | Unité |
|---|---|---|---|
| ART-001 | Planche de chêne 2 m | 85,000 | Pièce |
| ART-002 | Panneau MDF 18 mm | 62,500 | Pièce |
| ART-003 | Boîte de vis 4x40 (200 pièces) | 12,800 | Pièce |
| ART-004 | Bidon de colle à bois 5 L | 38,000 | Pièce |
| ART-005 | Peinture blanche mate | 24,500 | Litre |
| ART-006 | Huile de machine | 18,000 | Litre |
| ART-007 | Courroie de transmission | 46,000 | Pièce |
| ART-008 | Ramette de papier A4 (500 feuilles) | 9,500 | Pièce |
| ART-009 | Cartouche d'encre noire | 55,000 | Pièce |
| ART-010 | Câble réseau Ethernet | 1,800 | Mètre |

## 3. Configuration (3 paramètres)

| Nom du paramètre | Valeur | Utilité |
|---|---|---|
| Délai de relance (jours) | 3 | Une demande en attente depuis plus de ce nombre de jours déclenche une relance (RG6) |
| E-mail du responsable | adresse de test du développeur | Destinataire des demandes à valider pendant les tests |
| E-mail de l'acheteur | adresse de test du développeur | Destinataire des notifications d'achat pendant les tests |

Pendant les tests, les deux adresses de rôle pointent vers la boîte de messagerie du développeur afin de recevoir les e-mails des flux.

## 4. Demandes d'achat (6) et leurs lignes

Les demandes sont créées dans l'ordre ci-dessous, de sorte que la numérotation automatique donne DA-0001 à DA-0006.

### DA-0001, statut **Brouillon**
Département : Production. Demandeur : `employe.production@atlas-mobilier.example`

| Article | Quantité | Prix unitaire (DT) | Montant de ligne (DT) |
|---|---|---|---|
| ART-002 Panneau MDF 18 mm | 10 | 62,500 | 625,000 |
| ART-003 Boîte de vis 4x40 | 5 | 12,800 | 64,000 |

**Montant total : 689,000 DT**

### DA-0002, statut **En attente**
Département : Maintenance. Demandeur : `employe.maintenance@atlas-mobilier.example`

| Article | Quantité | Prix unitaire (DT) | Montant de ligne (DT) |
|---|---|---|---|
| ART-007 Courroie de transmission | 2 | 46,000 | 92,000 |
| ART-006 Huile de machine | 6 | 18,000 | 108,000 |

**Montant total : 200,000 DT**

### DA-0003, statut **Approuvée**
Département : Administration. Demandeur : `employe.admin@atlas-mobilier.example`

| Article | Quantité | Prix unitaire (DT) | Montant de ligne (DT) |
|---|---|---|---|
| ART-008 Ramette de papier A4 | 20 | 9,500 | 190,000 |
| ART-009 Cartouche d'encre noire | 3 | 55,000 | 165,000 |

**Montant total : 355,000 DT**

### DA-0004, statut **Refusée**
Département : Commercial. Demandeur : `employe.commercial@atlas-mobilier.example`
Motif de décision : *Budget du trimestre dépassé*

| Article | Quantité | Prix unitaire (DT) | Montant de ligne (DT) |
|---|---|---|---|
| ART-005 Peinture blanche mate | 8 | 24,500 | 196,000 |

**Montant total : 196,000 DT**

### DA-0005, statut **Commandée**
Département : Production. Demandeur : `employe.production@atlas-mobilier.example`

| Article | Quantité | Prix unitaire (DT) | Montant de ligne (DT) |
|---|---|---|---|
| ART-001 Planche de chêne 2 m | 4 | 85,000 | 340,000 |
| ART-004 Bidon de colle à bois 5 L | 3 | 38,000 | 114,000 |

**Montant total : 454,000 DT**

### DA-0006, statut **Reçue**
Département : Maintenance. Demandeur : `employe.maintenance@atlas-mobilier.example`

| Article | Quantité | Prix unitaire (DT) | Montant de ligne (DT) |
|---|---|---|---|
| ART-007 Courroie de transmission | 1 | 46,000 | 46,000 |

**Montant total : 46,000 DT**

## 5. Commandes d'achat (2)

| Numéro | Demande | Fournisseur | Date de commande | Date de réception | Statut |
|---|---|---|---|---|---|
| CA-0001 | DA-0005 | Tunis Bois SARL | 2 décembre 2026 | (vide) | Commandée |
| CA-0002 | DA-0006 | Méca Pièces Tunisie | 25 novembre 2026 | 30 novembre 2026 | Reçue |

## 6. Résultats attendus pour le rapport Power BI

| Statut | Nombre de demandes | Montant total (DT) |
|---|---|---|
| Brouillon | 1 | 689,000 |
| En attente | 1 | 200,000 |
| Approuvée | 1 | 355,000 |
| Refusée | 1 | 196,000 |
| Commandée | 1 | 454,000 |
| Reçue | 1 | 46,000 |
| **Total** | **6** | **1 940,000** |

| Département | Montant total (DT) |
|---|---|
| Production | 1 143,000 |
| Maintenance | 246,000 |
| Administration | 355,000 |
| Commercial | 196,000 |
| **Total** | **1 940,000** |

## 7. Remarque sur les tests avec des comptes réels

Les demandeurs ci-dessus sont fictifs. Pour tester l'application avec le compte du développeur (filtrage « mes demandes »), créer en plus une ou deux demandes depuis l'application : leur demandeur sera alors l'adresse du compte connecté.