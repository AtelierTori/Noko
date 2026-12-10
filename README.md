![Noko bêta : fiches de débit et calepinage](docs/media/banderole.png)

<p align="center"><strong>Outil gratuit et open source de calepinage et de débit pour la menuiserie, l'ébénisterie et l'agencement.</strong></p>

<p align="center">
  <a href="https://www.ateliertori.com/tool/noko">Essayer Noko</a> ·
  <a href="docs/noko.md">Guide d'utilisation</a> ·
  <a href="docs/noko.en.md">User guide (EN)</a> ·
  <a href="https://github.com/AtelierTori/noko/issues">Issues</a> ·
  <a href="https://www.ateliertori.com">Atelier Tori</a> ·
  <a href="README.en.md">English version</a>
</p>

[![Noko en action : ouverture d'un fichier, rotation dans le viewer 3D, puis défilement jusqu'au calepinage](docs/media/00-interface.gif)](docs/media/00-interface.mp4)

*De l'ouverture du fichier au calepinage, en quelques secondes. [Vidéo (MP4)](docs/media/00-interface.mp4).*

Noko lit un modèle 3D ([SolidCraft](https://github.com/tangency-labs/solidcraft), FBX, SketchUp) et en tire la liste des pièces, avec leurs dimensions et leurs matières. Le **sens du fil** et les **chants** se règlent ensuite directement dans Noko, pièce par pièce ou sur le modèle 3D. Noko calcule enfin le calepinage sur vos panneaux et produit une fiche de débit prête à imprimer.

---

## Ce que fait Noko

### 1. Importer son modèle

Noko importe :
- une scène **SolidCraft** (`.sc`) ;
- un modèle **SketchUp** (`.skp`) ;
- un export **FBX** (`.fbx`) venant de n'importe quel autre logiciel de 3D.

> [!IMPORTANT]
> Pour profiter pleinement de Noko, la modélisation doit être réalisée **dans les règles de l'art de la menuiserie**, quel que soit le logiciel. Noko lit ce qui est dans le fichier : plus la 3D est propre, moins il y a de réglages à faire.

- **Pièce par pièce** : chaque pièce est un objet à part, avec sa vraie **épaisseur de panneau**.
- **Sous-ensembles** : dans SolidCraft, **grouper les objets** crée des sous-ensembles (caisson, porte, plateau…) que Noko reprend.
- **Matériaux cohérents partout** : chaque pièce a un matériau, avec un nom clair pour les **panneaux** (« MDF », « CP plaqué chêne »…) comme pour les **massifs** (« Chêne », « Frêne »…). Noko s'en sert pour lister les matériaux et compter les panneaux.

Si la 3D est bien préparée en amont, tout devrait bien se passer dans Noko. Le sens du fil et les chants, eux, se règlent ensuite dans Noko.

### 2. Un viewer 3D pour contrôler le modèle

Le modèle importé s'affiche en 3D, coloré par sous-ensemble ou par matière, avec le sens du fil dessiné sur chaque pièce.

- <img src="docs/img/icones/clic-gauche.svg" width="22" height="22" alt="" align="absmiddle"> **Tourner** : clic gauche et glisser. <img src="docs/img/icones/clic-droit.svg" width="22" height="22" alt="" align="absmiddle"> **Déplacer** : clic droit et glisser. <img src="docs/img/icones/molette.svg" width="22" height="22" alt="" align="absmiddle"> **Zoom** : molette. <img src="docs/img/icones/double-clic.svg" width="26" height="26" alt="" align="absmiddle"> **Recentrer** : double clic.
- **Survol d'une pièce** : son repère, son sous-ensemble, ses dimensions (longueur × largeur × épaisseur) et sa matière s'affichent en haut à droite.
- <img src="docs/img/icones/double-clic-droit.svg" width="26" height="26" alt="" align="absmiddle"> **Double clic droit** sur une pièce : elle est isolée et les autres deviennent transparentes. Un double clic droit dans le vide réaffiche tout.
- <img src="docs/img/icones/sous-ensembles.svg" width="22" height="22" alt="" align="absmiddle"> / <img src="docs/img/icones/massif.svg" width="22" height="22" alt="" align="absmiddle"> Le bouton **Sous-ensemble / Matière** choisit si les pièces sont colorées par sous-ensemble ou par matière.
- <img src="docs/img/icones/legende.svg" width="22" height="22" alt="" align="absmiddle"> Le bouton **Légende** affiche la liste des sous-ensembles et des matières de la scène.

![Rotation, survol et isolation d'une pièce dans le viewer 3D](docs/media/01-viewer-3d.gif)

### 3. Un éditeur de chants directement dans le viewer 3D

Plus besoin de cocher des cases dans un tableau en essayant de se souvenir quelle tranche est la « gauche » de quelle pièce : on pose les chants sur le modèle.

- Le bouton **Éditeur de chants** <img src="docs/img/icones/edition-chants.svg" width="22" height="22" alt="" align="absmiddle"> active le mode édition.
- Si c'est nécessaire, on **isole une pièce** (<img src="docs/img/icones/double-clic-droit.svg" width="26" height="26" alt="" align="absmiddle"> double clic droit) et on la rapproche à la molette <img src="docs/img/icones/molette.svg" width="22" height="22" alt="" align="absmiddle">.
- On **clique sur une tranche** pour poser un chant. Un nouveau clic le retire.
- Les chants posés sont repris dans la fiche de débit, dans le calepinage et dans le PDF.

![Pose et retrait de chants sur les tranches d'une pièce isolée](docs/media/02-editeur-chants.gif)

### 4. Les panneaux cintrés, dépliés automatiquement

Un panneau cintré (du contreplaqué cintré, par exemple) se débite à plat, puis se cintre : c'est son **développé** qui compte. Noko reconnaît ces pièces à l'import, les déplie et calcule les dimensions de coupe.

- **Sens du fil** : le fil suit la longueur du développé, dans le viewer comme dans le calepinage.
- **Chants** : seules les tranches rectilignes peuvent recevoir des chants.

![Panneaux cintrés dans le viewer, puis leurs dimensions dépliées dans la fiche de débit et le calepinage](docs/media/03-panneaux-cintres.gif)

### 5. Calepinage

**Qu'est-ce que le calepinage ?** C'est le plan de découpe : répartir toutes les pièces du projet sur les panneaux en perdant le moins de matière possible, pour savoir combien de panneaux acheter.

**Ce que propose Noko**
- Il **détecte automatiquement les matériaux** du projet et les liste.
- Il **indique le nombre de panneaux nécessaires** pour chaque matière, avec le taux d'utilisation et le coût HT estimé.
- Il **positionne automatiquement les pièces** sur chaque panneau, avec les lignes de fil et les chants.

![Choix du sens du fil dans le stock puis calepinage des pièces sur les panneaux](docs/media/04-calepinage.gif)

**Régler les paramètres**

<img src="docs/img/icones/panneau.svg" width="22" height="22" alt="" align="absmiddle"> *Panneaux*
- <img src="docs/img/icones/lame.svg" width="22" height="22" alt="" align="absmiddle"> **Épaisseur de lame** : l'épaisseur du trait de scie, retirée entre deux pièces.
- <img src="docs/img/icones/rive.svg" width="22" height="22" alt="" align="absmiddle"> **Rive** : le bord de chaque panneau laissé inutilisé.
- <img src="docs/img/icones/surcote.svg" width="22" height="22" alt="" align="absmiddle"> **Surcote** : une majoration ajoutée à la longueur et à la largeur finies de chaque pièce.
- <img src="docs/img/icones/guillotine.svg" width="22" height="22" alt="" align="absmiddle"> **Découpe** : *Guillotine* (coupe longueur prioritaire : on coupe dans la longueur du panneau, puis dans sa largeur) ou *Libre* (coupes dans l'ordre qui économise le plus de matière).
- <img src="docs/img/icones/edition-chants.svg" width="22" height="22" alt="" align="absmiddle"> **Chants déduits** : retranche l'épaisseur des chants posés des dimensions de débit.

<img src="docs/img/icones/massif.svg" width="22" height="22" alt="" align="absmiddle"> *Bois massif*
- <img src="docs/img/icones/largeur.svg" width="22" height="22" alt="" align="absmiddle"> **Largeur**, <img src="docs/img/icones/longueur.svg" width="22" height="22" alt="" align="absmiddle"> **Longueur** et <img src="docs/img/icones/epaisseur.svg" width="22" height="22" alt="" align="absmiddle"> **Épaisseur** : les surcotes de débit. L'épaisseur est arrondie à l'épaisseur commerciale supérieure la plus proche.
- <img src="docs/img/icones/trash.svg" width="22" height="22" alt="" align="absmiddle"> **Perte** : une perte supplémentaire (défauts du bois, nœuds, chutes), ajoutée au volume pour estimer le prix.

<img src="docs/img/icones/matieres.svg" width="22" height="22" alt="" align="absmiddle"> *Prix : HT / TTC et coefficient*
- **Prix HT / TTC** : l'interrupteur à côté de « Prix » (Informations générales) choisit si les prix saisis et affichés sont **hors taxe** ou **TTC** (+ 20 % de TVA). Les prix sont toujours mémorisés hors taxe : basculer ne change rien au calcul, seulement l'affichage et les montants des tableaux, de la synthèse et du PDF.
- **Coef** : le **coefficient multiplicateur** de votre marge sur la matière. *Prix de vente HT = prix d'achat HT × coef* (1 par défaut, donc aucune marge). Avec un coef de 1,30, 100 € de matière achetée deviennent 130 € HT, puis 156 € TTC si la TVA est activée. Il s'applique aux montants de la synthèse et du PDF, **pas** aux prix d'achat que vous saisissez. La synthèse affiche alors « revente » au lieu de « total », et la colonne Coût indique le coef actif.

**Les matières**
- Pour chaque matière de panneau, Noko propose un format et un prix. On peut **modifier le nom du matériau, les dimensions du panneau et le prix HT** au m².
- Les panneaux **plaqués** (« CP plaqué chêne », « aggloméré replaqué »…) reçoivent un fil long par défaut. Le choix fait sur une matière s'applique à toutes ses pièces.
- Le **sens du fil** se choisit pour chaque matière : <img src="docs/img/icones/fil-long.svg" width="22" height="22" alt="" align="absmiddle"> fil long, <img src="docs/img/icones/fil-court.svg" width="22" height="22" alt="" align="absmiddle"> fil court, ou <img src="docs/img/icones/fil-aucun.svg" width="22" height="22" alt="" align="absmiddle"> sans fil (par exemple pour du MDF). Le calepinage en tient compte et dessine les lignes de fil sur les pièces.
- Le **bois massif** se règle de la même façon : nom de la matière, épaisseur du plot à utiliser et prix HT au m³.
- Dès qu'un chant est posé, un bloc **Chants** apparaît : on y modifie aussi le nom, l'épaisseur et le prix au mètre linéaire.

### 6. La fiche de débit en PDF

Un clic sur **Exporter**, puis **PDF** : le document est généré sans passer par un serveur.

- Page de garde avec la vue 3D du projet, en haute définition, avec les fils du bois.
- **Fiche de débit** complète : repère, désignation, quantité, matière, dimensions brutes et dimensions de coupe, sens du fil, chants.
- **Synthèse** : matières à approvisionner, panneaux à acheter, **achat HT ou TTC**, **total** (ou **revente** si un coef est réglé).
- **Vues des chants** (si des chants sont posés) : deux vues du meuble, 3/4 droite vu du dessus et 3/4 arrière vu du dessous, pièces en gris et chants en couleur, avec leur légende.
- **Un plan de coupe par panneau**, pièces numérotées et dimensionnées.
- **Sur demande**, Noko exporte aussi des **feuilles de découpe pour des prestataires** comme **Dispano** et **Jean Hue & Socoda** (<img src="docs/img/icones/xls.svg" width="20" height="20" alt="" align="absmiddle"> fiches Excel, déjà disponibles en version bêta dans le bouton Exporter). Un autre prestataire vous intéresse, ou un format à adapter ? [Ouvrez une issue](https://github.com/AtelierTori/noko/issues) pour demander une modification.

![Export de la fiche de débit en PDF et aperçu des pages](docs/media/05-export-pdf.gif)

Un exemple de fiche générée est fourni : [`exemple-fiche-de-debit.pdf`](docs/media/exemple-fiche-de-debit.pdf).

---

### 7. Petits plus

- **Annuler / rétablir** : `Ctrl + Z` et `Ctrl + Y` (ou `Ctrl + Maj + Z`) reviennent sur les 50 dernières modifications de réglages (chants, fil, prix, paramètres…). Le modèle 3D n'est pas concerné.
- **Chants avant / arrière** : alignés entre la vue 3D et la fiche de débit.

---

## Formats

| | Formats |
|---|---|
| **Import** | [SolidCraft](https://github.com/tangency-labs/solidcraft) (`.sc`), FBX, SketchUp (`.skp`), projet Noko |
| **Export** | PDF (fiche de débit et calepinage), projet Noko, fiches fournisseurs au format Excel (Dispano, Jean Hue & Socoda, *version bêta*) |

Les fiches fournisseurs sont en bêta : vérifiez-les et ajoutez-y vos références produits avant de les envoyer.

## Utiliser Noko

1. Ouvrir [ateliertori.com/tool/noko](https://www.ateliertori.com/tool/noko).
2. Glisser un fichier de modèle sur la page, ou utiliser **Ouvrir un fichier**.
3. Contrôler le modèle dans le viewer, poser les chants, ajuster si besoin les paramètres et les matières.
4. Vérifier le calepinage.
5. **Exporter**.

Noko existe en français et en anglais (bouton FR / EN en haut à droite) et s'adapte au téléphone. Les coordonnées saisies pour les fiches prestataires ne sont enregistrées que dans votre navigateur.

## Statut

Noko est en version bêta et évolue vite. Les imports de modèles très atypiques et les fiches fournisseurs sont les zones les moins éprouvées. Si un fichier se comporte mal, une issue avec le fichier joint est la meilleure aide.

## Publication

Le fichier `index.html` est l'application entière. À chaque modification de `index.html` sur la branche `main`, une action GitHub le copie dans [ateliertori-site](https://github.com/AtelierTori/ateliertori-site) (dossier `tool/noko/`), ce qui met à jour [ateliertori.com/tool/noko](https://www.ateliertori.com/tool/noko). Le dossier `tool/noko/` du dépôt du site est donc généré : on modifie Noko ici.

## Contribuer

Les retours, les fichiers de test et les propositions sont bienvenus : [ouvrez une issue](https://github.com/AtelierTori/noko/issues). Une demande de modification, une idée de prestataire ou un bug : tout est utile.

## Licence

Le code de Noko est sous licence MIT (voir [LICENSE](LICENSE) et [LISEZMOI-LICENCE.md](LISEZMOI-LICENCE.md)). Les photographies, textes et le logo d'Atelier Tori ne sont pas sous licence libre.
