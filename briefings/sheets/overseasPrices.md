# `overseasPrices` · Les prix outre-mer (saisie à la main)

**Vérifiée le 04/12/2026** : chaque valeur lue dans la publication du producteur par un agent dans un navigateur, et recoupée (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `overseasPrices`, dossier « Pouvoir d'achat et logement » (`purchasingPower`), page de type comparaison, branche `claude/hexagone-metropole-search-i0fkm4` de l'app (PR Mitchnsun/moi-president#619, recherche du 04/12/2026) |
| Données | `briefings/manual/overseasPrices.json`, saisi à la main le 2026-12-04 |
| Sources | Insee, « En 2022, les prix à la consommation restent plus élevés dans les DOM qu'en France métropolitaine », Insee Première n° 1958 (2023-07-11), https://www.insee.fr/fr/statistiques/7648939, licence `etalab-2.0` |
| Série `guadeloupe` | percent, 1 point, 2022 |
| Répartitions | `overall` (tous produits) et `food` (alimentation), percent, 2022, cinq départements |
| Chiffre clé | 15,8, 2022, sans tendance (aucune enquête précédente saisie) |
| Règles | Les seules valeurs lues dans la publication du producteur (règle du PO du 30/11/2026). Le terme « France métropolitaine » est celui de l'Insee : les champs statistiques gardent le terme de leur source (PO, 04/12/2026). La recherche : `research/outre-mer-2026-12/verification-sources.md` dans le dépôt de l'app |
| Première édition | à remplir |

## Valeurs

| Département | Fisher | Panier métropolitain | Panier local | Alimentation (Fisher) |
| --- | --- | --- | --- | --- |
| Guadeloupe | 15,8 | 19,2 | 12,6 | 41,8 |
| Martinique | 13,8 | 17,1 | 10,6 | 40,2 |
| Guyane | 13,7 | 17,6 | 10,0 | 39,4 |
| La Réunion | 8,9 | 12,3 | 5,5 | 36,7 |
| Mayotte (hors loyers) | 10,3 | 17,7 | 3,4 | 30,2 |

## « À savoir »

1. L'écart est l'indice de Fisher de l'Insee : la moyenne de l'écart mesuré avec le panier de consommation de la France métropolitaine et de celui mesuré avec le panier du département. Avec le seul panier métropolitain, il atteint 19,2 % en Guadeloupe ; avec le panier local, 12,6 %.
2. L'alimentation fait l'essentiel de l'écart : de 30 à 42 % plus chère selon le département, contre 9 à 16 % pour l'ensemble des produits.
3. À Mayotte, l'Insee compare les prix hors loyers. L'enquête n'a lieu qu'environ tous les cinq ans : celle de mars 2022, publiée en juillet 2023, est la dernière.

## Double vérification

Valeurs lues le 04/12/2026 par un agent dans un navigateur sur la version HTML de l'étude (le PDF ne s'est pas ouvert), relevé dans `research/outre-mer-2026-12/verification-sources.md`, point 3 ; recoupées avec le résumé de l'agent de recherche (Sonnet) du même jour.

**Conclusion.** Aucun écart non expliqué.

## Mises à jour

- **28/12/2026** : Insee Première n° 1958 relue en ligne (version HTML, https://www.insee.fr/fr/statistiques/7648939) : les cinq départements, tous produits et alimentation, paniers métropolitain et local, identiques. Aucune enquête plus récente trouvée.
