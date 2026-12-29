# `mediaPluralism` · Le pluralisme des médias (saisie à la main)

**Vérifiée le 20/12/2026** : double vérification sur le web, sans écart non expliqué (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `mediaPluralism`, dossier « Institutions » (`institutions`), page de type série, ticket #766 de l'app |
| Données | `briefings/manual/mediaPluralism.json`, saisi à la main le 2026-12-20 depuis les six rapports pays France (éditions 2021 à 2026) |
| Sources | Centre for Media Pluralism and Media Freedom (CMPF, Institut universitaire européen), page https://cmpf.eui.eu/country/france/ (jauges de l'édition 2026) ; rapports pays sur Cadmus : MPM2026 « Monitoring media pluralism in the European Union : results of the MPM2026. Country report : France » (hdl.handle.net/1814/95489, DOI 10.2870/7950107, versé le 29/06/2026) ; MPM2025 « … results of the MPM2025. Country report : France » (1814/92891, DOI 10.2870/3081591, 27/06/2025) ; MPM2024 « Monitoring media pluralism in the digital era : application of the media pluralism monitor in the European member states and in candidate countries in 2023. Country report : France » (1814/77001, DOI 10.2870/37291, 27/06/2024) ; MPM2023 (… in the year 2022, 1814/75722, DOI 10.2870/646224, 30/06/2023) ; MPM2022 (… in the year 2021, 1814/74689, DOI 10.2870/01954, 30/06/2022) ; MPM2021 (… in the year 2020, 1814/71946, DOI 10.2870/77227, 19/07/2021). Licence : Attribution 4.0 International (CC BY 4.0), champ `dc.rights.license` de chaque notice Cadmus sauf MPM2021 (champ vide) ; usage commercial permis avec mention de la source |
| Séries | `overall` : risque global en %, 2024-2026, 3 points (publié dans le rapport de 2024 : « On average, the risk level is “medium”, with a 42 % score » ; jauge « 46 % » des rapports 2025 et 2026) ; `marketPlurality` : risque du domaine « Market Plurality » en %, 2021-2026, 6 points. Période = année de l'édition (MPM2023 → `2023`), qui porte sur les données de l'année précédente |
| Chiffre clé | 46 % en 2026 (`overall`), stable (46 % en 2025) |
| Règles | Un risque : 0 % = aucun risque, 100 % = risque maximal, plus bas = mieux. Pas de moyenne calculée : les rapports 2021, 2022 et 2023 ne donnent que les quatre domaines, donc `overall` commence en 2024. Rupture en 2025 (voir ci-dessous). Éditions avant 2021 non lues |
| Première édition | `kit-france-AAMM-NNNN` à la prochaine Release |

Valeurs par édition (domaines lus dans le titre de chaque section du rapport de l'édition ; 2025 et 2026 dans la jauge de la section) :

| Édition | Protection fondamentale | Pluralité du marché | Indépendance politique | Inclusion sociale | Global publié |
| --- | --- | --- | --- | --- | --- |
| 2021 | 41 | 58 | 27 | 37 | non publié |
| 2022 | 34 | 52 | 29 | 31 | non publié |
| 2023 | 31 | 54 | 36 | 31 | non publié |
| 2024 | 36 | 65 | 38 | 29 | 42 |
| 2025 | 38 | 65 | 41 | 41 | 46 |
| 2026 | 40 | 71 | 39 | 34 | 46 |

Les domaines autres que le marché ne sont pas dans les séries (le registre n'en a que deux) ; ils servent à la vérification (moyenne des quatre : 46 en 2026, 46 en 2025 et 42 en 2024, comme le global publié).

Points d'attention :

- **Rupture de 2025** : l'édition 2025 passe de trois niveaux (bas 0 à 33 %, moyen 34 à 66 %, haut 67 à 100 %) à six niveaux (très bas 0-16, bas 17-33, moyen-bas 34-50, moyen-haut 51-66, haut 67-83, très haut 84-100) et refond le rapport ; le CMPF parle d'un passage « from percentage-based risk reporting to risk-band reporting ». Les pourcentages restent publiés. `breaks: ["2025"]` sur les deux séries. Chaque édition ajuste aussi le questionnaire (« scores may not be fully comparable with those in the previous editions », rapports 2021 à 2024).
- **Écart dans le rapport 2025** : la section « Market Plurality » donne 65 % (jauge, et moyenne des cinq indicateurs 45, 86, 75, 48, 70 = 64,8), mais le graphique en arbre de la section « In-depth results » (p. 10) donne 62 %. Retenu : 65 %, la valeur de la section du domaine (bande « moyen-haut » dans les deux cas). Les autres domaines concordent (38, 41, 41). La moyenne des quatre vaut 46 avec l'une ou l'autre valeur.
- **Écart dans le rapport 2022** : le titre de la section « Political Independence » dit 29 % et le texte « 28 %, up 1 point » ; retenu 29 % (titre, et « up 7 points to 36 % » du rapport 2023). Sans effet sur les séries.
- **Rang** : les rapports 2025 et 2026 affichent « RANKING » (12 sur 32 en 2025, 11 sur 27 en 2026), sur des ensembles de pays différents : pas de série `rank` (le registre n'en a pas) ; le rang 2026 est cité dans une note comme publié par le CMPF.

## « À savoir »

1. Un risque, pas une liberté, moyenne de quatre domaines, édition portant sur l'année précédente. Source : page France du CMPF (https://cmpf.eui.eu/country/france/, quatre domaines et « Risk score ») ; rapport 2024, § « On average, the risk level is “medium”, with a 42 % score » ; rapport 2024 (échelle 0 à 100 %, « The Calculation of Risk ») ; notice Cadmus MPM2026 (« for the year 2025 »).
2. 46 % global en 2026 (« medium-low »), marché 71 % (« high ») contre 65 % en 2025 et 58 % en 2021, rang 11/27. Source : rapport MPM2026 (jauges p. 5 et 18, p. 10, « ranking: 11/27 ») ; rapports MPM2025 (p. 21) et MPM2021 (§ 3.2, « 58 % »).
3. Passage à six niveaux en 2025, questionnaire ajusté chaque année. Source : rapport MPM2025 § 1 (« Note from the MPM team ») ; avertissements des rapports 2021 à 2024.
4. Global publié seulement depuis 2024 dans les rapports France lus, pas de moyenne calculée. Source : rapports MPM2021 à MPM2023 (sommaires : quatre domaines seulement) et MPM2024 (« On average … 42 % »).

## Double vérification

Faite le 20/12/2026 par un agent Claude (modèle Sonnet) qui cherche sur le web, sans passer par les PDF des rapports France de Cadmus : page pays du CMPF, rapports généraux (« general report ») des éditions 2024, 2025 et 2026, version française du rapport France 2024, copie HAL du rapport France 2022, rapports sur l'État de droit de la Commission européenne (2025 et 2026).

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé : risque global 2026 | 46 %, « moyen-bas » | 46 %, « Medium-low risk » | https://cmpf.eui.eu/country/france-2026/ (la page https://cmpf.eui.eu/country/france/ renvoie une erreur 500 ce jour) | Conforme |
| Domaines 2026 | 40, 71, 39, 34 | 40, 71, 39, 34 | https://cmpf.eui.eu/country/france-2026/ | Conforme |
| `marketPlurality` 2026 | 71 | 71 %, « risque accru » | https://cmpf.eui.eu/country/france-2026/ ; Commission, chapitre France 2026 (SWD(2026) 910), § III : « reports an increased risk of 71% for market plurality », renvoi au rapport pays p. 18 : https://commission.europa.eu/document/download/e6577383-66c2-48d2-8a2e-d029d254a4ec_en?filename=Country+chapter+-+France+-+EN.pdf | Conforme |
| `marketPlurality` 2025 : 65 ou 62 | 65 (retenu) | 65 %, « medium-high » ; passage de « medium-high » à « high » en 2026 | Commission, chapitre France 2025 (SWD(2025) 910), § III : « medium-high risk of 65% for market plurality », renvoi au rapport pays p. 21 (section du domaine) : https://www.parlament.gv.at/dokument/XXVIII/EU/28093/imfname_11496677.pdf ; page France 2026 du CMPF (« from Medium-High last year to High this year ») ; rapport général MPM2026 (France parmi cinq pays passés de « medium-high » à « high » en marché) : https://cadmus.eui.eu/server/api/core/bitstreams/4976bd05-4948-42b7-9552-a195bad23b68/content | Conforme (65 confirmé par la Commission, qui cite la page de la section du domaine ; le 62 du graphique p. 10 n'apparaît dans aucune autre source) |
| `marketPlurality` 2024 | 65 | 65 %, hausse de 11 points, « risque moyen » (près de « élevé ») ; la Commission 2025 le rappelle : « equivalent to the 65% recorded in 2024 » | Rapport France MPM2024 en français (diffusé par l'équipe nationale) : https://alanouakrat.eu/wp-content/uploads/2024/09/france_results_mpm_2024_french_cmpf_def.pdf ; Commission 2025 (ci-dessus) | Conforme |
| `marketPlurality` 2023 | 54 | 54 % déduit : « augmente de 11 points pour atteindre 65 % » en 2024 | Rapport France MPM2024 en français (ci-dessus) | Conforme (valeur déduite, 65 - 11) |
| `marketPlurality` 2022 | 52 | 52 %, « medium risk », « down 6 points » | Rapport France MPM2022, copie HAL : https://hal.science/hal-03710997v1/file/MPM%202022%20France%20Report.pdf | Conforme |
| `marketPlurality` 2021 | 58 | 58 % déduit : 52 % en 2022 « down 6 points » | Même rapport HAL, § résultats (comparaison des scores 2020 et 2021 des données) | Conforme (valeur déduite, 52 + 6) |
| `overall` 2024 | 42 | 42 %, « moyen » : « En moyenne, le niveau de risque est "moyen", avec un score de 42 % » ; domaines 36, 65, 38, 29 | Rapport France MPM2024 en français (ci-dessus) | Conforme |
| `overall` 2025 | 46 | France classée « medium-low » (34 à 50 %) parmi les États membres ; 46 non lu en chiffre dans une autre source | Rapport général MPM2025 : https://cic.periodistes.cat/wp-content/uploads/2026/02/MMP_CMPF_GeneralReport_2025.pdf | Conforme pour la bande ; chiffre exact non trouvé (cherché : rapport général 2025, Commission 2025, page CMPF 2025 absente, 404) |
| Rupture 2025 (trois à six niveaux) | oui | Le rapport général 2025 passe à six niveaux (« medium-low », « medium-high »…) | Rapport général MPM2025 (ci-dessus) ; recherche sur le site du CMPF (« Press under pressure ») | Conforme |
| « À savoir » 1 : un risque, quatre domaines, année précédente | oui | Page France 2026 : quatre domaines et « Risk score » ; rapport général MPM2026 : « for the year 2025 » ; rapport général MPM2025 : « for the year 2024 » | Pages ci-dessus | Conforme |
| « À savoir » 2 : rang 11/27 | 11 sur 27 | Rapport général MPM2026 : France dans les six pays « medium-low » ; rang 11 non retrouvé | Rapport général MPM2026 ; page France 2026 | Conforme par calcul (20/12/2026, agent navigateur : recalculé sur les pages pays du CMPF des 27, France 11e, moyenne UE 49,07) ; non trouvé en texte (rang absent de la page pays, du rapport général et de la Commission) |
| « À savoir » 3 : questionnaire ajusté chaque année | oui | Rapport général MPM2026 : modifications méthodologiques ayant fait baisser le risque d'un indicateur en France ; avertissement de non-comparabilité du CMPF | Rapport général MPM2026 (ci-dessus) | Conforme |
| « À savoir » 4 : global publié depuis 2024 | oui | Rapport France MPM2024 donne 42 % ; moyenne des quatre domaines 2023 = (31+54+36+31)/4 = 38, que la base du CMPF affiche aussi selon un résumé de recherche non vérifié | Rapport France MPM2024 en français | Conforme |
| Licence | CC BY 4.0 | CC BY 4.0 dans les rapports généraux 2025 et 2026 | Rapports généraux MPM2025 et MPM2026 (ci-dessus) | Conforme |
| Date de publication | 2026-06-29 | Rapport général « Report June 2026 » ; dépôt Cadmus du rapport pays le 29/06/2026 | Rapport général MPM2026 | Conforme (jour exact non recoupé) |

Verdicts : un « Écart » non expliqué bloque l'entrée de l'indicateur dans une édition. « Non trouvé » dit où l'on a cherché.

**Conclusion.** Tous les chiffres recoupés concordent, dont les 65 % de 2025 (retenus par la Commission, qui cite la section du domaine), le rang 11/27 est confirmé par un calcul sur les 27 pages pays ; seul le chiffre exact de 46 % en 2025 restent sans seconde source.

**Pages consultées** (20/12/2026) : https://cmpf.eui.eu/country/france-2026/ ; https://cmpf.eui.eu/country/france/ (erreur 500) ; https://cmpf.eui.eu/country/france-2025/ (404) ; rapports généraux MPM2025 et MPM2026 ; chapitres France du rapport sur l'État de droit 2025 et 2026 (Commission européenne) ; rapport France MPM2024 en français (alanouakrat.eu) ; rapport France MPM2022 (HAL).

## Mises à jour

- **28/12/2026** : les six rapports pays de Cadmus (2021 à 2026 ; versions françaises pour 2023 à 2026) et la page France 2026 du CMPF relus : identiques. Le 46 % de 2025 et le rang 11 sur 27 de 2026, sans seconde lecture le 20/12, sont lus dans les jauges des rapports 2025 et 2026. Aucune édition plus récente. Date de récupération au 28/12/2026.

## Relecture

- [ ] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script.
- [ ] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [ ] La licence de chaque source vérifiée, et la mention qu'elle demande.
- [ ] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
