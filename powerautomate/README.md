# Power Automate — Solution « Gestion des achats »

Ce dossier contient les flux Power Automate et les règles métier de la solution Dataverse **Gestion des achats** (nom unique : `Gestiondesachats`, version `1.0.3.0`, solution non managée, préfixe `ga_`, éditeur : Fida Ghourabi).

Les flux automatisent le circuit de validation des demandes d'achat de l'application canvas *Atlas Procurement Hub* (nom visible dans les e-mails des flux).

> Ce README décrit uniquement ce qui est présent dans l'export de la solution. Les points que je n'ai pas pu confirmer sont signalés dans la section **Points d'attention**.

---

## Contenu du dossier

| Fichier | Type | Rôle |
|---|---|---|
| `Flux1-Approbationdemande-….json` | Flux cloud | Lance l'approbation par le responsable |
| `Flux2-Notificationdecision-….json` | Flux cloud | Informe le demandeur de la décision |
| `Flux3-Relancequotidienne-….json` | Flux cloud | Relance quotidienne du responsable |
| `Flux4Confirmation-….json` | Flux cloud (déclenché depuis Power Apps) | Envoie un e-mail de confirmation de soumission |
| `Demandevideinterdite-….xaml` | Règle métier | Bloque une demande sans montant |
| `Motifobligatoiresirefus-….xaml` | Règle métier | Exige un motif en cas de refus |

Tous les flux sont à l'état **activé** dans l'export.

---

## Données utilisées (Dataverse)

Tables de la solution : `ga_article`, `ga_demandedachat`, `ga_lignededemande`, `ga_commandedachat`, `ga_fournisseur`, `ga_configuration`, `ga_utilisateurapplicatif`.

Les flux utilisent principalement :

- **`ga_demandedachat`** (Demande d'achat) : `ga_numero`, `ga_demandeur`, `ga_departement`, `ga_montanttotal`, `ga_statut`, `ga_datedesoumission`, `ga_datededecision`, `ga_motifdedecision`.
- **`ga_configuration`** (paramètres sous forme nom/valeur) : deux paramètres sont lus par les flux :
  - `E-mail du responsable` (adresse du validateur),
  - `Délai de relance (jours)` (utilisé par le Flux 3).

Valeurs du champ `ga_statut` (choix `ga_statutdelademande`) :

| Valeur | Libellé |
|---|---|
| 122660000 | Brouillon |
| 122660001 | En attente |
| 122660002 | Approuvée |
| 122660003 | Refusée |
| 122660004 | Commandée |
| 122660005 | Reçue |

---

## Les flux

### Flux 1 — Approbation demande

**Déclencheur :** Dataverse, quand une ligne de `ga_demandedachat` est ajoutée ou modifiée (portée : organisation), filtré sur la colonne `ga_statut` avec la condition `ga_statut = En attente (122660001)`.

**Étapes :**
1. Lit dans `ga_configurations` la valeur du paramètre `E-mail du responsable` (1 ligne).
2. Crée une approbation **Approvals** de type *Basic* (« Démarrer et attendre une approbation »), assignée à cet e-mail. Le titre est `Validation de la demande <numéro>`. Le détail contient le numéro, le demandeur et le montant total en DT, et demande d'écrire le motif dans le commentaire en cas de refus. Notifications et réaffectation sont activées.
3. Relit la demande (`Get item`) après la réponse.
4. **Si la demande est toujours « En attente »** :
   - Résultat = *Approve* → statut `Approuvée` et `ga_datededecision = utcNow()`.
   - Sinon → statut `Refusée`, `ga_datededecision = utcNow()`, et `ga_motifdedecision` = commentaire de la première réponse, ou `Motif non précisé` s'il est vide.

**Gestion d'erreur :** les actions sont dans un scope `Try`. Si `Try` échoue ou expire, le scope `Catch` envoie un e-mail « ÉCHEC - Flux 1 Approbation » (numéro de demande + identifiant d'exécution) puis termine le flux en statut *Failed*.

### Flux 2 — Notification décision

**Déclencheur :** Dataverse, quand une ligne de `ga_demandedachat` est **modifiée**, filtré sur `ga_statut` avec la condition `Approuvée (122660002)` ou `Refusée (122660003)`.

**Étapes :** envoie un e-mail Office 365 au contenu de `ga_demandeur` :
- Statut `Approuvée` → « Votre demande <numéro> est approuvée » (montant en DT, précise que l'acheteur va passer la commande).
- Sinon (Refusée) → « Votre demande <numéro> est refusée » avec le contenu de `ga_motifdedecision`.

**Gestion d'erreur :** même schéma Try/Catch (e-mail « ÉCHEC - Flux 2 Notification » puis arrêt en échec).

### Flux 3 — Relance quotidienne

**Déclencheur :** récurrence, **tous les jours à 08:00**, fuseau `W. Central Africa Standard Time`.

**Étapes :**
1. Lit `Délai de relance (jours)` dans `ga_configurations`. Si la valeur est absente, **3 jours** est utilisé par défaut.
2. Calcule le seuil = maintenant − délai.
3. Lit l'e-mail du responsable (`E-mail du responsable`).
4. Récupère les demandes au statut `En attente` dont `ga_datedesoumission` est antérieure au seuil.
5. Parcourt les résultats : construit une liste HTML (`numéro - demandeur - montant DT`) et compte les demandes.
6. **Si le compteur est supérieur à 0**, envoie **un seul e-mail récapitulatif** au responsable (« Relance : demandes en attente de validation »).

**Gestion d'erreur :** même schéma Try/Catch (e-mail « ÉCHEC - Flux 3 Relance »).

### Flux 4 — Confirmation

**Déclencheur :** *Power Apps (V2)*. Trois entrées texte obligatoires : `numero`, `email`, `montant`.

**Étape unique :** envoie un e-mail Office 365 à l'adresse reçue, objet `Confirmation : demande <numéro> soumise`, indiquant que la demande du montant indiqué a été soumise au responsable.

Ce flux n'a **pas** de bloc Try/Catch. Sa connexion Office 365 est en mode `invoker` (exécution avec la connexion de l'utilisateur qui lance le flux), contrairement aux flux 1 à 3 où la connexion est intégrée au flux.

---

## Règles métier (dossier `Workflows`, fichiers `.xaml`)

Ce ne sont pas des flux Power Automate mais des règles métier Dataverse, livrées dans le même dossier `Workflows` de la solution.

| Règle | Condition | Effet |
|---|---|---|
| **Demande vide interdite** | `ga_statut = En attente` **et** `ga_montanttotal ≤ 0` | Message d'erreur sur `ga_montanttotal` : « Une demande doit contenir au moins une ligne pour être soumise. » |
| **Motif obligatoire si refus** | `ga_statut = Refusée` **et** `ga_motifdedecision` vide | Message d'erreur sur `ga_motifdedecision` : « Le motif est obligatoire en cas de refus. » |

---

## Connexions requises

Références de connexion utilisées par les flux :

- **Microsoft Dataverse** (`shared_commondataserviceforapps`) : flux 1, 2, 3
- **Approbations** (`shared_approvals`) : flux 1
- **Office 365 Outlook** (`shared_office365`) : flux 1, 2, 3 (connexion intégrée) et flux 4 (connexion `invoker`)

À l'import dans un autre environnement, ces références de connexion devront être reliées à des connexions valides.

---

## Points d'attention

Ces points sont issus de ce que j'ai vérifié dans le zip, pour que le README reste exact :

1. **Les deux règles métier sont à l'état « Brouillon »** dans l'export (non activées), contrairement aux flux qui sont activés. Elles sont aussi de type « message d'erreur », donc conçues pour les formulaires, pas pour l'application canvas. À vérifier dans l'environnement avant d'affirmer qu'elles sont actives.
2. **Le Flux 4 n'est pas appelé par l'application canvas incluse dans ce zip** : je n'ai trouvé aucun `.Run(` ni aucune source de données de type flux dans le code de l'application (version `ga_fida_36d1f`). Il est donc prévu pour être appelé depuis Power Apps, mais cet appel n'est pas présent dans cette version.
3. **Le statut `Approuvée`/`Refusée` est aussi modifié directement par l'application canvas** (écran Validation : boutons Approuver/Refuser, qui mettent à jour `ga_statut`, la date et le motif). Le Flux 1 peut produire le même résultat via Approvals. Les deux mécanismes existent dans la solution ; je n'ai pas déterminé lequel est utilisé en pratique. Le Flux 2 réagit dans les deux cas, car il se déclenche sur le changement de statut.
4. **Adresse d'alerte codée en dur** : les blocs Catch des flux 1, 2 et 3 envoient les e-mails d'échec à une adresse étudiante écrite directement dans le flux (pas dans `ga_configurations`).
5. **Seul l'e-mail du responsable est paramétrable** via `ga_configurations` ; il n'y a pas de gestion de plusieurs approbateurs ni de seuils de montant dans ces flux.
6. **Le Flux 3 n'envoie rien** s'il n'y a aucune demande en retard.

---

## Import

1. Power Apps / Power Automate → **Solutions** → **Importer une solution** → sélectionner `Gestiondesachats_1_0_3_0.zip`.
2. Renseigner ou créer les connexions demandées (Dataverse, Approbations, Office 365).
3. Créer dans la table `Configuration` les deux lignes `E-mail du responsable` et `Délai de relance (jours)` si elles n'existent pas dans l'environnement cible.
4. Vérifier que les flux sont activés, et activer les règles métier si elles doivent l'être.