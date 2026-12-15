# `coinedWord` · Votre mot inventé

**Retenue par le PO le 15/12/2026**, au premier essai, avec `primeTime.webp` comme référence. Elle sert telle quelle en clair et en sombre.

![Votre mot inventé](../../illustrations/buzz/coinedWord.webp)

| Champ | Valeur |
| --- | --- |
| Carte | `coinedWord`, catégorie `buzz` (Buzz), poids 0,2 : une carte de master sans image jusqu'ici |
| Style | Reportage dessiné, trait de `primeTime` |
| Ton | Légèrement ironique, postures un peu appuyées mais jamais les visages, lumière claire de printemps sur la pierre grise et les crêtes vertes |
| Date | 2026-12-15 (prompt écrit le même jour) |
| Outil | ChatGPT Images, modèle GPT 6.3 Astra, effort Light |
| Format rendu | 1672 × 941 (16:9) : export en 1290 × 726 px depuis l'image partagée dans la conversation avec Claude, WebP de qualité 75, 220 Ko, sans recadrage |
| Fichier d'origine | Image de ChatGPT, chez le PO. L'export du dépôt a été fait depuis la copie partagée dans la conversation avec Claude |
| Première édition | La prochaine Release qui suit le merge de la PR #722 de l'app |

## Texte de la carte

> **Votre mot inventé**
>
> En déplacement à l'étranger, devant un monument célèbre, vous concluez votre discours par un mot de votre cru, que le dictionnaire ne connaît pas. Les chroniqueuses et chroniqueurs s'en amusent déjà, et le mot ouvre les revues de presse.

Les réponses : ne plus employer le mot ; en rire en proposant le mot au dictionnaire ; assumer le mot : « Qui va sur la Grande Muraille conquiert la bravitude » ; charger votre porte-parole de dire ce que le mot veut dire.

## Le moment choisi

Un tronçon de la Grande Muraille de Chine, juste après le discours, un matin clair de printemps : le chemin de ronde et ses créneaux, les tours de guet sur les crêtes boisées, quelques touristes au loin. La troisième réponse nomme la Grande Muraille, d'où le lieu (un monument permis par le gabarit). Le candidat est hors champ : au premier plan, seulement les feuillets de son discours sur le parapet, sous une pierre. À droite, une chroniqueuse française, le téléphone à la main, regarde le candidat avec un demi-sourire entendu ; à côté, deux journalistes de la presse qui suit le déplacement se retiennent de rire ; un peu à l'écart, le guide reste poli et perplexe ; à gauche, une conseillère du candidat se frotte le front.

## Prompt complet

Dans une nouvelle conversation, avec [`primeTime.webp`](../../illustrations/media/primeTime.webp) comme seule image de référence :

```
Use the attached image as the style reference and copy its drawing: a realistic reportage drawing made on the spot for a newspaper, with quick, nervous pencil lines, often drawn twice, ink hatching in the shadows, transparent watercolour washes that spill a little over the lines, and the warm paper showing through. Take from the reference its line, its washes and its paper, not the finish of the presenter's face, which is the most finished and almost photographic part of it: every face here stays a drawing. Not the same scene and not the same people: never reuse the face or the hair of the woman in the reference.
Like in the reference, the setting can be full when the story needs it, with the things that say where we are and what is happening, but each one is sketched with a few pencil lines and a light wash, never rendered or finished, and the drawing gets looser and paler towards the edges until it fades into the bare paper.
This must look like a drawing made by hand on paper by a press illustrator, halfway between a quick sketch and a realistic picture: never a photograph, a film poster or a digital painting, and never a cartoon, a comic strip, a caricature or a children's book illustration. Continuous lines, never dotted or dashed outlines; the fine mottled grain of the reference is welcome, as long as the pencil lines and the washes stay clearly visible under it, but never a heavy texture, an oil-paint look or a hatching filter laid over a finished picture; no glossy highlights, no smooth gradients, in the sky and on the walls too. Colour can be rich in places, on a piece of clothing, a light or a flag, but it stays transparent and within the palette below. The fade into the paper at the edges stays narrow, without a wide white margin. No blur and no depth-of-field effect: everything, the foreground included, is drawn sharp, like a sketch made on the spot.
People are drawn from life with realistic anatomy and proportions: each face is drawn with the same visible pencil and ink lines, hatching and transparent washes as the clothes and the room, looser and sketchier than the presenter's face in the reference, with realistic features but never photographic (no photographic skin, no smooth shading, no airbrushed or digital-painting look). Expressions stay natural and restrained, even in laughter or tears: no exaggerated grins, no wide-open mouths full of teeth, no rubbery or cartoonish faces.

Editorial illustration, landscape 16:9 (1536 × 864 px), the scene filling the frame, with only a light fade into the paper at the edges. A section of the Great Wall of China in 2027, on a clear spring morning, just after the French candidate's short speech: the grey stone walkway with its crenellated parapet winding away over green wooded ridges, square watchtowers rising one after another into a hazy blue distance, a few tourists far off. The player's candidate stays off-camera, standing on the walkway: in the foreground, only the candidate's few pages of speech notes resting on the stone parapet under a small stone, no hand or arm of theirs visible. In the right third, the main character, a French political columnist in her forties, white, tall and slender, with a sleek dark bob and sunglasses pushed up on her head, in a trench coat, holds her phone, having just posted something, and looks at the viewer with a restrained, amused, knowing half-smile, her face above mid-height. Beside her, two French journalists of the travelling press: a round young man of Guadeloupean descent with short twists and a camera bag, biting his lip to keep from laughing, and an older man with a grey beard and a notebook, eyebrows raised. A little apart, the local guide, a Chinese man in his fifties, slim, with neat grey hair and a windbreaker, looks politely puzzled. On the left, one of the candidate's advisers, a young woman of Lebanese descent with a ponytail and a lanyard, rubs her forehead. The columnist and the adviser look at the viewer; the others look at each other. Nothing on the notes, the phone, the notebook, the lanyard or the stones is readable. Each person's body ends only at the edge of the picture or behind an object or another person: never in the middle of the drawing, no legs or body fading into blank paper or stopping on nothing.

Style: Reportage drawing made on the spot, like a press illustrator or courtroom sketch artist: pencil and ink with loose watercolour washes, lively unfinished lines, white paper showing through.

Palette: navy #13203F, vellum #F5EFE1, gold #A9802A, brick #B5523B, ochre #D9A441, sage #8FA58A, slate #5E7186, sand #DCC8A4, warm grey #8C8279; use 4 to 6 of them, subtle warm paper grain.

Tone: gently ironic, postures slightly exaggerated but never the faces, the clear spring light on the grey stone and the green ridges.

Constraints: realistic proportions, natural expressions, never cartoonish or caricatured faces, drawn like the rest of the illustration and never photographic; people of varied ages, genders, origins and body types (heavy, stocky, round, tall, short, wiry, not only slim), each with a distinct face and haircut (no two people alike), drawn with respect and never as a joke; each person's age, build and look plausible for their job and the scene (working people of working age), no stereotype tying an origin or a gender to a role, and no person of colour shown alone in a featured service or deferential role; the Chinese guide drawn with respect, never as a caricature; anatomically correct hands with exactly five fingers, few hands visible, the others in pockets, behind objects or out of frame; no readable text anywhere (the notes, the phone, the notebook, the lanyard and the stones stay unreadable, no signs, no Chinese characters); no captions or speech bubbles; no logos or political party colours, no flags; no recognisable real person, no lookalike of a real politician, of a known columnist or journalist, nor of the politician who coined a famous word on the Great Wall in 2007; no explicit violence; no photographic rendering, no blur or bokeh, no dotted outlines, no heavy texture or hatching filter over a finished picture (the fine grain of the reference is fine), no oil-paint texture, no wide white margin or frame (a light fade into the paper at the edges is fine).

Format: if 16:9 is not available, make 1536 × 1024 and keep the top 80 px and the bottom 80 px free of anything important (faces, hands, the main action): they will be cropped.
```

## Décisions prises sur cette image

- **Loin de la scène réelle de 2007** : la carte rappelle un mot inventé sur la Grande Muraille en 2007, sans nommer personne ; le candidat reste hors champ, et le prompt écarte toute ressemblance avec la personnalité qui l'avait prononcé.

## Essais écartés

Aucun.

## Retouches

Aucune.

## Relecture

Faite par Claude ; image retenue par le PO le 15/12/2026.

- [x] Aucun texte lisible : rien sur les feuillets, le téléphone, le carnet, le badge ni les pierres, aucun caractère chinois.
- [x] Aucun sosie d'une personne réelle à première vue ; la chroniqueuse reste à l'œil du PO.
- [x] Le candidat du joueur est hors champ : seuls ses feuillets sous une pierre sur le parapet, aucune main.
- [x] Mains, visages et foules sans défaut visible à 343 px de large : la main au front, la main au téléphone, la main au carnet.
- [x] Aucune couleur ni aucun logo de parti, aucun drapeau ; le guide est dessiné avec respect. Des personnes variées par l'âge, le corps, l'origine et la coiffure.
- [x] En 3:2 : sans objet, l'image est en 16:9.
- [ ] Lisible sur la page de l'événement, en clair et en sombre : à voir dans l'app une fois la carte livrée (la carte arrive avec la PR #722 de l'app).

Ce que la relecture a relevé sans le corriger : le journaliste d'origine guadeloupéenne est devenu une journaliste, ce qui ne change rien à la scène ; un arbre en fleurs en haut à gauche.
