# `farms` · Les exploitations agricoles (saisie à la main)

**Vérifiée le 30/11/2026** : chaque valeur lue dans le document du producteur, et recoupée (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `farms`, dossier « Économie » (`economy`), aussi dans « Travail et retraites » (`work`), page de type série, ticket Mitchnsun/moi-president#571 (recherche du 30/11/2026) |
| Données | `briefings/manual/farms.json`, saisi à la main le 2026-11-30 |
| Sources | Insee, « Nombre d'exploitations » (2024-02-27), https://www.insee.fr/fr/statistiques/7728861, licence `etalab-2.0` ; Insee, « Exploitants agricoles » (2024-02-27), https://www.insee.fr/fr/statistiques/7728869, licence `etalab-2.0` |
| Série `farms` | count, 6 points, 1970 à 2020 |
| Chiffre clé | 390000, 2020, tendance down |
| Règles | Les seules valeurs lues dans le document du producteur ; aucune valeur vue seulement dans la presse ou un résumé de recherche (règle du PO du 30/11/2026). La recherche : `research/dossiers-agri-handicap-2026-11/` dans le dépôt de l'app |
| Première édition | à remplir |

## « À savoir »

1. Le nombre d'exploitations a été divisé par quatre depuis 1970. La baisse porte surtout sur les plus petites : de 2010 à 2020, les microexploitations ont reculé de 4 % par an, et les grandes ont progressé de 0,4 % par an. La surface moyenne est passée de 55 à 69 hectares.
2. En 2020, l'âge moyen des chefs d'exploitation, coexploitants et associés était de 51,4 ans, contre 50,2 en 2010, et la moitié des exploitations étaient dirigées par au moins un exploitant de 55 ans ou plus.
3. Les recensements comptent toutes les exploitations. L'enquête de 2023 sur leur structure, faite par sondage, n'est pas dans la série. Les départements d'outre-mer, qui comptaient 27 000 exploitations en 2020, n'y sont pas non plus.

## Double vérification

Série relue dans `AGRI24-F12.xlsx` (Insee, figure 1) le 30/11/2026 ; âge moyen et part des 55 ans et plus lus dans `AGRI24-F16.xlsx` par un agent Claude (Sonnet). Recoupé avec Eurostat (393 030 exploitations en 2020, autre champ : la France entière).

**Conclusion.** Aucun écart non expliqué.

## Mises à jour

- **01/12/2026** (passe de vérification avant la 0.3.0) : fichiers de l'Insee relus (AGRI24-F12 et F16), six valeurs inchangées ; aucune publication plus récente que le recensement de 2020.
- **22/12/2026** : série complète relue à la source et comparée par script, années anciennes comprises : identiques. Date de récupération au 21/12/2026.
