<div align="center">

# Vidéo de démonstration

**Gestion des achats : demandes d'achat avec validation**
Atlas Mobilier SARL · Dataverse · Power Apps · Power Automate · Power BI

<a href="Demo_Gestion_Achats.mp4">
  <img src="miniature.png" alt="Miniature de la vidéo : centre de pilotage de l'application Gestion des achats" width="760">
</a>

![Durée](https://img.shields.io/badge/dur%C3%A9e-6_min_26_s-0F8B7A?style=for-the-badge)
![Qualité](https://img.shields.io/badge/qualit%C3%A9-1080p_%C2%B7_30_i%2Fs-0E2433?style=for-the-badge)
![Chapitres](https://img.shields.io/badge/chapitres-13-F2B134?style=for-the-badge)
![Données](https://img.shields.io/badge/donn%C3%A9es-fictives-6E7781?style=for-the-badge)

**[▶ Regarder la vidéo](Demo_Gestion_Achats.mp4)** &nbsp;·&nbsp; [⬇ Télécharger](https://github.com/ERP-IGL5/ghourabi-fida-gestion-achats/raw/main/video/Demo_Gestion_Achats.mp4) &nbsp;·&nbsp; [⌂ README principal](../README.md)

</div>

---

## Aperçu

<div align="center">

<a href="Demo_Gestion_Achats.mp4">
  <img src="apercu.gif" alt="Aperçu animé : recherche d'un dossier puis création d'une nouvelle demande d'achat" width="720">
</a>

<sub>Extrait de 10 secondes (chapitre « Centre de pilotage et nouvelle demande d'achat »)</sub>

</div>

La vidéo montre le **cycle d'achat complet** de la solution, de bout en bout, avec les trois rôles métier, les e-mails réellement reçus, l'application **Approbations** de Power Automate et le rapport **Power BI** actualisé. Aucune maquette : tout est tourné sur l'environnement Dataverse du projet.

> Toutes les données présentées sont **fictives** (mention rappelée dans le bandeau de la vidéo).

---

## Fiche technique

| | |
|---|---|
| **Fichier** | [`Demo_Gestion_Achats.mp4`](Demo_Gestion_Achats.mp4) |
| **Durée** | 6 min 26 s (consigne du sujet : 5 à 8 minutes) |
| **Image** | 1920 × 1080, 30 images par seconde |
| **Codecs** | H.264 (vidéo), AAC (audio), compatible tous navigateurs et lecteurs |
| **Poids** | 29,6 Mio (31 057 405 octets) |
| **Réalisation** | Décembre 2026, par Fida Ghourabi |
| **Solution présentée** | Dataverse `Gestiondesachats`, version 1.0.4.0 |
| **Navigation** | Bandeau de chapitre affiché en bas de l'écran, avec le rôle ou l'outil en cours |

---

## Chapitres

Chaque chapitre correspond à un bandeau affiché dans la vidéo. La colonne **Preuves** renvoie aux identifiants du [plan de tests](../docs/06-tests.md), dont les captures sont dans [`docs/captures/tests/`](../docs/captures/tests/).

| Minute | Rôle ou outil | Chapitre | Ce qui est démontré | Preuves |
|---|---|---|---|---|
| `0:00` | | **Titre** | Présentation du projet, des quatre outils et de l'auteur | |
| `0:05` | Employé | **Centre de pilotage et nouvelle demande d'achat** | Indicateurs clés, recherche et filtre par statut, formulaire de demande en 3 étapes, ajout d'articles, total estimé | A2, A5 |
| `1:01` | Employé | **Brouillon, ajout d'articles et soumission au responsable** | Modification d'un brouillon, récapitulatif, soumission, message de succès | A2, A3a, A7 |
| `1:51` | Notification | **E-mail de confirmation de soumission** | Flux 4, appelé depuis Power Apps, confirme au demandeur | F1 |
| `2:01` | Employé | **Suivi de la demande dans « Mes demandes »** | Le portefeuille de l'employé, filtré sur ses dossiers | A5 |
| `2:13` | Power Automate | **Circuit d'approbation (Approbations)** | Flux 1 : demande d'approbation reçue par le responsable, réponse *Approuver* | F2, F3 |
| `2:42` | Employé | **Statut de la demande mis à jour** | Le tableau de bord et la liste reflètent la décision (filtre *Approuvée*), sans intervention manuelle | F3 |
| `2:58` | Notification | **E-mail « demande approuvée »** | Flux 2 prévient le demandeur | F4 |
| `3:06` | Employé | **Suppression d'un brouillon** | Suppression d'un brouillon par son auteur (RG2) | A3b |
| `3:28` | Responsable | **Validation, contrôle du motif obligatoire et refus** | Refus **bloqué sans motif** (RG3), puis refus avec motif, fiche en statut *Refusée* | A8, A10, A11, D2, D3 |
| `4:23` | Notification | **E-mail « demande refusée »** | Flux 2 envoie le **motif du refus** au demandeur | F6 |
| `4:30` | Acheteur | **Création de la commande et réception fournisseur** | Rôle Acheteur : demandes Approuvées, commande `CA-xxxx` avec fournisseur, enregistrement de la réception | A13, A14, A15, A16 |
| `5:46` | Power Automate | **Relance automatique des demandes en retard** | Flux 3 : e-mail récapitulatif des demandes en attente depuis plus de 3 jours (RG6) | F9, F11 |
| `5:57` | Power BI | **Tableau de bord de suivi des achats** | Pages *Validations* et *Commandes et fournisseurs* : taux d'approbation, délais, montants par fournisseur | B2, B3 |
| `6:22` | | **Clôture** | « Cycle complet : demande, validation, commande, réception et suivi » | |

---

## Le parcours en un schéma

```mermaid
flowchart LR
    A["Employé<br/>crée et soumet<br/>0:05 – 1:51"] --> B["Flux 4 et Flux 1<br/>e-mail et approbation<br/>1:51 – 2:42"]
    B --> C["Responsable<br/>approuve ou refuse<br/>2:13 – 4:30"]
    C --> D["Flux 2<br/>e-mail de décision<br/>2:58 et 4:23"]
    D --> E["Acheteur<br/>commande et réception<br/>4:30 – 5:46"]
    E --> F["Flux 3<br/>relance quotidienne<br/>5:46"]
    F --> G["Power BI<br/>pilotage<br/>5:57"]

    classDef r fill:#0F8B7A,stroke:#0E2433,color:#fff
    classDef f fill:#0066FF,stroke:#0E2433,color:#fff
    classDef b fill:#F2C811,stroke:#0E2433,color:#000
    class A,C,E r
    class B,D,F f
    class G b
```

Le processus correspondant est modélisé en **BPMN 2.0** dans [`docs/diagrammes/processus-bpmn.bpmn`](../docs/diagrammes/processus-bpmn.bpmn) (voir le [README principal](../README.md#2-processus-métier-bpmn-20)).

---

## Ce que la vidéo démontre

| Exigence | Où la voir |
|---|---|
| **Trois rôles** avec écrans et droits différents | Employé (`0:05`), Responsable (`3:28`), Acheteur (`4:30`) |
| **Circuit de validation** avec décision et motif | `2:13` approbation, `3:28` refus avec motif |
| **Règle de gestion appliquée en direct** | Refus sans motif bloqué (RG3, `3:28`) ; suppression d'un brouillon par son auteur (RG2, `3:06`) |
| **Notifications automatiques** | Confirmation (`1:51`), approbation (`2:58`), refus (`4:23`) |
| **Automatisation planifiée** | Relance des demandes en retard (RG6, `5:46`) |
| **Intégration entre les outils** | Power Apps, Dataverse, Power Automate et Power BI sur les mêmes données |
| **Tableau de bord métier** | Power BI (`5:57`) |
| **Cycle complet** | Brouillon, En attente, Approuvée ou Refusée, Commandée, Reçue |

---

## Reproduire la démonstration

La vidéo peut être rejouée à l'identique sur un environnement de test :

1. Suivre l'[installation et l'import](../README.md#5-installation-et-import) de la solution `Gestiondesachats_1_0_4_0.zip`.
2. Saisir le [jeu de données de test](../docs/04-jeu-de-donnees-test.md).
3. Utiliser le profil **Administrateur** et le menu *Mode démonstration / Rôle* pour basculer entre Employé, Responsable et Acheteur : voir les [comptes de démonstration](../README.md#6-comptes-et-rôles-de-démonstration).
4. Pour recevoir les e-mails, créer les demandes depuis l'application avec un compte à **adresse réelle** : les adresses `.example` ne reçoivent rien.
5. Suivre le **parcours guidé en 6 étapes** du [README principal](../README.md#parcours-de-démonstration-guidé-5-minutes).

Le scénario de la soutenance en direct est décrit dans [`presentation/README.md`](../presentation/README.md).

---

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| [`Demo_Gestion_Achats.mp4`](Demo_Gestion_Achats.mp4) | La vidéo de démonstration |
| [`miniature.png`](miniature.png) | Image d'aperçu (1280 px de large), extraite de la vidéo à `0:12` |
| [`apercu.gif`](apercu.gif) | Boucle animée de 10 secondes, utilisée dans le README principal |
| `README.md` | Ce fichier |

<details>
<summary><b>Régénérer la miniature et l'aperçu animé (ffmpeg)</b></summary>

Les deux visuels sont produits à partir de la vidéo avec [FFmpeg](https://ffmpeg.org/). À lancer depuis le dossier `video/` :

```bash
# Miniature : image à la 12e seconde
ffmpeg -ss 12 -i Demo_Gestion_Achats.mp4 -frames:v 1 -vf "scale=1280:-1" miniature.png

# Aperçu animé : 10 s à partir de 0:36, recadré sur l'application, palette optimisée
ffmpeg -ss 36 -t 10 -i Demo_Gestion_Achats.mp4 \
  -vf "crop=1176:662:364:224,fps=7,scale=760:-1:flags=lanczos,split[a][b];[a]palettegen=max_colors=96:stats_mode=diff[p];[b][p]paletteuse=dither=bayer:bayer_scale=4" \
  apercu.gif
```

</details>

<details>
<summary><b>Lire la vidéo directement dans le navigateur ou la partager</b></summary>

- **Dans GitHub** : cliquer sur [`Demo_Gestion_Achats.mp4`](Demo_Gestion_Achats.mp4) ouvre une page avec un lecteur intégré.
- **Hors GitHub** : utiliser le lien de [téléchargement direct](https://github.com/ERP-IGL5/ghourabi-fida-gestion-achats/raw/main/video/Demo_Gestion_Achats.mp4).
- **Lecteur intégré dans un README** : GitHub affiche un lecteur en ligne pour un fichier MP4 glissé-déposé dans l'éditeur web d'un README ou d'un commentaire (le fichier est alors hébergé par GitHub).
- **Poids du dépôt** : la vidéo pèse 29,6 Mio, sous la limite de 100 Mio par fichier de GitHub. Un clone complet du dépôt la télécharge ; pour l'éviter, utiliser `git clone --filter=blob:limit=10m`.

</details>

---

<div align="center">

[⌂ Retour au README principal](../README.md) &nbsp;·&nbsp; [Rapport](../rapport/README.md) &nbsp;·&nbsp; [Présentation](../presentation/README.md) &nbsp;·&nbsp; [Tests](../docs/06-tests.md)

<sub>**Auteur :** Fida Ghourabi, IGL5, module ERP · Toutes les données présentées sont fictives.</sub>

</div>
