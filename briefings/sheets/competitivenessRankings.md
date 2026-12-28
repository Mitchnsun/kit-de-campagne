# `competitivenessRankings` · La France dans les classements de compétitivité et d'innovation (saisie à la main)

**Vérifiée le 20/12/2026** : double vérification sur le web, sans écart non expliqué (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `competitivenessRankings`, dossier « Économie » (`economy`), page de type série, ticket #766 de l'app |
| Données | `briefings/manual/competitivenessRankings.json`, saisi à la main le 2026-12-20, valeurs lues dans les documents des producteurs (voir « Sources ») |
| Sources | 1. IMD World Competitiveness Center, « IMD World Competitiveness Ranking 2026 » (édition de juin 2026, communiqué du 18/06/2026), page https://www.imd.org/centers/wcc/world-competitiveness-center/rankings/world-competitiveness-ranking/ , livret https://imd.widen.net/content/soqks0qkhi/pdf/Booklet_WCY_2026.pdf (172 pages, ISSN 1026-2628). 2. OMPI (WIPO), « Global Innovation Index 2026: Powering entrepreneurs at the frontier of science » (publié le 29/09/2026, communiqué PR/2026/959), page https://www.wipo.int/web-publications/global-innovation-index-2026/en/gii-2026-results.html , fiche France https://www.wipo.int/edocs/gii-ranking/2026/fr.pdf |
| Séries | `imd` : rang de la France au IMD World Competitiveness Ranking, 2016-2026, 11 points ; `gii` : rang de la France au Global Innovation Index, 2018-2026, 9 points. Unité `rank`, annuelles |
| Chiffre clé | `imd` 2026 : 36e (32e en 2025), le rang augmente donc `up` |
| Règles | Rangs publiés seulement, aucun rang calculé. Pas de `breaks` : ni l'IMD ni l'OMPI ne déclarent de rupture de méthode ; l'OMPI avertit seulement, chaque année, que « data availability and changes to the GII model framework influence year-on-year comparisons ». Le nombre d'économies change (IMD : 63 en 2020, 64 en 2021, 67 en 2024, 69 en 2025, 70 en 2026 ; GII : 131 en 2020, 132 en 2021, 133 en 2024, 139 en 2025 et 2026), ce que dit la note 1 |
| Première édition | La prochaine Release qui suit le merge de la PR de l'app |

## Origine de chaque série

**`imd`** (rang sur l'ensemble des économies classées) :

| Période | Rang | Document lu |
| --- | --- | --- |
| 2026 | 36 | Livret IMD 2026, p. 66 (« 2026 Overall Results », 70 économies, score 66,75, −4) et tableau « Factor Rankings: Five-year Overview » |
| 2025 | 32 | Livret IMD 2025 (« 2025 IMD WCY Booklet FINAL », copie CEDA https://www.ceda.com.au/getmedia/f3d1ba13-0a29-4c41-9cf2-c9376ebffd2d/2025-IMD-WCY-Booklet-FINAL.pdf : 69 économies, score 69,93) et tableau quinquennal du livret 2026 |
| 2022-2024 : 28, 33, 31 | | Tableau quinquennal du livret 2026 (2022-2026 : 28, 33, 31, 32, 36) et livret 2024 (copie https://km.fti.or.th/wp-content/uploads/2024/06/Booklet-World-Competitiveness-2024-by-IMD.pdf, 2020-2024 : 32, 29, 28, 33, 31 ; 67 économies) |
| 2020-2021 : 32, 29 | | Livret 2024 (tableau 2020-2024) ; classement 2021 de l'IMD (copie CEDA https://cedakenticomedia.blob.core.windows.net/cedamediatest/kentico/media/researchcataloguedocuments/pdfs/wcy2021_imd-ranking_2021.pdf : « (32) France 29 », 64 économies) ; classement 2020 (« (31) France 32 », 63 économies) |
| 2016-2019 : 32, 31, 28, 31 | | « IMD World Competitiveness Yearbook 2020 », extrait d'échantillon des tableaux statistiques, copie https://nonews.co/wp-content/uploads/2021/03/WCY2020.pdf, tableau « Factor Rankings - 5 years overview » (2016-2020 : 32, 31, 28, 31, 32). 2019 et 2020 recoupés avec le classement 2020 (« (31) France 32 ») ; 2018 recoupé hors du fichier avec Business France |

Les copies ci-dessus sont celles de documents IMD hébergées ailleurs que sur imd.org (les livrets d'avant 2026 ne sont plus en ligne chez l'IMD) : à confirmer par la double vérification. Rangs du livret 2026 (tableau quinquennal, 2022-2026) : économie 17, 24, 29, 21, 26 ; efficacité de l'État 40, 47, 43, 47, 52 ; efficacité des entreprises 35, 39, 32, 40, 44 ; infrastructures 15, 17, 21, 18, 18. Allemagne 23e en 2026 (73,64).

**`gii`** : fiches « France ranking in the Global Innovation Index » de l'OMPI, https://www.wipo.int/edocs/gii-ranking/<année>/fr.pdf pour 2021 à 2026 (la fiche 2020 : https://www.wipo.int/edocs/pubdocs/en/wipo_pub_gii_2020/fr.pdf). Tableau de la fiche 2026 (2020-2026) : 12, 11, 12, 11, 12, 13, 13 ; 2018 et 2019 : tableau de la fiche 2020 (« Rankings of France (2018-2020) » : 16, 16, 12), 2019 reconfirmé par la fiche 2021 (16). Économies classées : 131 (2020), 132 (2021-2023), 133 (2024), 139 (2025-2026). 2026 : 13e sur 139, intervalle de confiance du rang de 12 à 14, 12e des 54 économies à revenu élevé, 8e des 39 économies d'Europe. Allemagne 11e (communiqué de l'OMPI du 29/09/2026 et page des résultats).

## Licences et conditions de réutilisation

- **OMPI** : l'édition 2026 du Global Innovation Index est publiée sous licence **CC BY 4.0** (couverture du résumé https://www.wipo.int/edocs/pubdocs/en/wipo-pub-2000-2026-exec-en-global-innovation-index-2026.pdf : « Attribution 4.0 International (CC BY 4.0) », « The CC license does not apply to non-WIPO content in this publication »). Usage commercial permis avec mention de l'OMPI et des modifications. Les rangs sont des données de l'OMPI : la licence suffit. Le registre dit `citation-only`, ce qui est plus prudent que nécessaire : il peut passer à CC BY 4.0, avec la mention « WIPO, Global Innovation Index 2026 (CC BY 4.0) ». Les fiches France des éditions antérieures n'affichent pas de licence : même régime de publication de l'OMPI, non relevé édition par édition.
- **IMD** : © 2026 IMD, tous droits réservés (livret, p. 2). Pas de licence ouverte : le livret est « un résumé » à lire et télécharger gratuitement, le Yearbook et la base World Competitiveness Online (séries chronologiques) sont vendus. Citer des rangs publiés avec leur source reste de la citation ; la série annuelle des rangs sur dix ans est proche du contenu de la base payante : **demande d'accord à l'IMD recommandée** (wccinfo@imd.org), le jeu étant gratuit et les achats intégrés n'ouvrant jamais de données. Le registre dit `citation-only` : juste.

## « À savoir »

1. L'IMD mêle statistiques (deux tiers) et enquête de dirigeants (un tiers), 70 économies en 2026, 63 en 2020. Source : livret 2026, pages « What is the IMD World Competitiveness Ranking? » (« hard criteria represent a weight of 2/3 … survey data … 1/3 »), p. 66 (70 économies) ; classement 2020 (« 63 economies covered by the WCY »).
2. 36e en 2026, rang le plus bas de la série, 32e en 2025 ; efficacité de l'État 52e (47e), efficacité des entreprises 44e (40e), performance économique 26e (21e) ; infrastructures 18e, stable. Source : tableau « Factor Rankings: Five-year Overview » du livret 2026. Ni le livret ni le communiqué du 18/06/2026 n'expliquent la chute de la France : le communiqué ne parle de la France nulle part (il évoque un « gradual slippage » des économies européennes du top 10) ; la note ne donne donc aucune cause.
3. GII : 139 économies, environ 80 indicateurs, France 13e, intervalle de confiance du rang de 12 à 14, avertissement de l'OMPI sur les comparaisons annuelles. Source : fiche France 2026 (https://www.wipo.int/edocs/gii-ranking/2026/fr.pdf).
4. Allemagne 2026 : 23e à l'IMD (73,64), 11e au GII ; France 36e et 13e. Sources : livret 2026 p. 66 ; communiqué de l'OMPI PR/2026/959 (« Germany (11) … France (13) »). Mise en garde sur la comparabilité de nature : le jeu le dit.

## Double vérification

Faite le 20/12/2026 par un agent Claude (modèle Sonnet) qui cherche sur le web, sans passer par la source du script : d'autres publications du producteur (pages et communiqués de l'IMD et de l'OMPI), d'autres diffuseurs (Chambre de Commerce du Luxembourg, KBC, Globes, Business France, INPI) et la presse.

CC = Chambre de Commerce du Luxembourg, dossiers de presse sur l'IMD (une source distincte de l'IMD qui cite ses rangs). « Dérivé » : le rang n'est pas écrit tel quel, il se déduit du rang de l'année voisine et du mouvement (± places) publié.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé IMD | 36e en 2026, 32e en 2025 (`up`) | « la France 4 [places] également (36e) », donc 32e en 2025 ; 70 économies | CC, flash de juin 2026, https://www.cc.lu/toute-linformation/publications/download/835/53782 ; liste des 70 économies de l'IMD (France classée juste avant la Nouvelle-Zélande, 37e), https://www.imd.org/entity-profile/france-wcr/ | Conforme |
| IMD 2016 | 32 | 2017 : « la France à la 31e place (+1) », donc 32e en 2016 (dérivé) | CC, dossier de presse du 31/05/2017, https://www.cc.lu/fileadmin/user_upload/tx_ccnews/CP_IMD_WCY.pdf | Conforme (dérivé) |
| IMD 2017 | 31 | 31e (+1) | même dossier | Conforme |
| IMD 2018 | 28 | « France, Portugal and Italy see an improvement … by three (28th) » ; 63 économies | page de l'IMD lui-même, https://www.imd.org/news/updates/the-us-overtakes-hong-kong-at-first-place-among-worlds-most-competitive-economies/ ; Business France, 23/05/2018 (« France up three places … ranked 28th », page signalée par la recherche, non relue : 404 au chargement) | Conforme (imd.org) |
| IMD 2019 | 31 | « la Belgique et la France ne sont respectivement que 27e et 31e » | CC, dossier du 28/05/2019, https://www.cc.lu/fileadmin/user_upload/tx_ccnews/CP_IMD_2019.pdf | Conforme |
| IMD 2020 | 32 | « une 32e pour la France » ; 63 pays | CC, https://www.cc.lu/fileadmin/user_upload/tx_ccnews/IMD_WCY2020_01.pdf | Conforme |
| IMD 2021 | 29 | « la France au 29e (+3) » ; 64 économies (donc 32e en 2020) | CC, https://www.cc.lu/fileadmin/user_upload/tx_ccnews/IMD_2021_Dossier_de_presse.pdf | Conforme |
| IMD 2022 | 28 | « la France, de la 29e à la 28e place » ; « France is 28th » | CC, https://www.cc.lu/fileadmin/user_upload/tx_ccnews/IMD_2022_Dossier_de_presse_IMD.pdf ; Globes, https://en.globes.co.il/en/article-israel-reverses-decline-in-imd-competitiveness-ranking-1001415107 | Conforme |
| IMD 2023 | 33 | « France … dropping to the 33rd spot this year » (publié le 22/06/2023) ; « -5 » depuis 28e | KBC, https://kbc.com/en/economics/publications/imd-world-competitiveness-ranking%20.html | Conforme (presse, pas de page IMD) |
| IMD 2024 | 31 | France 31e, score 69,67, « risen two spots » ; 67 économies | Lovemoney, https://www.lovemoney.com/gallerylist/355255/the-worlds-most-competitive-countries-ranked ; Statista cité par la recherche (non relu) | Conforme (presse, pas de page IMD) |
| IMD 2025 | 32 | 32e, 69,93, marqueur -1 (donc 31e en 2024) ; 2026 : « -4 » | tableau IMD 2025 (copie CEDA), https://www.ceda.com.au/getmedia/c98407a9-6493-4a71-b4c1-02397f142794/2025-IMD-WCY-Overall-Rankings.pdf ; CC 2026 (ci-dessus) | Conforme (copie CEDA, et dérivé du -4 de CC) |
| Économies classées IMD | 63 (2020), 64 (2021), 67 (2024), 69 (2025), 70 (2026) | 63, 64, 67, 69, 70 | CC 2020 et 2021 ; booklet 2024 (copie https://productivity.gov.ng/wp-content/uploads/2025/03/WCY_Bookletv1_2024-1.pdf) ; recherche (2025, 2026) ; communiqué IMD du 18/06/2026 (70) | Conforme |
| GII 2018 | 16 | 16e | fiche OMPI 2018, https://www.wipo.int/edocs/gii-ranking/2018/fr.pdf | Conforme |
| GII 2019 | 16 | 16e sur 129 | fiche OMPI 2019, https://www.wipo.int/edocs/gii-ranking/2019/fr.pdf | Conforme |
| GII 2020 | 12 | 12e sur 131 | fiche OMPI 2020, https://www.wipo.int/edocs/gii-ranking/2020/fr.pdf | Conforme |
| GII 2021 | 11 | 11e sur 132 | fiche 2021, .../gii-ranking/2021/fr.pdf | Conforme |
| GII 2022 | 12 | 12e sur 132 | fiche 2022, .../gii-ranking/2022/fr.pdf | Conforme |
| GII 2023 | 11 | 11e sur 132 | fiche 2023, .../gii-ranking/2023/fr.pdf | Conforme |
| GII 2024 | 12 | 12e sur 133 | fiche 2024, .../gii-ranking/2024/fr.pdf | Conforme |
| GII 2025 | 13 | 13e sur 139 | fiche 2025, .../gii-ranking/2025/fr.pdf | Conforme |
| GII 2026 | 13 | 13e sur 139, intervalle 12-14, 12e des 54 économies à revenu élevé, 8e des 39 d'Europe, « roughly 80 indicators » ; tableau 2020-2026 : 12, 11, 12, 11, 12, 13, 13 | fiche 2026, https://www.wipo.int/edocs/gii-ranking/2026/fr.pdf ; résumé exécutif de l'OMPI (tableau : Allemagne 11e, 54,0 pour la France 13e), https://www.wipo.int/edocs/pubdocs/en/wipo-pub-2000-2026-exec-en-global-innovation-index-2026.pdf | Conforme |
| Note 3, avertissement de l'OMPI | comparaisons d'une année à l'autre pesées par les changements de données et de modèle | « data availability and changes to the GII model framework influence year-on-year comparisons » (fiches 2019 à 2026) | fiches OMPI ci-dessus | Conforme |
| Note 1, pondération IMD | deux tiers de statistiques, un tiers d'enquête | « Hard criteria represent a weight of 2/3 … survey data … 1/3 » | livret IMD 2024 (copie productivity.gov.ng, ci-dessus) | Conforme |
| Note 2, Allemagne 23e (IMD) | 23e contre 36e | « l'Allemagne 4 (23e) et la France 4 également (36e) » | CC 2026 | Conforme |
| Note 4, Allemagne 11e (GII) | 11e contre 13e | tableau de classement : 11 Allemagne, 13 France | résumé exécutif de l'OMPI (ci-dessus) | Conforme |
| Note 2, rangs par facteur 2026 (52e, 44e, 26e ; 47e, 40e, 21e en 2025 ; infrastructures 18e) | voir fichier | infrastructures 18e confirmé par CC 2026 (« français (18e) »). Les trois autres, pas de source distincte : le livret IMD 2026 (celui du script) les donne | CC 2026 ; recherches web et presse sans résultat sur ces facteurs | Non trouvé (sauf infrastructures) |
| Note 2, « aucune cause donnée » | le communiqué ne parle pas de la France | communiqué IMD du 18/06/2026 relu en texte : aucune occurrence de « France » | https://www.imd.org/wp-content/uploads/2026/06/Embargoed-Press-Release-2026-IMD-World-Competitiveness-Ranking.pdf | Conforme |
| Licence OMPI | CC BY 4.0 (édition 2026) | couverture du résumé : « Attribution 4.0 International (CC BY 4.0) », avec mention d'un contenu non OMPI exclu | résumé exécutif de l'OMPI | Conforme |
| Licence IMD | © IMD, citation seulement | pas de licence ouverte relevée (contenu hébergé sans licence, « all rights reserved ») ; le livret 2026 est téléchargeable sur https://imd.widen.net/content/soqks0qkhi/pdf/Booklet_WCY_2026.pdf | livret 2026 | Conforme (demande d'accord toujours recommandée) |
| Date de publication | 18/06/2026 (IMD) ; 29/09/2026 (OMPI) | 18/06/2026 ; 29/09/2026 (annoncé par l'OMPI) | communiqué IMD (embargo « 09:00 CEST, 18 June 2026 ») ; recherche web pour l'OMPI | Conforme |

Verdicts : un « Écart » non expliqué bloque l'entrée de l'indicateur dans une édition. « Non trouvé » dit où l'on a cherché.

**Conclusion.** Tous les rangs de l'IMD (2016-2026) et du GII (2018-2026) sont retrouvés dans une source distincte de celle du script, sans écart ; limites : le rang IMD de 2016, de 2023, de 2024 et de 2025 vient d'un mouvement publié (±) ou de la presse, et non d'une page de l'IMD, et les rangs 2026 par facteur (efficacité de l'État, des entreprises, performance économique) ne sont pas confirmés ailleurs que dans le livret IMD 2026.

**Où l'IMD lui-même confirme** : 2018 (page imd.org) ; 2026 (liste ordonnée des 70 économies sur imd.org, sans chiffre affiché). Le reste de la série IMD n'est confirmé que par la Chambre de Commerce du Luxembourg (2017 à 2022, 2026), la presse (2022 à 2024) et la copie CEDA du tableau 2025 ; aucun communiqué officiel français (ministère de l'Économie, Business France) retrouvé en lecture directe, hors la page Business France de 2018 qui n'a pas pu être relue.

**Pages consultées** le 20/12/2026 : celles des sources ci-dessus ; en plus https://www.imd.org/news/french-newsletter/le-danemark-prend-la-tete-du-classement-2022-de-la-competitivite-et-detrone-la-suisse/ (sans la France), https://www.imd.org/?p=177552 (idem), pages imd.org 2019, 2020, 2024 et 2025 (sans la France).

## Mises à jour

- **28/12/2026** : IMD relu dans le livret 2026 et, pour 2016-2021, dans les copies hébergées hors d'imd.org citées plus haut (extrait du Yearbook 2020, classement 2021 chez CEDA) ; GII relu dans les fiches France de l'OMPI 2018-2026 et le résumé 2026 : identiques ; aucune édition plus récente. Date de récupération au 28/12/2026.

## Relecture

- [ ] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script.
- [ ] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [ ] La licence de chaque source vérifiée, et la mention qu'elle demande.
- [ ] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
