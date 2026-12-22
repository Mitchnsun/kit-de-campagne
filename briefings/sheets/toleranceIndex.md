# `toleranceIndex` · L'indice de tolérance (saisi à la main)

| Champ | Valeur |
| --- | --- |
| Indicateur | `toleranceIndex`, dossier « Électorat » (`electorate`), page de type série, nature statistique (PO, 27/11/2026) |
| Données | `briefings/manual/toleranceIndex.json`, saisi à la main le 2026-11-27, valeurs relues à la source le 2026-12-01 |
| Source | CNCDH, « La lutte contre le racisme, l'antisémitisme et la xénophobie - Année 2025 », publié le 25/06/2026 (communiqué de presse du même jour), page https://www.cncdh.fr/actualite/lutte-contre-le-racisme-lantisemitisme-et-la-xenophobie-la-cncdh-publie-son-rapport-2025, PDF https://www.cncdh.fr/sites/default/files/2026-06/CNCDH_Rapport%20racisme%202025.pdf (383 pages). Reproduction soumise à l'autorisation de l'éditeur (mention du rapport) : citation seule |
| Série | `tolerance`, indice longitudinal de tolérance sur 100, figure 13 du rapport (« L'indice longitudinal de tolérance (1990-2025) », p. 257 imprimée, page 258 du PDF) : les 19 années dont le graphique écrit la valeur, 1990 52 ; 1991 46 ; 1993 50 ; 1994 49 ; 1995 50 ; 1998 56 ; 2000 49 ; 2002 59 ; 2003 61 ; 2005 55 ; 2009 63 ; 2013 51 ; 2017 63 ; 2018 62 ; 2019 65 ; 2022 65 ; 2023 63 ; 2024 64 ; 2025 64 |
| Chiffre clé | 64 sur 100 en 2025, stable (64 en 2024) ; aussi p. 5 des « Essentiels » (« L'indice longitudinal de tolérance se situe à 64/100 ») |
| Règles | Seules les valeurs écrites sur le graphique sont saisies, jamais une valeur lue sur la courbe. Chaque étiquette a été rattachée à son année par la position des marqueurs du graphique (vecteurs du PDF, `pdfplumber`) : chaque étiquette tombe sur la valeur du marqueur de son année. L'étiquette « 61 » est rattachée à 2003, le marqueur le plus proche ; celui de 2004 est aussi à 61, non saisi. Vérifié dans un navigateur le 27/11/2026 sur le graphique des « Essentiels » (p. 5) : l'étiquette est placée au-dessus du point de 2003. Le texte confirme 1990 (64 − 12 = 52), 1991 (minimum, 64 − 18 = 46), 2013 (basses eaux 2012-2014, 64 − 13 = 51), 2023 et 2024 (+ 1 point en 2024) |
| Laissé de côté | Les indices par minorité (figure 18, p. 268 : Juifs 72, Musulmans 61, Maghrébins 71, Noirs 79, Roms 50 en 2025 ; aucun pour les Asiatiques) : les auteurs écrivent qu'« il est de moins en moins correct méthodologiquement de les comparer » et les montrent dans des graphiques séparés. Le PO ne les retient pas (27/11/2026) |

## « À savoir »

1. 64 en 2025 comme en 2024, un point sous le plus haut (65 en 2019 et 2022) ; échelle de 0 à 100. Source : rapport p. 257 ; « Essentiels » p. 4-5.
2. 75 séries de questions, face à face depuis 1990 ; vague 2025 Ipsos, 1 013 personnes, 25 novembre-12 décembre 2025, France hexagonale. Source : rapport p. 254 et 256.
3. Seules 19 années écrites sur le graphique ; pas d'enquête en 2020, enquête en ligne en mars 2021 hors du graphique en face à face. Source : figure 13 et note 15, p. 254.
4. L'indice est recalculé (nouvelles séries, recalibrage de 2022) ; mesure d'opinion, non décompte des actes. Source : encadré p. 256.

## Relecture

- [ ] Relue par le PO.

## Mises à jour

- **01/12/2026** : valeurs relues à la source, date de récupération au 01/12/2026.
- **22/12/2026** : série complète relue à la source et comparée par script, années anciennes comprises : identiques. Date de récupération au 21/12/2026.
