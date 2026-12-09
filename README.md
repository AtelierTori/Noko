# Noko

**Du modèle 3D à la fiche de débit : un outil gratuit de calepinage et de débit pour la menuiserie et l'agencement, qui tourne dans le navigateur.**

Noko lit un modèle 3D (SolidCraft, FBX, SketchUp) et en tire la liste des pièces, avec leurs dimensions et leurs matières. Le **sens du fil** et les **chants** se règlent ensuite directement dans Noko, pièce par pièce ou sur le modèle 3D. Noko calcule enfin le calepinage sur vos panneaux en stock et produit une fiche de débit prête à imprimer. Tout se passe dans une seule page web : aucun compte, aucune installation, et le calcul se fait dans votre navigateur.

[Site](https://www.ateliertori.com/tool/noko) · [Essayer Noko dans le navigateur](https://www.ateliertori.com/tool/noko) · [Guide d'utilisation](docs/noko.md) · [User guide (EN)](docs/noko.en.md) · [Atelier Tori](https://www.ateliertori.com)

[![Visite du viewer 3D de Noko : rotation du modèle d'un meuble à cinq caissons, survol d'une pièce avec ses dimensions et sa matière, isolation d'une pièce par double clic droit](docs/media/01-viewer-3d.gif)](docs/media/01-viewer-3d.mp4)

*Un meuble à cinq caissons importé dans Noko : rotation, survol des pièces, isolation d'un plateau. [Vidéo complète (MP4)](docs/media/01-viewer-3d.mp4).*

---

## Ce que fait Noko

### 1. Un viewer 3D pour contrôler le modèle

Le modèle importé s'affiche en 3D, coloré par sous-ensemble ou par matière, avec le sens du fil dessiné sur chaque pièce.

- **Rotation, déplacement, zoom** à la souris ou au doigt, **double clic** pour recentrer.
- **Survol d'une pièce** : son repère, son sous-ensemble, ses dimensions (longueur × largeur × épaisseur) et sa matière s'affichent en haut à droite.
- **Double clic droit** sur une pièce : elle est isolée, les autres deviennent transparentes. Un double clic droit dans le vide réaffiche tout.
- La **légende** liste les sous-ensembles et permet de les masquer.

![Rotation, survol et isolation d'une pièce dans le viewer 3D](docs/media/01-viewer-3d.gif)

### 2. Un éditeur de chants directement sur le modèle

Plus besoin de cocher des cases dans un tableau en essayant de se souvenir quelle tranche est la « gauche » de quelle pièce : on les pose sur le modèle.

- Le bouton **Éditeur de chants** active le mode d'édition.
- On **isole une pièce** (double clic droit), on la rapproche à la molette, puis on **clique sur une tranche** pour poser un chant. Un nouveau clic le retire.
- Les chants posés sont repris dans la fiche de débit, dans le calepinage et dans le PDF.

![Pose et retrait de chants sur les tranches d'une pièce isolée](docs/media/02-editeur-chants.gif)

### 3. Les panneaux cintrés, dépliés automatiquement

Un panneau cintré (contreplaqué cintré, par exemple) ne se débite pas à plat : c'est son **développé** qui compte. Noko reconnaît ces pièces à l'import, les déplie et calcule les dimensions de coupe.

- **Dimensions** : la longueur développée, la largeur et l'épaisseur remplacent les cotes de la pièce cintrée.
- **Sens du fil** : le fil suit la longueur du développé, dans le viewer comme dans le calepinage.
- **Chants** : seules les vraies tranches reçoivent un chant ; les faces d'extrémité du cintrage sont exclues.
- Un cintrage léger (grand rayon) est reconnu comme un cintrage prononcé.

![Panneaux cintrés dans le viewer, puis leurs dimensions dépliées dans la fiche de débit et le calepinage](docs/media/03-panneaux-cintres.gif)

### 4. Le calepinage sur les panneaux du stock

Vous déclarez vos panneaux en stock (matière, format, épaisseur, prix, sens du fil), et Noko répartit les pièces dessus.

- **Découpe** en guillotine (coupes de bord à bord) ou libre.
- **Lame, rives et surcotes** réglables ; les **chants** peuvent être déduits des cotes de coupe.
- **Sens du fil** par matière : les lignes de fil sont dessinées sur chaque pièce et le calepinage s'adapte (fil long ou fil court).
- Pour chaque panneau : pièces posées, surface utilisée, **coût HT estimé** et pourcentage d'utilisation. Le résumé donne le nombre de panneaux à acheter.
- Le **bois massif** est traité à part, avec ses surcotes et son taux de perte.

![Choix du sens du fil dans le stock puis calepinage des pièces sur les panneaux](docs/media/04-calepinage.gif)

### 5. La fiche de débit en PDF

Un clic sur **Exporter**, puis **PDF** : le document est généré dans le navigateur, sans passer par un serveur.

- Page de garde avec la vue 3D du projet.
- **Fiche de débit** complète : repère, désignation, quantité, matière, dimensions brutes et dimensions de coupe, sens du fil, chants.
- **Synthèse** : matières à approvisionner, panneaux à acheter, taux d'utilisation, estimation HT.
- **Un plan de coupe par panneau**, pièces numérotées et dimensionnées.

![Export de la fiche de débit en PDF et aperçu des pages](docs/media/05-export-pdf.gif)

Un exemple de fiche générée est fourni : [`exemple-fiche-de-debit.pdf`](docs/media/exemple-fiche-de-debit.pdf).

---

## Formats

| | Formats |
|---|---|
| **Import** | SolidCraft (`.sc`), FBX, SketchUp (`.skp`), projet Noko |
| **Export** | PDF (fiche de débit et calepinage), projet Noko, fiches fournisseurs au format Excel (Dispano, Jean Hue & Socoda, *version bêta*) |

Les fiches fournisseurs sont en bêta : vérifiez-les et ajoutez-y vos références produits avant de les envoyer.

## Utiliser Noko

1. Ouvrir [ateliertori.com/tool/noko](https://www.ateliertori.com/tool/noko).
2. Glisser un fichier de modèle sur la page, ou utiliser **Ouvrir un fichier**.
3. Renseigner vos **matières en stock** et les paramètres de découpe.
4. Contrôler le modèle dans le viewer, poser les chants, vérifier le calepinage.
5. **Exporter**.

Noko existe en français et en anglais (bouton FR / EN en haut à droite) et s'adapte au téléphone. Les coordonnées saisies pour les fiches prestataires ne sont enregistrées que dans votre navigateur.

## Statut

Noko est jeune et évolue vite. Les imports de modèles très atypiques et les fiches fournisseurs sont les zones les moins éprouvées. Si un fichier se comporte mal, une issue avec le fichier joint est la meilleure aide.

## Publication

Le fichier `index.html` est l'application entière. À chaque modification de `index.html` sur la branche `main`, une action GitHub le copie dans [ateliertori-site](https://github.com/AtelierTori/ateliertori-site) (dossier `tool/noko/`), ce qui met à jour [ateliertori.com/tool/noko](https://www.ateliertori.com/tool/noko). Le dossier `tool/noko/` du dépôt du site est donc généré : on modifie Noko ici.

## Contribuer

Les retours, les fichiers de test et les propositions sont bienvenus : ouvrez une issue sur ce dépôt.

## Licence

Le code de Noko est sous licence MIT (voir [LICENSE](LICENSE) et [LISEZMOI-LICENCE.md](LISEZMOI-LICENCE.md)). Les photographies, textes et le logo d'Atelier Tori ne sont pas sous licence libre.
