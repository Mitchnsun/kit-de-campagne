# `gdpPerCapita` · PIB et consommation par habitant

**Vérifiée le 26/12/2026** : sans écart non expliqué (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `gdpPerCapita`, quatrième partie de la page composite `growth`, dossier « Économie et fiscalité » (`economy`), page de type série, recherche « bilan économique » du 26/12/2026 (`research/bilan-economique-2026-12/` dans le dépôt de l'app) |
| Données | `briefings/data/gdpPerCapita.json`, écrit par `yarn briefings gdpPerCapita` le 2026-12-26 |
| Sources | Eurostat, « Purchasing power parities (PPPs), price level indices and real expenditures », https://ec.europa.eu/eurostat/databrowser/view/prc_ppp_ind_1/default/table?lang=fr ; `VI_PPS_EU27_2020_HAB` ; mise à jour du 17/12/2026 ; politique de réutilisation d'Eurostat |
| Séries | PIB (`GDP`) et consommation individuelle effective (`A01`) par habitant, France, zone euro (EA20) et Allemagne, UE27 = 100, 1995 à 2025, 31 points chacune |
| Chiffre clé | 96 en 2025 (provisoire), en baisse (97 en 2024) |
| Règles | Les indices sont repris tels quels, à l'unité. 2024 et 2025 provisoires pour la France et l'Allemagne (drapeau `p`) |
| Première édition | La prochaine édition du kit |

## « À savoir »

1. Lu dans le fichier.
2. Lu dans le fichier ; la définition d'après les métadonnées d'Eurostat (la consommation individuelle effective compte les achats des ménages, des institutions sans but lucratif et des administrations), https://ec.europa.eu/eurostat/cache/metadata/en/prc_ppp_esms.htm .
3. Même page, section 15.2 : les parités servent d'abord à comparer des lieux à un moment donné.
4. Banque mondiale, `NY.GDP.PCAP.PP.KD` (PPA constantes), mise à jour du 16/12/2026 : -2,83 % en 2025, -0,85 % en 2017. Sans l'Irlande : (PIB de la zone - PIB de l'Irlande) / (populations), soit -0,93 % en 2025 et +0,09 % en 2017 ; `NY.GDP.MKTP.PP.KD` et `SP.POP.TOTL`, https://api.worldbank.org/v2/country/FRA;EMU;IRL/indicator/NY.GDP.PCAP.PP.KD?format=json .

## Double vérification

Faite le 26/12/2026 par un agent Claude (modèle Sonnet), qui a relevé les chiffres à la source sans le script, puis par la session qui a écrit le script, avec un calcul séparé.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| France sous la zone euro, 2025 | 96 contre 104 (-7,7 %) | -2,8 % | Banque mondiale, ci-dessus | Écart expliqué : prix et parités de l'année chez Eurostat, constants à la Banque mondiale ; l'« À savoir » le dit |
| France, zone euro, 2017 | 103 et 107 | -0,9 % | Banque mondiale | Écart expliqué, même raison |

Verdicts : un « Écart » non expliqué bloque l'entrée de l'indicateur dans une édition. « Non trouvé » dit où l'on a cherché.

**Conclusion.** Les deux sources donnent le même sens et des ampleurs différentes, que la page annonce.

**Pages consultées** le 26/12/2026 : l'API et les métadonnées d'Eurostat, l'API de la Banque mondiale.

## Mises à jour

Aucune.

## Relecture

- [x] Les chiffres clés et quelques points des séries recalculés hors du script.
- [x] Chaque « À savoir » relu en français et en anglais.
- [x] La licence de chaque source : celle des autres pages du même producteur dans le kit.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
