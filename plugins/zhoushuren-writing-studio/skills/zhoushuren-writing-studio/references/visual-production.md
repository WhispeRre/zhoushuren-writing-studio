# Visual Production / 视觉生产

Visuals must be publishable, not placeholders. Use multimodal image generation when available, but deterministic SVG/HTML/CSS can still produce strong editorial graphics.

## 1. Two Routes

### A. Multimodal / Image Route

Best for:

- cover images
- founder or team atmosphere
- product scene mood
- editorial illustration
- textured opening images

Rules:

- Write a visual direction before prompting: subject, setting, tone, composition, crop safety, typography needs.
- Do not ask an image model to render small Chinese text. Add text later with SVG/HTML/Word.
- Keep the center safe for square-card cropping.
- Use generated image as material, then add title, labels, masks, grain, and hierarchy deterministically.
- Avoid generic glowing circuits, robot faces, fake dashboards, and stock-photo handshakes.

### B. Deterministic Code Route

Best for:

- mechanism diagrams
- process maps
- comparison charts
- evidence cards
- product/workflow diagrams
- cover plates with structured abstract visuals

Tools:

- HTML/CSS rendered by browser automation
- SVG diagrams
- Canvas
- Python/Pillow for final composition or resizing

Rules:

- Use layout, hierarchy, spacing, and contrast to create quality.
- Every visual needs at least three layers: background texture, structural diagram, editorial labels.
- Use article-specific substance: actor names, product steps, evidence categories, constraints, numbers, or tradeoffs.
- Keep labels readable at 390px mobile width.
- Simplify the diagram before shrinking text.

## 2. Visual Direction Matrix

| Direction | Best for | Look | Avoid |
|---|---|---|---|
| Clean Analyst | finance, strategy, market analysis | warm white, sharp type, thin rules, restrained accent | dark tech wallpaper |
| Public Ledger | policy, regulation, public institutions | documents, stamps, timelines, notices | courtroom cliche overload |
| Industrial Report | manufacturing, hardware, supply chain | blueprint lines, machine-map geometry | sci-fi glow |
| Product Interface | SaaS, AI workflow, enterprise software | light UI panels, workflow cards | fake tiny screenshots |
| Human Profile | founders, teams, interviews | portrait space, artifact, quote | corporate collage |
| Data Evidence | statistics, comparisons, reports | hero number, compact chips, source note | unsupported precision |
| Conceptual Cover | abstract thesis | symbolic structure, split surface | private metaphor |
| Event Pricing Board | market repricing, finance news | filing board, market tape, restrained red/teal | rockets, flags, cheap arrows |

## 3. Image Types

### Editorial Cover

Purpose: win the first glance and set the article's world.

Structure:

- 2.35:1 canvas.
- Clean title zone.
- Subject or structure occupies center/right.
- 2-3 strong signals before adding small labels.
- Crop-safe square-card center.

### Mechanism Diagram

Purpose: explain how something works.

Structure:

- 3-5 nodes.
- one highlighted feedback or decision path.
- minimal labels.
- one note at the bottom.

### Evidence Card

Purpose: carry a public fact or key number.

Structure:

- one hero number or claim.
- 2-4 support chips.
- source note.
- no unsupported precision.

### Workflow Map

Purpose: show how work moves between actors or systems.

Structure:

- left-to-right or top-to-bottom sequence.
- status chips.
- bottleneck marker.
- final action.

### Comparison Figure

Purpose: contrast routes, models, or decisions.

Structure:

- two columns with shared fields.
- one highlighted difference.
- no fake symmetry if the story is not symmetric.

## 4. Required Visual Note

In the publishing note, list each visual:

```text
cover.svg / cover / deterministic SVG / no external license
fig01.svg / mechanism diagram / deterministic SVG / source: [link]
photo01.jpg / scene image / licensed web image / license URL
```
