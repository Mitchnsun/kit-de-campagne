# `headquartersSearch` · La perquisition à l'aube

**Retenue par le PO le 15/12/2026**, au premier essai, avec `primeTime.webp` comme référence. Elle sert telle quelle en clair et en sombre.

![La perquisition à l'aube](../../illustrations/affair/headquartersSearch.webp)

| Champ | Valeur |
| --- | --- |
| Carte | `headquartersSearch`, catégorie `affair` (Affaire), poids 0,1 (0,4 pour une candidature exposée), `integrityRisk` : une carte de master sans image jusqu'ici |
| Style | Reportage dessiné, trait de `primeTime` |
| Ton | Tendu, bleu froid de l'aube qui rosit sur la pierre, jaune des derniers réverbères |
| Date | 2026-12-15 (prompt écrit le même jour) |
| Outil | ChatGPT Images, modèle GPT 6.3 Astra, effort Light |
| Format rendu | 1672 × 941 (16:9) : export en 1290 × 726 px depuis l'image partagée dans la conversation avec Claude, WebP de qualité 75, 211 Ko, sans recadrage |
| Fichier d'origine | Image de ChatGPT, chez le PO. L'export du dépôt a été fait depuis la copie partagée dans la conversation avec Claude |
| Première édition | La prochaine Release qui suit le merge de la PR #722 de l'app |

## Texte de la carte

> **La perquisition à l'aube**
>
> À l'aube, des enquêteurs se présentent à votre siège de campagne avec un mandat du juge, dans le cadre d'une enquête préliminaire sur le financement de votre campagne. Les caméras sont déjà sur le trottoir.

Les réponses : ouvrir les portes et laisser faire ; faire contester le mandat par vos avocats ; faire une déclaration brève et calme sur le perron ; « La République, c'est moi ! ».

## Le moment choisi

L'entrée du siège de campagne, dans une rue du 10e arrondissement de Paris, à l'aube : immeubles de pierre et balcons de fer forgé, réverbères encore allumés, ciel qui passe du bleu au rose, et sur le trottoir les caméras et les photographes déjà là. Le candidat est hors champ, tout juste arrivé : au premier plan, seulement son trousseau de clés encore dans la serrure de la porte cochère. À droite, l'enquêtrice qui dirige la perquisition, le mandat plié à la main, regarde le candidat, calme et ferme ; derrière elle, deux enquêteurs en civil avec des cartons d'archives vides et une sacoche ; à gauche, une jeune salariée de la campagne, arrivée en courant, un café à la main, regarde le candidat, inquiète.

## Prompt complet

Dans une nouvelle conversation, avec [`primeTime.webp`](../../illustrations/media/primeTime.webp) comme seule image de référence :

```
Use the attached image as the style reference and copy its drawing: a realistic reportage drawing made on the spot for a newspaper, with quick, nervous pencil lines, often drawn twice, ink hatching in the shadows, transparent watercolour washes that spill a little over the lines, and the warm paper showing through. Take from the reference its line, its washes and its paper, not the finish of the presenter's face, which is the most finished and almost photographic part of it: every face here stays a drawing. Not the same scene and not the same people: never reuse the face or the hair of the woman in the reference.
Like in the reference, the setting can be full when the story needs it, with the things that say where we are and what is happening, but each one is sketched with a few pencil lines and a light wash, never rendered or finished, and the drawing gets looser and paler towards the edges until it fades into the bare paper.
This must look like a drawing made by hand on paper by a press illustrator, halfway between a quick sketch and a realistic picture: never a photograph, a film poster or a digital painting, and never a cartoon, a comic strip, a caricature or a children's book illustration. Continuous lines, never dotted or dashed outlines; the fine mottled grain of the reference is welcome, as long as the pencil lines and the washes stay clearly visible under it, but never a heavy texture, an oil-paint look or a hatching filter laid over a finished picture; no glossy highlights, no smooth gradients, in the sky and on the walls too. Colour can be rich in places, on a piece of clothing, a light or a flag, but it stays transparent and within the palette below. The fade into the paper at the edges stays narrow, without a wide white margin. No blur and no depth-of-field effect: everything, the foreground included, is drawn sharp, like a sketch made on the spot.
People are drawn from life with realistic anatomy and proportions: each face is drawn with the same visible pencil and ink lines, hatching and transparent washes as the clothes and the room, looser and sketchier than the presenter's face in the reference, with realistic features but never photographic (no photographic skin, no smooth shading, no airbrushed or digital-painting look). Expressions stay natural and restrained, even in laughter or tears: no exaggerated grins, no wide-open mouths full of teeth, no rubbery or cartoonish faces.

Editorial illustration, landscape 16:9 (1536 × 864 px), the scene filling the frame, with only a light fade into the paper at the edges. The entrance of the campaign headquarters in a street of the 10th arrondissement of Paris, in 2027, at dawn: pale stone buildings with wrought-iron balconies, a tall green carriage door half open, street lamps still lit, the sky turning from deep blue to pale pink, and on the opposite pavement a cluster of journalists with television cameras on their shoulders, microphones and photographers already waiting. The player's candidate stays off-camera, just arrived at the door: in the foreground, only the candidate's bunch of keys still hanging in the lock of the carriage door, no hand or arm of theirs visible. In the right third, the main character, the investigator leading the search, a white woman in her late forties, tall and solid, with short dark hair streaked with grey and a calm, professional face, in a plain dark parka over civilian clothes, holds a folded warrant in one hand and looks at the viewer with a level, courteous, firm look, her face above mid-height. Behind her, two plain-clothes investigators: a stocky man in his forties of Vietnamese descent, with a shaved head and a puffer jacket, carrying a stack of empty cardboard archive boxes; and a tall young man of Algerian descent, with a short beard and a rain jacket, carrying a laptop case. On the left, a young campaign staffer of Malagasy descent, small, with tousled hair, a coat thrown over a hoodie and a takeaway coffee in her hand, has just arrived running and looks at the viewer, alarmed. The investigator and the staffer look at the viewer; the investigators carry their boxes; the journalists across the street aim their cameras at the door. Nothing on the warrant, the boxes, the cameras, the coffee cup, the door or the walls is readable. Each person's body ends only at the edge of the picture or behind an object or another person: never in the middle of the drawing, no legs or body fading into blank paper or stopping on nothing.

Style: Reportage drawing made on the spot, like a press illustrator or courtroom sketch artist: pencil and ink with loose watercolour washes, lively unfinished lines, white paper showing through.

Palette: navy #13203F, vellum #F5EFE1, gold #A9802A, brick #B5523B, ochre #D9A441, sage #8FA58A, slate #5E7186, sand #DCC8A4, warm grey #8C8279; use 4 to 6 of them, subtle warm paper grain.

Tone: tense, the cold blue of dawn turning pink over the stone, the yellow of the last street lamps.

Constraints: realistic proportions, natural expressions, never cartoonish or caricatured faces, drawn like the rest of the illustration and never photographic; people of varied ages, genders, origins and body types (heavy, stocky, round, tall, short, wiry, not only slim), each with a distinct face and haircut (no two people alike), drawn with respect and never as a joke; each person's age, build and look plausible for their job and the scene (working people of working age), no stereotype tying an origin or a gender to a role, and no person of colour shown alone in a featured service or deferential role; anatomically correct hands with exactly five fingers, few hands visible, the others in pockets, behind objects or out of frame; no police uniforms, no armbands or vests with words, no handcuffs, no visible weapons; no readable text anywhere (the warrant, the boxes, the cameras, the cup, the door and the walls stay unreadable, no plaque on the door, no street sign); no captions or speech bubbles; no logos or political party colours, no television channel logo, no police emblem; no recognisable real person, no lookalike of a real politician, magistrate or journalist; no recognisable real party headquarters; no explicit violence; no photographic rendering, no blur or bokeh, no dotted outlines, no heavy texture or hatching filter over a finished picture (the fine grain of the reference is fine), no oil-paint texture, no wide white margin or frame (a light fade into the paper at the edges is fine).

Format: if 16:9 is not available, make 1536 × 1024 and keep the top 80 px and the bottom 80 px free of anything important (faces, hands, the main action): they will be cropped.
```

## Décisions prises sur cette image

- **Des enquêteurs en civil** : ni uniforme, ni brassard à inscription, ni arme, ni menottes ; le mandat et les cartons vides disent la perquisition.

## Essais écartés

Aucun.

## Retouches

Aucune.

## Relecture

Faite par Claude ; image retenue par le PO le 15/12/2026.

- [x] Aucun texte lisible : rien sur le mandat, les cartons, les caméras, le gobelet, la porte ni les murs.
- [x] Aucun sosie d'une personne réelle à première vue.
- [x] Le candidat du joueur est hors champ : seul son trousseau dans la serrure, à gauche, aucune main.
- [x] Mains, visages et foules sans défaut visible à 343 px de large : les mains sous les cartons, à la sacoche, au mandat, au gobelet.
- [x] Aucune couleur ni aucun logo de parti, de chaîne ni de police. Des personnes variées par l'âge, le corps, l'origine et la coiffure.
- [x] En 3:2 : sans objet, l'image est en 16:9.
- [ ] Lisible sur la page de l'événement, en clair et en sombre : à voir dans l'app une fois la carte livrée (la carte arrive avec la PR #722 de l'app).

Ce que la relecture a relevé sans le corriger : les journalistes sont sur le même trottoir, juste derrière les enquêteurs, plutôt qu'en face.
