# `happiness` · Le bonheur en France (World Happiness Report)

**Vérifiée le 20/12/2026** : double vérification sur le web, sans écart non expliqué (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `happiness`, dossier « Électorat » (`electorate`), page de type série, ticket #766 de l'app |
| Données | `briefings/manual/happiness.json`, saisi à la main depuis les fichiers de données du World Happiness Report le 2026-12-20 |
| Sources | World Happiness Report (publié par le Wellbeing Research Centre de l'université d'Oxford, avec Gallup, le SDSN des Nations unies et un comité éditorial indépendant), « World Happiness Report 2026 », publié le 19/03/2026. Page : https://worldhappiness.report/. Fichier : https://files.worldhappiness.report/WHR26_Data_Figure_2.1.xlsx (feuille « Data for Figure 2.1 (2011–2025) », colonnes Year, Rank, Country name, Life evaluation (3-year average)) |
| Licence | CC BY 4.0, pour le contenu et les données du site (https://worldhappiness.report/data-sharing/ : « freely available under a Creative Commons Attribution (CC BY 4.0) licence ... provided you give appropriate credit »). Usage commercial permis avec mention de la source ; aucune donnée n'est ouverte par un achat intégré. Mention à porter : « World Happiness Report, Wellbeing Research Centre, University of Oxford, avec Gallup et le SDSN des Nations unies » |
| Séries | `rank` : rang de la France dans chaque édition, 2012 à 2026, 14 points (pas d'édition 2014). `score` : évaluation de vie moyenne sur 10 (« Life evaluation (3-year average) »), mêmes 14 points, 3 décimales |
| Chiffre clé | `rank` 2026 : 35e, contre 33e en 2025 (le chiffre du rang augmente : `up`) |
| Règles | L'édition de l'année N est la ligne « Year » = N - 1 du fichier WHR26 (la ligne porte l'année finale de la fenêtre de trois ans ; 2025 = rapport 2026). Aucune ligne 2013 dans le fichier, d'où aucune édition 2014. Aucun rang calculé par le jeu |
| Première édition | à renseigner |

## Vérification des éditions

Rangs et scores recoupés dans les fichiers de chaque édition : WHR12_Data.xlsx (feuille ladder-GWP, 2012 : 23e, 6,746 en triant par échelle de vie), WHR17_Data.xlsx (2017 : 31e, 6,442), WHR20 à WHR24_Data_Figure_2.1.xls (2020 : 23e, 2021 : 21e, 2022 : 20e, 2023 : 21e, 2024 : 27e, rangs recalculés en triant le score), WHR25_Data_Figure_2.1v3.xlsx (2025 : 33e), WHR26 (2026 : 35e). 2013, 2015, 2016, 2018 et 2019 : fichier consolidé WHR26 seulement (pas de fichier d'édition lu). Écart signalé : le fichier WHR25 donne 22e pour l'édition 2021, le fichier de l'édition 2021 et le fichier WHR26 donnent 21e ; le fichier d'édition (21e) est retenu.

## « À savoir »

1. L'indicateur repose sur l'échelle de Cantril (Gallup World Poll), une évaluation de sa vie de 0 à 10. Source : https://worldhappiness.report/faq/.
2. Chaque édition fait la moyenne de trois années ; l'édition 2026 couvre 2023 à 2025 ; pas d'édition 2014. Source : https://worldhappiness.report/data-sharing/ et feuille « Data for Figure 2.1 » du fichier WHR26.
3. France 35e sur 147 en 2026, 6,586 ; Allemagne 17e, Royaume-Uni 29e, Italie 38e, Espagne 41e ; plus bas rang de la série. Source : WHR26_Data_Figure_2.1.xlsx.
4. Le nombre de pays classés va de 137 à 158 selon l'édition. Source : fichiers des éditions (WHR20 à WHR26).

## Double vérification

Faite le 20/12/2026 par un agent Claude (modèle Sonnet) qui cherche sur le web, sans passer par la source du script : d'autres publications du producteur, d'autres diffuseurs, la presse.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé : rang 2026 | 35e | 35e sur 147, 6,586 | https://files.worldhappiness.report/WHR26_Statistical_Appendix.pdf (tableau des rangs, « 35 (c.i. 25−45) France(6.586) ») | Conforme |
| Score 2026 | 6,586 | 6,586 | https://files.worldhappiness.report/WHR26_Statistical_Appendix.pdf ; https://en.wikipedia.org/wiki/World_Happiness_Report | Conforme |
| Rang et score 2025 | 33 ; 6,593 | 33 ; 6,593 | https://files.worldhappiness.report/WHR25.pdf (tableau, ligne France 33) ; https://en.wikipedia.org/wiki/World_Happiness_Report (33, 6,593) | Conforme |
| Rang et score 2024 | 27 ; 6,609 | 27 ; 6,609 | https://files.worldhappiness.report/WHR24.pdf (« France (6.609) », 95 % c.i. 20–33) | Conforme |
| Rang et score 2023 | 21 ; 6,661 | 21 ; 6,661 | https://files.worldhappiness.report/WHR23.pdf | Conforme |
| Rang et score 2022 | 20 ; 6,687 | 20 ; 6,687 | https://files.worldhappiness.report/WHR22.pdf (« 20. France (6.687) ») | Conforme |
| Rang et score 2021 (rupture signalée dans la fiche : 21e / 22e) | 21 ; 6,690 | 21 ; 6,690 | https://files.worldhappiness.report/WHR21.pdf (« 21. France (6.690) ») | Conforme (le 22e du fichier WHR25 n'a pas été recoupé : non trouvé hors du fichier) |
| Rang et score 2020 | 23 ; 6,664 | 23 ; 6,664 | https://files.worldhappiness.report/WHR20.pdf | Conforme |
| Rang et score 2019 | 24 ; 6,592 | 24 ; 6,592 | https://files.worldhappiness.report/WHR19.pdf | Conforme |
| Rang et score 2018 | 23 ; 6,489 | 23 ; 6,489 | https://files.worldhappiness.report/WHR18.pdf | Conforme |
| Rang et score 2017 | 31 ; 6,442 | 31 ; 6,442 | https://files.worldhappiness.report/WHR17.pdf | Conforme |
| Rang et score 2016 | 32 ; 6,478 | 32 ; 6,478 | https://files.worldhappiness.report/WHR16_Vol01_Ch02.pdf | Conforme |
| Rang et score 2015 | 29 ; 6,575 | 29 ; 6,575 | https://files.worldhappiness.report/WHR15.pdf | Conforme |
| Rang et score 2013 | 25 ; 6,764 | 25 ; 6,764 | https://files.worldhappiness.report/WHR13.pdf ; https://en.wikipedia.org/wiki/World_Happiness_Report | Conforme |
| Rang et score 2012 | 23 ; 6,746 | 23 ; 6,746 (donnée étiquetée 2011 par le diffuseur, 2012 = édition) ; absent du texte extractible du PDF WHR12 | https://countryeconomy.com/demography/world-happiness-index/france (ligne 2011) ; https://files.worldhappiness.report/WHR12.pdf (tableau non lisible en texte) | Écart expliqué (étiquette d'année du diffuseur : année des données, pas de l'édition ; même valeur) |
| Pas d'édition 2014 | aucune | aucune ligne 2014 dans le rapport | https://en.wikipedia.org/wiki/World_Happiness_Report (« published every year since 2012 (except for 2014) ») | Conforme |
| Note : 147 pays en 2026 | 147 | 147 (dernier rang : Afghanistan, 147) | https://files.worldhappiness.report/WHR26_Statistical_Appendix.pdf | Conforme |
| Note : Allemagne 17e, Royaume-Uni 29e, Italie 38e, Espagne 41e | 17, 29, 38, 41 | 17, 29, 38, 41 | https://files.worldhappiness.report/WHR26_Statistical_Appendix.pdf (Germany 6.882, Italy 6.574, Spain 6.540 ; UK 29 dans le tableau) | Conforme |
| Note : 137 à 158 pays selon l'édition | 137 ; 158 | 137 en 2023 (dernier : 137 Afghanistan) ; 158 en 2015 (« 158. Togo ») | https://files.worldhappiness.report/WHR23.pdf ; https://files.worldhappiness.report/WHR15.pdf | Conforme (bornes recoupées ; autres éditions non dénombrées) |
| Note : moyenne de trois ans, échelle de Cantril, 2026 = 2023-2025 | énoncé | énoncé | https://files.worldhappiness.report/WHR25.pdf ; https://worldhappiness.report/data-sharing/ | Conforme |
| Licence | CC BY 4.0, mention du producteur | « freely available under a Creative Commons Attribution (CC BY 4.0) licence … provided you give appropriate credit » | https://worldhappiness.report/data-sharing/ | Conforme |
| Date de publication | 19/03/2026 | 19/03/2026 (date dans l'URL de l'article du Happier Lives Institute, jour de la publication) | https://www.happierlivesinstitute.org/2026/03/19/world-happiness-report-2026-full-country-rankings-our-favourite-finding/ | Conforme |

Verdicts : un « Écart » non expliqué bloque l'entrée de l'indicateur dans une édition. « Non trouvé » dit où l'on a cherché.

**Conclusion.** Chiffre clé, treize des quatorze points de rang et de score, les comparaisons de 2026, les bornes du nombre de pays et la licence sont conformes aux rapports de chaque édition ; seul le point 2012 n'a pas pu être lu dans le PDF de l'édition (recoupé par un diffuseur qui l'étiquette 2011) et l'écart de la 21e / 22e place de 2021 reste à lire dans le seul fichier WHR25.

**Pages consultées** (toutes le 20/12/2026) : https://files.worldhappiness.report/ (rapports PDF WHR12 à WHR26 et annexe statistique 2026) ; https://worldhappiness.report/data-sharing/ ; https://en.wikipedia.org/wiki/World_Happiness_Report ; https://countryeconomy.com/demography/world-happiness-index/france ; https://www.happierlivesinstitute.org/2026/03/19/world-happiness-report-2026-full-country-rankings-our-favourite-finding/.

## Mises à jour

- **28/12/2026** : les 14 rangs et scores relus dans WHR26_Data_Figure_2.1.xlsx, avec les rangs 2026 des quatre voisins : identiques ; aucune édition plus récente. Date de récupération au 28/12/2026.

## Relecture

- [ ] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script.
- [ ] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [ ] La licence de chaque source vérifiée, et la mention qu'elle demande.
- [ ] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
