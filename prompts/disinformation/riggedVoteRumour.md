# `riggedVoteRumour` · La rumeur du scrutin truqué

**Retenue par le PO le 15/12/2026**, au premier essai, avec `primeTime.webp` comme référence. Elle sert telle quelle en clair et en sombre.

![La rumeur du scrutin truqué](../../illustrations/disinformation/riggedVoteRumour.webp)

| Champ | Valeur |
| --- | --- |
| Carte | `riggedVoteRumour`, catégorie `disinformation` (Désinformation), poids 0,4, sans étape : tirée pour un joueur sans étiquette seulement, un angle mort de sa famille (`conditions.families`, Mitchnsun/moi-president#693, PO, 14/12/2026) |
| Style | Reportage dessiné, trait de `primeTime` |
| Ton | Tendu, palette de fin de soirée, lueur froide des écrans sur les visages contre les lampes chaudes et les fenêtres éclairées de la vieille ville |
| Date | 2026-12-15 (prompt écrit le même jour) |
| Outil | ChatGPT Images, modèle GPT 6.3 Astra, effort Light |
| Format rendu | 1672 × 941 (16:9) : export en 1290 × 726 px depuis l'image partagée dans la conversation avec Claude, WebP de qualité 75, 243 Ko, sans recadrage |
| Fichier d'origine | Image de ChatGPT, chez le PO. L'export du dépôt a été fait depuis la copie partagée dans la conversation avec Claude |
| Première édition | La prochaine Release qui suit le merge de la PR #722 de l'app |

## Texte de la carte

> **La rumeur du scrutin truqué**
>
> Une vidéo affirme que les résultats de la présidentielle seront « arrangés » dans les préfectures. Vos soutiens la partagent par milliers, en citant votre nom. En France, le dépouillement est public et fait par les électrices et électeurs eux-mêmes, sous le regard de qui veut. Les journalistes vous demandent ce que vous en pensez.

Les réponses : démentir la rumeur et expliquer le dépouillement ; appeler vos soutiens à tenir des bureaux de vote ; dire que les questions sont légitimes ; ne pas commenter.

## Le moment choisi

Le QG de campagne à Strasbourg, tard le soir : un open space sous les poutres d'un ancien entrepôt, des tables partagées couvertes d'ordinateurs, de cartons de tracts et de boîtes à pizza, et par la grande verrière les maisons à colombages de la Petite France éclairées au bord du canal. Le candidat est hors champ : au premier plan, seulement son gobelet de café et son badge de campagne vierge. À droite, le responsable numérique tourne son ordinateur vers le candidat : l'écran montre la carte des partages, un réseau de points sans rien de lisible ; derrière lui, l'attachée de presse, au téléphone, fait signe que les journalistes attendent ; à gauche, deux bénévoles regardent la vidéo sur leurs téléphones.

## Prompt complet

Dans une nouvelle conversation, avec [`primeTime.webp`](../../illustrations/media/primeTime.webp) comme seule image de référence :

```
Use the attached image as the style reference and copy its drawing: a realistic reportage drawing made on the spot for a newspaper, with quick, nervous pencil lines, often drawn twice, ink hatching in the shadows, transparent watercolour washes that spill a little over the lines, and the warm paper showing through. Take from the reference its line, its washes and its paper, not the finish of the presenter's face, which is the most finished and almost photographic part of it: every face here stays a drawing. Not the same scene and not the same people: never reuse the face or the hair of the woman in the reference.
Like in the reference, the setting can be full when the story needs it, with the things that say where we are and what is happening, but each one is sketched with a few pencil lines and a light wash, never rendered or finished, and the drawing gets looser and paler towards the edges until it fades into the bare paper.
This must look like a drawing made by hand on paper by a press illustrator, halfway between a quick sketch and a realistic picture: never a photograph, a film poster or a digital painting, and never a cartoon, a comic strip, a caricature or a children's book illustration. Continuous lines, never dotted or dashed outlines; the fine mottled grain of the reference is welcome, as long as the pencil lines and the washes stay clearly visible under it, but never a heavy texture, an oil-paint look or a hatching filter laid over a finished picture; no glossy highlights, no smooth gradients, in the sky and on the walls too. Colour can be rich in places, on a piece of clothing, a light or a flag, but it stays transparent and within the palette below. The fade into the paper at the edges stays narrow, without a wide white margin. No blur and no depth-of-field effect: everything, the foreground included, is drawn sharp, like a sketch made on the spot.
People are drawn from life with realistic anatomy and proportions: each face is drawn with the same visible pencil and ink lines, hatching and transparent washes as the clothes and the room, looser and sketchier than the presenter's face in the reference, with realistic features but never photographic (no photographic skin, no smooth shading, no airbrushed or digital-painting look). Expressions stay natural and restrained, even in laughter or tears: no exaggerated grins, no wide-open mouths full of teeth, no rubbery or cartoonish faces.

Editorial illustration, landscape 16:9 (1536 × 864 px), the scene filling the frame, with only a light fade into the paper at the edges. The campaign headquarters in Strasbourg, Alsace, France, in 2027, late in the evening: an open-plan office in a converted warehouse with exposed wooden beams, long shared desks covered with laptops, cables, cardboard boxes of leaflets and empty pizza boxes, desk lamps, and through a large window the half-timbered houses of the Petite France quarter lit up along the dark canal. The player's candidate stays off-camera, standing at a desk: in the foreground, only the candidate's paper coffee cup and a blank campaign lanyard badge on the desk, no hand or arm of theirs visible. In the right third, the main character, the digital campaign manager, a man in his early thirties of Kabyle descent, wiry and restless, with short curly black hair, a two-day beard and dark circles under his eyes, in a grey hoodie, turns his open laptop towards the viewer; its screen shows a sprawling network map of shares, a web of dots and lines with nothing readable, and he looks at the viewer with an urgent, worried look, his face above mid-height. Behind him, the press officer, a white woman in her forties, tall and angular, with a short grey-blond crop and a black turtleneck, holds a phone to her ear and raises one hand to signal that the journalists are waiting, looking at the viewer. At the next desk, two volunteers watch the same video on their phones, their faces lit by the screens: a round-faced young woman of Turkish descent with a headscarf, and a heavy-set man in his sixties with a grey ponytail. The digital manager and the press officer look at the viewer; the volunteers look at their phones. Nothing on the laptop, the phones, the boxes, the badge or the walls is readable. Each person's body ends only at the edge of the picture or behind an object or another person: never in the middle of the drawing, no legs or body fading into blank paper or stopping on nothing.

Style: Reportage drawing made on the spot, like a press illustrator or courtroom sketch artist: pencil and ink with loose watercolour washes, lively unfinished lines, white paper showing through.

Palette: navy #13203F, vellum #F5EFE1, gold #A9802A, brick #B5523B, ochre #D9A441, sage #8FA58A, slate #5E7186, sand #DCC8A4, warm grey #8C8279; use 4 to 6 of them, subtle warm paper grain.

Tone: tense, late-night palette, the cold glow of the screens on the faces against the warm desk lamps and the lit windows of the old town outside.

Constraints: realistic proportions, natural expressions, never cartoonish or caricatured faces, drawn like the rest of the illustration and never photographic; people of varied ages, genders, origins and body types (heavy, stocky, round, tall, short, wiry, not only slim), each with a distinct face and haircut (no two people alike), drawn with respect and never as a joke; each person's age, build and look plausible for their job and the scene (working people of working age), no stereotype tying an origin or a gender to a role, and no person of colour shown alone in a featured service or deferential role; anatomically correct hands with exactly five fingers, few hands visible, the others in pockets, behind objects or out of frame; no readable text anywhere (the laptop, the phones, the boxes, the badge and the walls stay unreadable, no posters with words, no ballot papers); no captions or speech bubbles; no logos or political party colours, no social network logo or interface that can be recognised; no recognisable real person, no lookalike of a real politician; no explicit violence; no photographic rendering, no blur or bokeh, no dotted outlines, no heavy texture or hatching filter over a finished picture (the fine grain of the reference is fine), no oil-paint texture, no wide white margin or frame (a light fade into the paper at the edges is fine).

Format: if 16:9 is not available, make 1536 × 1024 and keep the top 80 px and the bottom 80 px free of anything important (faces, hands, the main action): they will be cropped.
```

## Essais écartés

Aucun.

## Retouches

Aucune.

## Relecture

Faite par Claude ; image retenue par le PO le 15/12/2026.

- [x] Aucun texte lisible : l'écran ne montre qu'un réseau de points, rien sur les téléphones, les cartons, le badge ni les murs.
- [x] Aucun sosie d'une personne réelle à première vue.
- [x] Le candidat du joueur est hors champ : seuls son gobelet et son badge vierge sur le bureau, aucune main.
- [x] Mains, visages et foules sans défaut visible à 343 px de large : la main levée de l'attachée de presse a ses cinq doigts, les mains sur l'ordinateur et les téléphones sont justes.
- [x] Aucune couleur ni aucun logo de parti ni de réseau social. Des personnes variées par l'âge, le corps, l'origine et la coiffure.
- [x] En 3:2 : sans objet, l'image est en 16:9.
- [ ] Lisible sur la page de l'événement, en clair et en sombre : à voir dans l'app une fois la carte livrée (la carte arrive avec la PR #722 de l'app).

Ce que la relecture a relevé sans le corriger : la flèche de la cathédrale au-dessus des toits, que le prompt ne demandait pas, situe Strasbourg (un monument permis par le gabarit) ; le canal est vu plus large qu'à la Petite France.
