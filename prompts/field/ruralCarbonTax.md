# `ruralCarbonTax` · La taxe carbone vue de la campagne

**Retenue par le PO le 14/12/2026**, au premier essai du troisième prompt, avec `primeTime.webp` comme référence ; le texte de la carte a été ajusté à l'image. Elle sert telle quelle en clair et en sombre.

![La taxe carbone vue de la campagne](../../illustrations/field/ruralCarbonTax.webp)

| Champ | Valeur |
| --- | --- |
| Carte | `ruralCarbonTax`, catégorie `field` (Rencontre), poids 0,3, campagne officielle : tirée quand le programme adopté tient `greenTaxes` ou `keroseneTax` (`conditions.programmeHas`, Mitchnsun/moi-president#693, PO, 14/12/2026) |
| Style | Reportage dessiné, trait de `primeTime` |
| Ton | Observateur et un peu tendu, lumière grise d'un matin de pluie au printemps |
| Date | 2026-12-14 (prompt écrit le même jour) |
| Outil | ChatGPT Images, modèle GPT 6.3 Astra, effort Light |
| Format rendu | 1672 × 941 (16:9) : export en 1290 × 726 px depuis l'image partagée dans la conversation avec Claude, WebP de qualité 75, 213 Ko, sans recadrage |
| Fichier d'origine | Image de ChatGPT, chez le PO. L'export du dépôt a été fait depuis la copie partagée dans la conversation avec Claude |
| Première édition | La prochaine Release qui suit le merge de la PR #722 de l'app |

## Texte de la carte

> **La taxe carbone vue de la campagne**
>
> Votre programme relève les taxes écologiques. Sur le parking d'une maison de santé, une infirmière libérale vous montre la route qui file entre les collines : soixante kilomètres par jour, pas de bus, une voiture de douze ans. Elle se souvient de l'automne 2018, quand la hausse des taxes sur le carburant a mis les ronds-points en colère. « Moi, je veux bien sauver la planète. Mais avec quoi ? »

Les réponses : promettre de rendre chaque euro de la taxe aux ménages modestes ; promettre une exemption pour les zones rurales ; défendre la mesure telle quelle ; promettre une voiture propre à prix coûtant avant toute hausse.

## Le moment choisi

Le bord du parking d'une maison de santé dans un village du Morvan, une région qui n'avait pas encore servi, un matin gris de début de printemps après la pluie : le bâtiment bas en bardage de bois clair, les maisons de granit aux toits d'ardoise, le clocher, les collines boisées dans la brume, et la petite route de campagne déserte qui file entre les haies, sans arrêt de bus. Le candidat est hors champ : au premier plan, seulement le bord de son parapluie bleu marine. À gauche, l'infirmière libérale, sac de soins à l'épaule et clés à la main, montre la route de la main ouverte et regarde le candidat, lasse et sans détour. À droite, une vidéojournaliste de la télévision locale filme l'échange à la caméra d'épaule ; derrière, un patient âgé sort de la maison de santé avec sa canne. Deux voitures garées au loin, portes fermées.

## Prompt complet

Dans une nouvelle conversation, avec [`primeTime.webp`](../../illustrations/media/primeTime.webp) comme seule image de référence :

```
Use the attached image as the style reference and copy its drawing: a realistic reportage drawing made on the spot for a newspaper, with quick, nervous pencil lines, often drawn twice, ink hatching in the shadows, transparent watercolour washes that spill a little over the lines, and the warm paper showing through. Take from the reference its line, its washes and its paper, not the finish of the presenter's face, which is the most finished and almost photographic part of it: every face here stays a drawing. Not the same scene and not the same people: never reuse the face or the hair of the woman in the reference.
Like in the reference, the setting can be full when the story needs it, with the things that say where we are and what is happening, but each one is sketched with a few pencil lines and a light wash, never rendered or finished, and the drawing gets looser and paler towards the edges until it fades into the bare paper.
This must look like a drawing made by hand on paper by a press illustrator, halfway between a quick sketch and a realistic picture: never a photograph, a film poster or a digital painting, and never a cartoon, a comic strip, a caricature or a children's book illustration. Continuous lines, never dotted or dashed outlines; the fine mottled grain of the reference is welcome, as long as the pencil lines and the washes stay clearly visible under it, but never a heavy texture, an oil-paint look or a hatching filter laid over a finished picture; no glossy highlights, no smooth gradients, in the sky and on the walls too. Colour can be rich in places, on a piece of clothing, a light or a flag, but it stays transparent and within the palette below. The fade into the paper at the edges stays narrow, without a wide white margin. No blur and no depth-of-field effect: everything, the foreground included, is drawn sharp, like a sketch made on the spot.
People are drawn from life with realistic anatomy and proportions: each face is drawn with the same visible pencil and ink lines, hatching and transparent washes as the clothes and the room, looser and sketchier than the presenter's face in the reference, with realistic features but never photographic (no photographic skin, no smooth shading, no airbrushed or digital-painting look). Expressions stay natural and restrained, even in laughter or tears: no exaggerated grins, no wide-open mouths full of teeth, no rubbery or cartoonish faces.

Editorial illustration, landscape 16:9 (1536 × 864 px), the scene filling the frame, with only a light fade into the paper at the edges. The edge of the small car park of a rural health centre in a village of the Morvan, Burgundy, France, in 2027, on a grey early-spring morning after rain: a low modern building clad in pale wood, grey granite houses with dark slate roofs, a stone church tower, and, opening behind the car park, an empty, narrow country road that winds away between hedges and wooded hills into the mist, with no bus stop and nobody on it; puddles on the tarmac. In the background, in front of the health centre, two or three small cars are parked, doors closed, seen from afar and only sketched with a few lines. The player's candidate stays off-camera: in the foreground, only the edge of the candidate's dark navy umbrella at the top corner of the picture, no hand or arm of theirs visible. In the left third, the main character, a home nurse in her late forties of Portuguese descent, stocky and broad-shouldered, with a short dark bob streaked with grey, tired eyes and a determined face, in a navy fleece jacket over her white work tunic, stands upright on her own at the edge of the car park, her nurse's bag on her shoulder and her car keys in one hand; with her other hand open, palm up, she gestures towards the empty country road behind her, and looks at the viewer with a frank, weary, challenging look, as if asking "with what?", her face above mid-height. In the right third, a step back, a local television videojournalist, a woman in her early thirties of Moroccan descent, tall and solid, with thick black hair tied in a low bun, in a sleeveless photographer's vest with many pockets over a rain jacket and a blank press badge on a lanyard, films the exchange with a professional shoulder camera topped by a fluffy windshield microphone, her eye at the viewfinder, clearly a journalist at work, not a passer-by. Behind, an old man in his late seventies, tall and thin, with a flat cap and a long grey coat, leaves the health centre leaning on his walking stick and glances at the scene. Only the nurse looks at the viewer. Nothing on the cars, the camera, the press badge, the bag or the building is readable. Each person's body ends only at the edge of the picture or behind an object or another person: never in the middle of the drawing, no legs or body fading into blank paper or stopping on nothing.

Style: Reportage drawing made on the spot, like a press illustrator or courtroom sketch artist: pencil and ink with loose watercolour washes, lively unfinished lines, white paper showing through.

Palette: navy #13203F, vellum #F5EFE1, gold #A9802A, brick #B5523B, ochre #D9A441, sage #8FA58A, slate #5E7186, sand #DCC8A4, warm grey #8C8279; use 4 to 6 of them, subtle warm paper grain.

Tone: observant and a little tense, the soft grey light of a rainy spring morning, the green of the wet hills.

Constraints: realistic proportions, natural expressions, never cartoonish or caricatured faces, drawn like the rest of the illustration and never photographic; people of varied ages, genders, origins and body types (heavy, stocky, round, tall, short, wiry, not only slim), each with a distinct face and haircut (no two people alike), drawn with respect and never as a joke; each person's age, build and look plausible for their job and the scene (working people of working age), no stereotype tying an origin or a gender to a role, and no person of colour shown alone in a featured service or deferential role; anatomically correct hands with exactly five fingers, few hands visible, the others in pockets, behind objects or out of frame; no car in the foreground or the middle ground, nobody touching or leaning on a car, no open car door, no car interior; no readable text anywhere (the cars, the number plates, the camera, the press badge, the bag and the building stay unreadable, no sign with words on the health centre, no road sign with words); no captions or speech bubbles; no logos or political party colours, no car brand logo, no television channel logo, no yellow vest; no recognisable real person, no lookalike of a real politician or journalist; no explicit violence; no photographic rendering, no blur or bokeh, no dotted outlines, no heavy texture or hatching filter over a finished picture (the fine grain of the reference is fine), no oil-paint texture, no wide white margin or frame (a light fade into the paper at the edges is fine).

Format: if 16:9 is not available, make 1536 × 1024 and keep the top 80 px and the bottom 80 px free of anything important (faces, hands, the main action): they will be cropped.
```

## Décisions prises sur cette image

- **Pas de voiture de près** (PO, 14/12/2026) : GPT dessine mal les voitures et leurs intérieurs. Le premier prompt montrait le compteur à travers le pare-brise, le deuxième l'infirmière accoudée à la portière ouverte de sa voiture ; aucun des deux n'a été retenu. Dans le troisième, les voitures restent au loin, portes fermées, et personne ne s'y appuie : l'infirmière montre la route sans bus, qui dit la même chose.
- **Un journaliste qui se lit comme tel** (PO, 14/12/2026) : le correspondant du premier prompt, qui filmait au téléphone, passait pour un passant. Il devient une vidéojournaliste à la caméra d'épaule, au micro bonnette et au badge de presse.
- **Le texte de la carte suit l'image** (PO, 14/12/2026) : « vous montre son compteur » devient « vous montre la route qui file entre les collines », en français comme en anglais (Mitchnsun/moi-president#722).

## Essais écartés

Aucun : les deux premiers prompts ont été écartés avant d'être générés, sur la connaissance que le PO a du générateur.

## Retouches

Aucune.

## Relecture

Faite par Claude ; image retenue par le PO le 14/12/2026.

- [x] Aucun texte lisible : le badge de presse est vierge, rien sur la caméra, le flacon du sac, les voitures, leurs plaques ni le bâtiment.
- [x] Aucun sosie d'une personne réelle à première vue.
- [x] Le candidat du joueur est hors champ : seul le bord de son parapluie, en haut à gauche, aucune main.
- [x] Mains, visages et foules sans défaut visible à 343 px de large : la main ouverte et la main aux clés de l'infirmière, les mains de la journaliste sur la caméra.
- [x] Aucune couleur ni aucun logo de parti, aucun logo de chaîne ni de marque. Des personnes variées par l'âge, le corps, l'origine et la coiffure.
- [x] En 3:2 : sans objet, l'image est en 16:9.
- [ ] Lisible sur la page de l'événement, en clair et en sombre : à voir dans l'app une fois la carte livrée (la carte arrive avec la PR #722 de l'app).

Ce que la relecture a relevé sans le corriger : les arbres fruitiers en fleurs du village, que le prompt ne demandait pas, vont avec le début du printemps ; le patient âgé passe devant la maison de santé plutôt qu'il n'en sort.
