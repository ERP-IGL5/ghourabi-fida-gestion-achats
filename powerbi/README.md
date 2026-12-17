# Power BI : tableau de bord de la gestion des achats

Rapport Power BI du projet **Gestion des demandes d'achat avec validation** (module ERP, IGL5), réalisé pour l'entreprise fictive **Atlas Mobilier SARL**.

Il constitue l'**état utile au métier** (équivalent du *Report* NAV) et le **bonus Power BI** du sujet. Il lit les tables **Dataverse** de la solution `Gestiondesachats` (préfixe `ga_`), les mêmes que celles utilisées par l'application Power Apps et les flux Power Automate.

> Toutes les données sont **fictives**. Aucune donnée réelle ou confidentielle n'est utilisée.

---

## 1. Contenu du dossier

```
powerbi/
├── Achats.pbix                 Fichier Power BI à ouvrir (livrable)
├── Achats.pbip                 Projet Power BI (format texte, versionnable dans Git)
├── Achats.SemanticModel/       Modèle de données : tables, relations, mesures DAX, rôles RLS
│   ├── model.bim
│   └── definition.pbism
├── Achats.Report/              Rapport : 4 pages, au format PBIR
│   ├── definition.pbir
│   └── definition/
├── donnees-test/               Jeu de test en CSV (secours)
├── captures/                   Captures d'écran des pages
└── README.md                   Ce fichier
```

---

## 2. Rôle dans l'architecture

```mermaid
flowchart LR
    U["Utilisateurs<br/>Employé, Responsable, Acheteur"] --> PA["Power Apps<br/>application Canvas"]
    PA <--> DV[("Dataverse<br/>solution Gestiondesachats")]
    PAU["Power Automate<br/>approbation, notification, relance"] <--> DV
    DV -- "API web OData" --> PBI["Power BI<br/>modèle + rapport 4 pages"]
    PBI --> R["Responsable / Direction<br/>suivi des achats"]
```


**Besoins métier couverts** (voir `docs/01-analyse-des-besoins.md`) : BF13 (tableau de bord), et en appui BF6, BF7, BF9 à BF12 (suivi des validations, des commandes et des relances).

---

## 3. Ouvrir le projet

### Prérequis
- **Power BI Desktop**, version de novembre 2026 ou plus récente (Windows).
- Pour le mode Dataverse : un compte ayant accès à l'environnement et un rôle de sécurité donnant la **lecture** sur les tables `ga_*` (par exemple Administrateur système).

### Ouverture
1. Ouvrir `Achats.pbix`, ou double-cliquer sur `Achats.pbip`.
2. Cliquer sur **Actualiser** si Desktop signale « Certaines tables ont des données incomplètes » ou « Une ou plusieurs relations ont été modifiées » : c'est normal à la première ouverture.

Par défaut le rapport est en **mode Test** : il fonctionne sans connexion, avec le jeu de données de `docs/04-jeu-de-donnees-test.md`.

---

## 4. Passer sur les données réelles (Dataverse)

Le rapport possède deux paramètres : *Accueil > Transformer les données > Gérer les paramètres*.

| Paramètre | Valeur | Rôle |
|---|---|---|
| `ModeDonnees` | `Test` (défaut) ou `Dataverse` | `Test` : jeu de données intégré. `Dataverse` : données réelles de l'environnement |
| `DataverseUrl` | `https://orgXXXXXXXX.crm4.dynamics.com` | URL de l'environnement, avec ou sans `https://` |

**Procédure**
1. Mettre `ModeDonnees` à `Dataverse`.
2. Renseigner `DataverseUrl` avec l'URL de l'environnement (make.powerapps.com, *Paramètres > Informations sur la session*, ou centre d'administration Power Platform).
3. *Fermer et appliquer*.
4. À la première connexion, choisir **Compte professionnel** et se connecter avec le compte de l'environnement.

La connexion utilise l'**API web OData v4** de Dataverse (`/api/data/v9.2/...`), en HTTPS. C'est la même API que celle testée dans `docs/captures` (« tester l'API web OData »).

### Tables lues

| Table du modèle | Table Dataverse | Ensemble OData |
|---|---|---|
| Demande | `ga_demandedachat` | `ga_demandedachats` |
| Ligne | `ga_lignededemande` | `ga_lignededemandes` |
| Article | `ga_article` | `ga_articles` |
| Fournisseur | `ga_fournisseur` | `ga_fournisseurs` |
| Commande | `ga_commandedachat` | `ga_commandedachats` |
| Configuration | `ga_configuration` | `ga_configurations` |
| Calendrier | (générée dans Power Query, 2026 à 2027) | |

Seuls les enregistrements actifs (`statecode = 0`) sont chargés. La table *Utilisateur applicatif* n'est pas chargée : elle sert à l'application, pas au rapport.

### Transformation des données
- Les **listes de choix** sont converties en libellés à partir des valeurs de la solution : statut de demande (`122660000` à `122660005` : Brouillon, En attente, Approuvée, Refusée, Commandée, Reçue), département (`122660000` à `122660003`), statut de commande, unité de mesure.
- Les **colonnes de recherche** (Demande, Article, Fournisseur) sont lues sous leur forme `_ga_..._value` puis renommées.
- Le **délai de décision** (soumission vers décision) et le **délai de livraison** (commande vers réception) sont calculés en jours.

---

## 5. Modèle de données

Schéma en étoile centré sur `Demande`.

```mermaid
erDiagram
    CALENDRIER ||--o{ DEMANDE : "DateDemande"
    DEMANDE ||--o{ LIGNE : "DemandeId"
    DEMANDE ||--o{ COMMANDE : "DemandeId"
    ARTICLE ||--o{ LIGNE : "ArticleId"
    FOURNISSEUR ||--o{ COMMANDE : "FournisseurId"
```

| Table | Colonnes principales |
|---|---|
| **Demande** | Numero, Demandeur, Departement, Statut, DateDemande, DateSoumission, DateDecision, MontantTotal, MotifDecision, DelaiDecisionJours |
| **Ligne** | Quantite, PrixUnitaire, MontantLigne |
| **Article** | Code, Designation, PrixEstime, Unite |
| **Fournisseur** | Fournisseur, Email, Telephone, Ville |
| **Commande** | NumeroCommande, DateCommande, DateReception, StatutCommande, DelaiLivraisonJours |
| **Configuration** | Parametre, Valeur (délai de relance lu ici, règle RG6) |
| **Calendrier** | Date, Annee, Mois, AnneeMois |
| **Mesures** | Table vide qui regroupe les 23 mesures DAX |

Les colonnes techniques (identifiants, colonnes d'ordre de tri) sont masquées. `Statut` et `Departement` sont triés par leurs colonnes d'ordre pour respecter le cycle de vie (Brouillon, En attente, Approuvée, Refusée, Commandée, Reçue).

Toutes les relations sont de type plusieurs-à-un, à filtrage dans un seul sens.

---

## 6. Mesures DAX (23)

| Dossier | Mesure | Définition |
|---|---|---|
| 1 - Demandes | Nb demandes | Nombre de demandes |
| | Montant total | Somme des montants des demandes (RG5) |
| | Montant moyen par demande | Montant total divisé par le nombre de demandes |
| | Part du montant total | Part du montant dans la sélection |
| 2 - Validation | Nb demandes en attente | Demandes au statut En attente |
| | Montant en attente | Montant des demandes En attente |
| | Nb demandes approuvées | Statuts Approuvée, Commandée ou Reçue |
| | Nb demandes refusées | Statut Refusée |
| | Taux d'approbation | Approuvées / (approuvées + refusées) |
| | Délai moyen de décision (j) | Moyenne des délais soumission vers décision |
| | Délai de relance (j) | Lu dans la table Configuration (« Délai de relance (jours) », 3 par défaut) |
| | Nb demandes en retard | Demandes En attente depuis plus que le délai de relance (RG6) |
| | Jours d'attente | Jours écoulés depuis la soumission, pour les demandes En attente |
| 3 - Commandes | Nb commandes | Nombre de commandes |
| | Montant commandé | Montant des demandes ayant donné lieu à une commande |
| | Nb commandes en cours | Commandes au statut Commandée |
| | Nb commandes reçues | Commandes au statut Reçue |
| | Taux de réception | Reçues / total des commandes |
| | Délai moyen de livraison (j) | Moyenne des délais commande vers réception |
| 4 - Articles | Quantité demandée | Somme des quantités des lignes |
| | Montant des lignes | Somme des montants de ligne |
| | Nb articles distincts demandés | Nombre d'articles différents demandés |
| 5 - Contrôle | Écart lignes / en-têtes | Montant des lignes moins montant total : doit valoir 0 |

---

## 7. Pages du rapport

### Page 1 : Vue d'ensemble
Filtres : Département, Statut.
- 4 indicateurs : nombre de demandes, montant total, montant moyen par demande, montant en attente.
- Demandes par statut (anneau, couleurs par statut).
- Montant par département.
- Montant des demandes par mois.
- Liste des demandes d'achat.

### Page 2 : Validations
Filtre : Département.
- 4 indicateurs : demandes en attente, demandes en retard, délai moyen de décision, taux d'approbation.
- Délai moyen de décision par département.
- Demandes par département et par statut (barres empilées).
- Tableau « À traiter » : demandes En attente avec leurs jours d'attente.
- Tableau « Demandes refusées et motifs » (RG3).

### Page 3 : Commandes et fournisseurs
Filtres : Fournisseur, Statut de la commande.
- 4 indicateurs : nombre de commandes, montant commandé, commandes en cours, délai moyen de livraison.
- Montant commandé par fournisseur.
- Commandes par statut.
- Suivi des commandes d'achat.

### Page 4 : Articles
Filtre : Département.
- 3 indicateurs : quantité demandée, montant des lignes, nombre d'articles distincts.
- Montant demandé par article.
- Quantité demandée par article.
- Catalogue et consommation.

**Charte graphique** : bandeau bleu marine, une couleur par statut utilisée sur toutes les pages (gris Brouillon, orange En attente, vert Approuvée, rouge Refusée, bleu Commandée, marine Reçue), indicateurs colorés selon leur sens (orange pour l'attente, rouge pour le retard, vert pour l'approbation).

---

## 8. Sécurité (bonus : filtrage des données par utilisateur)

Trois rôles de sécurité au niveau des lignes (RLS), alignés sur les rôles métier :

| Rôle | Règle | Effet |
|---|---|---|
| `Employe` | `Demande[Demandeur] = USERPRINCIPALNAME()` | L'employé ne voit que ses propres demandes (et leurs lignes) |
| `Responsable` | aucun filtre | Lecture de toutes les données |
| `Acheteur` | aucun filtre | Lecture de toutes les données |

- Test dans Desktop : *Modélisation > Afficher en tant que*.
- Après publication dans le service Power BI : *Sécurité* sur le modèle sémantique, puis ajout des membres de chaque rôle.
- Le filtre `Employe` suppose que la colonne `Demandeur` contient l'adresse e-mail de la personne, ce qui est le cas dans l'application.

---

## 9. Tests et contrôles

### En mode Test (jeu de données de `docs/04-jeu-de-donnees-test.md`)

| Indicateur | Valeur attendue |
|---|---|
| Nb demandes | 6 |
| Montant total | 1 940,000 DT |
| Montant par département : Production, Maintenance, Administration, Commercial | 1 143 / 246 / 355 / 196 DT |
| Montant par statut : Brouillon, En attente, Approuvée, Refusée, Commandée, Reçue | 689 / 200 / 355 / 196 / 454 / 46 DT |
| Taux d'approbation | 75 % |
| Demandes en retard (plus de 3 jours) | 1 (DA-0002) |
| Délai moyen de livraison | 5 jours |
| Nb commandes / montant commandé | 2 / 500 DT |
| Écart lignes / en-têtes | 0 |

Le document de jeu de test ne fournit pas les dates de demande, de soumission et de décision : elles ont été fixées de façon fictive et cohérente avec les dates de commande documentées.

### En mode Dataverse
1. Noter les valeurs de la page Vue d'ensemble.
2. Créer une demande depuis l'application Power Apps, puis la soumettre.
3. Actualiser le rapport : le nombre de demandes et le montant augmentent, et la demande apparaît dans le tableau « À traiter » de la page Validations.

---

## 10. Résolution de problèmes

| Symptôme | Cause probable et solution |
|---|---|
| « Certaines tables ont des données incomplètes » à l'ouverture | Normal avant la première actualisation : cliquer sur **Actualiser** |
| Erreur 401 ou 403 en mode Dataverse | Le compte n'a pas de rôle de sécurité avec lecture sur les tables `ga_*` : attribuer un rôle (par exemple Administrateur système) |
| Erreur de connexion en mode Dataverse | Vérifier `DataverseUrl` (adresse de l'environnement, sans espace) et se reconnecter : *Fichier > Options > Paramètres de la source de données > Effacer les autorisations* |
| Colonne introuvable en mode Dataverse | Vérifier que la solution importée est bien la version 1.0.4.0 (noms logiques `ga_...`) |
| Les valeurs ne changent pas après une saisie dans l'application | Cliquer sur **Actualiser** : le rapport est en mode Import |
| Statut ou département vide | Une valeur de liste de choix absente de la solution : vérifier les libellés dans Dataverse |
| Fichier `.pbip` non reconnu | *Fichier > Options > Fonctionnalités en préversion > Projets Power BI (.pbip)*, puis redémarrer |

Le dossier `donnees-test/` contient le jeu de test en CSV si l'on souhaite reconstruire le rapport manuellement.

---

## 11. Choix techniques

- **Mode Import** : les données sont copiées dans le modèle, ce qui donne un rapport rapide. Elles se mettent à jour à l'actualisation.
- **Deux sources dans un même modèle** : le paramètre `ModeDonnees` permet de présenter le projet sans connexion (jeu de test intégré) ou en direct sur Dataverse, sans changer le rapport.
- **API web OData** plutôt que le connecteur SQL (TDS) de Dataverse : elle fonctionne en HTTPS, sans activation particulière, et correspond à l'exigence du sujet d'exposer les données par un web service.
- **Format de projet PBIP / PBIR** : les fichiers sont en texte, donc versionnables dans Git avec des commits lisibles.
- **Rôles RLS** : le filtrage par utilisateur est appliqué dans le modèle, indépendamment des visuels.

---

## 12. Ressources externes citées

- Documentation Microsoft : [Power BI Desktop](https://learn.microsoft.com/fr-fr/power-bi/fundamentals/desktop-what-is-desktop)
- Documentation Microsoft : [Connecter Power BI à Dataverse](https://learn.microsoft.com/fr-fr/power-apps/maker/data-platform/data-platform-powerbi-connector)
- Documentation Microsoft : [API web Dataverse (OData)](https://learn.microsoft.com/fr-fr/power-apps/developer/data-platform/webapi/overview)
- Documentation Microsoft : [Projets Power BI (PBIP)](https://learn.microsoft.com/fr-fr/power-bi/developer/projects/projects-overview)
- Schémas du format de rapport PBIR : dépôt [microsoft/json-schemas](https://github.com/microsoft/json-schemas)


---

**Auteur :** Fida Ghourabi, IGL5, module ERP.