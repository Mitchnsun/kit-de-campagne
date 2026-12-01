# `farmIncome` · Le revenu agricole (saisie à la main)

**Vérifiée le 30/11/2026** : chaque valeur lue dans le document du producteur, et recoupée (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `farmIncome`, dossier « Économie » (`economy`), aussi dans « Travail et retraites » (`work`), page de type série, ticket Mitchnsun/moi-president#571 (recherche du 30/11/2026) |
| Données | `briefings/manual/farmIncome.json`, saisi à la main le 2026-11-30 |
| Sources | Insee, « Comptes de l'agriculture en 2024 » (2025-06-19), https://www.insee.fr/fr/statistiques/8586658, licence `etalab-2.0` ; Insee, « L'agriculture en 2025. Les comptes nationaux provisoires de l'agriculture en 2025 » (2026-07-07), https://www.insee.fr/fr/statistiques/9019175, licence `etalab-2.0` ; Agreste, « Résultats économiques des exploitations agricoles en 2023 (RICA) » (2024-12-10), https://agreste.agriculture.gouv.fr/agreste-web/download/publication/publie/Pri2408/Primeur2024-8_RICA.pdf, licence `citation-only` |
| Série `netRealChange` | percent, 11 points, 2015 à 2025 |
| Chiffre clé | 32.4, 2025, tendance up |
| Règles | Les seules valeurs lues dans le document du producteur ; aucune valeur vue seulement dans la presse ou un résumé de recherche (règle du PO du 30/11/2026). La recherche : `research/dossiers-agri-handicap-2026-11/` dans le dépôt de l'app |
| Première édition | à remplir |

## « À savoir »

1. Il s'agit du revenu de la branche agricole, tous statuts confondus, avant impôts et cotisations, rapporté à l'emploi non salarié en équivalent temps plein : ce n'est pas le revenu d'un ménage d'agriculteurs. Les évolutions sont corrigées de l'inflation par le prix du PIB.
2. Les comptes sont révisés d'une édition à l'autre : de 2015 à 2023, les évolutions viennent des comptes de juin 2025 ; 2024 et 2025, des comptes provisoires de juillet 2026. L'Insee ne publie pas le niveau en euros de 2024 et 2025.
3. Les écarts entre filières sont grands. En 2023, selon le RICA d'Agreste, le résultat courant avant impôt par actif non salarié était de 11 969 € en céréales et oléoprotéagineux, 17 641 € en ovins et caprins, 106 283 € en porcins, pour 36 195 € en moyenne.

## Double vérification

Évolutions réelles 2015-2023 lues dans `t_10.104.xlsx` (Insee, juin 2025) et 2024-2025 dans le DT2026-11 (tableaux 17, A7, A8), par un agent Claude (Sonnet) le 30/11/2026 ; RCAI par orientation lu dans le Primeur Agreste 2024-8 (tableau 1). Recoupé avec la presse agricole (Réussir, « le PIB agricole a rebondi de 10,7 % en 2025 »).

**Conclusion.** Aucun écart non expliqué.

## Mises à jour

Aucune.
