# `replacementClaim` · Le « grand remplacement » d'un élu

**Retenue par le PO le 15/12/2026**, au deuxième essai, après un message de correction, avec `primeTime.webp` comme référence. Elle sert telle quelle en clair et en sombre.

![Le « grand remplacement » d'un élu](../../illustrations/polemic/replacementClaim.webp)

| Champ | Valeur |
| --- | --- |
| Carte | `replacementClaim`, catégorie `polemic` (Polémique), poids 0,4, sans étape : tirée pour un joueur de l'extrême droite seulement, un angle mort de sa famille (`conditions.families`, Mitchnsun/moi-president#693, PO, 14/12/2026) |
| Style | Reportage dessiné, trait de `primeTime` |
| Ton | Tendu, bandes de lumière dure des persiennes, lueur froide de la télévision dans la pièce chaude |
| Date | 2026-12-15 (prompt écrit le même jour) |
| Outil | ChatGPT Images, modèle GPT 6.3 Astra, effort Light |
| Format rendu | 1672 × 941 (16:9) : export en 1290 × 726 px depuis l'image partagée dans la conversation avec Claude, WebP de qualité 75, 146 Ko, sans recadrage |
| Fichier d'origine | Image de ChatGPT, chez le PO. L'export du dépôt a été fait depuis la copie partagée dans la conversation avec Claude |
| Première édition | La prochaine Release qui suit le merge de la PR #722 de l'app |

## Texte de la carte

> **Le « grand remplacement » d'un élu**
>
> Un conseiller régional de votre parti, déjà investi pour les législatives, parle de « grand remplacement » en réunion publique. Le soir même, un démographe lui répond sur un plateau avec les chiffres de l'Insee : les personnes immigrées font 11,6 % de la population en 2025 selon une estimation provisoire, contre 5 % en 1946, et rien dans les données ne montre une population « remplacée ». Vos adversaires parlent d'une théorie complotiste et raciste. On attend votre réponse.

Les réponses : retirer son investiture à l'élu ; dire que ce ne sont pas vos mots, sans le sanctionner ; reprendre les chiffres de l'Insee à votre compte ; reprendre la formule à votre compte.

## Le moment choisi

La salle de réunion de la fédération du parti à Perpignan, le lendemain matin : murs blancs, persiennes, un palmier et des murs roses dans la cour, aucune affiche ni couleur de parti ; au mur, la télévision repasse l'extrait du démographe et sa courbe. Le candidat est hors champ : au premier plan, seulement son porte-documents de cuir fermé sur la table. À droite, le conseiller régional, bras croisés, regarde le candidat, sûr de lui ; près de la fenêtre, la secrétaire de la fédération serre un dossier contre elle, mal à l'aise, en attendant la décision.

## Prompt complet

Dans une nouvelle conversation, avec [`primeTime.webp`](../../illustrations/media/primeTime.webp) comme seule image de référence :

```
Use the attached image as the style reference and copy its drawing: a realistic reportage drawing made on the spot for a newspaper, with quick, nervous pencil lines, often drawn twice, ink hatching in the shadows, transparent watercolour washes that spill a little over the lines, and the warm paper showing through. Take from the reference its line, its washes and its paper, not the finish of the presenter's face, which is the most finished and almost photographic part of it: every face here stays a drawing. Not the same scene and not the same people: never reuse the face or the hair of the woman in the reference.
Like in the reference, the setting can be full when the story needs it, with the things that say where we are and what is happening, but each one is sketched with a few pencil lines and a light wash, never rendered or finished, and the drawing gets looser and paler towards the edges until it fades into the bare paper.
This must look like a drawing made by hand on paper by a press illustrator, halfway between a quick sketch and a realistic picture: never a photograph, a film poster or a digital painting, and never a cartoon, a comic strip, a caricature or a children's book illustration. Continuous lines, never dotted or dashed outlines; the fine mottled grain of the reference is welcome, as long as the pencil lines and the washes stay clearly visible under it, but never a heavy texture, an oil-paint look or a hatching filter laid over a finished picture; no glossy highlights, no smooth gradients, in the sky and on the walls too. Colour can be rich in places, on a piece of clothing, a light or a flag, but it stays transparent and within the palette below. The fade into the paper at the edges stays narrow, without a wide white margin. No blur and no depth-of-field effect: everything, the foreground included, is drawn sharp, like a sketch made on the spot.
People are drawn from life with realistic anatomy and proportions: each face is drawn with the same visible pencil and ink lines, hatching and transparent washes as the clothes and the room, looser and sketchier than the presenter's face in the reference, with realistic features but never photographic (no photographic skin, no smooth shading, no airbrushed or digital-painting look). Expressions stay natural and restrained, even in laughter or tears: no exaggerated grins, no wide-open mouths full of teeth, no rubbery or cartoonish faces.

Editorial illustration, landscape 16:9 (1536 × 864 px), the scene filling the frame, with only a light fade into the paper at the edges. The meeting room of a party's local office in Perpignan, in the south of France, in 2027, the morning after: plain white walls, half-closed wooden shutters letting in stripes of bright Mediterranean light, a long table with a few chairs and bottles of water, and through the window a courtyard with a palm tree and pink-washed walls; on the wall, a flat television replays a news extract of a demographer beside a simple line chart, with nothing readable. The room has no posters, no flags and no party colours. The player's candidate stays off-camera, standing at the end of the table: in the foreground, only the candidate's closed leather document folder lying on the table, no hand or arm of theirs visible. In the right third, the main character, the regional councillor, a white man in his mid-fifties, broad and heavy, with slicked-back dark hair greying at the temples, a fleshy face and a confident half-smile, in a navy blazer over an open-collared white shirt, sits back in his chair with his arms crossed and looks at the viewer, self-assured, unrepentant, his face above mid-height. Standing near the window, the local party secretary, a woman in her forties, short and stocky, with a dark bob and red-framed glasses, in a grey cardigan, holds a closed folder against her chest and looks at the viewer, ill at ease, waiting for the decision. Only the councillor and the secretary look at the viewer. Nothing on the television, the folder, the bottles or the walls is readable. Each person's body ends only at the edge of the picture or behind an object or another person: never in the middle of the drawing, no legs or body fading into blank paper or stopping on nothing.

Style: Reportage drawing made on the spot, like a press illustrator or courtroom sketch artist: pencil and ink with loose watercolour washes, lively unfinished lines, white paper showing through.

Palette: navy #13203F, vellum #F5EFE1, gold #A9802A, brick #B5523B, ochre #D9A441, sage #8FA58A, slate #5E7186, sand #DCC8A4, warm grey #8C8279; use 4 to 6 of them, subtle warm paper grain.

Tone: tense, hard stripes of light and shadow from the shutters, the cold glow of the television in the warm room.

Constraints: realistic proportions, natural expressions, never cartoonish or caricatured faces, drawn like the rest of the illustration and never photographic; people of varied ages, genders, origins and body types (heavy, stocky, round, tall, short, wiry, not only slim), each with a distinct face and haircut (no two people alike), drawn with respect and never as a joke; each person's age, build and look plausible for their job and the scene (working people of working age), no stereotype tying an origin or a gender to a role, and no person of colour shown alone in a featured service or deferential role; anatomically correct hands with exactly five fingers, few hands visible, the others in pockets, behind objects or out of frame; no readable text anywhere (the television, the chart, the folder, the bottles and the walls stay unreadable, no slogans, no banners); no captions or speech bubbles; no logos or political party colours, no flame, no flags, no symbols of any movement; no recognisable real person, no lookalike of a real politician or demographer; no explicit violence; no photographic rendering, no blur or bokeh, no dotted outlines, no heavy texture or hatching filter over a finished picture (the fine grain of the reference is fine), no oil-paint texture, no wide white margin or frame (a light fade into the paper at the edges is fine).

Format: if 16:9 is not available, make 1536 × 1024 and keep the top 80 px and the bottom 80 px free of anything important (faces, hands, the main action): they will be cropped.
```

### Message de correction

Envoyé dans la même conversation, après le premier essai, il a donné l'image retenue :

```
Keep the same scene, the same people, the same places, the same poses and the same rendering, and change only the television: the chart beside the demographer shows a single line rising very slowly and gently from left to right, almost flat, with no second line, no crossing lines and no line going down; the demographer is seen from the back or in a distant three-quarter view, short and round, with thick dark hair, so that he looks like no real person. Everything else stays the same: nothing readable, exactly five fingers on every visible hand.
```

## Décisions prises sur cette image

- **La courbe et le démographe** (PO, 15/12/2026) : au premier essai, la courbe de la télévision montrait une ligne qui monte et une ligne qui descend en se croisant, ce qui se lisait comme la thèse que le démographe réfute ; et le démographe, de profil, cheveux blancs et lunettes, pouvait évoquer un démographe connu. La correction ne garde qu'une ligne qui monte doucement, comme la part des personnes immigrées de 1946 à 2025, et montre le démographe de dos.

## Essais écartés

- 15/12/2026, premier essai : la courbe aux deux lignes croisées et le démographe de profil (plus haut).

## Retouches

Aucune.

## Relecture

Faite par Claude sur le deuxième essai ; image retenue par le PO le 15/12/2026.

- [x] La courbe de la télévision : une seule ligne qui monte doucement, sans chiffre.
- [x] Aucun texte lisible : rien sur la télévision, le porte-documents, les bouteilles ni les murs.
- [x] Aucun sosie d'une personne réelle : le démographe est vu de dos.
- [x] Le candidat du joueur est hors champ : seul son porte-documents sur la table, aucune main.
- [x] Mains, visages et foules sans défaut visible à 343 px de large : les bras croisés du conseiller, les mains de la secrétaire sur son dossier.
- [x] Aucune couleur ni aucun logo de parti, aucun drapeau ni symbole. Des personnes variées par l'âge, le corps et la coiffure.
- [x] En 3:2 : sans objet, l'image est en 16:9.
- [ ] Lisible sur la page de l'événement, en clair et en sombre : à voir dans l'app une fois la carte livrée (la carte arrive avec la PR #722 de l'app).

Ce que la relecture a relevé sans le corriger : la secrétaire est debout entre la fenêtre et la table, comme demandé ; la cour est vue en partie seulement.
