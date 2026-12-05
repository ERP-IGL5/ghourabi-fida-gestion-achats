# Analyse des besoins

**Projet :** Gestion des demandes d'achat avec validation
**Auteur :** Fida Ghourabi
**Module :** ERP, IGL5
**Date :** 5 décembre 2026

---

## 1. Contexte

L'entreprise fictive étudiée est **Atlas Mobilier SARL**, une PME tunisienne basée à Tunis. Elle fabrique et vend du mobilier de bureau (bureaux, chaises, armoires) à des entreprises et à des administrations.

Elle emploie environ **85 personnes**, réparties en quatre départements :

| Département | Rôle dans l'entreprise | Exemples d'achats |
|---|---|---|
| Production | Fabrication du mobilier | Bois, visserie, peinture, colle |
| Maintenance | Entretien des machines | Pièces détachées, huiles, outils |
| Administration | Gestion et support | Fournitures de bureau, matériel informatique |
| Commercial | Vente et relation client | Catalogues, échantillons, matériel de salon |

Chaque département a besoin d'acheter régulièrement des articles auprès de fournisseurs externes. Aujourd'hui, ces achats sont gérés **par e-mail, par appel téléphonique et par feuilles Excel**, sans circuit de validation formalisé.

## 2. Problèmes constatés

1. **Aucune traçabilité** : personne ne sait précisément où en est une demande (envoyée, vue, validée, commandée).
2. **Validation lente et informelle** : le responsable valide par mail ou oralement, souvent plusieurs jours plus tard, sans aucune relance.
3. **Pertes et doublons** : des demandes se perdent dans les boîtes mail, et d'autres sont saisies deux fois.
4. **Pas de motif de refus conservé** : quand une demande est refusée, l'employé n'a pas toujours d'explication écrite.
5. **Pas de vue globale** : la direction ne peut pas connaître facilement le montant des achats par département ou par statut.
6. **Commandes mal liées aux demandes** : l'acheteur recrée les informations à la main, avec un risque d'erreur.

## 3. Objectifs

- **Centraliser** toutes les demandes d'achat dans une seule application.
- **Mettre en place un circuit de validation** clair, avec un responsable qui approuve ou refuse en indiquant un motif.
- **Suivre chaque demande** de sa création jusqu'à la réception de la marchandise.
- **Automatiser** les notifications et les relances des demandes en attente.
- **Fournir un tableau de bord** pour suivre les achats par statut et par département.

## 4. Acteurs

| Rôle | Description | Responsabilités |
|---|---|---|
| **Employé** | Tout salarié d'un département qui a besoin d'acheter quelque chose | Crée ses demandes, les soumet, suit leur état, modifie ou supprime ses brouillons |
| **Responsable** | Chef de département qui valide les achats | Consulte les demandes en attente, approuve ou refuse (avec motif obligatoire en cas de refus) |
| **Acheteur** | Personne du service achats chargée de commander | Crée une commande à partir d'une demande approuvée, choisit le fournisseur, enregistre la réception |

Le projet comporte donc **trois rôles** et une **logique de validation**, comme l'exige le sujet (au moins deux rôles).

## 5. Besoins fonctionnels

| Code | Besoin | Rôle concerné |
|---|---|---|
| BF1 | Créer une demande d'achat avec une ou plusieurs lignes (article, quantité) | Employé |
| BF2 | Modifier ou supprimer une demande tant qu'elle est en brouillon | Employé |
| BF3 | Soumettre une demande pour validation | Employé |
| BF4 | Consulter la liste de ses propres demandes et leur statut | Employé |
| BF5 | Être notifié de la décision (approbation ou refus) | Employé |
| BF6 | Consulter les demandes en attente de validation | Responsable |
| BF7 | Approuver ou refuser une demande, avec motif en cas de refus | Responsable |
| BF8 | Recevoir une notification lorsqu'une demande est soumise | Responsable |
| BF9 | Consulter les demandes approuvées | Acheteur |
| BF10 | Créer une commande d'achat à partir d'une demande approuvée | Acheteur |
| BF11 | Enregistrer la réception d'une commande | Acheteur |
| BF12 | Relancer automatiquement le responsable lorsqu'une demande reste en attente trop longtemps | Système |
| BF13 | Afficher un tableau de bord : demandes par statut, montants par département | Responsable |
| BF14 | Afficher les écrans et les boutons selon le rôle de l'utilisateur | Système |

## 6. Besoins non fonctionnels

- **Ergonomie** : interface simple, cohérente, utilisable sur ordinateur, tablette et téléphone.
- **Sécurité** : chaque utilisateur n'accède qu'aux données et aux actions autorisées par son rôle. Un employé ne voit que ses propres demandes.
- **Traçabilité** : chaque changement de statut est daté.
- **Fiabilité** : les erreurs des automatisations sont signalées par une notification d'échec.
- **Données** : uniquement des données fictives, aucune donnée réelle ou confidentielle.
- **Monnaie** : les montants sont exprimés en dinars tunisiens (DT).

## 7. Règles de gestion

| Code | Règle |
|---|---|
| RG1 | Une demande doit contenir **au moins une ligne** pour pouvoir être soumise. |
| RG2 | Seul le demandeur peut modifier ou supprimer sa demande, et **uniquement lorsqu'elle est en Brouillon**. |
| RG3 | Un **refus doit être accompagné d'un motif**. |
| RG4 | Une commande d'achat ne peut être créée que **depuis une demande approuvée**. |
| RG5 | Le montant total d'une demande est **la somme des montants de ses lignes** (quantité × prix unitaire estimé). |
| RG6 | Une demande **en attente depuis plus de 3 jours** déclenche une relance quotidienne au responsable. |
| RG7 | Le numéro d'une demande est généré automatiquement (DA-0001, DA-0002, ...) et celui d'une commande aussi (CA-0001, CA-0002, ...). |
| RG8 | Le statut d'une demande suit toujours le cycle : Brouillon, En attente, puis Approuvée ou Refusée ; si approuvée : Commandée, puis Reçue. |

## 8. Contraintes

- **Outils imposés** : Power Apps (interface), Power Automate (automatisations), Dataverse (données).
- **Environnement** : essai gratuit de Dynamics 365 Sales, créé le 5 décembre 2026. Ses limites de durée imposent d'exporter régulièrement la solution, l'application et les flux.
- **Délai** : soutenance le **15 décembre 2026**.
- **Travail individuel** : le projet est réalisé seul.
- **Versionnement** : tout le travail est documenté et versionné dans le dépôt GitHub du cours.

## 9. Périmètre

**Inclus :**
- création, modification, suppression et suivi des demandes d'achat
- circuit de validation par le responsable
- création des commandes et enregistrement des réceptions
- notifications et relances automatiques
- tableau de bord de suivi

**Exclu :**
- facturation et paiement des fournisseurs
- comptabilité et gestion des stocks
- gestion des appels d'offres et des devis fournisseurs