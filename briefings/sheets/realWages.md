# `realWages` · Les salaires réels

**Vérifiée le 26/12/2026** : sans écart non expliqué (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `realWages`, dossier « Travail et retraites » (`work`), aussi dans « Pouvoir d'achat et logement », page de type série, recherche « bilan économique » du 26/12/2026 (`research/bilan-economique-2026-12/` dans le dépôt de l'app) |
| Données | `briefings/data/realWages.json`, écrit par `yarn briefings realWages` le 2026-12-26 |
| Sources | Insee, « Les salaires dans le secteur privé en 2025 », Insee Première n° 2132, https://www.insee.fr/fr/statistiques/9087193 ; Dares, « Les indices de salaire de base », par la BDM ; Insee, « Indice des prix à la consommation » ; Licence Ouverte 2.0 |
| Séries | `meanChange` et `meanIndex` : BDM `010752333` / `011814639`, 1997 à 2025 et 1996 à 2025 (base 100 en 1996) ; `baseIndex` : BDM `010562695` / moyenne trimestrielle de `011814630`, 2020-T2 à 2026-T3 (base 100 = moyenne de 2021) |
| Chiffre clé | +1,5 % en 2025, en hausse (+0,8 % en 2024) |
| Règles | Séries calculées, chiffres observés seulement, aucune prévision. L'enquête Acemo a été suspendue au printemps 2020 : l'indice n'a pas de valeur au 1er trimestre 2020, la série part du trimestre suivant |
| Première édition | La prochaine édition du kit |

## « À savoir »

1. +1,5 % et +0,8 % : Insee Première n° 2132, mot pour mot ; 2023 et 2022 : lus dans le fichier. +2,5 % : 115,533 / 112,673.
2. -0,8 % : OCDE, « Average annual wages », prix constants, 44 644 € en 2017 et 44 304 € en 2025 (euros de 2025), https://sdmx.oecd.org/public/rest/data/OECD.ELS.SAE,DSD_EARNINGS@AV_AN_WAGE,1.0/FRA.......?startPeriod=1990&format=csvfilewithlabels . Pas de série : l'API ne donne pas de date de publication.
3. L'effet de structure : Insee Première n° 2132, sur l'« évolution de la structure des postes ».
4. 98,706 / 100,084 et 98,706 / 98,005 : lus dans le fichier.

## Double vérification

Faite le 26/12/2026 par un agent Claude (modèle Sonnet), qui a relevé les chiffres à la source sans le script, puis par la session qui a écrit le script, avec un calcul séparé.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Salaire net moyen réel, 2025 | +1,532 % | +1,5 % | Insee Première n° 2132 | Conforme |
| 2024 | +0,764 % | +0,8 % | Insee Première n° 2132 | Conforme |
| Salaire de base réel, 2021-T2 à 2026-T3 | -1,4 % | -1,38 % | calcul de l'agent, mêmes séries | Conforme |
| Publication de la Dares du 3e trimestre 2026 |  |  | site de la Dares, qui refuse les scripts | Non trouvé : à relire au navigateur |

Verdicts : un « Écart » non expliqué bloque l'entrée de l'indicateur dans une édition. « Non trouvé » dit où l'on a cherché.

**Conclusion.** Le chiffre clé est celui que l'Insee publie. L'évolution réelle du salaire de base reste à comparer à celle que publie la Dares.

**Pages consultées** le 26/12/2026 : l'Insee Première n° 2132, la BDM de l'Insee, l'API de l'OCDE.

## Mises à jour

Aucune.

## Relecture

- [x] Les chiffres clés et quelques points des séries recalculés hors du script.
- [x] Chaque « À savoir » relu en français et en anglais.
- [x] La licence de chaque source : celle des autres pages du même producteur dans le kit.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
