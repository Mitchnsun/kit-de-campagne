# `youngPayRetirement` · Qui paiera ma retraite ?

**Retenue par le PO le 14/12/2026**, au premier essai, avec `primeTime.webp` comme référence. Elle sert telle quelle en clair et en sombre.

![Qui paiera ma retraite ?](../../illustrations/field/youngPayRetirement.webp)

| Champ | Valeur |
| --- | --- |
| Carte | `youngPayRetirement`, catégorie `field` (Rencontre), poids 0,3, campagne officielle : tirée quand le programme adopté tient `retirement60` ou `retirement60Full75` (`conditions.programmeHas`, Mitchnsun/moi-president#693, PO, 14/12/2026) |
| Style | Reportage dessiné, trait de `primeTime` |
| Ton | Observateur et vivant, lumière franche des verrières de l'atelier |
| Date | 2026-12-14 (prompt écrit le même jour) |
| Outil | ChatGPT Images, modèle GPT 6.3 Astra, effort Light |
| Format rendu | 1672 × 941 (16:9) : export en 1290 × 726 px depuis l'image partagée dans la conversation avec Claude, WebP de qualité 75, 256 Ko, sans recadrage |
| Fichier d'origine | Image de ChatGPT, chez le PO. L'export du dépôt a été fait depuis la copie partagée dans la conversation avec Claude |
| Première édition | La prochaine Release qui suit le merge de la PR #722 de l'app |

## Texte de la carte

> **Qui paiera ma retraite ?**
>
> Votre programme ramène l'âge de départ à 60 ans. Dans un centre de formation, une apprentie en mécanique de 25 ans lève la main : « J'ai commencé à cotiser avec mon apprentissage. Ma génération paie déjà la dette. Qui paiera votre retraite à 60 ans, et est-ce qu'il en restera une pour moi ? » La salle applaudit.

Les réponses : détailler le financement par les revenus du capital ; promettre une mise en œuvre étalée sur dix ans ; répondre que la retraite des uns et le salaire des autres sont le même combat ; promettre un plan pour les salaires des moins de 30 ans.

## Le moment choisi

L'atelier de mécanique d'un centre de formation d'apprentis à Amiens, en fin de matinée au printemps : la charpente d'acier, les grandes verrières sur les maisons de brique et, au loin, la flèche de la cathédrale ; des établis à étaux, des servantes rouges, un bloc moteur sur son support, aucune voiture. Le candidat est hors champ, devant la salle : au premier plan, seulement son micro sans fil posé sur un établi à côté d'une clé dynamométrique. À droite, l'apprentie lève la main et regarde le candidat, droite et un peu frondeuse ; autour d'elle, des apprentis et apprenties applaudissent ou écoutent bras croisés, et le formateur, au fond près du tableau, sourit à demi.

## Prompt complet

Dans une nouvelle conversation, avec [`primeTime.webp`](../../illustrations/media/primeTime.webp) comme seule image de référence :

```
Use the attached image as the style reference and copy its drawing: a realistic reportage drawing made on the spot for a newspaper, with quick, nervous pencil lines, often drawn twice, ink hatching in the shadows, transparent watercolour washes that spill a little over the lines, and the warm paper showing through. Take from the reference its line, its washes and its paper, not the finish of the presenter's face, which is the most finished and almost photographic part of it: every face here stays a drawing. Not the same scene and not the same people: never reuse the face or the hair of the woman in the reference.
Like in the reference, the setting can be full when the story needs it, with the things that say where we are and what is happening, but each one is sketched with a few pencil lines and a light wash, never rendered or finished, and the drawing gets looser and paler towards the edges until it fades into the bare paper.
This must look like a drawing made by hand on paper by a press illustrator, halfway between a quick sketch and a realistic picture: never a photograph, a film poster or a digital painting, and never a cartoon, a comic strip, a caricature or a children's book illustration. Continuous lines, never dotted or dashed outlines; the fine mottled grain of the reference is welcome, as long as the pencil lines and the washes stay clearly visible under it, but never a heavy texture, an oil-paint look or a hatching filter laid over a finished picture; no glossy highlights, no smooth gradients, in the sky and on the walls too. Colour can be rich in places, on a piece of clothing, a light or a flag, but it stays transparent and within the palette below. The fade into the paper at the edges stays narrow, without a wide white margin. No blur and no depth-of-field effect: everything, the foreground included, is drawn sharp, like a sketch made on the spot.
People are drawn from life with realistic anatomy and proportions: each face is drawn with the same visible pencil and ink lines, hatching and transparent washes as the clothes and the room, looser and sketchier than the presenter's face in the reference, with realistic features but never photographic (no photographic skin, no smooth shading, no airbrushed or digital-painting look). Expressions stay natural and restrained, even in laughter or tears: no exaggerated grins, no wide-open mouths full of teeth, no rubbery or cartoonish faces.

Editorial illustration, landscape 16:9 (1536 × 864 px), the scene filling the frame, with only a light fade into the paper at the edges. The mechanics workshop of an apprentice training centre in Amiens, France, in 2027, late on a spring morning: a high workshop with steel trusses and tall glazed windows looking out on rows of red-brick terraced houses and, in the distance, the slender spire of Amiens cathedral; workbenches with vices, red rolling tool cabinets, and in the middle of the room an engine block on an engine stand, no car anywhere. About fifteen apprentices in work overalls stand or sit on stools around the benches, turned towards the off-camera candidate. The player's candidate stays off-camera, at the front of the room: in the foreground, only the candidate's wireless microphone lying on the edge of a workbench next to a torque wrench, no hand or arm of theirs visible. In the right third, the main character, an apprentice mechanic of twenty-five of Vietnamese and French descent, short and sturdy, with a dark undercut tied in a small topknot and a smear of grease on her cheekbone, in navy work overalls with the top tied around her waist over a grey T-shirt, stands with one hand raised high, palm open, and looks at the viewer with a direct, steady, slightly defiant look, her face above mid-height. Around her, a few apprentices applaud: a tall, heavy-set young man of Congolese descent with short twists, a wiry young woman with a blond ponytail; others listen with their arms crossed, among them a round-faced young man of Turkish descent with a thin moustache. At the back, by a whiteboard covered only with an engine diagram, the trainer, a man in his late fifties, stocky and bald with a grey goatee and reading glasses on a cord, in a grey work coat, watches the viewer, arms folded, half smiling. Most people look at the viewer, without posing; nobody looks at the reader as if for a group photo. Nothing on the whiteboard, the overalls, the tool cabinets or the microphone is readable. Each person's body ends only at the edge of the picture or behind an object or another person: never in the middle of the drawing, no legs or body fading into blank paper or stopping on nothing.

Style: Reportage drawing made on the spot, like a press illustrator or courtroom sketch artist: pencil and ink with loose watercolour washes, lively unfinished lines, white paper showing through.

Palette: navy #13203F, vellum #F5EFE1, gold #A9802A, brick #B5523B, ochre #D9A441, sage #8FA58A, slate #5E7186, sand #DCC8A4, warm grey #8C8279; use 4 to 6 of them, subtle warm paper grain.

Tone: observant and lively, the bright, even daylight of the workshop windows, the red of the tool cabinets.

Constraints: realistic proportions, natural expressions, never cartoonish or caricatured faces, drawn like the rest of the illustration and never photographic; people of varied ages, genders, origins and body types (heavy, stocky, round, tall, short, wiry, not only slim), each with a distinct face and haircut (no two people alike), drawn with respect and never as a joke; each person's age, build and look plausible for their job and the scene (working people of working age), no stereotype tying an origin or a gender to a role, and no person of colour shown alone in a featured service or deferential role; anatomically correct hands with exactly five fingers, few hands visible, the others in pockets, behind objects or out of frame; no car, no car body, no car interior; no readable text anywhere (the whiteboard, the overalls, the tool cabinets and the microphone stay unreadable, no sign with words on the walls); no captions or speech bubbles; no logos or political party colours, no tool or car brand logo, no trade union logo or colours; no recognisable real person, no lookalike of a real politician; no explicit violence; no photographic rendering, no blur or bokeh, no dotted outlines, no heavy texture or hatching filter over a finished picture (the fine grain of the reference is fine), no oil-paint texture, no wide white margin or frame (a light fade into the paper at the edges is fine).

Format: if 16:9 is not available, make 1536 × 1024 and keep the top 80 px and the bottom 80 px free of anything important (faces, hands, the main action): they will be cropped.
```

## Décisions prises sur cette image

- **Pas de voiture** : l'apprentie est en mécanique, mais GPT dessine mal les voitures (PO, 14/12/2026, [`ruralCarbonTax`](ruralCarbonTax.md)) ; l'atelier montre un bloc moteur sur son support.
- **Le texte de la carte corrigé** (PO, 14/12/2026) : l'apprentie disait « Je cotiserai pendant quarante-trois ans », la durée exigée aujourd'hui pour le taux plein, alors qu'à 25 ans un départ à 60 ans fait 35 ans de cotisation. La citation ne chiffre plus la durée : « J'ai commencé à cotiser avec mon apprentissage », juste pour les deux mesures qui tirent la carte (Mitchnsun/moi-president#722). L'image n'en dépend pas.

## Essais écartés

Aucun.

## Retouches

Aucune.

## Relecture

Faite par Claude ; image retenue par le PO le 14/12/2026.

- [x] Aucun texte lisible : le tableau ne montre qu'un dessin de moteur, rien sur les bleus de travail, les servantes ni le micro.
- [x] Aucun sosie d'une personne réelle à première vue.
- [x] Le candidat du joueur est hors champ : seuls son micro et une clé dynamométrique sur l'établi, en bas à gauche, aucune main.
- [x] Mains, visages et foules sans défaut visible à 343 px de large : la main levée de l'apprentie a ses cinq doigts, les mains qui applaudissent sont justes.
- [x] Aucune couleur ni aucun logo de parti, de marque ni de syndicat. Des personnes variées par l'âge, le corps, l'origine et la coiffure.
- [x] En 3:2 : sans objet, l'image est en 16:9.
- [ ] Lisible sur la page de l'événement, en clair et en sombre : à voir dans l'app une fois la carte livrée (la carte arrive avec la PR #722 de l'app).

Ce que la relecture a relevé sans le corriger : la salle compte une vingtaine d'apprentis plutôt qu'une quinzaine, presque tous tournés vers le candidat ; l'apprentie porte le haut de son bleu noué à la taille, comme demandé, mais pas de bleu sur le T-shirt.
