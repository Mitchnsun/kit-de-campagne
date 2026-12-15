# `workOrBenefits` · Le travail ou les minima ?

**Retenue par le PO le 15/12/2026**, au premier essai, avec `primeTime.webp` comme référence. Elle sert telle quelle en clair et en sombre.

![Le travail ou les minima ?](../../illustrations/field/workOrBenefits.webp)

| Champ | Valeur |
| --- | --- |
| Carte | `workOrBenefits`, catégorie `field` (Rencontre), poids 0,2, plus probable à gauche (`leaning`) : une carte de master sans image jusqu'ici |
| Style | Reportage dessiné, trait de `primeTime` |
| Ton | Observateur et sobre, lumière vive et changeante d'un jour de vent en Bretagne sur le métal gris et les champs |
| Date | 2026-12-15 (prompt écrit le même jour) |
| Outil | ChatGPT Images, modèle GPT 6.3 Astra, effort Light |
| Format rendu | 1672 × 941 (16:9) : export en 1290 × 726 px depuis l'image partagée dans la conversation avec Claude, WebP de qualité 75, 248 Ko, sans recadrage |
| Fichier d'origine | Image de ChatGPT, chez le PO. L'export du dépôt a été fait depuis la copie partagée dans la conversation avec Claude |
| Première édition | La prochaine Release qui suit le merge de la PR #722 de l'app |

## Texte de la carte

> **Le travail ou les minima ?**
>
> Devant une usine, à la sortie de l'équipe du matin, une ouvrière vous dit que le travail ne paie plus assez, et un militant d'une association de lutte contre la pauvreté rappelle que les minima sociaux sont déjà trop bas. Un journaliste de radio vous tend le micro : où se situe votre camp ?

Les réponses : répondre qu'il ne faut opposer personne ; défendre d'abord un relèvement des minima sociaux ; annoncer une hausse des plus bas salaires, sans toucher aux minima ; « Défendre le travail et le salaire, et ne pas être la gauche des allocations et des minima sociaux ».

## Le moment choisi

La sortie du personnel d'une usine agroalimentaire près de Lamballe, dans les Côtes-d'Armor, à la relève de 13 heures, un jour de vent au printemps : bâtiment de bardage métallique gris, tourniquet, abri à vélos, champs et haies au-delà de la clôture. Les grilles de [`familyApart`](familyApart.md) et de [`pastRecord`](pastRecord.md) ne sont pas reprises. Le candidat est hors champ : au premier plan, seulement son gobelet de café sur une borne. À droite, l'ouvrière, sa charlotte encore à la main, regarde le candidat, fatiguée et directe ; à gauche, le militant de l'association tient ses tracts ; au centre, le journaliste de radio tend son micro ; derrière, des collègues passent le tourniquet.

## Prompt complet

Dans une nouvelle conversation, avec [`primeTime.webp`](../../illustrations/media/primeTime.webp) comme seule image de référence :

```
Use the attached image as the style reference and copy its drawing: a realistic reportage drawing made on the spot for a newspaper, with quick, nervous pencil lines, often drawn twice, ink hatching in the shadows, transparent watercolour washes that spill a little over the lines, and the warm paper showing through. Take from the reference its line, its washes and its paper, not the finish of the presenter's face, which is the most finished and almost photographic part of it: every face here stays a drawing. Not the same scene and not the same people: never reuse the face or the hair of the woman in the reference.
Like in the reference, the setting can be full when the story needs it, with the things that say where we are and what is happening, but each one is sketched with a few pencil lines and a light wash, never rendered or finished, and the drawing gets looser and paler towards the edges until it fades into the bare paper.
This must look like a drawing made by hand on paper by a press illustrator, halfway between a quick sketch and a realistic picture: never a photograph, a film poster or a digital painting, and never a cartoon, a comic strip, a caricature or a children's book illustration. Continuous lines, never dotted or dashed outlines; the fine mottled grain of the reference is welcome, as long as the pencil lines and the washes stay clearly visible under it, but never a heavy texture, an oil-paint look or a hatching filter laid over a finished picture; no glossy highlights, no smooth gradients, in the sky and on the walls too. Colour can be rich in places, on a piece of clothing, a light or a flag, but it stays transparent and within the palette below. The fade into the paper at the edges stays narrow, without a wide white margin. No blur and no depth-of-field effect: everything, the foreground included, is drawn sharp, like a sketch made on the spot.
People are drawn from life with realistic anatomy and proportions: each face is drawn with the same visible pencil and ink lines, hatching and transparent washes as the clothes and the room, looser and sketchier than the presenter's face in the reference, with realistic features but never photographic (no photographic skin, no smooth shading, no airbrushed or digital-painting look). Expressions stay natural and restrained, even in laughter or tears: no exaggerated grins, no wide-open mouths full of teeth, no rubbery or cartoonish faces.

Editorial illustration, landscape 16:9 (1536 × 864 px), the scene filling the frame, with only a light fade into the paper at the edges. The staff exit of a food-processing plant near Lamballe, in the Côtes-d'Armor, Brittany, France, in 2027, at the 1 p.m. shift change on a bright, windy spring day: a long modern building clad in pale grey metal panels, a full-height turnstile at the staff entrance, a bike shelter, a strip of grass, and green fields and hedges stretching beyond the fence under a moving sky. The player's candidate stays off-camera, standing near the turnstile: in the foreground, only the candidate's paper cup of coffee resting on top of a short concrete bollard, no hand or arm of theirs visible. In the right third, the main character, a production line worker in her late forties, white, stocky and broad-shouldered, with short red-brown hair flattened by her hairnet, which she still holds in one hand, in a white work smock under an open fleece, has just come off the morning shift and looks at the viewer with a tired, direct, unsmiling look, her face above mid-height. Beside her, an anti-poverty activist in his sixties of Malagasy descent, slight and wiry, with short grey hair, round glasses and a quilted vest, holds a small stack of leaflets and looks at the viewer, earnest. Between them, a radio journalist, a heavy-set young man of Portuguese descent with a beard and a beanie, holds out a microphone with a plain foam windscreen towards the viewer. Behind them, a few colleagues pass through the turnstile in white smocks and fleeces, chatting, not looking. The worker, the activist and the journalist look at the viewer. Nothing on the leaflets, the smocks, the building, the turnstile or the cup is readable. Each person's body ends only at the edge of the picture or behind an object or another person: never in the middle of the drawing, no legs or body fading into blank paper or stopping on nothing.

Style: Reportage drawing made on the spot, like a press illustrator or courtroom sketch artist: pencil and ink with loose watercolour washes, lively unfinished lines, white paper showing through.

Palette: navy #13203F, vellum #F5EFE1, gold #A9802A, brick #B5523B, ochre #D9A441, sage #8FA58A, slate #5E7186, sand #DCC8A4, warm grey #8C8279; use 4 to 6 of them, subtle warm paper grain.

Tone: observant and sober, the bright, shifting light of a windy Breton spring day on the grey metal and the green fields.

Constraints: realistic proportions, natural expressions, never cartoonish or caricatured faces, drawn like the rest of the illustration and never photographic; people of varied ages, genders, origins and body types (heavy, stocky, round, tall, short, wiry, not only slim), each with a distinct face and haircut (no two people alike), drawn with respect and never as a joke; each person's age, build and look plausible for their job and the scene (working people of working age), no stereotype tying an origin or a gender to a role, and no person of colour shown alone in a featured service or deferential role; anatomically correct hands with exactly five fingers, few hands visible, the others in pockets, behind objects or out of frame; no car in the foreground; no readable text anywhere (the leaflets, the smocks, the building, the turnstile and the cup stay unreadable, no company name or logo, no signs); no captions or speech bubbles; no logos or political party colours, no association, trade union or radio logo; no recognisable real person, no lookalike of a real politician; no explicit violence; no photographic rendering, no blur or bokeh, no dotted outlines, no heavy texture or hatching filter over a finished picture (the fine grain of the reference is fine), no oil-paint texture, no wide white margin or frame (a light fade into the paper at the edges is fine).

Format: if 16:9 is not available, make 1536 × 1024 and keep the top 80 px and the bottom 80 px free of anything important (faces, hands, the main action): they will be cropped.
```

## Essais écartés

Aucun.

## Retouches

Aucune.

## Relecture

Faite par Claude ; image retenue par le PO le 15/12/2026.

- [x] Aucun texte lisible : rien sur les tracts, les blouses, le bâtiment, le tourniquet ni le gobelet.
- [x] Aucun sosie d'une personne réelle à première vue.
- [x] Le candidat du joueur est hors champ : seul son gobelet sur la borne, en bas à gauche, aucune main.
- [x] Mains, visages et foules sans défaut visible à 343 px de large : la main au micro, les mains aux tracts, la main à la charlotte.
- [x] Aucune couleur ni aucun logo de parti, d'association, de syndicat ni de radio. Des personnes variées par l'âge, le corps, l'origine et la coiffure.
- [x] En 3:2 : sans objet, l'image est en 16:9.
- [ ] Lisible sur la page de l'événement, en clair et en sombre : à voir dans l'app une fois la carte livrée (la carte arrive avec la PR #722 de l'app).

Ce que la relecture a relevé sans le corriger : le militant de l'association porte une blouse blanche sous sa doudoune sans manches, qui le fait passer pour un salarié de l'usine ; le texte de la carte le présente seulement comme militant.
