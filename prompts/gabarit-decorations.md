# Gabarit de prompt des décorations

Les décorations du Profil (« Réalisations ») reçoivent chacune une illustration : une médaille imaginaire, dessinée dans le reportage dessiné des cartes, posée sur du papier nu. La direction est celle du PO du 08/11/2026, dans le ticket #335 du dépôt de l'app, et ses quatre arbitrages ont été validés le 07/12/2026 :

- la forme de chaque famille, décrite plus bas ;
- les images dans ce kit, catégorie `decorations` ;
- l'état « à obtenir » dessiné par l'app : l'image désaturée et estompée (niveaux de gris, opacité 45 %) ;
- une image par marche de l'échelle des objectifs (5), que partagent les médailles de tous les paliers de départ, et une image par autre décoration.

Cela fait **32 images** : 5 marches, 5 de la Collection, 5 Exploits, 8 Moments de campagne, le Cabinet de curiosités et les 8 événements incroyables. Chacune a sa fiche, `prompts/decorations/<id>.md`, sur le modèle des fiches de cartes ([`modele-fiche.md`](modele-fiche.md)), et l'image validée va en `illustrations/decorations/<id>.webp`. L'`id` est celui de la décoration dans `utils/achievements.ts` de l'app ; pour l'échelle, c'est la marche (`score5`, `score10`, `score15`, `qualified`, `elected`), et pour un événement incroyable, l'`id` de la carte (`comet`).

Le générateur est celui des cartes : ChatGPT Images, avec le modèle en usage que donne le [gabarit des cartes](gabarit.md).

## Ce que dit chaque partie de la médaille

- **La forme dit la famille.**

  | Famille | Forme | Ruban (proposition) |
  | --- | --- | --- |
  | L'échelle des objectifs | étoile à cinq branches doubles, émaillée crème bordée de bleu nuit, médaillon central cerclé de laurier, bélière en couronne de feuilles de chêne | bleu nuit, deux fines rayures or |
  | Collection | médaille ronde, cerclée d'une couronne de chêne et de laurier | sauge, deux fines rayures or |
  | Exploits | croix pattée émaillée bleu nuit, bordée d'or, médaillon central | brique, deux fines rayures or |
  | Moments de campagne | médaille ovale, bordée de feuilles de chêne | ocre, deux fines rayures or |
  | Incroyable | étoile à huit pointes rayonnantes, émail ocre, médaillon central | ardoise, deux fines rayures or |

- **Le métal dit le rang** : bronze pour 5 %, argent pour 10 %, or pour tout le reste. Le mot « bronze » dans la forme ne suffit pas : le premier essai de [`score5`](decorations/score5.md) est sorti tout en or (07/12/2026). Une médaille en bronze ou en argent porte donc une phrase de plus, qui nomme chaque pièce de métal, sa couleur et ses ombres, et interdit l'or.
- **Un large ruban bordé d'or** pour les deux sommets : l'Élysée (la marche `elected`) et le Raz-de-marée (`landslide`).
- **La scène gravée dans le médaillon dit la décoration** : un bas-relief du métal de la médaille, en quelques grandes formes.
- Le palier de « Deux fois à l'Élysée » (×2, ×5, ×10) n'est jamais dans l'image : l'app l'écrit sur son propre ruban.

## Les règles

1. **Jamais un insigne existant.** Imiter une décoration officielle est interdit : la médaille s'inspire des formes des ordres et médailles d'honneur sans en reprendre aucun. L'étoile de l'échelle est la plus proche de la Légion d'honneur (cinq branches doubles, chêne et laurier) : elle s'en écarte par l'émail crème bordé de bleu nuit (pas blanc), l'absence de couronne entre les branches et de ruban rouge, et le médaillon qui porte une scène et non une effigie. Une image qu'on pourrait prendre pour une décoration réelle est écartée. Le prompt nomme les ordres à ne pas imiter.
2. **Aucune lettre, aucun chiffre**, ni devise, ni initiale, ni date : l'app est en français et en anglais, et le palier s'écrit sur le ruban de l'app.
3. **Lisible à 44 px.** La médaille s'affiche en 44, 56 et 96 px : une silhouette franche, de grandes formes, un contraste net entre l'émail, le métal et la scène. Un détail qui disparaît à 44 px ne sert à rien.
4. **Personnages sans visage ni genre** : une silhouette gravée, lisse, comme une figurine fondue dans le métal. Le candidat du joueur n'a ni visage, ni genre, ni couleur de peau ; ici, aucune silhouette n'en a.
5. **Permis** : le drapeau tricolore, la façade de l'Élysée, la Marianne (K6.3 de #159). **Interdits** : un logo ou une couleur de parti, une personne réelle reconnaissable, un objet tiré d'un film connu.
6. **Le style** est celui des cartes ([gabarit](gabarit.md), point 8) : un dessin de reportage au crayon, à l'encre et au lavis sur papier chaud, d'après la référence [`primeTime.webp`](../illustrations/media/primeTime.webp). Ni rendu 3D, ni métal brillant de synthèse, ni photo d'objet.
7. **Seule sur le papier** : la médaille et son ruban, de face, centrés, sans table, sans écrin, sans main, sans décor.

## Le prompt

Avec [`primeTime.webp`](../illustrations/media/primeTime.webp) comme seule image de référence, dans une nouvelle conversation. Pour les marches de l'échelle qui suivent `score5`, une seconde image est jointe après elle, [`score5.webp`](../illustrations/decorations/score5.webp), qui donne la forme de la médaille mais ni son métal ni sa scène : les cinq marches restent la même étoile (PO, 07/12/2026). Les trois premiers paragraphes sont communs à toutes les fiches ; la fiche remplit la médaille, son ruban et la scène.

```
Use the attached image as the style reference and copy its drawing only: a realistic reportage drawing made by hand for a newspaper, with quick pencil lines, ink hatching in the shadows, transparent watercolour washes that spill a little over the lines, and the warm paper showing through. Not its scene, not its people, not its setting: here there is one object only.
This must look like a drawing made by hand on paper by a press illustrator: never a photograph of an object, a 3D render, glossy computer-generated metal or a digital painting, and never a cartoon, an icon, a logo or a flat vector badge. Continuous pencil and ink lines, never dotted or dashed outlines. The metal is drawn with washes and a few white paper highlights, not with smooth gradients. The fine mottled grain of the reference is welcome, as long as the lines and the washes stay visible.
One imaginary French civic decoration, seen straight from the front, centred, alone on bare warm paper, square 1:1 (1024 × 1024 px), the medal and its ribbon filling about 85 % of the height, with only a light fade into the paper at the edges: no table, no box, no cushion, no hand, no background scene, no shadow cast on a surface.

[MEDAL: the shape of the family, its enamel and its metal.] [RIBBON: the ribbon it hangs from, at the top.] In the central medallion, engraved in low relief in the [metal], like a small bas-relief: [SCENE]. The engraved scene is made of a few large, simple shapes that stay readable when the whole medal is shown 44 pixels wide; no fine detail that would disappear at that size.

Palette: navy #13203F, vellum #F5EFE1, gold #A9802A, brick #B5523B, ochre #D9A441, sage #8FA58A, slate #5E7186, sand #DCC8A4, warm grey #8C8279; bronze, silver and gold drawn with these washes; subtle warm paper grain.

Constraints: no letters, numbers, words, initials, dates or mottos anywhere, neither on the medal nor on the ribbon; not a copy or a close imitation of any real order, medal or decoration (not the Légion d'honneur, the Ordre national du Mérite, the Croix de guerre, the Médaille militaire, the Palmes académiques, the Mérite agricole or any foreign order): its own shapes only; any human figure is a small smooth silhouette cast in the metal, with no face, no gender and no skin colour; no party logo or party colours; the French tricolour flag and the façade of the Élysée palace are allowed; no photographic rendering, no 3D or CGI look, no blur, no dotted outlines, no heavy texture, no wide white margin or frame.
```

## Quand le rendu dérive

Le générateur tire une médaille vers l'objet photographié ou la 3D brillante. Un message de correction, dans la même conversation, qui ne change que le rendu :

```
Keep exactly the same medal, the same shape, the same ribbon and the same engraved scene, but match the rendering of the reference image much more closely: a hand-made reportage drawing on warm paper, pencil and ink lines, loose watercolour washes, plenty of paper showing through, the metal drawn with washes and white paper highlights, never a photograph or a 3D render, no glossy reflections and no smooth gradients. Still no letters or numbers anywhere.
```

Si la médaille ressemble à une décoration réelle, ou si la scène est illisible en petit, nouvelle conversation et nouvel essai : une correction ne change pas une forme.

## Format rendu

L'image validée est exportée en **384 × 384 px**, WebP de qualité 80, depuis l'image partagée dans la conversation avec Claude. Le kit la range en `illustrations/decorations/<id>.webp`, et la fiche en note la taille.
