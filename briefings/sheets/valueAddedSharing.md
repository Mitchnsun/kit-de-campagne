# `valueAddedSharing` · Le partage de la valeur ajoutée

**Vérifiée le 26/12/2026** : sans écart non expliqué (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `valueAddedSharing`, dossier « Économie et fiscalité » (`economy`), aussi dans « Travail et retraites », page de type série, recherche « bilan économique » du 26/12/2026 (`research/bilan-economique-2026-12/` dans le dépôt de l'app) |
| Données | `briefings/data/valueAddedSharing.json`, écrit par `yarn briefings valueAddedSharing` le 2026-12-26 |
| Sources | Insee, « Comptes nationaux trimestriels », https://www.insee.fr/fr/metadonnees/source/serie/s1185 ; BDM, mise à jour du 27/11/2026 ; Licence Ouverte 2.0 |
| Séries | Sociétés non financières, 1980 à 2025, en part de la valeur ajoutée (`011794722`) : `marginRate` (`011794733`), `compensationShare` (`011794500`), `investmentRate` (`011794792`), `netDividendRate` (`011794592` moins `011794593`) |
| Chiffre clé | 32,4 % en 2025 (provisoire), en baisse (32,8 % en 2024) |
| Règles | Chaque année est la somme de ses quatre trimestres ; 2026, incomplète, est écartée. Les statuts sont ceux du PIB annuel. Les comptes trimestriels sont révisés à chaque publication |
| Première édition | La prochaine édition du kit |

## « À savoir »

1. Définition comptable du taux de marge.
2. Lu dans le fichier (24,643 en 1982, 33,334 en 2021).
3. La transformation du CICE en 2019 : la part des rémunérations passe de 68,1 % à 65,6 % cette année-là.
4. Le champ des séries : les sociétés non financières.

## Double vérification

Faite le 26/12/2026 par un agent Claude (modèle Sonnet), qui a relevé les chiffres à la source sans le script, puis par la session qui a écrit le script, avec un calcul séparé.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Taux de marge, 2025 | 32,4 % | 32,2 % | Insee Première n° 2105 (mai 2026) | Écart expliqué : comptes annuels de mai, comptes trimestriels révisés en novembre |
| Hausse de la valeur ajoutée, 2017 à 2025 |  | 390 Md€, dont 58 % aux rémunérations et 37 % à l'excédent brut | recalcul séparé sur la BDM | Conforme à « Ce qu'on entend » |

Verdicts : un « Écart » non expliqué bloque l'entrée de l'indicateur dans une édition. « Non trouvé » dit où l'on a cherché.

**Conclusion.** Les ordres de grandeur se recoupent à 0,2 point près.

**Pages consultées** le 26/12/2026 : la BDM de l'Insee, l'Insee Première n° 2105.

## Mises à jour

Aucune.

## Relecture

- [x] Les chiffres clés et quelques points des séries recalculés hors du script.
- [x] Chaque « À savoir » relu en français et en anglais.
- [x] La licence de chaque source : celle des autres pages du même producteur dans le kit.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
