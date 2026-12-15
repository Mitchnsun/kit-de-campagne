# `farmerLosesCap` · Et la PAC ?

**Retenue par le PO le 15/12/2026**, au premier essai, avec `primeTime.webp` comme référence. Elle sert telle quelle en clair et en sombre.

![Et la PAC ?](../../illustrations/field/farmerLosesCap.webp)

| Champ | Valeur |
| --- | --- |
| Carte | `farmerLosesCap`, catégorie `field` (Rencontre), poids 0,3, campagne officielle : tirée quand le programme adopté tient `euExitReferendum` ou `leaveEU` (`conditions.programmeHas`, Mitchnsun/moi-president#693, PO, 14/12/2026) |
| Style | Reportage dessiné, trait de `primeTime` |
| Ton | Observateur et sobre, lumière claire et froide d'un matin de printemps sur le plateau |
| Date | 2026-12-15 (prompt écrit le 14/12/2026) |
| Outil | ChatGPT Images, modèle GPT 6.3 Astra, effort Light |
| Format rendu | 1672 × 941 (16:9) : export en 1290 × 726 px depuis l'image partagée dans la conversation avec Claude, WebP de qualité 75, 245 Ko, sans recadrage |
| Fichier d'origine | Image de ChatGPT, chez le PO. L'export du dépôt a été fait depuis la copie partagée dans la conversation avec Claude |
| Première édition | La prochaine Release qui suit le merge de la PR #722 de l'app |

## Texte de la carte

> **Et la PAC ?**
>
> Votre programme veut sortir de l'Union. Dans une ferme laitière, une éleveuse vous montre ses comptes : sans les aides de la politique agricole commune, son exploitation ne tient pas. La France en est la première bénéficiaire, autour de 9 milliards d'euros par an. « Qui me les versera, le lendemain ? »

Les réponses : promettre une aide nationale au même niveau ; promettre de négocier un accord agricole avant toute sortie ; répondre que la liberté de décider vaut mieux que les subventions ; rester la journée à la ferme.

## Le moment choisi

La cour d'une ferme laitière du Velay, en Haute-Loire, une région qui n'avait pas encore servi, un matin clair et froid de printemps : bâtiments de pierre volcanique sombre aux toits de lauze, stabulation ouverte où les montbéliardes mangent au cornadis, tank à lait à la porte de la laiterie, et le plateau avec ses sucs à l'horizon. Le candidat est hors champ, dans la cour : au premier plan, seulement le bout de ses bottes en caoutchouc vertes sur le béton mouillé. À gauche, l'éleveuse, le doigt sur une colonne de son classeur de comptes posé sur une botte de paille, regarde le candidat sans détour ; derrière elle, son fils pousse le fourrage sans lever la tête ; à droite, un photographe de l'hebdomadaire agricole prend la scène. La cuisine normande de [`farmDistress`](farmDistress.md) n'est pas reprise.

## Prompt complet

Dans une nouvelle conversation, avec [`primeTime.webp`](../../illustrations/media/primeTime.webp) comme seule image de référence :

```
Use the attached image as the style reference and copy its drawing: a realistic reportage drawing made on the spot for a newspaper, with quick, nervous pencil lines, often drawn twice, ink hatching in the shadows, transparent watercolour washes that spill a little over the lines, and the warm paper showing through. Take from the reference its line, its washes and its paper, not the finish of the presenter's face, which is the most finished and almost photographic part of it: every face here stays a drawing. Not the same scene and not the same people: never reuse the face or the hair of the woman in the reference.
Like in the reference, the setting can be full when the story needs it, with the things that say where we are and what is happening, but each one is sketched with a few pencil lines and a light wash, never rendered or finished, and the drawing gets looser and paler towards the edges until it fades into the bare paper.
This must look like a drawing made by hand on paper by a press illustrator, halfway between a quick sketch and a realistic picture: never a photograph, a film poster or a digital painting, and never a cartoon, a comic strip, a caricature or a children's book illustration. Continuous lines, never dotted or dashed outlines; the fine mottled grain of the reference is welcome, as long as the pencil lines and the washes stay clearly visible under it, but never a heavy texture, an oil-paint look or a hatching filter laid over a finished picture; no glossy highlights, no smooth gradients, in the sky and on the walls too. Colour can be rich in places, on a piece of clothing, a light or a flag, but it stays transparent and within the palette below. The fade into the paper at the edges stays narrow, without a wide white margin. No blur and no depth-of-field effect: everything, the foreground included, is drawn sharp, like a sketch made on the spot.
People are drawn from life with realistic anatomy and proportions: each face is drawn with the same visible pencil and ink lines, hatching and transparent washes as the clothes and the room, looser and sketchier than the presenter's face in the reference, with realistic features but never photographic (no photographic skin, no smooth shading, no airbrushed or digital-painting look). Expressions stay natural and restrained, even in laughter or tears: no exaggerated grins, no wide-open mouths full of teeth, no rubbery or cartoonish faces.

Editorial illustration, landscape 16:9 (1536 × 864 px), the scene filling the frame, with only a light fade into the paper at the edges. The yard of a dairy farm on the Velay plateau, Haute-Loire, France, in 2027, on a clear, cold spring morning: farm buildings of dark volcanic stone with heavy stone-slab roofs, an open-sided cattle shed where a row of red-and-white Montbéliarde cows eat at the feed barrier, a stainless steel milk tank by the dairy room door, and beyond the yard the high green plateau with the rounded cones of old volcanoes on the horizon. The player's candidate stays off-camera, standing in the yard: in the foreground, only the toes of the candidate's green rubber boots on the wet concrete, no hand or arm of theirs visible. In the left third, the main character, a dairy farmer in her mid-fifties, white, tall and broad-shouldered, with a weathered face, strong jaw and short iron-grey hair under no hat, in a faded blue work jacket and rubber boots, stands beside a square straw bale on which lies an open ring binder of accounts; one finger rests on a column of figures, and she looks at the viewer with a level, unsentimental, questioning look, her face above mid-height. In the cattle shed behind her, her son, a lanky teenager with curly black hair and freckles, in overalls, pushes hay towards the cows with a fork and does not look up. In the right third, a little apart, a photographer from the local farming weekly, a short, round man in his forties of Algerian descent, with a shaved head, glasses and a quilted jacket, takes the scene with a reflex camera. Only the farmer looks at the viewer. Nothing in the binder, on the milk tank, the jackets, the camera or the buildings is readable; the cows have plain ear tags with no numbers. Each person's body ends only at the edge of the picture or behind an object or another person: never in the middle of the drawing, no legs or body fading into blank paper or stopping on nothing.

Style: Reportage drawing made on the spot, like a press illustrator or courtroom sketch artist: pencil and ink with loose watercolour washes, lively unfinished lines, white paper showing through.

Palette: navy #13203F, vellum #F5EFE1, gold #A9802A, brick #B5523B, ochre #D9A441, sage #8FA58A, slate #5E7186, sand #DCC8A4, warm grey #8C8279; use 4 to 6 of them, subtle warm paper grain.

Tone: observant and sober, the clear cold light of a spring morning on the plateau, the dark stone and the green of the grass.

Constraints: realistic proportions, natural expressions, never cartoonish or caricatured faces, drawn like the rest of the illustration and never photographic; people of varied ages, genders, origins and body types (heavy, stocky, round, tall, short, wiry, not only slim), each with a distinct face and haircut (no two people alike), drawn with respect and never as a joke; each person's age, build and look plausible for their job and the scene (working people of working age), no stereotype tying an origin or a gender to a role, and no person of colour shown alone in a featured service or deferential role; anatomically correct hands with exactly five fingers, few hands visible, the others in pockets, behind objects or out of frame; animals with correct anatomy; no car and no tractor in the foreground; no readable text anywhere (the binder, the milk tank, the ear tags, the jackets, the camera and the buildings stay unreadable); no captions or speech bubbles; no logos or political party colours, no European flag, no farming union logo or colours, no dairy brand; no recognisable real person, no lookalike of a real politician; no explicit violence; no photographic rendering, no blur or bokeh, no dotted outlines, no heavy texture or hatching filter over a finished picture (the fine grain of the reference is fine), no oil-paint texture, no wide white margin or frame (a light fade into the paper at the edges is fine).

Format: if 16:9 is not available, make 1536 × 1024 and keep the top 80 px and the bottom 80 px free of anything important (faces, hands, the main action): they will be cropped.
```

## Décisions prises sur cette image

- **Une réponse corrigée** (PO, 15/12/2026) : la réussite de « la liberté de décider » disait « et la salle se lève », sans salle dans une ferme ; elle dit « et la vidéo fait le tour de vos soutiens » (Mitchnsun/moi-president#722). L'image n'en dépend pas.
- **Les bottes du candidat** au premier plan : un objet à lui, sans main ni peau visible, comme le demande le [gabarit](../gabarit.md).

## Essais écartés

Aucun.

## Retouches

Aucune.

## Relecture

Faite par Claude ; image retenue par le PO le 15/12/2026.

- [x] Aucun texte lisible : le classeur n'a que des gribouillis, les boucles d'oreilles des vaches sont sans numéro, rien sur le tank, les vestes, l'appareil ni les bâtiments.
- [x] Aucun sosie d'une personne réelle à première vue.
- [x] Le candidat du joueur est hors champ : seul le bout de ses bottes, en bas au centre, aucune main.
- [x] Mains, visages et foules sans défaut visible à 343 px de large : le doigt de l'éleveuse sur le classeur, les mains du fils sur la fourche, celles du photographe sur l'appareil ; les vaches sont justes.
- [x] Aucune couleur ni aucun logo de parti, de syndicat agricole ni de laiterie, aucun drapeau européen. Des personnes variées par l'âge, le corps, l'origine et la coiffure.
- [x] En 3:2 : sans objet, l'image est en 16:9.
- [ ] Lisible sur la page de l'événement, en clair et en sombre : à voir dans l'app une fois la carte livrée (la carte arrive avec la PR #722 de l'app).

Ce que la relecture a relevé sans le corriger : un peu de neige sur les sucs, qui va avec le printemps du plateau ; la cour est très mouillée, et le photographe se tient plus près que « un peu à l'écart ».
