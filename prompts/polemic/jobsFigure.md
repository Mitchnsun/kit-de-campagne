# `jobsFigure` · Le chômage recule

**Retenue par le PO le 15/12/2026**, au premier essai, avec `primeTime.webp` comme référence. Elle sert telle quelle en clair et en sombre.

![Le chômage recule](../../illustrations/polemic/jobsFigure.webp)

| Champ | Valeur |
| --- | --- |
| Carte | `jobsFigure`, catégorie `polemic` (Polémique), poids 0,2 : une carte de master sans image jusqu'ici |
| Style | Reportage dessiné, trait de `primeTime` |
| Ton | Observateur, lumière douce du matin sur la brique rouge, une bonne nouvelle qui n'atteint pas tout le monde |
| Date | 2026-12-15 (prompt écrit le même jour) |
| Outil | ChatGPT Images, modèle GPT 6.3 Astra, effort Light |
| Format rendu | 1672 × 941 (16:9) : export en 1290 × 726 px depuis l'image partagée dans la conversation avec Claude, WebP de qualité 75, 261 Ko, sans recadrage |
| Fichier d'origine | Image de ChatGPT, chez le PO. L'export du dépôt a été fait depuis la copie partagée dans la conversation avec Claude |
| Première édition | La prochaine Release qui suit le merge de la PR #722 de l'app |

## Texte de la carte

> **Le chômage recule**
>
> L'institut national de la statistique publie une baisse du chômage pour le troisième trimestre de suite. Le gouvernement parle d'un tournant, et la presse vous demande ce que vous en pensez.

Les réponses : saluer le chiffre, sans en dire plus ; contester la lecture du chiffre ; parler de celles et ceux que le chiffre ne dit pas ; reconnaître que « ça va mieux ».

## Le moment choisi

Le trottoir devant une agence pour l'emploi à Saint-Quentin, dans l'Aisne, une région qui n'avait pas encore servi, un matin de printemps : façades de brique et ornements Art déco, vitrine de l'agence sans logo, banc, abribus. Le candidat est hors champ : au premier plan, seulement son journal du matin plié sur le banc, ouvert sur une courbe qui descend, sans chiffre. À droite, la journaliste radio tend son micro et attend sa lecture du chiffre ; derrière elle, un homme sort de l'agence avec une chemise cartonnée, l'air las, et une jeune femme lit une offre sur son téléphone à l'abribus : celles et ceux que le chiffre ne dit pas.

## Prompt complet

Dans une nouvelle conversation, avec [`primeTime.webp`](../../illustrations/media/primeTime.webp) comme seule image de référence :

```
Use the attached image as the style reference and copy its drawing: a realistic reportage drawing made on the spot for a newspaper, with quick, nervous pencil lines, often drawn twice, ink hatching in the shadows, transparent watercolour washes that spill a little over the lines, and the warm paper showing through. Take from the reference its line, its washes and its paper, not the finish of the presenter's face, which is the most finished and almost photographic part of it: every face here stays a drawing. Not the same scene and not the same people: never reuse the face or the hair of the woman in the reference.
Like in the reference, the setting can be full when the story needs it, with the things that say where we are and what is happening, but each one is sketched with a few pencil lines and a light wash, never rendered or finished, and the drawing gets looser and paler towards the edges until it fades into the bare paper.
This must look like a drawing made by hand on paper by a press illustrator, halfway between a quick sketch and a realistic picture: never a photograph, a film poster or a digital painting, and never a cartoon, a comic strip, a caricature or a children's book illustration. Continuous lines, never dotted or dashed outlines; the fine mottled grain of the reference is welcome, as long as the pencil lines and the washes stay clearly visible under it, but never a heavy texture, an oil-paint look or a hatching filter laid over a finished picture; no glossy highlights, no smooth gradients, in the sky and on the walls too. Colour can be rich in places, on a piece of clothing, a light or a flag, but it stays transparent and within the palette below. The fade into the paper at the edges stays narrow, without a wide white margin. No blur and no depth-of-field effect: everything, the foreground included, is drawn sharp, like a sketch made on the spot.
People are drawn from life with realistic anatomy and proportions: each face is drawn with the same visible pencil and ink lines, hatching and transparent washes as the clothes and the room, looser and sketchier than the presenter's face in the reference, with realistic features but never photographic (no photographic skin, no smooth shading, no airbrushed or digital-painting look). Expressions stay natural and restrained, even in laughter or tears: no exaggerated grins, no wide-open mouths full of teeth, no rubbery or cartoonish faces.

Editorial illustration, landscape 16:9 (1536 × 864 px), the scene filling the frame, with only a light fade into the paper at the edges. The pavement in front of an employment agency in Saint-Quentin, in the Aisne, northern France, in 2027, on a spring morning: red-brick and Art Deco façades with geometric ornaments typical of the town, the agency's plain glass front with no logo and no sign, a bench, a bus shelter, people passing. The player's candidate stays off-camera, standing on the pavement: in the foreground, only the candidate's morning newspaper folded on the armrest of the bench, open on a simple descending line chart with no figures and no words, no hand or arm of theirs visible. In the right third, the main character, a radio journalist in her thirties of Peruvian descent, short and energetic, with a long black ponytail and a red scarf, a recorder on a strap, holds out a microphone with a plain foam windscreen towards the viewer and waits for the candidate's reading of the figure, with a curious, slightly challenging look, her face above mid-height. Behind her, a man in his early fifties, white, heavy-set, with a grey stubble and a worn anorak, comes out of the agency holding a cardboard folder, looking tired, not at the viewer; and a young woman of Ivorian descent, slim, with short braids and a parka, stands by the bus shelter reading a job offer on her phone. Only the journalist looks at the viewer. Nothing on the newspaper, the folder, the phone, the agency or the façades is readable. Each person's body ends only at the edge of the picture or behind an object or another person: never in the middle of the drawing, no legs or body fading into blank paper or stopping on nothing.

Style: Reportage drawing made on the spot, like a press illustrator or courtroom sketch artist: pencil and ink with loose watercolour washes, lively unfinished lines, white paper showing through.

Palette: navy #13203F, vellum #F5EFE1, gold #A9802A, brick #B5523B, ochre #D9A441, sage #8FA58A, slate #5E7186, sand #DCC8A4, warm grey #8C8279; use 4 to 6 of them, subtle warm paper grain.

Tone: observant, the soft morning light on the red brick, a good piece of news that does not reach everyone.

Constraints: realistic proportions, natural expressions, never cartoonish or caricatured faces, drawn like the rest of the illustration and never photographic; people of varied ages, genders, origins and body types (heavy, stocky, round, tall, short, wiry, not only slim), each with a distinct face and haircut (no two people alike), drawn with respect and never as a joke; each person's age, build and look plausible for their job and the scene (working people of working age), no stereotype tying an origin or a gender to a role, and no person of colour shown alone in a featured service or deferential role; anatomically correct hands with exactly five fingers, few hands visible, the others in pockets, behind objects or out of frame; no readable text anywhere (the newspaper, the chart, the folder, the phone, the agency and the façades stay unreadable, no agency name or logo, no shop signs); no captions or speech bubbles; no logos or political party colours, no radio logo, no public employment service logo; no recognisable real person, no lookalike of a real politician or journalist; no explicit violence; no photographic rendering, no blur or bokeh, no dotted outlines, no heavy texture or hatching filter over a finished picture (the fine grain of the reference is fine), no oil-paint texture, no wide white margin or frame (a light fade into the paper at the edges is fine).

Format: if 16:9 is not available, make 1536 × 1024 and keep the top 80 px and the bottom 80 px free of anything important (faces, hands, the main action): they will be cropped.
```

## Essais écartés

Aucun.

## Retouches

Aucune.

## Relecture

Faite par Claude ; image retenue par le PO le 15/12/2026.

- [x] Aucun texte lisible : la courbe du journal est sans chiffre, ses colonnes ne sont que des traits, rien sur la chemise, le téléphone, l'agence ni les façades.
- [x] Aucun sosie d'une personne réelle à première vue.
- [x] Le candidat du joueur est hors champ : seul son journal sur le banc, en bas à gauche, aucune main.
- [x] Mains, visages et foules sans défaut visible à 343 px de large : la main au micro, la main sur la chemise, les mains au téléphone.
- [x] Aucune couleur ni aucun logo de parti, de radio ni d'agence. Des personnes variées par l'âge, le corps, l'origine et la coiffure.
- [x] En 3:2 : sans objet, l'image est en 16:9.
- [ ] Lisible sur la page de l'événement, en clair et en sombre : à voir dans l'app une fois la carte livrée (la carte arrive avec la PR #722 de l'app).

Ce que la relecture a relevé sans le corriger : le journal est posé sur le banc plutôt que sur l'accoudoir ; un autobus au loin, sans inscription lisible.
