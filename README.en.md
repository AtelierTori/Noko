![Noko beta: cutting lists and nesting](docs/media/banderole-en.png)

<p align="center"><strong>Free and open source nesting and cutting-list tool for joinery, cabinetmaking and interior fit-out.</strong></p>

<p align="center">
  <a href="https://www.ateliertori.com/tool/noko">Try Noko</a> ·
  <a href="docs/noko.en.md">User guide</a> ·
  <a href="https://github.com/AtelierTori/noko/issues">Issues</a> ·
  <a href="https://www.ateliertori.com">Atelier Tori</a> ·
  <a href="README.md">Version française</a>
</p>

[![Noko in action: opening a file, rotating in the 3D viewer, then scrolling down to the nesting](docs/media/00-interface-en.gif)](docs/media/00-interface-en.mp4)

*From opening the file to the nesting, in a few seconds. [Video (MP4)](docs/media/00-interface-en.mp4).*

Noko reads a 3D model ([SolidCraft](https://github.com/tangency-labs/solidcraft), FBX, SketchUp) and extracts the list of parts, with their dimensions and materials. The **grain direction** and the **edge banding** are then set directly in Noko, part by part or on the 3D model. Noko then computes the nesting on your panels and produces a cutting list ready to print.

> The interface is available in French and English (FR / EN switch at the top right). Part names in the screenshots come from the imported model and are left as they are.

---

## What Noko does

### 1. Importing your model

Noko imports:
- a **SolidCraft** scene (`.sc`);
- a **SketchUp** model (`.skp`);
- an **FBX** export (`.fbx`) from any other 3D software.

> [!IMPORTANT]
> To get the most out of Noko, the model must be built **following woodworking best practices**, whatever the software. Noko reads what is in the file: the cleaner the 3D, the less you have to adjust.

- **Part by part**: every part is a separate object, with its real **panel thickness**.
- **Subassemblies**: in SolidCraft, **grouping objects** creates subassemblies (cabinet, door, top…) that Noko picks up.
- **Consistent materials everywhere**: every part has a material, with a clear name for **panels** ("MDF", "oak veneered plywood"…) as well as for **solid wood** ("Oak", "Ash"…). Noko uses them to list the materials and count the panels.

If the 3D is properly prepared beforehand, everything should go smoothly in Noko. The grain direction and the edge banding are then set in Noko.

### 2. A 3D viewer to check the model

The imported model is shown in 3D, colored by subassembly or by material, with the grain direction drawn on every part.

- <img src="docs/img/icones/clic-gauche.svg" width="22" height="22" alt="" align="absmiddle"> **Rotate**: left click and drag. <img src="docs/img/icones/clic-droit.svg" width="22" height="22" alt="" align="absmiddle"> **Pan**: right click and drag. <img src="docs/img/icones/molette.svg" width="22" height="22" alt="" align="absmiddle"> **Zoom**: mouse wheel. <img src="docs/img/icones/double-clic.svg" width="26" height="26" alt="" align="absmiddle"> **Recenter**: double-click.
- **Hovering a part** shows its reference, its subassembly, its dimensions (length × width × thickness) and its material at the top right.
- <img src="docs/img/icones/double-clic-droit.svg" width="26" height="26" alt="" align="absmiddle"> **Right double-click** on a part isolates it and makes the others transparent. A right double-click on empty space shows everything again.
- <img src="docs/img/icones/sous-ensembles.svg" width="22" height="22" alt="" align="absmiddle"> / <img src="docs/img/icones/massif.svg" width="22" height="22" alt="" align="absmiddle"> The **Subassembly / Material** button chooses whether parts are colored by subassembly or by material.
- <img src="docs/img/icones/legende.svg" width="22" height="22" alt="" align="absmiddle"> The **Legend** button lists the subassemblies and materials of the scene.

![Rotating, hovering and isolating a part in the 3D viewer](docs/media/01-viewer-3d-en.gif)

### 3. An edge banding editor right in the 3D viewer

No more ticking boxes in a table while trying to remember which edge is the "left" one of which part: you place the edge banding directly on the model.

- The **Edge banding editor** button <img src="docs/img/icones/edition-chants.svg" width="22" height="22" alt="" align="absmiddle"> turns on edit mode.
- If needed, **isolate a part** (<img src="docs/img/icones/double-clic-droit.svg" width="26" height="26" alt="" align="absmiddle"> right double-click) and bring it closer with the wheel <img src="docs/img/icones/molette.svg" width="22" height="22" alt="" align="absmiddle">.
- **Click an edge** to add edge banding. Click again to remove it.
- The edge banding is carried over to the cutting list, the nesting and the PDF.

![Adding and removing edge banding on the edges of an isolated part](docs/media/02-edge-banding-editor-en.gif)

### 4. Bent panels, unfolded automatically

A bent panel (bent plywood, for example) is cut flat, then bent: it is its **unfolded size** that matters. Noko recognizes these parts on import, unfolds them and computes the cutting dimensions.

- **Grain direction**: the grain follows the length of the unfolded panel, in the viewer as well as in the nesting.
- **Edge banding**: only the straight edges can receive edge banding.

![Bent panels in the viewer, then their unfolded dimensions in the cutting list and the nesting](docs/media/03-bent-panels-en.gif)

### 5. Nesting

**What is nesting?** It is the cutting plan: spreading all the parts of the project over the panels while wasting as little material as possible, so you know how many panels to buy.

**What Noko offers**
- It **automatically detects the materials** of the project and lists them.
- It **tells you how many panels are needed** for each material, with the usage rate and the estimated cost excluding tax.
- It **automatically places the parts** on each panel, with grain lines and edge banding.

![Choosing the grain direction in the stock, then nesting the parts on the panels](docs/media/04-nesting-en.gif)

**Setting the parameters**

<img src="docs/img/icones/panneau.svg" width="22" height="22" alt="" align="absmiddle"> *Panels*
- <img src="docs/img/icones/lame.svg" width="22" height="22" alt="" align="absmiddle"> **Kerf**: the thickness of the saw cut, removed between two parts.
- <img src="docs/img/icones/rive.svg" width="22" height="22" alt="" align="absmiddle"> **Trim**: the border of each panel left unused.
- <img src="docs/img/icones/surcote.svg" width="22" height="22" alt="" align="absmiddle"> **Allowance**: an extra margin added to the finished length and width of each part.
- <img src="docs/img/icones/guillotine.svg" width="22" height="22" alt="" align="absmiddle"> **Cutting**: *Guillotine* (lengthwise cuts first: cut along the length of the panel, then across its width) or *Free* (cuts in whatever order saves the most material).
- <img src="docs/img/icones/edition-chants.svg" width="22" height="22" alt="" align="absmiddle"> **Edges deducted**: subtracts the thickness of the edge banding from the cutting dimensions.

<img src="docs/img/icones/massif.svg" width="22" height="22" alt="" align="absmiddle"> *Solid wood*
- <img src="docs/img/icones/largeur.svg" width="22" height="22" alt="" align="absmiddle"> **Width**, <img src="docs/img/icones/longueur.svg" width="22" height="22" alt="" align="absmiddle"> **Length** and <img src="docs/img/icones/epaisseur.svg" width="22" height="22" alt="" align="absmiddle"> **Thickness**: the cutting allowances. The thickness is rounded up to the next commercial thickness.
- <img src="docs/img/icones/trash.svg" width="22" height="22" alt="" align="absmiddle"> **Loss**: an extra loss (wood defects, knots, offcuts), added to the volume to estimate the price.

<img src="docs/img/icones/matieres.svg" width="22" height="22" alt="" align="absmiddle"> *Price: excl. / incl. tax and coefficient*
- **Price excl. / incl. tax**: the switch next to “Price” (General information) chooses whether the prices you enter and see are **excluding tax** or **including tax** (+20% VAT). Prices are always stored excluding tax: switching changes nothing in the calculation, only the display and the amounts in the tables, the summary and the PDF.
- **Coef**: the **multiplier coefficient** for your margin on materials. *Selling price excl. tax = purchase price excl. tax × coef* (1 by default, so no margin). With a coef of 1.30, €100 of purchased material becomes €130 excl. tax, then €156 incl. tax if VAT is on. It applies to the amounts in the summary and the PDF, **not** to the purchase prices you enter. The summary then shows “resale” instead of “total”, and the Cost column shows the active coef.

**Materials**
- For each panel material, Noko proposes a size and a price. You can **edit the material name, the panel dimensions and the price** per m² excluding tax.
- **Veneered** panels (“oak veneered plywood”, “veneered chipboard”…) get long grain by default. The choice made on a material applies to all its parts.
- The **grain direction** is chosen for each material: <img src="docs/img/icones/fil-long.svg" width="22" height="22" alt="" align="absmiddle"> long grain, <img src="docs/img/icones/fil-court.svg" width="22" height="22" alt="" align="absmiddle"> short grain, or <img src="docs/img/icones/fil-aucun.svg" width="22" height="22" alt="" align="absmiddle"> no grain (for MDF, for example). The nesting takes it into account and draws the grain lines on the parts.
- **Solid wood** is set up the same way: material name, thickness of the stock to use and price per m³ excluding tax.
- As soon as an edge banding is placed, an **Edge banding** block appears: there you can also edit the name, the thickness and the price per linear meter.

### 6. The cutting list as a PDF

Click **Export**, then **PDF**: the document is generated without going through a server.

- Cover page with the high-definition 3D view of the project, with the wood grain.
- Full **cutting list**: reference, description, quantity, material, raw and cutting dimensions, grain direction, edge banding.
- **Summary**: materials to supply, panels to buy, **purchase excl. / incl. tax**, **total** (or **resale** if a coef is set).
- **Edge views** (if edge banding is placed): two views of the piece, right 3/4 from above and rear 3/4 from below, parts in grey and edges in colour, with a legend.
- **One cutting plan per panel**, with numbered and dimensioned parts.
- **On request**, Noko also exports **cutting sheets for suppliers** such as **Dispano** and **Jean Hue & Socoda** (<img src="docs/img/icones/xls.svg" width="20" height="20" alt="" align="absmiddle"> Excel sheets, already available as a beta in the Export button). Need another supplier, or a format adapted? [Open an issue](https://github.com/AtelierTori/noko/issues) to ask for a change.

![Exporting the cutting list as a PDF and previewing the pages](docs/media/05-export-pdf-en.gif)

A sample cutting list is provided: [`cutting-list-example.pdf`](docs/media/cutting-list-example.pdf).

### 7. Small extras

- **Undo / redo**: `Ctrl + Z` and `Ctrl + Y` (or `Ctrl + Shift + Z`) step back through the last 50 setting changes (edges, grain, prices, parameters…). The 3D model is not affected.
- **Front / back edges**: now consistent between the 3D view and the cutting list.

---

## Formats

| | Formats |
|---|---|
| **Import** | [SolidCraft](https://github.com/tangency-labs/solidcraft) (`.sc`), FBX, SketchUp (`.skp`), Noko project |
| **Export** | PDF (cutting list and nesting), Noko project, supplier sheets in Excel format (Dispano, Jean Hue & Socoda, *beta*) |

The supplier sheets are in beta: check them and add your product references before sending them.

## Using Noko

1. Open [ateliertori.com/tool/noko](https://www.ateliertori.com/tool/noko).
2. Drop a model file onto the page, or use **Open a file**.
3. Check the model in the viewer, place the edge banding, and adjust the parameters and materials if needed.
4. Check the nesting.
5. **Export**.

Noko is available in French and English (FR / EN switch at the top right) and adapts to phones. The contact details you enter for supplier sheets are only stored in your browser.

## Status

Noko is in beta and changes quickly. Imports of very unusual models and the supplier sheets are the least battle-tested areas. If a file misbehaves, an issue with the file attached is the best help.

## Publishing

`index.html` is the whole application. Each time `index.html` changes on the `main` branch, a GitHub Action copies it into [ateliertori-site](https://github.com/AtelierTori/ateliertori-site) (`tool/noko/` folder), which updates [ateliertori.com/tool/noko](https://www.ateliertori.com/tool/noko). The `tool/noko/` folder in the site repository is therefore generated: Noko is edited here.

## Contributing

Feedback, test files and suggestions are welcome: [open an issue](https://github.com/AtelierTori/noko/issues). A change request, a supplier idea or a bug: everything helps.

## License

Noko's code is released under the MIT license (see [LICENSE](LICENSE) and [LISEZMOI-LICENCE.md](LISEZMOI-LICENCE.md)). Atelier Tori's photographs, texts and logo are not under a free license.
