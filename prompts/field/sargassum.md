# `sargassum` · L'odeur des algues

**À générer** : fiche écrite le 04/12/2026 avec la carte, prompt prêt, image pas encore faite. Les champs « Date », « Format rendu », « Première édition » et la relecture se remplissent à la validation par le PO.

| Champ | Valeur |
| --- | --- |
| Carte | `sargassum`, catégorie `field` (Terrain), une des dix-sept cartes des outre-mer (branche `claude/hexagone-metropole-search-i0fkm4` de l'app, PR Mitchnsun/moi-president#619) |
| Style | Reportage dessiné |
| Ton | Tendu |
| Date | À remplir |
| Outil | ChatGPT Images, modèle GPT 6.2 Astra, effort Light |
| Format rendu | À remplir |
| Fichier d'origine | À remplir |
| Première édition | À remplir |

## Texte de la carte

> **L'odeur des algues**
>
> Les sargasses reviennent avec le printemps. Sur une plage du sud de la Martinique, les algues s'échouent par tonnes, pourrissent et dégagent un gaz qui fait fuir les habitants et ferme l'école du quartier. 2025 a été une année record. Les ramasseurs n'en peuvent plus.

## Le moment choisi

Une plage du sud de la Martinique, un matin de printemps : un tapis d'algues brunes pourrit sur le sable ; au premier plan, un masque de protection posé pour le candidat (hors champ) sur le couvercle d'une glacière, sans aucune main (PO, 05/12/2026 : aucune main au premier plan). Un ramasseur épuisé, sa fourche à la main ; derrière, l'école fermée, une pelleteuse, des maisons aux volets clos.

## Prompt complet

Dans une nouvelle conversation, avec [`primeTime.webp`](../../illustrations/media/primeTime.webp) comme seule image de référence :

```
Use the attached image as the style reference and copy its drawing: a realistic reportage drawing made on the spot for a newspaper, with quick, nervous pencil lines, often drawn twice, ink hatching in the shadows, transparent watercolour washes that spill a little over the lines, and the warm paper showing through. Take from the reference its line, its washes and its paper, not the finish of the presenter's face, which is the most finished and almost photographic part of it: every face here stays a drawing. Not the same scene and not the same people: never reuse the face or the hair of the woman in the reference.
Like in the reference, the setting can be full when the story needs it, with the things that say where we are and what is happening, but each one is sketched with a few pencil lines and a light wash, never rendered or finished, and the drawing gets looser and paler towards the edges until it fades into the bare paper.
This must look like a drawing made by hand on paper by a press illustrator, halfway between a quick sketch and a realistic picture: never a photograph, a film poster or a digital painting, and never a cartoon, a comic strip, a caricature or a children's book illustration. Continuous lines, never dotted or dashed outlines; the fine mottled grain of the reference is welcome, as long as the pencil lines and the washes stay clearly visible under it, but never a heavy texture, an oil-paint look or a hatching filter laid over a finished picture; no glossy highlights, no smooth gradients, in the sky and on the walls too. Colour can be rich in places, on a piece of clothing, a light or a flag, but it stays transparent and within the palette below. The fade into the paper at the edges stays narrow, without a wide white margin. No blur and no depth-of-field effect: everything, the foreground included, is drawn sharp, like a sketch made on the spot.
People are drawn from life with realistic anatomy and proportions: each face is drawn with the same visible pencil and ink lines, hatching and transparent washes as the clothes and the room, looser and sketchier than the presenter's face in the reference, with realistic features but never photographic (no photographic skin, no smooth shading, no airbrushed or digital-painting look). Expressions stay natural and restrained, even in laughter or tears: no exaggerated grins, no wide-open mouths full of teeth, no rubbery or cartoonish faces.

Editorial illustration, landscape 16:9 (1536 × 864 px), the scene filling the frame, with only a light fade into the paper at the edges. A beach in the south of Martinique on a hazy spring morning in 2027. The sargassum seaweed has washed up by the tonne, rotting on the sand and giving off a gas that drives the residents away and has closed the school of the district; the collectors are exhausted. The scene is seen from the place of the player's candidate, who stays off-camera: in the foreground, only a white protective mask left for the candidate on the lid of a closed plastic cooler box on the sand; no hand, arm or body of the candidate is visible anywhere. In the right third, a seaweed collector in his forties of African-Caribbean descent, tall and wiry, with a short grey beard, a reflective vest over a soaked T-shirt and rubber boots, leans on his pitchfork and looks straight at the viewer, exhausted and angry, his face above mid-height. Around him, sketched in pencil and light washes: a thick brown carpet of rotting seaweed along the shore; a small mechanical digger; a heavy-set woman collector of Indo-Martinican descent with a cap and a mask pulled down, pushing a wheelbarrow and not looking at the viewer; a young mother holding her child away from the smell. Behind, the small school with its gate closed, houses with shutters shut, coconut palms and the dull turquoise sea. Each person's body ends only at the edge of the picture or behind an object or another person: never in the middle of the drawing, no legs or body fading into blank paper or stopping on nothing. Nothing on the vests, the school, the digger, the cooler or the mask is readable.

Style: Reportage drawing made on the spot, like a press illustrator or courtroom sketch artist: pencil and ink with loose watercolour washes, lively unfinished lines, white paper showing through.

Palette: navy #13203F, vellum #F5EFE1, gold #A9802A, brick #B5523B, ochre #D9A441, sage #8FA58A, slate #5E7186, sand #DCC8A4, warm grey #8C8279; use 4 to 6 of them, subtle warm paper grain.

Tone: tense, a hazy spring morning, a sickly yellowish light over the sea.

Constraints: realistic proportions, natural expressions, never cartoonish or caricatured faces, drawn like the rest of the illustration and never photographic; people of varied ages, genders, origins and body types (heavy, stocky, round, tall, short, wiry, not only slim), each with a distinct face and haircut (no two people alike), drawn with respect and never as a joke; each person's age, build and look plausible for their job and the scene (working people of working age), no stereotype tying an origin or a gender to a role, and no person of colour shown alone in a featured service or deferential role; anatomically correct hands with exactly five fingers, few hands visible, the others in pockets, behind objects or out of frame; no readable text anywhere (the vests, the school, the digger, the cooler and the mask stay unreadable); no captions or speech bubbles; no logos or political party colours; no recognisable real person, no lookalike of a real politician; no explicit violence; no photographic rendering, no blur or bokeh, no dotted outlines, no heavy texture or hatching filter over a finished picture (the fine grain of the reference is fine), no oil-paint texture, no wide white margin or frame (a light fade into the paper at the edges is fine).

Format: if 16:9 is not available, make 1536 × 1024 and keep the top 80 px and the bottom 80 px free of anything important (faces, hands, the main action): they will be cropped.

Draw every outline with continuous pencil lines (no dashed contours on clothes or objects), and keep the faces, the skin and the sky free of heavy cross-hatched texture: light washes on the warm paper, like the reference. No brand logos or stripes on any clothing.

```

## Décisions prises sur cette image

Aucune.

## Essais écartés

Aucun.

## Retouches

Aucune.

## Relecture

À faire.

- [ ] Aucun texte lisible : vests, school, digger, mask compris.
- [ ] Aucun sosie d'une personne réelle.
- [ ] Le candidat du joueur est hors champ ; toute image de lui n'a ni visage ni genre.
- [ ] Mains, visages et foules sans défaut visible à 343 px de large.
- [ ] Aucune couleur ni aucun logo de parti. Des personnes variées par l'âge, le corps, l'origine et la coiffure.
- [ ] En 3:2 : sans objet si l'image est en 16:9.
- [ ] Lisible sur la page de l'événement, en clair et en sombre.
