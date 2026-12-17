# Power Automate — Solution « Gestion des achats »

Flux Power Automate exportes (.zip) et description de chaque flux.
# Power Automate : flux de la gestion des achats

Ce dossier contient les **4 flux Power Automate** du projet *Gestion des demandes d'achat avec validation* (module ERP, IGL5), réalisé pour l'entreprise fictive **Atlas Mobilier SARL**.

Les flux automatisent le circuit de validation : ils lisent et écrivent dans les tables **Dataverse** de la solution `Gestiondesachats` (préfixe `ga_`), dans l'environnement d'essai **Dynamics 365 Sales**.

> Toutes les données et adresses e-mail sont **fictives**. Pendant les tests, les adresses des rôles pointent vers la boîte du développeur.

---

## 1. Contenu du dossier

```
powerautomate/
├── Workflows/      Définitions JSON des 4 flux, exportées depuis la solution
├── Captures/       Capture de chaque flux dans l'éditeur Power Automate
└── README.md       Ce fichier
```

Les flux font partie de la solution Dataverse, exportée dans [`nav/Gestiondesachats_1_0_4_0.zip`](../nav/) (version 1.0.4.0). Les flux ont été ajoutés dans la version 1.0.3.0 ; la version 1.0.4.0 relie en plus l'application au flux 4.

---

## 2. Vue d'ensemble

| # | Flux | Type | Déclencheur | Besoins couverts |
|---|---|---|---|---|
| 1 | **Approbation demande** | Approbation | Dataverse : demande ajoutée ou modifiée, avec statut *En attente* | BF7, BF8, RG3, RG8 |
| 2 | **Notification décision** | Notification | Dataverse : demande modifiée, avec statut *Approuvée* ou *Refusée* | BF5 |
| 3 | **Relance quotidienne** | Planifié | Chaque jour à 08:00 | BF12, RG6 |
| 4 | **Confirmation** | Notification, lancé depuis Power Apps | Bouton de l'application | BF3 |

Les exigences du sujet sont couvertes : un flux d'approbation (1), un flux de notification (2 et 4), un flux planifié (3), et en bonus le **déclenchement d'un flux depuis Power Apps** (4).

```mermaid
flowchart LR
    PA["Power Apps<br/>Soumettre la demande"] -- "statut = En attente" --> DV[("Dataverse<br/>ga_demandedachat")]
    PA -- "bouton" --> F4["Flux 4<br/>Confirmation"]
    F4 --> E1["E-mail au demandeur"]
    DV -- "déclencheur" --> F1["Flux 1<br/>Approbation"]
    F1 -- "demande d'approbation" --> R["Responsable"]
    R -- "Approuver / Refuser" --> F1
    F1 -- "statut = Approuvée ou Refusée" --> DV
    DV -- "déclencheur" --> F2["Flux 2<br/>Notification"]
    F2 --> E2["E-mail au demandeur"]
    S["Chaque jour 08:00"] --> F3["Flux 3<br/>Relance"]
    F3 -- "lit les demandes en retard" --> DV
    F3 --> E3["E-mail au responsable"]
```

Valeurs de la liste de choix **Statut** utilisées par les flux : `122660001` = En attente, `122660002` = Approuvée, `122660003` = Refusée.

---

## 3. Description de chaque flux

### Flux 1 : Approbation demande
![Flux 1](./Captures/Flux%201%20-%20Approbation%20demande.png)

**Rôle** : demander la décision du responsable et enregistrer le résultat dans Dataverse.

1. **Déclencheur** : une demande est ajoutée ou modifiée dans `ga_demandedachat`, avec le filtre `ga_statut eq 122660001` (En attente). Seule la colonne *Statut* est surveillée.
2. **Lire_config** : lit dans la table *Configuration* le paramètre « E-mail du responsable ».
3. **Approbation** : action *Démarrer et attendre une approbation* (type Basic). Le responsable reçoit une demande avec le numéro, le demandeur et le montant, et doit écrire le **motif dans le commentaire en cas de refus**.
4. **Demande_actuelle** : relit la demande, puis la condition **Encore_en_attente** vérifie que son statut est toujours *En attente* (évite d'écraser une demande modifiée pendant l'attente).
5. **Decision** :
   - *Approve* : statut → **Approuvée**, date de décision = maintenant.
   - sinon : statut → **Refusée**, date de décision, et **motif de décision** pris dans le commentaire (« Motif non précisé » s'il est vide), conformément à RG3.

### Flux 2 : Notification décision
![Flux 2](./Captures/Flux%202%20-%20Notification%20decision.png)

**Rôle** : informer le demandeur du résultat.

1. **Déclencheur** : une demande est modifiée avec le filtre `ga_statut eq 122660002 or ga_statut eq 122660003`, sur la colonne *Statut*. Il démarre donc après la mise à jour faite par le flux 1.
2. **Est_approuvee** :
   - *Approuvée* : e-mail au demandeur avec le numéro et le montant, indiquant que l'acheteur va passer la commande.
   - *Refusée* : e-mail au demandeur avec le **motif du refus**.

### Flux 3 : Relance quotidienne
![Flux 3](./Captures/Flux%203%20-%20Relance%20quotidienne.png)

**Rôle** : relancer le responsable pour les demandes restées sans décision (règle **RG6**).

1. **Déclencheur** : récurrence quotidienne à 08:00 (fuseau *W. Central Africa Standard Time*).
2. **Variables** : `listeDemandes` (chaîne, liste HTML) et `nbRelances` (entier).
3. **Lire_delai** et **Delai** : lisent « Délai de relance (jours) » dans la table *Configuration* (3 par défaut si absent). Le délai se modifie donc **sans toucher au flux**.
4. **Seuil** : date du jour moins le délai.
5. **Demandes_en_retard** : liste les demandes `ga_statut eq 122660001 and ga_datedesoumission lt Seuil`.
6. **Boucle** (*Pour chaque*) : ajoute chaque demande (numéro, demandeur, montant) à `listeDemandes` et incrémente `nbRelances`.
7. **Y_a-t-il_des_relances** : si `nbRelances > 0`, envoie **un seul e-mail récapitulatif** au responsable (et non un e-mail par demande).

### Flux 4 : Confirmation
![Flux 4](./Captures/Flux4Confirmation.png)

**Rôle** : confirmer au demandeur que sa demande a bien été soumise.

1. **Déclencheur** : *Power Apps (V2)*, avec trois paramètres texte : `numero`, `email`, `montant`.
2. **Envoyer un e-mail (V2)** : message « Confirmation : demande DA-xxxx soumise » envoyé à l'adresse reçue.

Ce flux utilise la connexion Office 365 de **l'utilisateur de l'application** (mode *invoker*), contrairement aux flux 1 à 3 qui utilisent des connexions intégrées à la solution.

---

## 4. Gestion des erreurs

Les flux 1, 2 et 3 suivent le même modèle **Try / Catch** :

| Bloc | Contenu |
|---|---|
| **Try** (*Étendue*) | Toutes les actions du flux |
| **Catch** (*Étendue*) | Configuré en **« run after »** sur `Failed` et `TimedOut` du bloc Try. Envoie un e-mail « ÉCHEC - Flux n » avec le numéro de la demande et l'identifiant d'exécution (`workflow()?['run']?['name']`), puis termine le flux avec le statut **Échec** (action *Terminer*) |

Ainsi, une erreur n'est jamais silencieuse : le développeur est averti et l'exécution apparaît en échec dans l'historique.

---

## 5. Éléments Power Automate utilisés

| Exigence du sujet | Où |
|---|---|
| Flux d'approbation | Flux 1 |
| Flux de notification (e-mail) | Flux 2 et 4 |
| Flux planifié ou déclenché par événement | Flux 3 (planifié), Flux 1 et 2 (événement Dataverse) |
| Gestion des erreurs, « run after », notification d'échec | Blocs Try / Catch des flux 1 à 3 |
| Conditions | Flux 1 (statut, décision), Flux 2 (approuvée ou refusée), Flux 3 (au moins une relance) |
| Boucles | Flux 3 (*Pour chaque*) |
| Variables | Flux 3 (`listeDemandes`, `nbRelances`) |
| Déclenchement depuis Power Apps (bonus) | Flux 4 |
| Paramétrage sans modifier le flux | Table *Configuration* (flux 1 et 3) |

---

## 6. Importer les flux

Les flux sont **dans la solution**, il n'y a rien à créer à la main.

1. Ouvrir <https://make.powerapps.com> et choisir l'environnement cible.
2. *Solutions > Importer la solution*, puis sélectionner `nav/Gestiondesachats_1_0_4_0.zip`.
3. Pendant l'import, **renseigner les connexions** demandées : *Microsoft Dataverse*, *Approbations* et *Office 365 Outlook*.
4. Publier toutes les personnalisations.
5. Dans la table **Configuration**, vérifier les lignes « E-mail du responsable » et « Délai de relance (jours) ».
6. Ouvrir la solution et vérifier que les flux 1 à 4 sont à l'état **Activé** ; sinon, les activer.
7. Le flux 4 est déjà relié à l'application de la solution (connecteur « Flux logiques »), il n'y a rien à ajouter.

Les définitions du dossier `Workflows/` servent de **référence lisible dans Git** ; l'import se fait par la solution.

---

## 7. Tester

| Test | Résultat attendu |
|---|---|
| Soumettre une demande dans l'application | Statut *En attente*, e-mail de confirmation (flux 4), demande d'approbation reçue par le responsable (flux 1) |
| Approuver la demande | Statut *Approuvée*, date de décision remplie, e-mail « approuvée » au demandeur (flux 2) |
| Refuser avec un commentaire | Statut *Refusée*, motif enregistré, e-mail « refusée » avec le motif |
| Refuser sans commentaire | Motif enregistré : « Motif non précisé » |
| Laisser une demande *En attente* plus de 3 jours, puis attendre 08:00 (ou lancer le flux 3 manuellement) | Un e-mail récapitulatif au responsable |
| Provoquer une erreur (par exemple supprimer la ligne « E-mail du responsable ») | E-mail « ÉCHEC - Flux 1 » et exécution en échec |

Chaque exécution est consultable dans *Solutions > flux > Historique des exécutions*.

---

## 8. Choix techniques

- **Connexions intégrées à la solution** (références de connexion) : les flux se déplacent avec la solution d'un environnement à l'autre.
- **Vérification du statut avant chaque transition** (flux 1) : respecte le cycle de vie de RG8 et évite les doubles traitements.
- **Filtres au niveau du déclencheur** (colonne surveillée et expression de filtre) : les flux ne démarrent que sur les changements utiles, ce qui limite les exécutions inutiles et les boucles entre flux 1 et 2.
- **Un seul e-mail de relance** par jour : un récapitulatif plutôt que de multiples messages.
- **Paramètres dans la table Configuration** : l'adresse du responsable et le délai de relance se changent sans modifier les flux.

---

## 9. Ressources externes citées

- Documentation Microsoft : [Power Automate](https://learn.microsoft.com/fr-fr/power-automate/getting-started)
- Documentation Microsoft : [Connecteur Microsoft Dataverse](https://learn.microsoft.com/fr-fr/power-automate/dataverse/overview)
- Documentation Microsoft : [Approbations dans Power Automate](https://learn.microsoft.com/fr-fr/power-automate/get-started-approvals)
- Documentation Microsoft : [Gérer les erreurs avec les étendues et « configurer l'exécution après »](https://learn.microsoft.com/fr-fr/power-automate/error-handling)

---

**Auteur :** Fida Ghourabi, IGL5, module ERP.
