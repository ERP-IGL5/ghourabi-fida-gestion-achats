# Guide utilisateur

Ce guide explique comment utiliser l'application **Gestion des achats** d'Atlas Mobilier SARL. Il s'adresse aux trois rôles : **Employé**, **Responsable** et **Acheteur**.

> Toutes les données montrées sont **fictives**.

---

## 1. Démarrer

### Accéder à l'application

1. Ouvrir <https://make.powerapps.com> et se connecter avec son compte professionnel.
2. Menu **Applications**, puis **Gestion des achats**, puis **Lire**.
3. L'application s'ouvre sur le **tableau de bord**, en format paysage (tablette ou ordinateur).

### Votre rôle

L'application affiche les écrans et les boutons selon votre **rôle**, enregistré par l'administrateur dans la table *Utilisateur applicatif*. Si votre adresse n'y figure pas, un message « Accès non autorisé » s'affiche.

L'administrateur (profil technique) dispose en plus de la zone **« Mode démonstration / Rôle »** dans le menu latéral : elle permet de simuler l'Employé, le Responsable ou l'Acheteur.

### Le menu latéral

| Entrée du menu | Pour quoi faire |
|---|---|
| ◈ Tableau de bord | Indicateurs, dernières demandes, répartition par statut |
| ▤ Mes demandes / Toutes les demandes | Liste des demandes (les vôtres, ou toutes selon le rôle) |
| ▤ Demandes approuvées | Demandes prêtes à être commandées |
| ＋ Nouvelle demande | Créer une demande (Employé) |

### Les statuts d'une demande

```
Brouillon  →  En attente  →  Approuvée  →  Commandée  →  Reçue
                   └──────→  Refusée (avec motif)
```

La fiche d'une demande affiche une **frise de suivi** (Brouillon, En attente, Approuvée, Commandée, Reçue) qui montre où en est le dossier.

---

## 2. Employé : créer et suivre une demande

### Créer une demande

1. Cliquer sur **＋ Nouvelle demande**.
2. **Étape 01, Informations** : choisir le département.
3. **Étape 02, Articles** : choisir un article, saisir la quantité et le prix (en DT), puis **＋ Ajouter la ligne**. Répéter pour chaque article. **Vider les lignes** efface la saisie.
4. **Étape 03, Vérification** : contrôler le récapitulatif et le **montant total estimé** (somme des lignes).
5. Choisir :
   - **Enregistrer le brouillon** pour continuer plus tard ;
   - **Soumettre au responsable** pour lancer la validation.

Une demande **sans aucune ligne ne peut pas être soumise** : un message « Ajoutez au moins un article. » s'affiche.

### Après la soumission

- La demande passe au statut **En attente**.
- Vous recevez un **e-mail de confirmation** avec le numéro (DA-xxxx) et le montant.
- Le responsable reçoit une demande d'approbation.

### Modifier ou supprimer une demande

Uniquement tant qu'elle est en **Brouillon** :

1. Ouvrir la demande depuis **Mes demandes** (la fiche s'affiche).
2. **✎ Modifier / soumettre** pour reprendre la saisie ; la suppression se fait aussi depuis la fiche.

Une demande **En attente** ou au-delà s'affiche en lecture seule.

### Connaître la décision

Vous recevez un **e-mail** dès que le responsable décide :

- **Approuvée** : l'e-mail rappelle le numéro et le montant, l'acheteur passera la commande.
- **Refusée** : l'e-mail contient le **motif du refus**.

Le statut et le motif sont aussi visibles sur la fiche de la demande.

---

## 3. Responsable : valider les demandes

### Recevoir et examiner

Chaque demande soumise déclenche une **demande d'approbation** envoyée par e-mail (également visible dans l'application *Approbations*). Dans l'application :

1. Ouvrir la liste filtrée sur le statut *En attente*.
2. Ouvrir la fiche d'une demande et cliquer sur **✓ Examiner cette demande**.

### Décider

L'écran **Centre de validation** affiche le dossier. Vérifier les articles et le montant, puis :

- **✓ Approuver** : la demande passe à *Approuvée*, la date de décision est enregistrée.
- **Refuser** : saisir le **motif du refus** (obligatoire), puis refuser. Sans motif, le refus est bloqué.

Une décision peut aussi être prise depuis la demande d'approbation reçue par e-mail ou dans l'application *Approbations*. **La première décision enregistrée fait foi** : une demande déjà traitée n'est pas modifiée par une seconde réponse.

### Relances

Si une demande reste **En attente plus de 3 jours**, vous recevez chaque jour à 8 h un **e-mail récapitulatif** des demandes à traiter.

---

## 4. Acheteur : commander et réceptionner

### Créer une commande

1. Ouvrir **▤ Demandes approuvées**.
2. Ouvrir la fiche d'une demande *Approuvée* et cliquer sur **▣ Créer une commande**. (Ce bouton n'existe que pour les demandes approuvées.)
3. Sur l'écran **Commandes fournisseurs**, choisir le **fournisseur**, puis **▣ Confirmer la commande**.
4. Un numéro de commande (CA-xxxx) est généré ; la demande passe à *Commandée*.

### Enregistrer la réception

1. Ouvrir la fiche de la demande *Commandée* et cliquer sur **▦ Rédiger la réception**.
2. Sur l'écran **Réceptions fournisseurs**, contrôler la livraison, cocher **« J'atteste avoir contrôlé la livraison »**, puis **✓ Confirmer la réception**.
3. La commande et la demande passent à *Reçue*, avec la date de réception.

---

## 5. Suivre les achats dans Power BI

Le responsable ou la direction consulte le rapport **Power BI** (fichier `powerbi/Achats.pbix`) :

| Page | Contenu |
|---|---|
| Vue d'ensemble | Nombre de demandes, montants, répartition par statut et par département |
| Validations | Demandes en attente, en retard, délai moyen de décision, taux d'approbation, motifs de refus |
| Commandes et fournisseurs | Commandes passées et reçues, délais de livraison, filtre par fournisseur |
| Articles demandés | Quantités et montants par article |

Un employé connecté au rapport avec le rôle `Employe` ne voit que **ses propres demandes**.

---

## 6. Problèmes fréquents

| Problème | Cause probable | Solution |
|---|---|---|
| « Accès non autorisé » | Votre adresse n'est pas dans la table *Utilisateur applicatif* | Demander à l'administrateur de l'ajouter avec votre rôle |
| Impossible de soumettre | La demande n'a aucune ligne | Ajouter au moins un article |
| Impossible de refuser | Le motif est vide | Saisir le motif du refus |
| Pas de bouton **Créer une commande** | La demande n'est pas *Approuvée*, ou vous n'êtes pas Acheteur | Vérifier le statut et le rôle |
| Impossible de modifier une demande | Elle n'est plus en *Brouillon* | Les demandes soumises sont en lecture seule |
| E-mail de confirmation non reçu | Le flux n'a pas pu envoyer l'e-mail ; l'application affiche un avertissement mais la demande reste soumise | Vérifier le statut sur la fiche ; contacter l'administrateur |
| Chiffres Power BI inchangés | Le rapport est en mode Import | Cliquer sur **Actualiser** |

---

## 7. Pour aller plus loin

- [Règles de gestion et rôles](05-securite-et-regles-metier.md)
- [Description de l'application](../powerapps/README.md)
- [Description des flux](../powerautomate/README.md)
- [Description du rapport Power BI](../powerbi/README.md)
