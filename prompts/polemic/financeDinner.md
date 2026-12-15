# `financeDinner` · Le dîner des banquiers

**Retenue par le PO le 15/12/2026**, au premier essai, avec `primeTime.webp` comme référence. Elle sert telle quelle en clair et en sombre.

![Le dîner des banquiers](../../illustrations/polemic/financeDinner.webp)

| Champ | Valeur |
| --- | --- |
| Carte | `financeDinner`, catégorie `polemic` (Polémique), poids 0,4, sans étape : tirée pour un joueur social-démocrate seulement, un angle mort de sa famille (`conditions.families`, Mitchnsun/moi-president#693, PO, 14/12/2026) |
| Style | Reportage dessiné, trait de `primeTime` |
| Ton | Légèrement ironique, soleil couchant doré sur les tours et le verre froid, l'aisance du banquier contre la gêne de la trésorière |
| Date | 2026-12-15 (prompt écrit le même jour) |
| Outil | ChatGPT Images, modèle GPT 6.3 Astra, effort Light |
| Format rendu | 1672 × 941 (16:9) : export en 1290 × 726 px depuis l'image partagée dans la conversation avec Claude, WebP de qualité 75, 196 Ko, sans recadrage |
| Fichier d'origine | Image de ChatGPT, chez le PO. L'export du dépôt a été fait depuis la copie partagée dans la conversation avec Claude |
| Première édition | La prochaine Release qui suit le merge de la PR #722 de l'app |

## Texte de la carte

> **Le dîner des banquiers**
>
> Un banquier d'affaires propose d'organiser un dîner de levée de fonds pour votre campagne. Votre trésorerie en a besoin. Mais un journaliste ressort la phrase prononcée au nom de votre famille politique en 2012 : « Mon véritable adversaire […], c'est le monde de la finance. » On vous demande si votre famille a vendu son âme à la finance.

Les réponses : refuser le dîner ; y aller pour leur dire ce qu'ils paieront ; promettre une taxe sur les transactions financières ; accepter le dîner, sans caméras.

## Le moment choisi

Le bureau vitré d'un banquier d'affaires dans une tour de La Défense, en fin d'après-midi : baies vitrées sur les tours et la Grande Arche au soleil couchant, bureau, fauteuils de cuir. La scène précède le dîner, pour ne pas présumer de la réponse. Le candidat est hors champ : au premier plan, seulement son manteau plié sur le dossier d'un fauteuil. À droite, le banquier tend un plan de table, courtois et sûr de lui ; à côté, la trésorière de la campagne, son dossier de comptes contre elle, regarde le candidat, pleine d'espoir et un peu gênée ; au fond, un assistant passe avec des dossiers.

## Prompt complet

Dans une nouvelle conversation, avec [`primeTime.webp`](../../illustrations/media/primeTime.webp) comme seule image de référence :

```
Use the attached image as the style reference and copy its drawing: a realistic reportage drawing made on the spot for a newspaper, with quick, nervous pencil lines, often drawn twice, ink hatching in the shadows, transparent watercolour washes that spill a little over the lines, and the warm paper showing through. Take from the reference its line, its washes and its paper, not the finish of the presenter's face, which is the most finished and almost photographic part of it: every face here stays a drawing. Not the same scene and not the same people: never reuse the face or the hair of the woman in the reference.
Like in the reference, the setting can be full when the story needs it, with the things that say where we are and what is happening, but each one is sketched with a few pencil lines and a light wash, never rendered or finished, and the drawing gets looser and paler towards the edges until it fades into the bare paper.
This must look like a drawing made by hand on paper by a press illustrator, halfway between a quick sketch and a realistic picture: never a photograph, a film poster or a digital painting, and never a cartoon, a comic strip, a caricature or a children's book illustration. Continuous lines, never dotted or dashed outlines; the fine mottled grain of the reference is welcome, as long as the pencil lines and the washes stay clearly visible under it, but never a heavy texture, an oil-paint look or a hatching filter laid over a finished picture; no glossy highlights, no smooth gradients, in the sky and on the walls too. Colour can be rich in places, on a piece of clothing, a light or a flag, but it stays transparent and within the palette below. The fade into the paper at the edges stays narrow, without a wide white margin. No blur and no depth-of-field effect: everything, the foreground included, is drawn sharp, like a sketch made on the spot.
People are drawn from life with realistic anatomy and proportions: each face is drawn with the same visible pencil and ink lines, hatching and transparent washes as the clothes and the room, looser and sketchier than the presenter's face in the reference, with realistic features but never photographic (no photographic skin, no smooth shading, no airbrushed or digital-painting look). Expressions stay natural and restrained, even in laughter or tears: no exaggerated grins, no wide-open mouths full of teeth, no rubbery or cartoonish faces.

Editorial illustration, landscape 16:9 (1536 × 864 px), the scene filling the frame, with only a light fade into the paper at the edges. The glass-walled office of an investment banker high in a tower of La Défense, near Paris, in 2027, late in the afternoon: floor-to-ceiling windows, and beyond them the other glass towers and the great cube of the Grande Arche glowing in a golden sunset, a low sideboard with a few art books, a sleek desk, two leather armchairs. The player's candidate stays off-camera, standing in the office: in the foreground, only the candidate's dark coat folded over the back of a leather armchair, no hand or arm of theirs visible. In the right third, the main character, the banker, a white man in his mid-fifties, tall and lean, with well-cut silver hair, a narrow tanned face and rimless glasses, in a perfectly tailored navy suit and an open-collared white shirt, holds out an elegant card showing a dinner seating plan towards the viewer with a courteous, confident smile, his face above mid-height. Beside him, the campaign treasurer, a woman in her forties of Haitian descent, round and solid, with short natural hair and a pair of glasses pushed up on her head, in a plain grey jacket, holds a thin folder of accounts against her chest and looks at the viewer, hopeful and a little ill at ease. In the background, an assistant, a young man of Vietnamese descent with a neat side parting, crosses the room with a stack of files, not looking at anyone. The banker and the treasurer look at the viewer. Nothing on the card, the folder, the files, the books or the windows is readable. Each person's body ends only at the edge of the picture or behind an object or another person: never in the middle of the drawing, no legs or body fading into blank paper or stopping on nothing.

Style: Reportage drawing made on the spot, like a press illustrator or courtroom sketch artist: pencil and ink with loose watercolour washes, lively unfinished lines, white paper showing through.

Palette: navy #13203F, vellum #F5EFE1, gold #A9802A, brick #B5523B, ochre #D9A441, sage #8FA58A, slate #5E7186, sand #DCC8A4, warm grey #8C8279; use 4 to 6 of them, subtle warm paper grain.

Tone: gently ironic, the warm golden sunset over the towers and the cool glass, the banker's ease against the treasurer's unease.

Constraints: realistic proportions, natural expressions, never cartoonish or caricatured faces, drawn like the rest of the illustration and never photographic; people of varied ages, genders, origins and body types (heavy, stocky, round, tall, short, wiry, not only slim), each with a distinct face and haircut (no two people alike), drawn with respect and never as a joke; each person's age, build and look plausible for their job and the scene (working people of working age), no stereotype tying an origin or a gender to a role, and no person of colour shown alone in a featured service or deferential role; anatomically correct hands with exactly five fingers, few hands visible, the others in pockets, behind objects or out of frame; no readable text anywhere (the card, the folder, the files, the books and the windows stay unreadable, no bank name, no company sign on the towers); no captions or speech bubbles; no logos or political party colours, no bank logo; no recognisable real person, no lookalike of a real politician or of a known banker; no money, no banknotes, no caricature of a banker; no explicit violence; no photographic rendering, no blur or bokeh, no dotted outlines, no heavy texture or hatching filter over a finished picture (the fine grain of the reference is fine), no oil-paint texture, no wide white margin or frame (a light fade into the paper at the edges is fine).

Format: if 16:9 is not available, make 1536 × 1024 and keep the top 80 px and the bottom 80 px free of anything important (faces, hands, the main action): they will be cropped.
```

## Décisions prises sur cette image

- **Avant le dîner** : la scène montre l'offre, pas le dîner, pour ne présumer d'aucune des quatre réponses.

## Essais écartés

Aucun.

## Retouches

Aucune.

## Relecture

Faite par Claude ; image retenue par le PO le 15/12/2026.

- [x] Aucun texte lisible : le plan de table ne montre que des tables rondes, rien sur le dossier, les livres ni les tours.
- [x] Aucun sosie d'une personne réelle à première vue ; le banquier reste à l'œil du PO.
- [x] Le candidat du joueur est hors champ : seul son manteau sur le fauteuil, en bas à gauche, aucune main.
- [x] Mains, visages et foules sans défaut visible à 343 px de large : la main du banquier au plan de table, celles de la trésorière sur son dossier.
- [x] Aucune couleur ni aucun logo de parti ou de banque, ni billets. Des personnes variées par l'âge, le corps, l'origine et la coiffure.
- [x] En 3:2 : sans objet, l'image est en 16:9.
- [ ] Lisible sur la page de l'événement, en clair et en sombre : à voir dans l'app une fois la carte livrée (la carte arrive avec la PR #722 de l'app).

Ce que la relecture a relevé sans le corriger : la Grande Arche, que le prompt nommait, situe La Défense (un monument permis par le gabarit) ; un bouquet de branches en fleurs sur le bureau.
