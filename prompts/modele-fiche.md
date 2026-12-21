# `<id-de-la-carte>` · <titre de la carte>

À copier en `prompts/<catégorie>/<id-de-la-carte>.md` (par exemple `prompts/polemic/marketGaffe.md`), la catégorie étant le `kind` de la carte, puis à remplir. L'image va en `illustrations/<catégorie>/<id-de-la-carte>.webp`. Le prompt suit le [gabarit](../gabarit.md). Les liens de ce modèle sont ceux de la fiche une fois copiée. Supprimer cette ligne.

**Validée par le PO le JJ/MM/AAAA**, au premier essai (ou à l'essai N, ou après une retouche). Elle sert telle quelle en clair et en sombre.

![<titre de la carte>](../../illustrations/<catégorie>/<id-de-la-carte>.webp)

| Champ | Valeur |
| --- | --- |
| Carte | `<id>`, catégorie `<kind>` (<nom de la catégorie dans le jeu>) |
| Style | Reportage dessiné ; ce qui s'écarte du style, s'il y a lieu |
| Ton | Observateur / Ironique / Tendu / Chaleureux, ou plus précis |
| Date | AAAA-MM-JJ |
| Outil | ChatGPT Images, modèle GPT 6.3 Astra, effort Light (le modèle en usage, donné par le [gabarit](../gabarit.md), sauf si le PO en précise un autre) |
| Format rendu | L × H (16:9) : export en 1290 × 726 px depuis l'image partagée dans la conversation avec Claude, WebP de qualité 75, NNN Ko, sans recadrage |
| Fichier d'origine | Image de ChatGPT, chez le PO. L'export du dépôt a été fait depuis la copie partagée dans la conversation avec Claude |
| Première édition | `kit-france-AAMM-NNNN` |

## Texte de la carte

> **<titre de la carte>**
>
> Le texte de la carte, en français, tel que le jeu l'affiche.

## Le moment choisi

La scène en quelques phrases : le lieu, le moment, qui fait quoi, où est le candidat.

## Prompt complet

Dans une nouvelle conversation, avec [`primeTime.webp`](../../illustrations/media/primeTime.webp) comme seule image de référence (ou les images jointes, dans l'ordre). Pour une ressemblance voulue, les deux étapes et les phrases de la fiche sont dans le [gabarit de la ressemblance voulue](../gabarit-ressemblance.md) :

```
Le prompt envoyé, en entier.
```

### Message de correction

Facultatif : chaque message envoyé ensuite dans la même conversation, en entier, et l'essai qu'il a donné.

## Décisions prises sur cette image

Facultatif : ce que le PO a décidé, et ce qui s'écarte du prompt ou du gabarit. Une ressemblance voulue se note ici : « d'après une photo de famille du PO, avec l'accord de la personne, confirmé par le PO », sans nom ; ni la photo ni le portrait ne vont dans le dépôt.

## Essais écartés

Aucun. Sinon, pour chaque essai : la date et ce qui n'allait pas.

## Retouches

Aucune. Sinon, chaque retouche faite sur une copie : texte effacé, main corrigée, recadrage…

## Relecture

Faite et validée par le PO le JJ/MM/AAAA.

- [ ] Aucun texte lisible : journaux, pancartes, enseignes, plans, tampons, écrans.
- [ ] Aucun sosie d'une personne réelle, hors une ressemblance voulue notée plus haut.
- [ ] Le candidat du joueur est hors champ ; toute image de lui (affiche, tract, double) n'a ni visage ni genre.
- [ ] Mains, visages et foules sans défaut visible à 343 px de large.
- [ ] Aucune couleur ni aucun logo de parti. Drapeaux, écharpes et Marianne seulement pour signaler un lieu ou un élu officiel. Des personnes variées par l'âge, le corps, l'origine et la coiffure.
- [ ] Personne en costume traditionnel, en wax, en foulard ou en couronne de fleurs que le prompt ne demande pas : le générateur en ajoute aux femmes noires et aux Polynésiennes (gabarit, PO, 21/12/2026).
- [ ] En 3:2 : rien d'important dans les 80 px du haut et du bas.
- [ ] Lisible sur la page de l'événement, en clair et en sombre.
