# `farmTrade` · Le commerce agricole et alimentaire (saisie à la main)

**Vérifiée le 30/11/2026** : chaque valeur lue dans le document du producteur, et recoupée (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `farmTrade`, dossier « Économie » (`economy`), page de type série, ticket Mitchnsun/moi-president#571 (recherche du 30/11/2026) |
| Données | `briefings/manual/farmTrade.json`, saisi à la main le 2026-11-30 |
| Sources | Insee, « Commerce extérieur de produits agroalimentaires. Données annuelles de 2000 à 2025 » (2026-05-29), https://www.insee.fr/fr/statistiques/2015402, licence `etalab-2.0` ; FranceAgriMer, « Les performances à l’export des filières agricoles et agroalimentaires françaises, situation en 2025 » (2026-06-03), https://www.franceagrimer.fr/sites/default/files/2026-06/BIL-MUL-PERF_AGRI_AGRO_EXPORT_2025.pdf, licence `citation-only` |
| Série `balance` | billionEuro, 26 points, 2000 à 2025 |
| Série `exports` | billionEuro, 26 points, 2000 à 2025 |
| Série `imports` | billionEuro, 26 points, 2000 à 2025 |
| Chiffre clé | 0.7, 2025, tendance down |
| Règles | Les seules valeurs lues dans le document du producteur ; aucune valeur vue seulement dans la presse ou un résumé de recherche (règle du PO du 30/11/2026). La recherche : `research/dossiers-agri-handicap-2026-11/` dans le dépôt de l'app |
| Première édition | à remplir |

## « À savoir »

1. Ces chiffres sont ceux des comptes nationaux de l'Insee. Les douanes comptent autrement : selon FranceAgriMer, le solde des produits agricoles et agroalimentaires est devenu négatif en 2025, à −838 millions d'euros, pour la première fois depuis cinquante ans.
2. Les vins et spiritueux portent l'excédent : 12,1 milliards d'euros en 2025, selon FranceAgriMer. Sans eux, le solde agricole et agroalimentaire serait d'environ −12,9 milliards d'euros (calcul sur ses chiffres).
3. En 2025, l'excédent fond parce que les importations progressent bien plus vite que les exportations : +5,3 milliards d'euros contre +0,8, en euros courants.

## Double vérification

Série relue dans `sect-iaa-com-ext.xlsx` (Insee, paru le 29/05/2026) le 30/11/2026, à la décimale près ; recoupée avec le dossier FranceAgriMer de juin 2026 (autre champ, douane : −838 M€ en 2025) et le rapport du Sénat n° 317 (2025-2026), « autour de −13 Md€ » hors vins et spiritueux.

**Conclusion.** Aucun écart non expliqué.

## Mises à jour

- **01/12/2026** (passe de vérification avant la 0.3.0) : fichier de l'Insee du 29/05/2026 relu, les 78 valeurs et les statuts inchangés ; aucune publication plus récente. Document de FranceAgriMer non rouvert (403).
- **22/12/2026** : les 78 valeurs comparées par script au fichier de l'Insee. Document de FranceAgriMer non rouvert (accès refusé), aucune valeur n'en vient : identiques. Date de récupération au 22/12/2026.
