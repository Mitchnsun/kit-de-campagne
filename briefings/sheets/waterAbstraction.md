# `waterAbstraction` · Les prélèvements d'eau

**Vérifiée le 20/12/2026** : double vérification sur le web contre une autre publication (le SDES), sans écart non expliqué (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `waterAbstraction`, dossier « Écologie » (`ecology`), page de type série, recherche « eau et plastique » du 20/12/2026 |
| Données | `briefings/data/waterAbstraction.json`, écrit par `yarn briefings waterAbstraction` le 2026-12-20 |
| Sources | Eurostat, « Annual freshwater abstraction by source and sector » (`env_wat_abs`), https://ec.europa.eu/eurostat/databrowser/view/env_wat_abs/default/table?lang=fr ; API https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/env_wat_abs?format=JSON&lang=fr&geo=FR&wat_src=FRW&unit=MIO_M3&wat_proc=ABST (puis `ABS_ELC_CL`, `ABS_PWS`, `ABS_AGR`, `ABS_IND`) ; politique de réutilisation d'Eurostat (mention de la source) |
| Séries | Eaux douces (de surface et souterraines), France, en milliards de m³ (Eurostat les donne en millions), 2000 à 2023, 24 points chacune : `total` (`ABST`, prélèvements bruts), `cooling` (`ABS_ELC_CL`, refroidissement des centrales), `drinking` (`ABS_PWS`, approvisionnement public en eau), `agriculture` (`ABS_AGR`, agriculture, sylviculture et pêche), `manufacturing` (`ABS_IND`, industries manufacturières) ; rupture (`b`) : agriculture 2008 ; valeurs estimées (`e`) par Eurostat pour l'industrie de 2000 à 2009 ; mise à jour d'Eurostat du 16/09/2026 |
| Chiffre clé | 23,4 Md m³ en 2023, en baisse (24,3 en 2022) |
| Règles | Les années avant 2000 sont écartées (la série de l'industrie passe de 3,7 à 2,4 Md m³ entre 1999 et 2000, et celle du total a des années manquantes) ; le script échoue sur un autre jeu de données (début du libellé), une réponse manquante, une année manquante, une série qui ne couvre pas les années du total ou une valeur hors de 0,1 à 60 Md m³. Les usages ne s'additionnent pas au total (1,1 milliard de m³ de différence en 2023, 23,391 contre 22,274 pour les quatre usages : les prélèvements qu'Eurostat ne range dans aucune des quatre séries) |
| Première édition | La prochaine édition du kit |

## « À savoir »

1. 23,4 Md m³ en 2023, 32,7 en 2000 : lus dans `briefings/data/waterAbstraction.json`.
2. 13,1 (refroidissement), 5,3 (approvisionnement public en eau, l’intitulé d’Eurostat) et 2,9 (agriculture) Md m³ en 2023 : lus dans le fichier. Plus de 95 % de l'eau prélevée pour le refroidissement des centrales est rendue au milieu ; pour l'agriculture, l'essentiel est absorbé par les plantes ou évaporé : SDES, « Les prélèvements d'eau douce par usage en France en 2023 », publié le 17/07/2026, lu le 20/12/2026, https://www.statistiques.developpement-durable.gouv.fr/les-prelevements-deau-douce-par-usage-en-france-en-2023 .
3. Le total du SDES, 29,4 Md m³ en 2023 (France métropolitaine : 28,9), dont 5,8 pour l'alimentation des canaux en métropole, hors production hydroélectrique : même page du SDES.
4. Les drapeaux `b` et `e` : réponse de l'API d'Eurostat, repris dans la rupture de série de l'agriculture et dans la note de la page.

## Double vérification

Faite le 20/12/2026 par un agent Claude (modèle Sonnet) qui cherche sur le web, sans passer par le script : la publication du SDES sur les prélèvements de 2023, une autre source que l'API d'Eurostat (les deux produits partent toutefois des déclarations de la France).

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Refroidissement des centrales, 2023 | 13,07 Md m³ | 13,1 Md m³ (France métropolitaine, 45 % du total du SDES) | SDES, page citée plus haut | Conforme |
| Eau potable, 2023 | 5,28 Md m³ | 5,1 Md m³ (17,6 %) | Idem | Écart expliqué : le SDES est un champ un peu différent (métropole, hors production hydroélectrique, estimations du SDES) |
| Agriculture, 2023 | 2,92 Md m³ | 2,8 Md m³ (9,8 %, surtout l'irrigation) | Idem | Écart expliqué : même raison |
| Industrie, 2023 | 1,00 Md m³ (manufacturière seule) | 2,1 Md m³ (« industrie et autres activités économiques ») | Idem | Écart expliqué : le SDES regroupe aussi l'extraction, les services et la construction ; Eurostat les sépare |
| Total, 2023 | 23,39 Md m³ | 29,4 Md m³, dont 5,8 de canaux ; 29,4 - 5,8 = 23,6 | Idem | Écart expliqué : le SDES compte l'alimentation des canaux, et l'outre-mer |

Verdicts : un « Écart » non expliqué bloque l'entrée de l'indicateur dans une édition. « Non trouvé » dit où l'on a cherché.

**Conclusion.** Les trois principaux usages d'Eurostat et ceux du SDES se recoupent à 0,2 Md m³ près, et le total se réconcilie une fois les canaux retirés.

**Pages consultées** le 20/12/2026 : la page du SDES ci-dessus ; l'API d'Eurostat pour `env_wat_abs`.

## Mises à jour

Aucune.

## Relecture

- [x] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée, et la mention qu'elle demande : celle des autres jeux d'Eurostat du kit.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.

## Relecture au navigateur (20/12/2026)

Les valeurs de 2023 ont été relues dans l'API JSON d'Eurostat (mise à jour du jeu de données : 16/09/2026) : total 23 390,89 millions de m³, refroidissement pour l'électricité 13 068,55, approvisionnement public en eau 5 276,83, agriculture, sylviculture et pêche 2 924,08. L'usage nommé « eau potable » jusque-là s'appelle désormais, comme chez Eurostat, l'approvisionnement public en eau.
