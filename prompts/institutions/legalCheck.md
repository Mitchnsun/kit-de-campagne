# `legalCheck` · Des juristes contestent une de vos mesures

**En attente de la validation du PO**, au premier essai, avec `primeTime.webp` comme référence. Elle sert telle quelle en clair et en sombre.

![Des juristes contestent une de vos mesures](../../illustrations/institutions/legalCheck.webp)

| Champ | Valeur |
| --- | --- |
| Carte | `legalCheck`, catégorie `institutions` (Institutions), poids 0,3, sans étape : tirée tant que le joueur tient une mesure juridiquement fragile (`conditions.fragileMeasure`, Mitchnsun/moi-president#691, PO, 12 et 14/12/2026) ; la mesure en cause est nommée sous le texte |
| Style | Reportage dessiné, trait de `primeTime` |
| Ton | Tendu mais observateur, lumière froide d'un matin d'hiver, lampes chaudes du studio |
| Date | 2026-12-14 (prompt écrit le même jour) |
| Outil | ChatGPT Images, modèle GPT 6.3 Astra, effort Light |
| Format rendu | 1672 × 941 (16:9) : export en 1290 × 726 px depuis l'image partagée dans la conversation avec Claude, WebP de qualité 75, 200 Ko, sans recadrage |
| Fichier d'origine | Image de ChatGPT, chez le PO. L'export du dépôt a été fait depuis la copie partagée dans la conversation avec Claude |
| Première édition | La prochaine Release qui suit le merge de la PR #722 de l'app |

## Texte de la carte

> **Des juristes contestent une de vos mesures**
>
> Dans une tribune, des professeurs de droit public jugent une de vos mesures contraire à la Constitution ou aux engagements européens de la France : votée telle quelle, elle serait sans doute censurée. Les journalistes vous demandent ce que vous en ferez.

Les réponses : défendre la mesure telle quelle ; promettre de la réécrire pour la rendre conforme ; y renoncer ; promettre de réviser la Constitution par référendum, sans le Congrès.

## Le moment choisi

La matinale d'une radio régionale à Metz, un matin d'hiver, vue depuis la place de l'invité. Le candidat est hors champ : au premier plan, seulement son micro sur bras articulé, sa tasse de café et ses fiches sur la table du studio. À droite, la présentatrice tend vers lui sa tablette ouverte sur la tribune et attend la réponse ; sur l'écran du studio, un professeur de droit public intervient en visio devant ses rayonnages de traités, l'index levé ; derrière la vitre, le technicien suit les niveaux à la régie. Par la fenêtre, la pierre de Jaumont dorée de la cathédrale Saint-Étienne. Le décor évite les marches d'une faculté de droit, déjà prises par [`constitutionalRuling`](constitutionalRuling.md).

## Prompt complet

Dans une nouvelle conversation, avec [`primeTime.webp`](../../illustrations/media/primeTime.webp) comme seule image de référence :

```
Use the attached image as the style reference and copy its drawing: a realistic reportage drawing made on the spot for a newspaper, with quick, nervous pencil lines, often drawn twice, ink hatching in the shadows, transparent watercolour washes that spill a little over the lines, and the warm paper showing through. Take from the reference its line, its washes and its paper, not the finish of the presenter's face, which is the most finished and almost photographic part of it: every face here stays a drawing. Not the same scene and not the same people: never reuse the face or the hair of the woman in the reference.
Like in the reference, the setting can be full when the story needs it, with the things that say where we are and what is happening, but each one is sketched with a few pencil lines and a light wash, never rendered or finished, and the drawing gets looser and paler towards the edges until it fades into the bare paper.
This must look like a drawing made by hand on paper by a press illustrator, halfway between a quick sketch and a realistic picture: never a photograph, a film poster or a digital painting, and never a cartoon, a comic strip, a caricature or a children's book illustration. Continuous lines, never dotted or dashed outlines; the fine mottled grain of the reference is welcome, as long as the pencil lines and the washes stay clearly visible under it, but never a heavy texture, an oil-paint look or a hatching filter laid over a finished picture; no glossy highlights, no smooth gradients, in the sky and on the walls too. Colour can be rich in places, on a piece of clothing, a light or a flag, but it stays transparent and within the palette below. The fade into the paper at the edges stays narrow, without a wide white margin. No blur and no depth-of-field effect: everything, the foreground included, is drawn sharp, like a sketch made on the spot.
People are drawn from life with realistic anatomy and proportions: each face is drawn with the same visible pencil and ink lines, hatching and transparent washes as the clothes and the room, looser and sketchier than the presenter's face in the reference, with realistic features but never photographic (no photographic skin, no smooth shading, no airbrushed or digital-painting look). Expressions stay natural and restrained, even in laughter or tears: no exaggerated grins, no wide-open mouths full of teeth, no rubbery or cartoonish faces.

Editorial illustration, landscape 16:9 (1536 × 864 px), the scene filling the frame, with only a light fade into the paper at the edges. The morning show of a regional radio station in Metz, France, in 2027, on a cold winter morning, seen from the guest's seat at the studio table. The player's candidate stays off-camera: in the foreground, only their microphone on its articulated arm, a cup of coffee and a few handwritten notes on the table, no hand or arm of theirs visible. In the right third, the host, a woman in her early fifties of North African origin, stocky, with short grey-streaked curly hair and narrow reading glasses pushed up on her head, a headset around her neck, in a dark red jumper, leans forward and holds up a tablet showing a long newspaper opinion piece towards the viewer, looking straight at the viewer with a calm, demanding expression, waiting for the answer, her face above mid-height. On a wall screen in the left third, a law professor joins by video: a tall, wiry man in his sixties of West African origin, bald, with a short white beard, in a navy jacket and open shirt, in front of a bookcase of thick law books, mid-sentence, one finger raised, looking slightly off to the side. Behind the glass of the control room in the background, a young sound technician, round-faced and heavy-set, with long dark hair tied back and headphones on, watches the levels and does not look at the viewer. Through the studio window, the golden Jaumont stone of Metz cathedral and its tall Gothic windows under a pale cold sky. The red "on air" lamp is lit, without any word on it. Nothing on the tablet, the screens, the notes or the walls is readable. Each person's body ends only at the edge of the picture or behind an object or another person: never in the middle of the drawing, no legs or body fading into blank paper or stopping on nothing.

Style: Reportage drawing made on the spot, like a press illustrator or courtroom sketch artist: pencil and ink with loose watercolour washes, lively unfinished lines, white paper showing through.

Palette: navy #13203F, vellum #F5EFE1, gold #A9802A, brick #B5523B, ochre #D9A441, sage #8FA58A, slate #5E7186, sand #DCC8A4, warm grey #8C8279; use 4 to 6 of them, subtle warm paper grain.

Tone: tense but observant, cold early-morning winter light from the window, warm studio lamps inside.

Constraints: realistic proportions, natural expressions, never cartoonish or caricatured faces, drawn like the rest of the illustration and never photographic; people of varied ages, genders, origins and body types (heavy, stocky, round, tall, short, wiry, not only slim), each with a distinct face and haircut (no two people alike), drawn with respect and never as a joke; each person's age, build and look plausible for their job and the scene (working people of working age), no stereotype tying an origin or a gender to a role, and no person of colour shown alone in a featured service or deferential role; anatomically correct hands with exactly five fingers, few hands visible, the others in pockets, behind objects or out of frame; no readable text anywhere (the tablet, the screens, the notes, the on-air lamp and the walls stay unreadable); no captions or speech bubbles; no logos or political party colours, no radio station logo; no recognisable real person, no lookalike of a real politician, radio host or jurist; no explicit violence; no photographic rendering, no blur or bokeh, no dotted outlines, no heavy texture or hatching filter over a finished picture (the fine grain of the reference is fine), no oil-paint texture, no wide white margin or frame (a light fade into the paper at the edges is fine).

Format: if 16:9 is not available, make 1536 × 1024 and keep the top 80 px and the bottom 80 px free of anything important (faces, hands, the main action): they will be cropped.
```

## Essais écartés

Aucun.

## Retouches

Aucune.

## Relecture

Faite par Claude, en attente de la validation du PO.

- [ ] Aucun texte lisible : les fiches et le corps de la tribune sont des gribouillis, mais le titre de la tribune sur la tablette forme un faux mot en lettres capitales manuscrites (« Wegxinia »), sans sens ; la lampe « on air » est sans mot. À trancher par le PO : garder, ou effacer le titre par une retouche.
- [x] Aucun sosie d'une personne réelle à première vue : ni la présentatrice ni le professeur n'évoquent une personne connue (à confirmer par le PO).
- [x] Le candidat du joueur est hors champ : seuls son micro, sa tasse et ses fiches, aucune main.
- [x] Mains, visages et foules sans défaut visible à 343 px de large : l'index levé du professeur et la main de la présentatrice sur la tablette ont leurs cinq doigts.
- [x] Aucune couleur ni aucun logo de parti, aucun logo de radio. Des personnes variées par l'âge, le corps, l'origine et la coiffure.
- [x] En 3:2 : sans objet, l'image est en 16:9.
- [ ] Lisible sur la page de l'événement, en clair et en sombre : à voir dans l'app une fois la carte livrée (la carte arrive avec la PR #722 de l'app).

Ce que la relecture a relevé sans le corriger : la neige sur les toits de Metz, que le prompt ne demandait pas, va avec le matin d'hiver ; la cathédrale est vue de plus loin et de plus haut que depuis un studio en ville.
