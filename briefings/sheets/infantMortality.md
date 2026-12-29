# `infantMortality` · La mortalité infantile en Europe (saisi à la main)

**Vérifiée le 20/12/2026** : double vérification faite (section « Double vérification »), ses écarts expliqués par une autre mesure (UN IGME) ; le rang n'a pas de seconde source, il est dit calculé par le jeu.

| Champ | Valeur |
| --- | --- |
| Indicateur | `infantMortality`, dossier « Santé » (`health`), page de type comparaison, ticket #766 de l'app |
| Données | `briefings/manual/infantMortality.json`, saisi à la main le 2026-12-20 depuis l'API d'Eurostat (valeurs lues dans le fichier JSON de l'API, pas dans une page) |
| Sources | Eurostat, « Infant mortality rates » (`demo_minfind`, le titre de l'API est identique à celui du registre), https://ec.europa.eu/eurostat/databrowser/view/demo_minfind/default/table?lang=fr (anglais `?lang=en`), API https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/demo_minfind?format=JSON&lang=en&indic_de=INFMORRT&sinceTimePeriod=2000. Métadonnées : https://ec.europa.eu/eurostat/cache/metadata/en/demo_mor_esms.htm |
| Date de publication | 2026-11-26 : champ `updated` de l'API (les données elles-mêmes datent du 2026-11-13, annotation `UPDATE_DATA`) |
| Séries | `france` (géo `FR`) et `europeanUnion` (géo `EU27_2020`) : décès d'enfants de moins d'un an pour 1 000 naissances vivantes (indicateur `INFMORRT`, unité `RT`), 2000 à 2024, 25 points chacune (France 4,5 puis 4,1 ; UE 6,0 puis 3,5) |
| Ventilation | `countries` (2024, dernière année où les 27 pays ont une valeur) : les 27 États membres, du plus élevé au plus faible (Roumanie 6,6 … Estonie 1,4 ; France 4,1, 7e plus élevé). Ex æquo dans l'ordre de l'API : Pays-Bas, Irlande, Allemagne 3,3 ; Portugal, Espagne, Chypre 3,0 |
| Chiffre clé | 4,1 décès pour 1 000 naissances vivantes en France en 2024, en hausse (4,0 en 2023) |
| Règles | Aucune valeur manquante pour la France, l'UE ni les 27 pays de 2000 à 2024. Aucun drapeau de rupture (`b`) dans les valeurs lues (seul drapeau : « p », provisoire, sur une valeur de Monaco hors UE, 2022), donc pas de `breaks`. Les agrégats de l'UE comptent la France entière depuis 1998 (rupture signalée par Eurostat avant la période saisie) |
| Première édition | À remplir à la publication |

## « À savoir »

1. 4,1 en France et 3,5 dans l'UE à 27 en 2024 ; la France a le 7e taux le plus élevé des 27 (rang du graphique, qui classe du taux le plus élevé au plus faible), et en 2000 le 7e taux le plus faible (4,5). Rangs calculés par le jeu sur les 27 valeurs de l'API, sans égalité touchant la France ni en 2024 ni en 2000 (en 2000, Espagne et Allemagne 4,4 derrière la France à 4,5). Source : `demo_minfind`, cellules FR et EU27_2020 de 2000 et 2024. Note reformulée le 20/12/2026 pour suivre l'ordre du graphique.
2. Périmètre : la France entière, départements d'outre-mer compris ; Mayotte depuis les événements de l'année 2014 ; Saint-Barthélemy exclue depuis 2012. Source : métadonnées d'Eurostat (rubrique sur les changements géographiques, `FX` = métropole, `FR` = toute la France), https://ec.europa.eu/eurostat/cache/metadata/en/demo_mor_esms.htm.
3. Définition : décès d'enfants de moins d'un an dans l'année rapportés aux naissances vivantes de la même année, pour 1 000. Un taux arrondi au dixième ; l'écart d'un dixième est à lire avec prudence (commentaire du jeu, pas une règle d'Eurostat). Source : même page de métadonnées (« Infant mortality rate »).

Les trois points en anglais disent la même chose que le français.

## Double vérification

Faite le 20/12/2026 par un agent Claude (modèle Sonnet) qui cherche sur le web, sans passer par la source du script (API `demo_minfind` d'Eurostat) : Insee, Banque mondiale, presse.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé, France 2024 | 4,1 ‰ | 4,10 ‰ (France entière, provisoire), environ 2 700 décès | Insee Première n° 2048, 10/04/2025, https://www.insee.fr/fr/statistiques/8547061 | Conforme |
| France 2000 (premier point, rang 7e) | 4,5 | 4,53 (France hors Mayotte) | Insee Première n° 2048 | Conforme |
| France 2011 (creux de la série) | 3,5 | 3,45 | Insee Première n° 2048 | Conforme |
| France 2023 | 4,0 | 4,0 | Insee Première n° 2048 | Conforme |
| UE à 27, 2023 | 3,3 | 3,3 | Insee Première n° 2048 ; Euronews, 04/06/2025, https://fr.euronews.com/2025/06/04/le-taux-de-mortalite-infantile-en-hausse-dans-certains-pays-de-lue | Conforme |
| UE à 27, 2024 | 3,5 | Non trouvé en dehors d'Eurostat | Cherché : Insee, Euronews, Eurostat News ; la Banque mondiale donne 3,20 (estimation modélisée du groupe UN IGME, autre méthode) | Non trouvé |
| UE à 27, 2000 | 6,0 | 5,90 (Banque mondiale, modélisé) | https://api.worldbank.org/v2/country/EUU/indicator/SP.DYN.IMRT.IN | Écart expliqué : estimation modélisée, pas les décès enregistrés |
| France 2000 / 2024, Banque mondiale | 4,5 / 4,1 | 4,1 / 3,4 | https://api.worldbank.org/v2/country/FRA/indicator/SP.DYN.IMRT.IN | Écart expliqué : estimation modélisée du groupe UN IGME, pas les décès enregistrés ; la hausse après 2011 y est plus faible ; périmètre non vérifié |
| Pays 2024 : Roumanie, Italie, Allemagne, Estonie, Lettonie | 6,6 ; 2,5 ; 3,3 ; 1,4 ; 1,5 | 6,0 ; 2,3 ; 3,1 ; 1,5 ; 2,2 (modélisé) | Banque mondiale, mêmes séries | Écart expliqué : estimations modélisées, ordre des pays voisin mais pas identique |
| « À savoir » 1 : 7e taux le plus élevé des 27 (21e du plus faible), 7e taux le plus faible en 2000 | calculé | Non recalculable hors Eurostat ; la France est au-dessus de la moyenne de l'UE depuis 2015 (Insee), cohérent | Insee Première n° 2048 | Non trouvé (le rang) |
| « À savoir » 2 : France entière, Mayotte depuis 2014 | idem | « France hors Mayotte » jusqu'en 2013, France entière depuis 2014 ; Saint-Barthélemy non vérifiée | Insee Première n° 2048 | Conforme (Saint-Barthélemy : non trouvé) |
| « À savoir » 3 : définition | décès de moins d'un an / naissances vivantes | idem, hausse tirée par les décès de 1 à 27 jours | Insee Première n° 2048 | Conforme |
| Licence | Eurostat, commercial permis, « Source : Eurostat », modifications signalées | Idem ; la mention peut prendre la forme « Source : [DOI du jeu], [date d'accès] » | https://ec.europa.eu/eurostat/web/main/help/copyright-notice | Conforme |
| Date de publication | 2026-11-26 | Non vérifiable hors de l'API | Cherché : page Eurostat de l'indicateur | Non trouvé |

Le français et l'anglais des « À savoir » disent la même chose (relu).

**Conclusion.** Les points français et l'UE de 2023 sont confirmés par l'Insee, et les écarts avec la Banque mondiale viennent d'estimations modélisées ; l'UE de 2024 (3,5), le rang et la date de publication n'ont pas été recoupés ailleurs, la fiche reste donc non vérifiée.

**Pages consultées** le 20/12/2026 : Insee Première n° 2048 ; API de la Banque mondiale (SP.DYN.IMRT.IN, mise à jour du 16/12/2026) ; Euronews du 04/06/2025 ; page des droits d'auteur d'Eurostat.

## Licence

Eurostat : réutilisation permise, commerciale comprise, avec la mention « Source : Eurostat » et les modifications signalées (https://ec.europa.eu/eurostat/help/copyright-notice). Le jeu est gratuit avec achats intégrés qui n'ouvrent jamais de données : sans objet.

## Mises à jour

- **28/12/2026** : API d’Eurostat `demo_minfind` relue (mise à jour du 26/11/2026) : 25 points de la France et de l’UE, 27 pays de 2024 et rangs identiques, aucun drapeau ; 2024 reste la dernière année.

## Relecture

- [ ] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script.
- [ ] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [ ] La licence de chaque source vérifiée, et la mention qu'elle demande (relevée ici, à confirmer).
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
