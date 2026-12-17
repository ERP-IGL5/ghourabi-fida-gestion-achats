# Application Power Apps : Gestion des achats

Application **Canvas** du projet *Gestion des demandes d'achat avec validation* (module ERP, IGL5), pour l'entreprise fictive **Atlas Mobilier SARL**. Elle est le point d'entrée des trois rôles métier (Employé, Responsable, Acheteur) et lit et écrit directement dans **Dataverse**.

> Toutes les données sont **fictives**.

## 1. Contenu du dossier

| Élément | Description |
|---|---|
| `GestionAchats.msapp` | Application exportée (importable dans Power Apps Studio) |
| `Src/` | Code source de l'application au format YAML (une application, 7 écrans), lisible dans Git |
| `../docs/captures/Ecrans/` | Captures d'écran de l'application |

L'application fait aussi partie de la solution Dataverse `Gestiondesachats` (version 1.0.4.0, dossier `../nav`).

## 2. Caractéristiques techniques

| Point | Valeur |
|---|---|
| Type | Application Canvas |
| Format | Paysage 1366 × 768, mise à l'échelle automatique selon l'écran |
| Source de données | Dataverse, connecteur natif |
| Flux Power Automate appelé | `Flux4Confirmation` (e-mail de confirmation à la soumission), via le connecteur « Flux logiques ». Le flux envoie l'e-mail avec la connexion Office 365 Outlook de l'utilisateur |
| Tables utilisées par les formules | Demande d'achat, Ligne de demande, Article, Fournisseur, Commande d'achat, Utilisateur applicatif |
| Table ajoutée à l'application mais non utilisée dans les formules | Configuration (lue par les flux, pas par l'application) |
| Écrans | 7 |
| Langue | Interface en français, dates au format `jj/mm/aaaa` |

## 3. Les 7 écrans

| Écran | Rôle | Contenu |
|---|---|---|
| `scrAccueil` | Tous | Tableau de bord : indicateurs (dossiers, à valider, approuvées, montant estimé), dernières demandes, répartition des dossiers par statut. Menu latéral selon le rôle |
| `scrListe` | Tous | Portefeuille des demandes : recherche par numéro, filtre par statut, pagination par 4 dossiers, accès à la fiche |
| `scrDemande` | Employé | Création et modification d'une demande en 3 étapes (informations, articles, vérification), ajout de lignes, enregistrement en brouillon ou soumission. À la soumission, la demande passe à *En attente* (ce qui déclenche le flux 1), puis l'application appelle le flux 4 ; si l'e-mail échoue, un avertissement s'affiche et la demande reste soumise |
| `scrDetailDemande` | Tous | Fiche d'une demande : informations, articles, frise de suivi (Brouillon, En attente, Approuvée, Commandée, Reçue), motif de refus, commande liée |
| `scrValidation` | Responsable | Décision sur une demande : approuver, ou refuser avec un motif |
| `scrCommandes` | Acheteur | Création d'une commande à partir d'une demande approuvée, choix du fournisseur |
| `scrReception` | Acheteur | Enregistrement de la réception d'une commande, avec case d'attestation du contrôle de la livraison |

## 4. Opérations réalisées sur Dataverse

| Opération | Où | Détail |
|---|---|---|
| **Consultation** | Accueil, Liste, Détail | Lecture des demandes, lignes, commandes, fournisseurs. Les données sont chargées dans les collections `colDemandesTous` et `colDemandesEmploye` |
| **Création** | `scrDemande` | Création de la demande (`Patch`), puis de ses lignes. Le numéro `DA-xxxx` est généré par Dataverse |
| **Modification** | `scrDemande` | Une demande en brouillon est ré-enregistrée : ses lignes sont supprimées puis recréées |
| **Suppression** | `scrDetailDemande` | Bouton « Supprimer » : supprime les lignes puis la demande, uniquement pour un brouillon dont on est l'auteur |
| **Soumission** | `scrDemande` | Statut `En attente` et date de soumission renseignée |
| **Approbation / refus** | `scrValidation` | Statut `Approuvée` ou `Refusée`, date de décision et motif enregistrés |
| **Commande** | `scrCommandes` | Création de la commande liée à la demande et au fournisseur, la demande passe à `Commandée` |
| **Réception** | `scrReception` | La commande passe à `Reçue` avec la date de réception, la demande aussi |

Le montant total d'une demande est calculé dans l'application (somme des quantités × prix des lignes) et enregistré dans la demande (règle RG5).

## 5. Gestion des rôles

Au démarrage (`App.OnStart`), l'application cherche l'adresse e-mail de l'utilisateur connecté dans la table **Utilisateur applicatif** :

- adresse trouvée : le rôle de la table devient le rôle actif (`varRole`) ;
- adresse absente : le rôle est « Aucun » et les écrans affichent **Accès non autorisé** ;
- rôle **Administrateur** (profil technique du développeur) : un menu déroulant « Mode démonstration / Rôle » apparaît à l'accueil et permet de simuler Employé, Responsable ou Acheteur avec un seul compte. Par défaut, l'administrateur démarre en tant qu'Employé.

Affichage selon le rôle :

| Fonction | Employé | Responsable | Acheteur |
|---|---|---|---|
| Créer, modifier, soumettre une demande | oui | non | non |
| Supprimer un brouillon | oui (le sien) | non | non |
| Voir les demandes | les siennes | toutes | approuvées, commandées et reçues |
| Approuver ou refuser | non | oui | non |
| Créer une commande | non | non | oui |
| Enregistrer une réception | non | non | oui |

Les écrans réservés affichent un message (par exemple « La validation est réservée au rôle Responsable ») et les formules d'enregistrement revérifient le rôle et le statut avant d'écrire.

## 6. Règles de gestion appliquées dans l'application

| Règle | Application dans l'application |
|---|---|
| RG1 : au moins une ligne | Soumission et enregistrement refusés si aucune ligne n'est ajoutée |
| RG2 : brouillon modifiable par son auteur | Boutons Modifier et Supprimer visibles seulement pour le demandeur, sur un brouillon |
| RG3 : motif de refus obligatoire | Le refus est refusé si le motif est vide |
| RG4 : commande depuis une demande approuvée | Le bouton de création n'apparaît que pour une demande `Approuvée`, et le statut est revérifié avant l'écriture |
| RG5 : montant = somme des lignes | Calculé à chaque ajout de ligne et enregistré |
| RG8 : cycle des statuts | Chaque action vérifie le statut courant (« Ce dossier a déjà été traité », « Cette commande a déjà été traitée ») |
| Contrôles de saisie | Article, quantité (≥ 1) et prix (≥ 0) validés avant l'ajout d'une ligne |

Les règles côté serveur (motif obligatoire, demande vide interdite) sont aussi définies dans Dataverse, voir `../docs/05-securite-et-regles-metier.md`.

## 7. Importer et utiliser l'application

1. Importer la solution `../nav/Gestiondesachats_1_0_4_0.zip` dans l'environnement (make.powerapps.com > Solutions > Importer). Elle contient l'application, les tables, les rôles de sécurité et les flux Power Automate. Renseigner les connexions demandées (Dataverse, Approbations, Office 365 Outlook).
2. Ajouter dans la table **Utilisateur applicatif** une ligne avec l'adresse e-mail de l'utilisateur et son rôle.
3. Saisir les données de test décrites dans `../docs/04-jeu-de-donnees-test.md`.
4. Ouvrir l'application depuis make.powerapps.com > Applications, puis la lancer.

Comptes de démonstration : voir le tableau de `../docs/05-securite-et-regles-metier.md`. Avec un seul compte, utiliser le profil **Administrateur** et le menu « Mode démonstration / Rôle ».

## 8. Ressources externes citées

- Documentation Microsoft : [Power Apps Canvas](https://learn.microsoft.com/fr-fr/power-apps/maker/canvas-apps/)
- Documentation Microsoft : [Connecteur Dataverse pour Power Apps](https://learn.microsoft.com/fr-fr/power-apps/maker/canvas-apps/connections/connection-common-data-service)


**Auteur :** Fida Ghourabi, IGL5, module ERP.