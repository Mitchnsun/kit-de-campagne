# `pressFreedom` · La liberté de la presse (saisie à la main)

**Vérifiée le 20/12/2026** : chaque valeur relue dans les fichiers CSV annuels de RSF ; double vérification ci-dessous (20/12/2026), trois éléments non trouvés.

| Champ | Valeur |
| --- | --- |
| Indicateur | `pressFreedom`, dossier « Institutions » (`institutions`), page de type série, ticket #766 de l'app |
| Données | `briefings/manual/pressFreedom.json`, saisi à la main le 2026-12-20 depuis les CSV annuels de RSF |
| Sources | Reporters sans frontières, « Classement mondial de la liberté de la presse 2026 », pages https://rsf.org/fr/classement et https://rsf.org/en/index, fichiers https://rsf.org/sites/default/files/import_classement/AAAA.csv (AAAA = 2002 à 2026 ; il n'y a pas de 2011, l'édition 2011-2012 est dans 2012.csv), méthode https://rsf.org/en/methodology-used-compiling-world-press-freedom-index-2026. Date de publication : 30/04/2026, d'après l'en-tête `last-modified` du fichier 2026.csv (la page ne l'indique pas) |
| Séries | `rank` : rang de la France publié, 24 points, 2002-2026 (sans 2011 : l'édition 2011-2012 est à 2012), colonne « Rank N » (2002-2021) puis « Rank » ; `breaks` 2013 et 2022. `score` : score global sur 100, 5 points, 2022-2026, colonne « Score » (« Score 2025 », « Score 2026 »). `economic` : colonne « Economic Context », 5 points, 2022-2026 |
| Chiffre clé | `rank` 2026 : 25, stable (25 en 2025) |
| Règles | Rien d'écarté. Le rang dans l'UE27 est calculé par le jeu, il n'entre dans aucune série |
| Première édition | à renseigner |

## Licence

Les mentions légales (https://rsf.org/en/node/79140) interdisent de reproduire le texte du site sans accord écrit préalable de RSF. La page de méthode porte une mention Creative Commons contradictoire (« BY-NC » dans l'intitulé, « Attribution – No Derivatives » dans le texte). Aucune licence propre aux fichiers CSV n'est trouvée : citation du rang et du score avec la source, `citation-only`. Usage non commercial exigé par la mention CC : le jeu est gratuit avec achats intégrés qui n'ouvrent jamais de données, mais la demande d'accord à RSF reste prudente.

## « À savoir »

1. Rang 2026 : 25e sur 180, score 76,68 ; 139 pays classés en 2002. Source : fichiers 2002.csv et 2026.csv, https://rsf.org/en/index.
2. Trois méthodes : jusqu'en 2012 (note de 0 à plus de 100, échelle inversée), 2013-2021, depuis 2022 (score sur 100, cinq indicateurs) ; l'édition 2011-2012 est à 2012. Source : fichiers CSV de chaque période (échelles différentes) et https://rsf.org/en/methodology-used-compiling-world-press-freedom-index-2026.
3. Indicateur économique : contraintes liées aux politiques publiques, aux annonceurs et aux propriétaires de médias ; France 68,87 (2023, 25e) puis 61,43 (2026, 28e). Source : méthode ci-dessus ; colonnes « Economic Context » et « Rank_Eco ».
4. Rang UE27 : 15e en 2026, calculé par le jeu sur les rangs publiés dans 2026.csv ; non publié par RSF.

## Double vérification

Faite le 20/12/2026 par un agent Claude (modèle Sonnet), sans passer par les CSV : pages de RSF (pays, éditions 2002, 2011-2012, 2022, 2023, 2024, 2025, 2026), Wikipédia, presse.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé 2026 | rang 25, stable | 25e sur 180, même rang qu'en 2025 | https://rsf.org/fr/pays/france | Conforme |
| Score 2026 / 2025 | 76,68 / 76,62 | 76,68 / 76,62 | https://rsf.org/fr/pays/france | Conforme |
| Économique 2026 / 2025 | 61,43 / 63,13 | 61,43 (28e) / 63,13 (26e) | https://rsf.org/fr/pays/france | Conforme |
| Rang 2002 | 11 | 11e (score 3,25), 139 pays | https://rsf.org/fr/reporters-sans-frontieres-publie-le-premier-classement-mondial-de-la-liberte-de-la-presse-octobre | Conforme |
| Rang 2007 / 2016 | 31 / 45 | 31e / 45e | https://fr.wikipedia.org/wiki/Libert%C3%A9_de_la_presse_en_France | Conforme |
| Rang 2010 | 44 | 44e (question écrite de l'Assemblée) | https://questions.assemblee-nationale.fr/dyn/13/questions/QANR5L13QE91580.pdf | Conforme (année déduite) |
| Rang 2012 (édition 2011-2012) / 2013 | 38 / 37 | 38e (« de la 44e à la 38e ») / 37e | https://rsf.org/fr/classement-de-la-libert%C3%A9-de-la-presse-20112012 ; recherche web (janvier 2013) | Conforme |
| Rang 2019 | 32 | 32e (score 22,21) | https://fr.wikipedia.org/wiki/Classement_mondial_de_la_libert%C3%A9_de_la_presse | Conforme |
| Rang 2021 / 2022 / 2023 | 34 / 26 / 24 | 34e / 26e / 24e | https://rsf.org/fr/classement-mondial-de-la-liberte-de-la-presse-2022-la-nouvelle-ere-de-la-polarisation-0 ; https://rsf.org/fr/classement-mondial-de-la-libert%C3%A9-de-la-presse-2023-les-dangers-de-l-industrie-du-simulacre | Conforme |
| Rang 2024 / 2025 | 21 / 25 | 21e (« de la 24e à la 21e », AFP) / 25e (recul de 4 places) | https://rsf.org/fr/classement-mondial-rsf-2025-la-fragilisation-%C3%A9conomique-des-m%C3%A9dias-constitue-l-une-des-principales | Conforme |
| Score 2022-2025 | 78,53 ; 78,72 ; 78,65 ; 76,62 | identiques | https://en.wikipedia.org/wiki/Press_Freedom_Index | Conforme |
| Ruptures 2013 et 2022 | `breaks` | méthode à sept critères dès 2013 ; nouvelle méthode en 2022 | https://en.wikipedia.org/wiki/Press_Freedom_Index | Conforme |
| Date de publication | 30/04/2026 | 30.04.2026 | https://rsf.org/fr/classement-mondial-2026-par-r%C3%A9gions-une-d%C3%A9gradation-de-la-libert%C3%A9-de-la-presse-dans-100-pays-sur | Conforme |
| « À savoir » 3 : économique 2023 (68,87, 25e) | 68,87, 25e | 2023 : non trouvé ; 2026 et 2025 conformes | pages RSF 2023 et 2024, recherches web | Non trouvé (2022-2024) |
| « À savoir » 4 : rang UE27 15e | 15e | rang calculé par le jeu, non publié ; rangs UE 2026 non listés sur la page régionale | https://rsf.org/fr/classement-mondial-2026-par-r%C3%A9gions-une-d%C3%A9gradation-de-la-libert%C3%A9-de-la-presse-dans-100-pays-sur | Non trouvé (à recalculer depuis 2026.csv) |
| Licence | pas de licence propre, `citation-only` | aucune licence trouvée hors mentions légales | https://rsf.org/en/node/79140 (non rouvert) | Non trouvé |

**Conclusion.** Tous les chiffres recoupés sont conformes ; restent non trouvés hors CSV l'indicateur économique 2022-2024, le rang UE27 (calculé) et la licence des fichiers.

**Pages consultées** le 20/12/2026 : rsf.org (pays France, éditions citées), fr et en.wikipedia.org, assemblee-nationale.fr.

### Arbitrage (20/12/2026)

Le rang de la France parmi les 27 de l'UE en 2026 a été recalculé sur https://rsf.org/sites/default/files/import_classement/2026.csv (colonne « Rank », les 27 codes ISO des États membres) : 15e. **Conforme** à la note, qui le dit calculé par le jeu.

## Mises à jour

- **28/12/2026** : rangs 2002-2026, scores et indicateur économique 2022-2026, rangs économiques et rang dans l'UE27 relus dans les CSV de RSF : identiques ; aucune édition plus récente. Date de récupération au 28/12/2026.

## Relecture

- [ ] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script.
- [ ] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [ ] La licence de chaque source vérifiée, et la mention qu'elle demande.
- [ ] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
