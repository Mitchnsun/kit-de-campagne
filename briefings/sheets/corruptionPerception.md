# `corruptionPerception` · La corruption perçue (saisie à la main)

**Vérifiée le 25/11/2026** : chaque valeur lue dans le classeur de Transparency International ; double vérification ci-dessous.

| Champ | Valeur |
| --- | --- |
| Indicateur | `corruptionPerception`, dossier « Institutions » (`institutions`), page de type série, demande du PO du 25/11/2026 |
| Données | `briefings/manual/corruptionPerception.json`, saisi à la main le 2026-11-25, valeurs relues à la source le 2026-12-01 |
| Sources | Transparency International, Corruption Perceptions Index 2025 (publié le 10/02/2026, « EMBARGOED UNTIL 10.02.2026 »), https://www.transparency.org/fr/cpi/2025, classeur https://images.transparencycdn.org/images/CPI2025_Results.xlsx (feuilles « CPI Timeseries 2012 - 2025 », « CPI 2025 Regional Averages », « Significant Changes since 2012 », « CPI2025 ») et note de méthode (CPI-2025-Methodology.zip). Licence CC BY-ND 4.0 : la FAQ demande de créditer « CONTENT TITLE (YEAR) by Transparency International is licensed under CC-BY-ND 4.0 » avec un lien, sans remanier le contenu ; les notes sont reprises telles quelles |
| Séries | `france` : note de la France sur 100, 2012-2025, 14 points ; `westernEurope` : moyenne de la région « WE/EU » (Europe de l'Ouest et Union européenne, 31 pays en 2025), 2016-2025, au centième, comme le classeur la donne (entière de 2023 à 2025) |
| Série `rank` | Rang de la France publié, 2012-2025, 14 points, sans recalcul (licence CC BY-ND 4.0) : 2017-2025 dans la feuille « CPI Timeseries 2012 - 2025 » (colonnes « Rank 20XX », ligne 84 ; pas de colonne de rang avant 2017) ; 2012-2016 dans la feuille « CPI Historical » du même classeur (colonne « Rank », lignes 781 à 785). Rangs communs aux deux feuilles de 2017 à 2024 : identiques. Nombre de pays classés (lignes de « CPI Historical » avec un rang) : 176 en 2012, 177 en 2013, 175 en 2014, 168 en 2015, 176 en 2016, 180 de 2017 à 2024, 182 en 2025 |
| Chiffre clé | 66 sur 100 en 2025, en baisse (67 en 2024) |
| Règles | Depuis 2012 seulement : la note de méthode et la FAQ disent les notes d'avant 2012 non comparables. La moyenne régionale avant 2016 n'est pas dans le classeur |
| Première édition | La prochaine Release qui suit le merge de la PR de l'app |

## « À savoir »

1. Une perception, pas un décompte : page de l'indice (« perceived levels of public sector corruption ») et note de méthode (enquêtes auprès d'experts et de dirigeants d'entreprise).
2. 27e sur 182, 66 sur 100, plus basse note depuis 2012, « Decliner », −6 depuis 2022 : feuilles « CPI2025 » (rang 27, 182 pays et territoires), « CPI Timeseries » et « Significant Changes since 2012 » (« -6 since 2022 », « Decliner »).
3. Comparables depuis 2012 seulement : FAQ (« Only CPI results from 2012 onwards can be compared ») et note de méthode.
4. Le rang est celui publié par Transparency International (sans recalcul) et dépend du nombre de pays classés : feuilles « CPI Timeseries 2012 - 2025 » et « CPI Historical ».

## Double vérification

Faite le 25/11/2026 par un agent Claude (modèle Sonnet) qui a décompressé le classeur (format OOXML strict) et lu sa note de méthode.

| Élément | Valeur du fichier | Valeur trouvée | Source | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé | 66 (2025) | 66, rang 27 sur 182 | « CPI Timeseries », D84 ; « CPI2025 », E31 | Conforme |
| `france` 2012-2025 | 14 valeurs | 14 valeurs identiques | « CPI Timeseries », ligne 84 | Conforme |
| `westernEurope` 2016-2025 | 10 valeurs | identiques au centième ; entières en 2023-2025 dans le classeur | « CPI 2025 Regional Averages », ligne 10 | Conforme |
| −6 depuis 2022, « Decliner » | — | « -6 since 2022 », « Decliner » | « Significant Changes since 2012 », ligne 18 | Conforme |
| Publication | 10/02/2026 | « EMBARGOED UNTIL 10.02.2026 » | classeur | Conforme |
| Licence | CC BY-ND 4.0 | « Creative Commons Attribution-NoDerivs 4.0 » | FAQ | Conforme |

**Conclusion.** Toutes les valeurs conformes ; la moyenne régionale a une précision inégale (entière de 2023 à 2025), reprise telle quelle.

### Double vérification du rang (20/12/2026)

Faite le 20/12/2026 par un agent Claude (modèle Sonnet), sans passer par le classeur CPI2025_Results.xlsx : pages de Transparency International, articles de la presse française, Trésor, Wikipédia.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Rang 2025 | 27 | 27 sur 182, note 66 (−1 sur un an) | https://www.transparency.org/en/countries/france | Conforme |
| Rang 2024 | 25 | 25e sur 179 (site agrégateur ; TI : 180 pays) | geofactbook.com (recherche web), https://tradingeconomics.com/france/corruption-rank (27 en 2025, « up from 25 ») | Conforme (rang) ; le nombre de pays d'un agrégateur n'est pas celui de la note |
| Rang 2023 | 20 | 20e sur 180, note 71 | transparency.org (résultat de recherche, CPI 2023) | Conforme |
| Rang 2018 | 21 | 21e, note 72 (les États-Unis 22e, 71) | https://www.npr.org/2019/01/29/689639808/u-s-slips-in-annual-global-corruption-rankings | Conforme |
| Rang 2015 | 23 | 23e | Trésor, https://www.tresor.economie.gouv.fr (CPI 2015) | Conforme |
| Rang 2013 | 22 | 22e, note 71 (« comme en 2012 ») | Transparency International France, rapport 2013 (https://www.coordinationsud.org/wp-content/uploads/rapport2013_transparency_france_031213.pdf) | Conforme |
| Rang 2012 | 22 | 22e, note 71 | https://www.economiematin.fr/?p=23625 ; https://www.transparency.org/en/news/in-frances-fight-against-corruption-every-signature-counts (71) | Conforme |
| Rang 2014 | 27 | 26e, ex aequo avec le Qatar (et l'Estonie), note 69, dans la publication de décembre 2014 | https://www.lettredesreseaux.com/P-1008-455-A1-classement-mondial-de-l-indice-de-perception-de-la-corruption-2014.html ; table TI 2014 citée par une recherche web | Écart : 27 dans le classeur 2025 (« CPI Historical »), 26 dans l'édition 2014 ; explication probable : rang départagé à égalité de note, non confirmée |
| Nombre de pays | 176 (2012), 175 (2014), 180 (2017-2024), 182 (2025) | 175 en 2014 ; 182 en 2025 ; 180 en 2023 ; 2012 non précisé | https://www.transparency.org/en/countries/france ; recherche web sur la brochure 2014 | Conforme (2014, 2023, 2025) ; 2012, 2013, 2015, 2016, 2017-2022 : non trouvé hors classeur |
| 4e note (méthode, nombre de pays) | rang dépend du nombre de pays classés | cohérent avec les nombres ci-dessus | idem | Conforme |

**Conclusion.** Sept rangs sur huit recoupés sont conformes ; le rang 2014 est 27 dans le classeur et 26 (à égalité) dans la publication de l'époque, à trancher par l'orchestrateur (note possible : « rang publié en 2014 : 26 »).

**Pages consultées** le 20/12/2026 : transparency.org (page France, 2012), economiematin.fr, lettredesreseaux.com, tradingeconomics.com, npr.org, coordinationsud.org (rapport TI France 2013) ; brochure 2014 (kpk-rs.si, slideshare, UNT) inaccessible (503, vide).

### Arbitrage de l'écart de 2014 (20/12/2026)

Le classeur de l'édition 2014 de Transparency International (https://images.transparencycdn.org/images/CPI2014_Results.xlsx, feuille « CPI 2014 », colonne « Country Rank ») donne à la France le rang 27, à égalité avec l'Estonie et le Qatar (note 69), comme le classeur de 2025. La presse de 2014 écrit 26e. **Écart expliqué** : le fichier garde le rang du producteur, 27.

## Mises à jour

- **28/12/2026** : valeurs relues dans le classeur CPI2025_Results.xlsx de Transparency International (note, rang 2012-2025, moyenne « WE/EU » 2016-2025, baisse significative depuis 2022, nombre de pays classés) : identiques ; aucune édition plus récente. Date de récupération au 28/12/2026.
- **01/12/2026** : valeurs relues à la source, date de récupération au 01/12/2026.
- **20/12/2026** : ajout de la série `rank` (rang publié, 2012-2025), lue dans le classeur CPI2025_Results.xlsx ; note sur le nombre de pays classés ; date de récupération au 20/12/2026.

## Relecture

- [x] Le chiffre clé et chaque point de la série recoupés par un second agent.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
