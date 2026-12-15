# `discoverySponsorshipsRetry` · Les parrainages, seconde chance

**À générer** : demandée par le PO le 15/12/2026, pour le mode Découverte de l'app (Mitchnsun/moi-president#703). L'app doit la lire à la place de [`discoverySponsorships`](discoverySponsorships.md) quand la carte revient en semaine 7.

![Les parrainages, seconde chance](../../illustrations/sponsorships/discoverySponsorshipsRetry.webp)

| Champ | Valeur |
| --- | --- |
| Carte | `discoverySponsorships`, catégorie `sponsorships` (Parrainages), quand elle revient en semaine 7 du mode Découverte, la seconde chance après un premier refus, la semaine du dépôt (Mitchnsun/moi-president#703). Image propre à ce retour : `discoverySponsorshipsRetry` |
| Style | Reportage dessiné |
| Ton | Tendu mais confiant, crépuscule d'hiver |
| Date | 2026-12-15 (fiche) |
| Outil | ChatGPT Images, modèle GPT 6.3 Astra, effort Light |
| Format rendu | À remplir à l'export : L × H (16:9), export en 1290 × 726 px, WebP de qualité 75 |
| Fichier d'origine | Image de ChatGPT, chez le PO. L'export du dépôt sera fait depuis la copie partagée dans la conversation avec Claude |
| Première édition | À venir |

## Texte de la carte

> **Les parrainages**
>
> Le dépôt des candidatures approche. Sans 500 signatures d'élus de 30 départements, votre nom ne sera pas sur les bulletins. Votre équipe vous demande où mettre ses forces cette semaine.

Trois réponses : « Faire la tournée des maires », « Mobiliser les élus de votre camp », « Miser sur votre élan national ».

## Le moment choisi

La dernière semaine avant le dépôt, à la tombée du jour, dans un village d'Alsace sous une neige légère : maisons à colombages, toits pentus, la mairie aux fenêtres éclairées. Le minibus de campagne est garé devant ; le candidat attend à la place du passager, hors champ : seuls ses gants et une carte routière pliée sur le tableau de bord, au premier plan, vus à travers le pare-brise. La responsable de la tournée sort de la mairie à pas rapides, une mince chemise sous le bras, et regarde le candidat avec un espoir prudent : une mairie de plus a promis. Sur le seuil, le maire la salue de la main. Au volant, un militant vérifie l'itinéraire sur son téléphone. Après le refus de la semaine 6, c'est la course : une autre région, un autre moment de la journée que la première image, la même équipe en mouvement.

## Prompt complet

Dans une nouvelle conversation, avec [`primeTime.webp`](../../illustrations/media/primeTime.webp) comme seule image de référence :

```
Use the attached image as the style reference and copy its drawing: a realistic reportage drawing made on the spot for a newspaper, with quick, nervous pencil lines, often drawn twice, ink hatching in the shadows, transparent watercolour washes that spill a little over the lines, and the warm paper showing through. Take from the reference its line, its washes and its paper, not the finish of the presenter's face, which is the most finished and almost photographic part of it: every face here stays a drawing. Not the same scene and not the same people: never reuse the face or the hair of the woman in the reference.
Like in the reference, the setting can be full when the story needs it, with the things that say where we are and what is happening, but each one is sketched with a few pencil lines and a light wash, never rendered or finished, and the drawing gets looser and paler towards the edges until it fades into the bare paper.
This must look like a drawing made by hand on paper by a press illustrator, halfway between a quick sketch and a realistic picture: never a photograph, a film poster or a digital painting, and never a cartoon, a comic strip, a caricature or a children's book illustration. Continuous lines, never dotted or dashed outlines; the fine mottled grain of the reference is welcome, as long as the pencil lines and the washes stay clearly visible under it, but never a heavy texture, an oil-paint look or a hatching filter laid over a finished picture; no glossy highlights, no smooth gradients, in the sky and on the walls too. Colour can be rich in places, on a piece of clothing, a light or a flag, but it stays transparent and within the palette below. The fade into the paper at the edges stays narrow, without a wide white margin. No blur and no depth-of-field effect: everything, the foreground included, is drawn sharp, like a sketch made on the spot.
People are drawn from life with realistic anatomy and proportions: each face is drawn with the same visible pencil and ink lines, hatching and transparent washes as the clothes and the room, looser and sketchier than the presenter's face in the reference, with realistic features but never photographic (no photographic skin, no smooth shading, no airbrushed or digital-painting look). Expressions stay natural and restrained, even in laughter or tears: no exaggerated grins, no wide-open mouths full of teeth, no rubbery or cartoonish faces.

Editorial illustration, landscape 16:9 (1536 × 864 px), the scene filling the frame, with only a light fade into the paper at the edges. The last week before the filing of the candidacies, at dusk, in a small village in Alsace under light snow, in February 2027: half-timbered houses with steep roofs, and the village hall with its windows lit, a tricolour flag above its door. The campaign minivan is parked in front of it, its headlights on. The view is from the passenger seat, where the player's candidate waits and stays off-camera: in the foreground, seen inside the windscreen, only the candidate's wool gloves and a folded road map lying on the dashboard. In the right third, the woman who runs the tour of the mayors, a wiry woman of Algerian descent in her thirties with a dark ponytail under a knitted hat and a long parka, walks quickly from the village hall towards the minivan with a thin cardboard folder under her arm, looking at the viewer with cautious hope, her face above mid-height. On the steps of the village hall, the mayor, a lean white man in his sixties with a grey crew cut and a thick cardigan, raises a hand to say goodbye, looking at her. At the left edge, behind the steering wheel, the driver, a heavy-set young man with a beard, looks down at the route on his phone, its screen unreadable. Snowflakes in the light of the headlights. Nothing on the folder, the road map, the phone screen or the village hall is readable. Each person's body ends only at the edge of the picture or behind an object or another person: never in the middle of the drawing, no legs or body fading into blank paper or stopping on nothing.

Style: Reportage drawing made on the spot, like a press illustrator or courtroom sketch artist: pencil and ink with loose watercolour washes, lively unfinished lines, white paper showing through.

Palette: navy #13203F, vellum #F5EFE1, gold #A9802A, brick #B5523B, ochre #D9A441, sage #8FA58A, slate #5E7186, sand #DCC8A4, warm grey #8C8279; use 4 to 6 of them, subtle warm paper grain.

Tone: tense but hopeful, the blue dusk of a winter evening against the warm yellow light of the village hall windows and the headlights, the urgency of a last chance.

Constraints: realistic proportions, natural expressions, never cartoonish or caricatured faces, drawn like the rest of the illustration and never photographic; people of varied ages, genders, origins and body types (heavy, stocky, round, tall, short, wiry, not only slim), each with a distinct face and haircut (no two people alike), drawn with respect and never as a joke; each person's age, build and look plausible for their job and the scene (working people of working age), no stereotype tying an origin or a gender to a role, and no person of colour shown alone in a featured service or deferential role; anatomically correct hands with exactly five fingers, few hands visible, the others in pockets, behind objects or out of frame; no readable text anywhere (the folder, the road map, the phone screen and the village hall stay unreadable); no captions or speech bubbles; no logos, no political party colours, the tricolour flag over the village hall door being the only flag; no recognisable real person, no lookalike of a real politician or of a real mayor; no explicit violence; no photographic rendering, no blur or bokeh, no dotted outlines, no heavy texture or hatching filter over a finished picture (the fine grain of the reference is fine), no oil-paint texture, no wide white margin or frame (a light fade into the paper at the edges is fine).

Format: if 16:9 is not available, make 1536 × 1024 and keep the top 80 px and the bottom 80 px free of anything important (faces, hands, the main action): they will be cropped.
```

## Décisions prises sur cette image

Rien encore. L'image du retour change de lieu (l'Alsace, qui n'avait pas encore servi), de lumière (le crépuscule après le matin de la semaine 6) et de moment (l'équipe sur la route, plus autour de la table), pour que le joueur voie que c'est la seconde chance. Le drapeau tricolore de la mairie est permis par le gabarit pour signaler un bâtiment officiel.

## Essais écartés

Aucun pour l'instant.

## Retouches

Aucune pour l'instant.

## Relecture

À faire une fois l'image générée.

- [ ] Aucun texte lisible : journaux, pancartes, enseignes, plans, tampons, écrans.
- [ ] Aucun sosie d'une personne réelle, hors une ressemblance voulue notée plus haut.
- [ ] Le candidat du joueur est hors champ ; toute image de lui (affiche, tract, double) n'a ni visage ni genre.
- [ ] Mains, visages et foules sans défaut visible à 343 px de large.
- [ ] Aucune couleur ni aucun logo de parti. Drapeaux, écharpes et Marianne seulement pour signaler un lieu ou un élu officiel. Des personnes variées par l'âge, le corps, l'origine et la coiffure.
- [ ] En 3:2 : rien d'important dans les 80 px du haut et du bas.
- [ ] Lisible sur la page de l'événement, en clair et en sombre.
