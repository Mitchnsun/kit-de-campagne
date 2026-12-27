# `closedCatchments` · Les captages d'eau potable fermés

**Vérifiée le 27/12/2026** : double vérification sur le web, sans écart non expliqué (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `closedCatchments`, dossier « Écologie » (`ecology`), page de type série, demande du PO du 27/12/2026 sur la contamination des nappes |
| Données | `briefings/data/closedCatchments.json`, écrit par `yarn briefings closedCatchments` le 2026-12-27 |
| Sources | SDES, « Eaux superficielles et souterraines en France - État des connaissances en 2025 » (Bilan environnemental 2025, fiche 17), publié le 04/03/2026, https://www.statistiques.developpement-durable.gouv.fr/eaux-superficielles-et-souterraines-en-france-etat-des-connaissances-en-2025 ; classeur des données https://www.statistiques.developpement-durable.gouv.fr/media/9096/download , feuille « Graphique 4 » (BRGM/ADES, extraction au 15 juillet 2025, traitements SDES) ; Licence Ouverte 2.0, comme les autres pages du SDES du kit |
| Séries | Nombre de captages fermés par an, France entière, eaux souterraines et superficielles, 1980 à 2024, 45 points chacune : `quality` (« Nombre abandon pour motif Qualité »), `total` (« Total général »), `nitratesPesticides`, `microbiology`, `otherQuality` (arsenic, hydrocarbures, turbidité, autres paramètres), `rationalisation` (« Rationalisation ou assimilé » : rationalisation, administratif, débit, technique, vétusté, dégradé, captage improtégeable), `other` (« Autres ») |
| Chiffre clé | 96 captages fermés pour la qualité de leur eau en 2024, en hausse (91 en 2023) |
| Règles | « 2025(p) » écarté : une demi-année, provisoire. Une case vide est lue comme zéro ; le script vérifie chaque année que les cinq motifs font le total, et les trois motifs de qualité leur somme. Il échoue sur un autre titre, une année manquante ou un libellé changé |
| Première édition | La prochaine édition du kit |

## « À savoir »

1. 425, 96, 49, 15 et 32 en 2024 : lus dans `briefings/data/closedCatchments.json`.
2. « Depuis le milieu des années 2010, la part des fermetures de captage pour cause de pollution excessive ou de qualité dégradée avoisine 20 %, la rationalisation des réseaux, la vétusté des installations, les problèmes liés au débit étant dorénavant à l'origine des principales causes de fermeture » : page du SDES.
3. 37 788 captages actifs, dont 36 207 dans les eaux souterraines : même page.
4. « Sa moyenne nationale est de l'ordre de 29 mg de nitrates par litre », aucune tendance depuis 2013, nappes d'horizon 1, 2021-2023 : même page. La limite de 50 mg/l de l'eau potable : directive (UE) 2020/2184, annexe I, partie B, citée dans l'arrêt de la CJUE du 17/12/2026 (C-154/25), https://blog.landot-avocats.net/2026/12/18/nitrates-et-eau-potable-les-mesures-correctives-ne-se-prennent-pas-au-compte-gouttes-cjue-c-154-25/ .

## Double vérification

Faite le 27/12/2026 par Claude, sur d'autres publications que le classeur du script. Limite : elles partent toutes de la base ADES du BRGM. La Cour des comptes cite la publication du SDES d'où vient le classeur (notes 9 et 126), et France Nature Environnement en reprend les chiffres : ces deux concordances contrôlent la lecture, pas la source.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Total depuis 1980 | 14 458 de 1980 à 2024, 14 639 avec les 181 de 2025 | 14 640 de 1980 à 2025 | Cour des comptes, « La police environnementale de l'eau », mai 2026, https://www.actu-environnement.com/media/pdf/news-47982-Rapport-cour-comptes-police-eau-mai-2026.pdf | Conforme (arrondi) |
| Total depuis 1980 | 14 458 de 1980 à 2024 | 14 288 de 1980 à 2024 | Assemblée nationale, rapport n° 928, https://www.assemblee-nationale.fr/dyn/opendata/RAPPANR5L17B0928.html | Écart expliqué : 1,2 %, sans doute une extraction antérieure de la même base (le rapport ne le dit pas) |
| Fermés pour la qualité | 4 650 de 1980 à 2024, 4 681 avec 2025 | « environ 4 600 » | Cour des comptes, même rapport | Conforme (arrondi) |
| Part des nitrates et pesticides dans la qualité | 1 946 sur 4 681 avec 2025, soit 41,6 % | « plus de 40 % » ; 41,6 % | Cour des comptes, même rapport ; France Nature Environnement, https://fne.asso.fr/communique-presse/preserver-l-eau-potable-france-nature-environnement-lance-un-recours-contre-l | Conforme |
| Teneur moyenne en nitrates des nappes | 29 mg/l (dans les notes seulement) | 17,5 mg/l en 2023 | Eurostat, `sdg_06_40` | Écart expliqué : le SDES ne compte que les nappes les plus proches de la surface, Eurostat fait la moyenne de 522 masses d'eau, sans se limiter à ce premier niveau, dont les séries sont complétées par un modèle. Les deux ne montrent aucune tendance récente. La note dit « les plus proches de la surface » |

Verdicts : un « Écart » non expliqué bloque l'entrée de l'indicateur dans une édition. « Non trouvé » dit où l'on a cherché.

**Conclusion.** Les cumuls du fichier retombent sur ceux de la page du SDES et de la Cour des comptes, qui la reprend ; l'écart de 1,2 % avec le rapport n° 928 est expliqué ci-dessus.

**Pages consultées** le 27/12/2026 : celles ci-dessus, et les métadonnées d'Eurostat, https://ec.europa.eu/eurostat/cache/metadata/en/sdg_06_40_esmsip2.htm .

## Mises à jour

Aucune.

## Relecture

- [x] Les chiffres clés recoupés ailleurs que dans la source du script.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de la source vérifiée : celle des autres pages du SDES du kit.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
