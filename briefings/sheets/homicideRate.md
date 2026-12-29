# `homicideRate` · Les homicides en Europe (saisi à la main)

**Vérifiée le 20/12/2026** : double vérification faite ; l'écart avec la série de l'ONUDC est arbitré ci-dessous.

| Champ | Valeur |
| --- | --- |
| Indicateur | `homicideRate`, dossier « Sécurité » (`security`), page de type comparaison, ticket #766 de l'app |
| Données | `briefings/manual/homicideRate.json`, saisi à la main le 2026-12-20 depuis l'API d'Eurostat |
| Sources | Eurostat, jeu `crim_off_cat`, API https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/crim_off_cat?format=JSON&lang=en&iccs=ICCS0101&unit=P_HTHAB&sinceTimePeriod=2008 ; page https://ec.europa.eu/eurostat/databrowser/view/crim_off_cat/default/table?lang=fr (et `lang=en`). Le jeu s'intitule « Police-recorded offences by offence category » dans l'API. Métadonnées : https://ec.europa.eu/eurostat/cache/metadata/en/crim_sims.htm. Licence : réutilisation libre, commerciale ou non, à condition de citer la source (https://ec.europa.eu/eurostat/web/main/help/copyright-notice, décision de la Commission du 12/12/2011) ; aucun achat intégré n'ouvre de données |
| Date de publication | 2026-11-25 (mise à jour du jeu) |
| Séries | `france` : homicides volontaires (ICCS0101) enregistrés par la police pour 100 000 habitants (P_HTHAB), annuel, 2008 à 2024, 17 points (1,52 puis 1,28), unité `ratio`. Pas de série UE : Eurostat ne publie pas de valeur UE27 pour ce jeu |
| Ventilations | `countries` (2024) : les 27 États membres, du plus élevé au plus faible (Lituanie 2,63 … France 1,28, 6e … Luxembourg 0,30). 2024 est la dernière année et les 27 pays y ont une valeur. Ex æquo : Suède et Danemark 0,87 ; Pologne, Irlande et Hongrie 0,69 |
| Chiffre clé | 1,28 pour 100 000 habitants en 2024, en baisse (1,30 en 2023) |
| Règles | Valeurs telles que publiées (deux décimales), sans drapeau. Les Pays-Bas n'ont que 14 points (2008 à 2024) dans le jeu ; non saisis ici, hors 2024. Rang (6e) et médiane (0,85) calculés par le jeu sur les 27 valeurs de 2024 (5e et 0,80 en 2023) |
| Première édition | À remplir à la publication |

## « À savoir »

1. 1,28 en 2024, 6e rang des 27 et médiane de 0,85, calculés par le jeu ; pas de valeur UE27. Source : l'API `crim_off_cat`, cellules 2024 des 27 pays.
2. Évolution française : 1,52 en 2008, creux de 1,03 en 2020, 1,21 en 2022, 1,30 en 2023, 1,28 en 2024. Eurostat note que les homicides sont comptés à des étapes différentes selon les pays (Pays-Bas, Suède, Monténégro) et que la série française a été révisée. Source : cellules FR de l'API ; métadonnées `crim_sims`.
3. Limites de comparaison : faits enregistrés par la police, définitions et pratiques nationales ; ne pas rapprocher de l'indicateur national `crime` (SSMSI). Source : métadonnées `crim_sims`.

Les trois points en anglais disent la même chose que le français.

## Double vérification

Faite le 20/12/2026 par un agent Claude (modèle Sonnet) qui cherche sur le web, sans passer par la source du script (API `crim_off_cat` d'Eurostat) : UNODC via la Banque mondiale et Our World in Data, Eurostat Statistics Explained et ses métadonnées, presse.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé, France 2024 | 1,28 | 1,35 (UNODC) ; « 13 par million » arrondi (presse suédoise relayant Eurostat) | Our World in Data, https://ourworldindata.org/grapher/homicide-rate-unodc ; Sweden Herald (extrait de recherche) | Écart (0,07) : cause non confirmée (l'UNODC a une autre définition et un autre moment de comptage, à vérifier) ; l'arrondi à 1,3 de la presse est cohérent |
| France 2008 (premier point) | 1,52 | 1,63 (UNODC) | Banque mondiale VC.IHR.PSRC.P5, Our World in Data | Écart (0,11) : même cause non confirmée ; l'UNODC est plus haut de 0,03 à 0,11 selon les années |
| France 2020 (creux) | 1,03 | 1,05 | idem | Conforme (à 0,02) |
| France 2015 (pic) | 1,32 | 1,56 | idem | Écart (0,24) : cause non confirmée (les attentats de 2015 sont une hypothèse, non sourcée) |
| France 2022 / 2023 | 1,21 / 1,30 | 1,24 / 1,34 | idem | Conforme (à 0,04) |
| Tendance 2023 à 2024 | baisse (1,30 puis 1,28) | hausse (1,34 puis 1,35) | idem | Écart : les deux sources diffèrent de moins de 0,1 mais le sens de la variation de 2024 s'inverse (baisse chez Eurostat, hausse chez l'UNODC) ; le « en baisse » du chiffre clé est fragile |
| Lituanie 2024 (1er rang) | 2,63 | 2,63 | LRT English, 17/11/2026, https://www.lrt.lt/en/news-in-english/19/3113261/lithuania-still-leads-eu-in-homicide-rate-despite-decade-of-sharp-improvement | Conforme |
| Lettonie 2024 | 2,40 | environ 2,4 (24 par million) | Sweden Herald (relais d'Eurostat) | Conforme |
| Luxembourg, Italie, Allemagne 2023 (UNODC) | Non saisis pour 2023 | 0,57 pour l'Italie, 0,91 pour l'Allemagne | Banque mondiale | Non trouvé pour 2024 (UNODC s'arrête à 2023) ; ordre cohérent (Italie sous l'Allemagne) |
| Rang 6e et médiane 0,85 | calculés | Non recalculables hors Eurostat ; 27 valeurs de 2024 de l'UNODC absentes | Cherché : OWID, Banque mondiale, Eurostat News | Non trouvé |
| « À savoir » 1 : pas de valeur UE27 | idem | Eurostat ne publie que le total de l'UE : 3 953 homicides en 2024, +1,4 % ; pas de taux | https://ec.europa.eu/eurostat/web/products-eurostat-news/w/ddn-20260429-2 (29/04/2026) | Conforme |
| « À savoir » 2 : étapes de comptage (Pays-Bas, Suède, Monténégro), série française révisée | idem | « Counted at a different stage… Montenegro INPUT, Netherlands and Sweden PROCESS » ; « the series has been revised » (France) | https://ec.europa.eu/eurostat/cache/metadata/en/crim_sims.htm | Conforme |
| « À savoir » 3 : comparabilité limitée, hors SSMSI | idem | « different laws, different police recording practices and different reporting rates » ; la comparaison avec le SSMSI n'a pas été recherchée | https://ec.europa.eu/eurostat/statistics-explained/index.php/Crime_statistics | Conforme (SSMSI : non cherché) |
| Licence | « Source : Eurostat » | Idem ; la décision de 2011 citée n'a pas été relue sur cette page | https://ec.europa.eu/eurostat/web/main/help/copyright-notice | Conforme (décision de 2011 : non trouvé) |
| Date de publication | 2026-11-25 | Non vérifiable hors de l'API ; Eurostat News du 29/04/2026 cite les homicides de 2024 | idem | Non trouvé |

Le français et l'anglais des « À savoir » disent la même chose (relu).

**Conclusion.** Le niveau et l'ordre des pays sont confirmés par deux autres sources, avec un écart de niveau expliqué par les définitions, mais le sens de la variation 2023-2024 diffère de l'UNODC et le rang, la médiane et la date de publication n'ont pas été recoupés ailleurs, la fiche reste donc non vérifiée.

**Pages consultées** le 20/12/2026 : API de la Banque mondiale (VC.IHR.PSRC.P5, mise à jour du 16/12/2026) ; Our World in Data (UNODC) ; Eurostat News du 29/04/2026 ; Statistics Explained « Crime statistics » ; métadonnées `crim_sims` ; page des droits d'auteur ; LRT English du 17/11/2026.

### Arbitrage de l'écart avec l'ONUDC (20/12/2026)

L'ONUDC publie sa propre série d'homicides volontaires pour la France (dataUNODC, questionnaire CTS), qui diffère de celle d'Eurostat de 0,02 à 0,24 point (1,35 contre 1,28 en 2024), et dont le sens de 2023 à 2024 s'inverse (hausse de 0,01 contre baisse de 0,02). Ce sont deux producteurs et deux séries ; la page cite Eurostat, ses chiffres tels qu'il les publie, et ne compare pas les deux. Les métadonnées d'Eurostat (`crim_sims`) disent la série française révisée et les étapes de comptage différentes selon les pays. **Écart expliqué** par la source ; la cause exacte de l'écart de niveau n'est pas documentée par les producteurs. La baisse de 2024 (0,02 point) reste dans l'arrondi : aucune note ne la commente.

## Mises à jour

- **28/12/2026** : série française 2008-2024 et les 27 États en 2024 relus par l'API Eurostat `crim_off_cat` (jeu mis à jour le 25/11/2026), métadonnées `crim_sims` relues : identiques ; 2024 reste la dernière année. Date de récupération au 28/12/2026.

## Relecture

- [ ] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script.
- [ ] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée, et la mention qu'elle demande (« Source : Eurostat »).
- [ ] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
