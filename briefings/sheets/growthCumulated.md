# `growthCumulated` · Le PIB sur la durée

**Vérifiée le 26/12/2026** : sans écart non expliqué (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `growthCumulated`, troisième partie de la page composite `growth`, dossier « Économie et fiscalité » (`economy`), page de type série, recherche « bilan économique » du 26/12/2026 (`research/bilan-economique-2026-12/` dans le dépôt de l'app) |
| Données | `briefings/data/growthCumulated.json`, écrit par `yarn briefings growthCumulated` le 2026-12-26 |
| Sources | Eurostat, « GDP and main components », https://ec.europa.eu/eurostat/databrowser/view/namq_10_gdp/default/table?lang=fr ; `CLV20_MEUR`, `SCA`, `B1GQ` ; mise à jour du 23/12/2026 ; politique de réutilisation d'Eurostat |
| Séries | `france`, `euroArea` (EA20), `germany`, `italy`, `spain` : PIB en volume, trimestriel, 1997-T1 à 2026-T3, indice calculé, base 100 = moyenne des quatre trimestres de 2017 |
| Chiffre clé | 109,6 au 3e trimestre 2026, en baisse (109,9 au trimestre précédent) |
| Règles | La base est une année entière, pour qu'aucun choix de trimestre ne déplace les courbes. Zone euro à 20 pays, champ fixe : à 21, l'indice serait de 112,2 et non 112,1. Aucun cumul par mandat présidentiel : il dépend des dates et des crises de chaque période. Le script échoue sur un trimestre manquant |
| Première édition | La prochaine édition du kit |

## « À savoir »

1. Indices du 3e trimestre 2026 : lus dans le fichier.
2. Hausses 1997-2007 et 2007-2017 : moyennes annuelles des mêmes niveaux d'Eurostat.
3. Définition du PIB total.
4. L'écart avec l'Italie (109,61 et 109,96) : lu dans le fichier.

## Double vérification

Faite le 26/12/2026 par un agent Claude (modèle Sonnet), qui a relevé les chiffres à la source sans le script, puis par la session qui a écrit le script, avec un calcul séparé.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| France, 2017-T2 à 2026-T3 | +9,99 % (Eurostat) | +9,99 % | Insee, BDM 011794860, https://api.insee.fr/series/BDM/V1/data/SERIES_BDM/011794860 | Conforme (Eurostat reçoit les données de l'Insee) |
| Zone euro, 2024-T4 à 2026-T3 | +2,1 % | +2,1 % | recalcul séparé sur les niveaux d'Eurostat | Conforme |

Verdicts : un « Écart » non expliqué bloque l'entrée de l'indicateur dans une édition. « Non trouvé » dit où l'on a cherché.

**Conclusion.** Les niveaux français d'Eurostat sont ceux de l'Insee ; les autres pays n'ont été contrôlés que chez Eurostat.

**Pages consultées** le 26/12/2026 : l'API d'Eurostat, la BDM de l'Insee.

## Mises à jour

Aucune.

## Relecture

- [x] Les chiffres clés et quelques points des séries recalculés hors du script.
- [x] Chaque « À savoir » relu en français et en anglais.
- [x] La licence de chaque source : celle des autres pages du même producteur dans le kit.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
