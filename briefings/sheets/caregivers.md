# `caregivers` · Les proches aidants (saisie à la main)

**Vérifiée le 30/11/2026** : chaque valeur lue dans le document du producteur, et recoupée (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `caregivers`, dossier « Santé » (`health`), aussi dans « Travail et retraites » (`work`), page de type série, ticket Mitchnsun/moi-president#572 (recherche du 30/11/2026) |
| Données | `briefings/manual/caregivers.json`, saisi à la main le 2026-11-30, valeurs relues à la source le 2026-12-01 |
| Sources | Cnaf, « Toutes prestations - Répartition des allocataires selon la prestation [National] » (2026-12-10), https://data.caf.fr/explore/dataset/s_ben_nat/, licence `etalab-2.0` ; DREES, « Le nombre de proches aidants à la vie quotidienne baisse de 6 % entre 2008 et 2022, et l’aide apportée s’intensifie » (2026-06-24), https://drees.solidarites-sante.gouv.fr/publications-communique-de-presse/etudes-et-resultats/260624_nombre-de-proches-aidants, licence `etalab-2.0` |
| Série `ajpa` | count, 6 points, 2020 à 2025 |
| Chiffre clé | 2118, 2025, tendance up |
| Règles | Les seules valeurs lues dans le document du producteur ; aucune valeur vue seulement dans la presse ou un résumé de recherche (règle du PO du 30/11/2026). La recherche : `research/dossiers-agri-handicap-2026-11/` dans le dépôt de l'app |
| Première édition | à remplir |

## « À savoir »

1. En 2022, 5,3 millions de personnes de 16 ans ou plus aidaient régulièrement un proche dans sa vie quotidienne, 6 % de moins qu'en 2008, selon la DREES. Une définition plus large en compte davantage.
2. L'allocation journalière du proche aidant indemnise des jours de congé pris pour aider un proche : elle ne touche qu'une petite part des aidants.
3. Les chiffres de la Cnaf ne comptent pas les allocataires de la MSA.

## Double vérification

Bénéficiaires de décembre relus dans le jeu `s_ben_nat` de la Cnaf (champ `indben_ajpa`, mis à jour le 23/11/2026) par un agent Claude (Sonnet) le 30/11/2026. 5,3 millions et −6 % lus sur la page de la DREES (ER n° 1377) par le même agent. Le plafond de jours, non relu sur un texte officiel, n'est pas sur la page.

**Conclusion.** Aucun écart non expliqué.

## Mises à jour

- **01/12/2026** : valeurs relues à la source, date de récupération au 01/12/2026.
- **22/12/2026** : série complète relue à la source et comparée par script, années anciennes comprises : identiques ; source 1 mise à jour le 10/12/2026 (avant : 23/11/2026), valeurs identiques. Date de récupération au 21/12/2026.
