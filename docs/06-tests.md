# Plan de tests

**Projet :** Gestion des demandes d'achat avec validation (Atlas Mobilier SARL)
**Auteur :** Fida Ghourabi, IGL5, module ERP
**Date :** 16 décembre 2026

Ce document décrit les tests de la solution complète : Dataverse (règles métier et sécurité), application Power Apps, flux Power Automate et rapport Power BI. Les données de test sont celles de [`04-jeu-de-donnees-test.md`](04-jeu-de-donnees-test.md) (toutes fictives).

La colonne **Résultat** indique `OK` si le résultat obtenu correspond au résultat attendu, et `KO` dans le cas contraire, avec une courte précision sur ce qui a été observé.

La colonne **Preuve** renvoie vers une capture rangée dans `docs/captures/tests/`.

---

## 1. Préparation

1. Importer la solution `Gestiondesachats_1_0_4_0.zip` (voir [`powerautomate/README.md`](../powerautomate/README.md), section 6).
2. Saisir le jeu de données (5 fournisseurs, 10 articles, 3 paramètres de configuration, 6 demandes, 2 commandes).
3. Ajouter les 4 lignes de la table **Utilisateur applicatif** (document 05, section 1.3).
4. Mettre **l'adresse du compte de test** dans les paramètres « E-mail du responsable » et « E-mail de l'acheteur », pour recevoir les e-mails des flux.
5. **Activer les flux 1, 2 et 3 après la saisie du jeu de données**, sinon la création de DA-0002 (statut En attente) déclenche une demande d'approbation inutile.
6. Pour recevoir les e-mails de confirmation et de décision, créer les demandes de test **depuis l'application avec le compte du développeur** : les adresses `.example` des demandes du jeu de données ne reçoivent rien.

---

## 2. Tests Dataverse : règles métier et validations

| ID | Règle | Scénario | Résultat attendu | Résultat | Preuve |
|---|---|---|---|---|---|
| D1 | RG1 | Dans Dataverse, créer directement une demande sans ligne, avec un montant total de 0 et le statut *En attente* | Erreur « Une demande doit contenir au moins une ligne pour être soumise. », enregistrement refusé | OK | [Capture](captures/tests/D1-erreur-demande-vide.png) |
| D2 | RG3 | Dans Dataverse, passer une demande de test à *Refusée* en laissant le motif vide, puis enregistrer | Erreur « Le motif est obligatoire en cas de refus. » | OK — la ligne sans motif n'est pas enregistrée ; les demandes refusées enregistrées ont un motif, y compris « Motif non précisé ». | [Ligne non enregistrée](captures/tests/D2-erreur-motif-obligatoire.png), [motifs dans Dataverse](captures/tests/D2-motifs-refus-dataverse.png) |
| D3 | RG3 | Dans Dataverse, passer une demande à *Refusée*, saisir un motif, puis enregistrer | Enregistrement accepté avec le motif renseigné | OK | [Capture](captures/tests/D3-refus-avec-motif.png) |
| D4 | Validation | Créer une ligne de demande avec une quantité de 0 | Refus (quantité minimale 1) | OK | [Capture](captures/tests/D4-erreur-quantite.png) |
| D5 | Validation | Créer une ligne avec un prix unitaire de -5 | Refus (minimum 0) | OK | [Capture](captures/tests/D5-erreur-prix.png) |
| D6 | RG5 | Vérifier dans Dataverse la ligne de DA-0001 et le total de la demande | Une ligne à 46 DT ; montant total = 46 DT | OK — la table *Ligne de demande* montre une ligne liée à DA-0001 de 46 DT et la table *Demande d'achat* affiche un montant total de 46 DT. | [Total de DA-0001](captures/tests/D6-total-DA0001.png), [ligne de DA-0001](captures/tests/D6-ligne-DA0001.png) |
| D7 | RG7 | Créer deux demandes à la suite | Numéros consécutifs au format DA-xxxx | OK — DA-0028 et DA-0029 sont consécutives. | [Capture](captures/tests/D7-numeros-consecutifs.png) |
| D8 | API | Ouvrir `/api/data/v9.2/ga_fournisseurs` dans le navigateur | Réponse JSON avec les fournisseurs (requête limitée à 5) | OK | [Capture](captures/tests/D8-api-fournisseurs.png) |

---

## 3. Tests de l'application Power Apps

Le profil **Administrateur** permet de simuler chaque rôle.

### 3.1 Rôle Employé

| ID | Scénario | Résultat attendu | Résultat | Preuve |
|---|---|---|---|---|
| A1 | Avec le rôle simulé *Employé*, ouvrir l'écran *Commandes fournisseurs*, réservé au rôle *Acheteur* | L'écran d'achat est bloqué et le message « Accès réservé au rôle Acheteur » s'affiche | OK — avec le rôle *Employé*, l'écran *Commandes fournisseurs* affiche « Accès réservé au rôle Acheteur ». | [Capture](captures/tests/A1-employe-acces-ecran-acheteur-refuse.png) |
| A2 | Créer une demande avec 2 lignes (ART-008 × 20, ART-009 × 3) | Statut *Brouillon*, total 355,000 DT | OK — DA-0030 enregistrée en brouillon avec 2 lignes et un total de 355,00 DT. | [Capture](captures/tests/A2-creation-demande.png) |
| A3 | Modifier puis supprimer la demande en *Brouillon* | Modification et suppression possibles (RG2) | OK — brouillon DA-0030 modifié et enregistré, puis supprimé. | [Modification](captures/tests/A3a-modification-brouillon.png), [suppression](captures/tests/A3b-suppression-brouillon.png) |
| A4 | Ouvrir une demande *En attente* | Pas de bouton Modifier ni Supprimer (RG2) | OK — DA-0031 est affichée en lecture seule pour le rôle Employé. | [Capture](captures/tests/A4-detail-demande-en-attente.png) |
| A5 | Consulter la liste des demandes | Seules les demandes du demandeur sont visibles | OK — liste consultée avec le rôle Employé connecté au compte demandeur. | [Capture](captures/tests/A5-liste-mes-demandes.png) |
| A6 | Soumettre une demande sans ligne | Soumission refusée (RG1) | OK — message « Ajoutez au moins un article. » affiché et bouton de soumission désactivé. | [Capture](captures/tests/A6-blocage-soumission-vide.png) |
| A7 | Soumettre une demande avec lignes | Statut *En attente* | OK — DA-0031 soumise au responsable et visible dans la liste avec le statut *En attente*. | [Capture](captures/tests/A7-demande-soumise.png) |

### 3.2 Rôle Responsable

| ID | Scénario | Résultat attendu | Résultat | Preuve |
|---|---|---|---|---|
| A8 | Ouvrir la validation | Liste des demandes *En attente* | OK — le rôle Responsable voit les 11 demandes en attente. | [Capture](captures/tests/A8-liste-attente-responsable.png) |
| A9 | Approuver une demande | Statut *Approuvée*, date de décision remplie | OK — Dataverse montre des demandes approuvées avec leur date de décision, notamment DA-0006 (15/12/2026 18:45). | [Formulaire](captures/tests/A9-formulaire-validation.png), [demande approuvée](captures/tests/A9-demande-approuvee-DA0014.png), [dates de décision](captures/tests/A9-dates-decision-dataverse.png) |
| A10 | Refuser sans motif | Refus bloqué (RG3) | OK — le refus sans motif est bloqué avec le message demandant de sélectionner une demande et de saisir le motif. | [Capture](captures/tests/A10-refus-sans-motif-bloque.png) |
| A11 | Refuser avec un motif | Statut *Refusée*, motif enregistré | OK — DA-0001 refusée et motif « test motif » enregistré. | [Motif saisi](captures/tests/A11-motif-refus-saisi.png), [refus enregistré](captures/tests/A11-refus-enregistre.png) |
| A12 | Chercher un bouton de commande sur une demande approuvée | Absent pour ce rôle | OK — aucun bouton de commande visible pour le rôle Responsable. | [Capture](captures/tests/A12-responsable-sans-commande.png) |

### 3.3 Rôle Acheteur

| ID | Scénario | Résultat attendu | Résultat | Preuve |
|---|---|---|---|---|
| A13 | Ouvrir DA-0002 (*Approuvée*) avec le rôle Acheteur | Bouton de création de commande visible | OK — bouton « Créer une commande » visible pour DA-0002 approuvée. | [Capture](captures/tests/A13-DA0002-approuvee-commande-visible.png) |
| A14 | Créer la commande de DA-0002 avec un fournisseur | Numéro CA-xxxx, demande en *Commandée* | OK — commande CA-0003 créée pour DA-0002 ; statut *Commandée*. | [Préparation](captures/tests/A14-preparation-commande-DA0002.png), [confirmation](captures/tests/A14-commande-creee.png), [commande créée](captures/tests/A14-CA0003-commande-DA0002.png) |
| A15 | Consulter les demandes avec le rôle Acheteur | Seules les demandes *Approuvée*, *Commandée* et *Reçue* sont visibles ; demandes *En attente* et *Brouillon* exclues | OK — la liste Acheteur affiche les statuts *Commandée*, *Approuvée* et *Reçue*. | [Capture](captures/tests/A15-liste-acheteur-statuts.png) |
| A16 | Enregistrer la réception de la commande CA-0001 | Commande et demande en *Reçue*, date de réception remplie | OK — CA-0001 liée à DA-0007 est *Reçue* avec la date du 15/12/2026 ; DA-0007 est également *Reçue*. | [Avant réception](captures/tests/A16-reception-a-confirmer.png), [confirmation](captures/tests/A16-reception-enregistree.png), [commande et date enregistrées](captures/tests/A16-commandes-dates-statuts-dataverse.png) |

### 3.4 Interface

| ID | Scénario | Résultat attendu | Résultat | Preuve |
|---|---|---|---|---|
| A17 | Ouvrir l'application sur téléphone ou en affichage tablette | Écrans lisibles, sans contenu coupé | OK — le tableau de bord est lisible sans coupure en aperçu tablette paysage et en aperçu téléphone paysage. | [Aperçu tablette](captures/tests/A17-tablette-paysage-1.png), [aperçu téléphone](captures/tests/A17-telephone-paysage.png) |

**A2 et A3 — exécution :** DA-0030 a été enregistrée en brouillon avec les deux lignes attendues et un total de 355,00 DT. Le brouillon a ensuite été modifié, enregistré, puis supprimé. Voir les captures A2 et A3 liées dans les tableaux.

---

## 4. Tests des flux Power Automate

Ce sont les tests les plus importants pour la démonstration : ils prouvent la robustesse des flux.

| ID | Flux | Scénario | Résultat attendu | Résultat | Preuve |
|---|---|---|---|---|---|
| F1 | 4 | Soumettre une demande depuis Power Apps | E-mail « Confirmation : demande DA-xxxx soumise » reçu avec le bon montant | OK — confirmation reçue pour DA-0049, montant 46,00 DT (15/12/2026 à 20:40). | [Soumission](captures/tests/F1-demande-soumise-DA0049.png), [e-mail](captures/tests/F1-email-confirmation-DA0049.png) |
| F2 | 1 | Même soumission | Demande d'approbation reçue par le responsable (e-mail et application Approbations) avec numéro, demandeur, montant | OK — demande DA-0049 reçue, avec demandeur et montant de 46 DT ; réponse ensuite enregistrée dans Approbations. | [E-mail d'approbation](captures/tests/F2-demande-approbation-DA0049.png), [réponse Approbations](captures/tests/F3-reponse-approbation-DA0049.png) |
| F3 | 1 | Approuver dans Approbations | Statut *Approuvée*, date de décision remplie | OK — DA-0049 est *Approuvée* ; date de décision vérifiée dans Dataverse : 15/12/2026 à 20:40 (heure locale). | [état Dataverse](captures/tests/F3-demande-approuvee-dataverse-DA0049.png) |
| F4 | 2 | Même approbation | E-mail « Votre demande DA-xxxx est approuvée » reçu | OK — e-mail reçu pour DA-0049 à 20:44. | [E-mail](captures/tests/F4-email-approuvee-DA0049.png) |
| F5 | 1 | Refuser avec un commentaire | Statut *Refusée*, commentaire enregistré comme motif | OK — DA-0048 est *Refusée* avec le motif « Test motif ». | [État et motif dans Dataverse](captures/tests/F5-refus-motif-dataverse-DA0048.png), [motif saisi](captures/tests/F5-refus-avec-motif-DA0048.png) |
| F6 | 2 | Même refus | E-mail « refusée » avec le motif | OK — e-mail reçu pour DA-0048 avec le motif « Test motif ». | [E-mail](captures/tests/F6-email-refusee-motif-DA0048.png) |
| F7 | 1 | Refuser sans commentaire | Motif « Motif non précisé » enregistré, la règle métier RG3 est satisfaite | OK — DA-0047 est *Refusée* sans commentaire et le motif « Motif non précisé » est enregistré dans Dataverse. | [Refus sans commentaire](captures/tests/F7-refus-sans-commentaire-DA0047.png), [e-mail avec motif par défaut](captures/tests/F7-email-refusee-motif-defaut-DA0047.png) |
| F8 | 1 | Modifier le statut d'une demande pendant l'attente de l'approbation, puis répondre | La décision n'écrase pas le statut (condition *Encore_en_attente*) | OK — DA-0046 a été passée à *Brouillon* pendant l'attente, puis est restée *Brouillon* après la réponse à l'approbation ; aucune date de décision n'a été renseignée. | [Demandes en attente](captures/tests/F8-liste-demandes-attente-DA0046.png), [statut Brouillon avant réponse](captures/tests/F8-statut-brouillon-avant-reponse-DA0046.png), [réponse à l'approbation](captures/tests/F8-reponse-approbation-DA0046.png), [statut final](captures/tests/F8-statut-final-brouillon-DA0046.png) |
| F9 | 3 | Mettre « Délai de relance (jours) » à 0, laisser DA-0012 *En attente*, lancer le flux 3 manuellement | Un e-mail récapitulatif au responsable contenant DA-0012 | OK — délai réglé à 0 ; exécution manuelle réussie et e-mail reçu avec 18 demandes en attente, dont DA-0012 (46 DT). | [Configuration](captures/tests/F9-configuration-delai-zero.png), [exécution](captures/tests/F9-execution-flux3-reussie.png), [e-mail](captures/tests/F9-email-relance-DA0012.png) |
| F10 | 3 | Même test sans aucune demande *En attente* | Aucun e-mail envoyé | OK — aucune demande en attente, aucun e-mail reçu (résultat communiqué par l'utilisatrice) ; l'exécution de Flux 3 est réussie. | [Historique de l'exécution](captures/tests/F10-aucune-relance.png) |
| F11 | 3 | Remettre le délai à 3 jours et relancer le flux | Les demandes récentes ne sont pas relancées ; seules les demandes en attente depuis plus de 3 jours apparaissent | OK — l'e-mail du 15/12 contient DA-0018 (en attente depuis plus de 3 jours) ; DA-0012, soumise le 13/12, n'y apparaît pas. | [DA-0012 en attente](captures/tests/F11-demande-recente-exclue-DA0012.png), [e-mail avec DA-0018 seulement](captures/tests/F11-email-relance-seuil-3-jours-DA0018.png) |
| F12 | 1 | Provoquer une erreur de configuration du responsable, puis soumettre | Bloc Catch : e-mail « ÉCHEC - Flux 1 », exécution en échec | OK — la soumission de DA-0050 déclenche l'e-mail « ÉCHEC - Flux 1 Approbation » ; l'historique montre l'action Approbation en échec, le Catch réussi et la terminaison en statut *Failed*. | [Soumission](captures/tests/F12-soumission-DA0050.png), [e-mail d'échec](captures/tests/F12-email-echec-DA0050.png), [historique du Catch](captures/tests/F12-historique-echec-catch-DA0050.png) |
| F13 | 1, 2, 3 | Vérifier le bloc Catch dans l'éditeur (run after : Failed, TimedOut) | Les options *a échoué* et *a expiré* sont cochées pour les trois flux | OK — les captures de configuration du Catch confirment les deux options cochées dans les flux 1, 2 et 3 ; l'exécution F12 prouve également le déclenchement du Catch après un échec (*Failed*). | [Flux 1](captures/tests/F13-run-after-flux1.png), [Flux 2](captures/tests/F13-run-after-flux2.png), [Flux 3](captures/tests/F13-run-after-flux3.png), [Exécution F12](captures/tests/F12-historique-echec-catch-DA0050.png) |
| F14 | 1 à 4 | Consulter l'historique des exécutions | Exécutions réussies pour F1 à F11, échec visible pour F12 | OK — les historiques des flux 1 à 4 montrent des exécutions réussies ; l'échec F12 est visible dans le flux 1. | [Flux 1](captures/tests/F14-historique-flux1.png), [Flux 2](captures/tests/F14-historique-flux2.png), [Flux 3](captures/tests/F14-historique-flux3.png), [Flux 4](captures/tests/F14-historique-flux4.png) |

Après F12 et F9, **remettre les paramètres de configuration à leur valeur d'origine**.

---

## 5. Tests du rapport Power BI

Les valeurs attendues du mode Test sont déjà listées dans [`powerbi/README.md`](../powerbi/README.md), section 9. Ils se déroulent ainsi :

| ID | Scénario | Résultat attendu | Résultat | Preuve |
|---|---|---|---|---|
| B1 | Page *Vue d'ensemble*, mode Test | 6 demandes, 1 940,000 DT | OK | [Capture](captures/tests/B1-vue-ensemble-test.png) 
| B2 | Page *Validations*, mode Test | 1 demande en retard (DA-0002), taux d'approbation 75 % | OK | [Capture](captures/tests/B2-validations-test.png)  |
| B3 | Page *Commandes et fournisseurs*, mode Test | 2 commandes, 500 DT, délai moyen de livraison 5 jours | OK | [Capture](captures/tests/B3-commandes-test.png)  |
| B4 | Page *Articles demandés*, mode Test | 62 unités, 1 940,000 DT de lignes, 9 articles distincts | OK | [Capture](captures/tests/B4-articles-demandes-test.png) |
| B5 | Mode Dataverse, actualisation du rapport | 24 demandes, 2 124,100 DT ; chiffres visibles sur les pages Vue d'ensemble, Validations, Commandes et Articles | OK | [Vue d'ensemble](captures/tests/B5-mode-dataverse-vue-ensemble.png) ; [Validations](captures/tests/B5-mode-dataverse-validations.png) ; [Commandes](captures/tests/B5-mode-dataverse-commandes.png) ; [Articles](captures/tests/B5-mode-dataverse-articles.png) |
| B6 | Afficher en tant que le rôle `Employe` avec un e-mail de demandeur | Seules les demandes de cette personne sont visibles (RLS) | OK — le rôle Employe et l'identité de test sont sélectionnés, puis le rapport s'affiche dans ce contexte. | [Sélection du rôle et de l'utilisateur](captures/tests/B6-afficher-comme-employe.png) ; [résultat après application](captures/tests/B6-resultat-articles.png) |

---

## 6. Scénario de bout en bout (pour la vidéo de démonstration)

Ce parcours enchaîne les tests précédents en 5 à 8 minutes :

1. **Employé** : créer une demande de 2 lignes, la soumettre (A2, A7).
2. **Flux 4 et 1** : montrer l'e-mail de confirmation et la demande d'approbation (F1, F2).
3. **Responsable** : approuver dans Approbations (F3), puis montrer l'e-mail reçu par le demandeur (F4).
4. **Acheteur** : créer la commande, puis enregistrer la réception (A14, A16).
5. **Power BI** : actualiser et montrer que les chiffres ont changé (B5).
6. **Un cas d'erreur** : un refus sans motif bloqué (D2) ou l'e-mail « ÉCHEC » (F12).

---

## 7. Synthèse

| Domaine | Tests | Résultat renseigné | À confirmer | À exécuter |
|---|---:|---:|---:|---:|
| Dataverse | 8 | 8 | 0 | 0 |
| Power Apps | 17 | 17 | 0 | 0 |
| Power Automate | 14 | 14 | 0 | 0 |
| Power BI | 6 | 6 | 0 | 0 |
| **Total** | **45** | **45** | **0** | **0** |

Les 45 tests ont un résultat renseigné et sont marqués OK. Aucun test ne reste à confirmer ou à exécuter.

---

## 8. Conditions d'exécution et limites

- **Environnement :** les tests ont été exécutés le 15 décembre 2026 dans l'environnement de développement *Sales Trial*. Cet environnement contenait déjà les demandes créées pendant le développement, en plus du jeu de données de [`04-jeu-de-donnees-test.md`](04-jeu-de-donnees-test.md). Les numéros de demande des preuves (DA-0046 à DA-0050, par exemple) viennent de ces données, et certains résultats attendus ont été adaptés en conséquence (D6, F9).
- **Power BI :** B1 à B4 ont été exécutés en mode `Test` (jeu de données CSV) ; B5 a été exécuté avec le mode `Dataverse`.
- **Rôles :** A1 a été vérifié avec le rôle simulé *Employé* sur l'écran *Commandes fournisseurs*, réservé au rôle *Acheteur*.
- **Flux :** F9, F11 et F12 modifient la table *Configuration* (délai de relance, e-mail du responsable) ; ces paramètres doivent être remis à leur valeur d'origine après les tests.
- **Version de la solution :** les règles métier de Dataverse (D1 à D3) ne sont actives qu'à partir de la version 1.0.4.0 ; elles étaient à l'état brouillon dans les versions précédentes. Les tests décrits ici correspondent donc à la version 1.0.4.0.
