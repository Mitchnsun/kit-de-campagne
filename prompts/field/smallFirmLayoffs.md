# `smallFirmLayoffs` · Le patron de trente salariés

**Retenue par le PO le 15/12/2026**, au premier essai, avec `primeTime.webp` comme référence. Elle sert telle quelle en clair et en sombre.

![Le patron de trente salariés](../../illustrations/field/smallFirmLayoffs.webp)

| Champ | Valeur |
| --- | --- |
| Carte | `smallFirmLayoffs`, catégorie `field` (Rencontre), poids 0,3, campagne officielle : tirée quand le programme adopté tient `banLayoffs` (`conditions.programmeHas`, Mitchnsun/moi-president#693, PO, 14/12/2026) |
| Style | Reportage dessiné, trait de `primeTime` |
| Ton | Observateur et tendu, lumière égale des sheds de l'atelier |
| Date | 2026-12-15 (prompt écrit le même jour) |
| Outil | ChatGPT Images, modèle GPT 6.3 Astra, effort Light |
| Format rendu | 1672 × 941 (16:9) : export en 1290 × 726 px depuis l'image partagée dans la conversation avec Claude, WebP de qualité 75, 249 Ko, sans recadrage |
| Fichier d'origine | Image de ChatGPT, chez le PO. L'export du dépôt a été fait depuis la copie partagée dans la conversation avec Claude |
| Première édition | La prochaine Release qui suit le merge de la PR #722 de l'app |

## Texte de la carte

> **Le patron de trente salariés**
>
> Votre programme interdit les licenciements. Dans un atelier de mécanique, le dirigeant d'une entreprise de trente salariés vous reçoit avec deux de ses ouvriers : son principal client part en Pologne. « Si je ne peux licencier personne, je dépose le bilan, et ce sont les trente qui partent. »

Les réponses : préciser que la mesure vise les groupes qui font des profits ; défendre la mesure pour toutes les entreprises ; promettre que l'État reprendra les entreprises qui ferment ; proposer une reprise en coopérative par les salariés.

## Le moment choisi

L'atelier d'usinage d'une PME près de Châtellerault, dans la Vienne, une ville qui n'avait pas encore servi, vers midi : tours et fraiseuses à commande numérique, racks de barres, une palette de pièces filmée qui attend un départ qui ne viendra pas, le bureau vitré au fond, et par la porte sectionnelle ouverte les murs de tuffeau et les toits d'ardoise de la ville. Le candidat est hors champ : au premier plan, seulement ses lunettes de protection de visiteur sur un établi, à côté d'un micromètre. À droite, le dirigeant, la main à plat sur la palette, regarde le candidat, inquiet et franc ; à côté, une régleuse écoute bras croisés, et un ouvrier proche de la retraite regarde son patron.

## Prompt complet

Dans une nouvelle conversation, avec [`primeTime.webp`](../../illustrations/media/primeTime.webp) comme seule image de référence :

```
Use the attached image as the style reference and copy its drawing: a realistic reportage drawing made on the spot for a newspaper, with quick, nervous pencil lines, often drawn twice, ink hatching in the shadows, transparent watercolour washes that spill a little over the lines, and the warm paper showing through. Take from the reference its line, its washes and its paper, not the finish of the presenter's face, which is the most finished and almost photographic part of it: every face here stays a drawing. Not the same scene and not the same people: never reuse the face or the hair of the woman in the reference.
Like in the reference, the setting can be full when the story needs it, with the things that say where we are and what is happening, but each one is sketched with a few pencil lines and a light wash, never rendered or finished, and the drawing gets looser and paler towards the edges until it fades into the bare paper.
This must look like a drawing made by hand on paper by a press illustrator, halfway between a quick sketch and a realistic picture: never a photograph, a film poster or a digital painting, and never a cartoon, a comic strip, a caricature or a children's book illustration. Continuous lines, never dotted or dashed outlines; the fine mottled grain of the reference is welcome, as long as the pencil lines and the washes stay clearly visible under it, but never a heavy texture, an oil-paint look or a hatching filter laid over a finished picture; no glossy highlights, no smooth gradients, in the sky and on the walls too. Colour can be rich in places, on a piece of clothing, a light or a flag, but it stays transparent and within the palette below. The fade into the paper at the edges stays narrow, without a wide white margin. No blur and no depth-of-field effect: everything, the foreground included, is drawn sharp, like a sketch made on the spot.
People are drawn from life with realistic anatomy and proportions: each face is drawn with the same visible pencil and ink lines, hatching and transparent washes as the clothes and the room, looser and sketchier than the presenter's face in the reference, with realistic features but never photographic (no photographic skin, no smooth shading, no airbrushed or digital-painting look). Expressions stay natural and restrained, even in laughter or tears: no exaggerated grins, no wide-open mouths full of teeth, no rubbery or cartoonish faces.

Editorial illustration, landscape 16:9 (1536 × 864 px), the scene filling the frame, with only a light fade into the paper at the edges. The machining workshop of a small engineering firm near Châtellerault, in the Vienne, France, in 2027, around midday: a clean, bright workshop under a steel roof with skylights, a few CNC lathes and milling machines with their sliding doors, racks of metal bars, a wooden pallet stacked with boxes of finished metal parts wrapped in stretch film, waiting to ship, a small glass-walled office at the back with a desk and a coffee machine; through the wide sectional door, open, the pale tufa-stone walls and grey slate roofs of the town and a strip of spring sky. The player's candidate stays off-camera, standing in the workshop: in the foreground, only the candidate's visitor safety glasses lying on the edge of a steel workbench next to a micrometer, no hand or arm of theirs visible. In the right third, the main character, the head of the firm, a man in his mid-fifties of Lebanese descent, stocky and barrel-chested, with thick greying hair combed back, a short salt-and-pepper beard and heavy eyebrows, in a blue shirt with the sleeves rolled up and an open fleece vest, stands with one hand resting flat on the wrapped pallet, and looks at the viewer with a worried, straightforward look, his face above mid-height. Beside him, a machine setter in her thirties, white, tall and wiry, with a short blond pixie cut and safety glasses pushed up on her head, in a grey work coat, listens with her arms crossed, looking at the viewer; and an older worker close to retirement, a short, round man in his early sixties of Portuguese descent, bald with a grey moustache, in navy overalls, stands a little behind, hands in his pockets, his eyes on his boss. Only the head of the firm and the setter look at the viewer. Nothing on the boxes, the film, the machines' screens, the office or the work clothes is readable. Each person's body ends only at the edge of the picture or behind an object or another person: never in the middle of the drawing, no legs or body fading into blank paper or stopping on nothing.

Style: Reportage drawing made on the spot, like a press illustrator or courtroom sketch artist: pencil and ink with loose watercolour washes, lively unfinished lines, white paper showing through.

Palette: navy #13203F, vellum #F5EFE1, gold #A9802A, brick #B5523B, ochre #D9A441, sage #8FA58A, slate #5E7186, sand #DCC8A4, warm grey #8C8279; use 4 to 6 of them, subtle warm paper grain.

Tone: observant and tense, the even daylight of the skylights, cool metal greys warmed by the wood of the pallet.

Constraints: realistic proportions, natural expressions, never cartoonish or caricatured faces, drawn like the rest of the illustration and never photographic; people of varied ages, genders, origins and body types (heavy, stocky, round, tall, short, wiry, not only slim), each with a distinct face and haircut (no two people alike), drawn with respect and never as a joke; each person's age, build and look plausible for their job and the scene (working people of working age), no stereotype tying an origin or a gender to a role, and no person of colour shown alone in a featured service or deferential role; anatomically correct hands with exactly five fingers, few hands visible, the others in pockets, behind objects or out of frame; no car, no forklift in the foreground; no readable text anywhere (the boxes, the film, the machines' screens, the office, the work clothes and the safety signs stay unreadable, no sign with words); no captions or speech bubbles; no logos or political party colours, no company or machine brand logo, no trade union logo or colours; no recognisable real person, no lookalike of a real politician or business leader; no explicit violence; no photographic rendering, no blur or bokeh, no dotted outlines, no heavy texture or hatching filter over a finished picture (the fine grain of the reference is fine), no oil-paint texture, no wide white margin or frame (a light fade into the paper at the edges is fine).

Format: if 16:9 is not available, make 1536 × 1024 and keep the top 80 px and the bottom 80 px free of anything important (faces, hands, the main action): they will be cropped.
```

## Essais écartés

Aucun.

## Retouches

Aucune.

## Relecture

Faite par Claude ; image retenue par le PO le 15/12/2026.

- [x] Aucun texte lisible : rien sur les cartons, le film, les écrans des machines, le bureau ni les vêtements ; les graduations du micromètre ne forment pas de texte.
- [x] Aucun sosie d'une personne réelle à première vue (à l'œil du PO pour le dirigeant).
- [x] Le candidat du joueur est hors champ : seuls ses lunettes de visiteur et le micromètre, en bas à gauche, aucune main.
- [x] Mains, visages et foules sans défaut visible à 343 px de large : la main du dirigeant à plat sur la palette, les bras croisés de la régleuse, les autres mains dans les poches.
- [x] Aucune couleur ni aucun logo de parti, d'entreprise, de marque de machine ni de syndicat. Des personnes variées par l'âge, le corps, l'origine et la coiffure.
- [x] En 3:2 : sans objet, l'image est en 16:9.
- [ ] Lisible sur la page de l'événement, en clair et en sombre : à voir dans l'app une fois la carte livrée (la carte arrive avec la PR #722 de l'app).

Ce que la relecture a relevé sans le corriger : un arbre en fleurs et une plante verte, que le prompt ne demandait pas ; l'ouvrier âgé regarde vers le haut plutôt que vers son patron.
