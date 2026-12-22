# `pesticideUse` · Les pesticides (saisie à la main)

**Vérifiée le 30/11/2026** : chaque valeur lue dans le document du producteur, et recoupée (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `pesticideUse`, dossier « Écologie et énergie » (`ecology`), page de type série, ticket Mitchnsun/moi-president#571 (recherche du 30/11/2026) |
| Données | `briefings/manual/pesticideUse.json`, saisi à la main le 2026-11-30 |
| Sources | SDES, « Ventes de produits phytosanitaires en 2024 : un rebond du fait d’un recours accru aux fongicides » (2026-07-24), https://www.statistiques.developpement-durable.gouv.fr/ventes-de-produits-phytosanitaires-en-2024-un-rebond-du-fait-dun-recours-accru-aux-fongicides, licence `etalab-2.0` ; Ministère de l'Agriculture, « Résultats des indicateurs de risque harmonisés pour l’année 2024 en France » (2026-09-08), https://agriculture.gouv.fr/telecharger/155816, licence `citation-only` |
| Série `sales` | tonne, 16 points, 2009 à 2024 |
| Chiffre clé | 70096, 2024, tendance up |
| Règles | Les seules valeurs lues dans le document du producteur ; aucune valeur vue seulement dans la presse ou un résumé de recherche (règle du PO du 30/11/2026). La recherche : `research/dossiers-agri-handicap-2026-11/` dans le dépôt de l'app |
| Première édition | à remplir |

## « À savoir »

1. 2018 et 2019 ne disent pas la tendance : les achats ont été anticipés en 2018, avant la hausse de la redevance au 1er janvier 2019, puis les stocks écoulés en 2019.
2. Le biocontrôle et les substances utilisables en bio font 26 870 tonnes des ventes de 2024, 38 %, surtout du soufre : la hausse de 2024 tient aux fongicides. Le glyphosate pèse 8 269 tonnes, les néonicotinoïdes 213 kilos.
3. L'indicateur HRI1, devenu celui du plan Écophyto 2030, pondère les tonnes par le danger des substances. Il est à 53 en 2024, 47 % sous la moyenne de 2011-2013. Ses valeurs changent d'une édition à l'autre avec les déclarations des ventes.

## Double vérification

Totaux recalculés le 30/11/2026 dans `Ventes de produits phytosanitaires en France - 2024` (SDES, onglet « Graphique 1 », somme des cinq colonnes de substances) : les seize années concordent à la tonne avec le relevé de l'agent Claude (Sonnet). Le SDES écrit « 70 100 tonnes » pour 2024 (arrondi). HRI1 (53 en 2024, 50 en 2023) lu sur le graphique du PDF du ministère et recoupé par son texte (« +3 points »).

**Conclusion.** Aucun écart non expliqué.

## Mises à jour

- **01/12/2026** (passe de vérification avant la 0.3.0) : page du SDES (24/07/2026) et fichier de données relus, 16 totaux et notes inchangés ; HRI1 relu sur le PDF du ministère (09/2026) ; pas de millésime 2025.
- **22/12/2026** : série complète relue à la source et comparée par script, années anciennes comprises : identiques. Date de récupération au 21/12/2026.
