# `pastSpeakingTime` · Le temps de parole de 2022

**Vérifiée le 16/12/2026** : recompte indépendant des fichiers en Python, et recoupement par l'agent navigateur du PO (2e passe) avec la presse et le rapport de l'Arcom, sans écart non expliqué (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `pastSpeakingTime`, dossier « Institutions » (`institutions`), aussi dans « Électorat », page de type comparaison, nature « scrutin historique » (vrais noms des candidatures retenues), demande du PO du 16/12/2026 |
| Données | `briefings/data/pastSpeakingTime.json`, écrit par `yarn briefings pastSpeakingTime` le 2026-12-16 (fichiers téléchargés, empreintes SHA-1 figées dans le script) |
| Sources | Arcom, data.gouv.fr, « Temps de parole des candidats - Election présidentielle 2022 », https://www.data.gouv.fr/datasets/temps-de-parole-des-candidats-election-presidentielle-2022 (dernière mise à jour le 09/10/2025), Licence Ouverte 2.0 (`lov2`). Trois des douze fichiers CSV (`;`, ISO-8859-1), cumulés par période : « 1er janvier au 7 mars 2022 » (`…/20251009-141859/tp-ta-presidentielle-2022-1er-janvier-au-7-mars-2022-v2.csv`, SHA-1 `c037150eda22558972c6a70170d76d9f284b174f`), « 8 au 27 mars 2022 » (`…/20251009-141746/tp-ta-presidentielle-2022-8-au-27-mars-2022-v2.csv`, SHA-1 `00b0f42defae47d5f5692680db8c9f823d766b9a`), « 28 mars au 8 avril 2022 » (`…/20251009-141555/tp-ta-presidentielle-2022-28-mars-au-8-avril-2022.csv`, SHA-1 `9b4d025ec11fa8273df5773235c0bd94f4980907`). data.gouv.fr ne déclare pas d'empreinte pour ces fichiers : celles-ci sont calculées au téléchargement du 16/12/2026. Page en français seulement |
| Séries | En heures. Un point, au 07/03/2022 (1er janvier – 7 mars) : `mostExposed` (la candidature la plus exposée : 158,571) et `leastExposed` (la moins exposée : 6,877). Quotidiennes, au dernier jour de chaque période (07/03, 27/03, 08/04/2022) : `candidates` (les douze candidatures : 883,051 ; 302,31 ; 172,666), `others` (autres personnalités : 39,683 ; 0 ; 0) |
| Listes (vrais noms) | Les 12 candidatures de la décision n° 2022-187 PDR, noms tels que le Conseil constitutionnel les écrit (« PÉCRESSE Valérie »), en heures, de la plus exposée à la moins exposée : `equity` (Macron 158,571 … Poutou 6,877), `enhancedEquity` (Macron 63,659 … Poutou 4,788), `equality` (Le Pen 14,612 … Poutou 13,72) |
| Chiffre clé | 158,6 heures de temps de parole pour la candidature la plus exposée du 1er janvier au 7 mars 2022, avant la liste officielle des candidats ; à côté, 6,9 heures pour la moins exposée. Pas de tendance : un seul point (PO, 16/12/2026 : l'écart de la campagne officielle, 0,9 heure, se lisait mal) |
| Règles | Le script garde la ligne « Total Temps de parole » (candidat et soutiens) de chaque nom et de chaque service, additionnée sur les services (27, 26 puis 23) et sur les tranches horaires (une colonne avant le 8 mars, quatre ensuite, 0h-6h comprise) ; jamais le temps d'antenne. Il s'arrête si l'empreinte SHA-1 change, si une colonne manque, si le nombre de lignes n'est pas 2 675, 1 690 ou 1 495, si une circonscription n'est pas `00_NATIONAL`, si un nom n'a pas ses cinq types de temps sur un service, si la somme des noms diffère de la ligne « Total candidats », si l'une des 12 candidatures manque, ou si un autre nom apparaît après le 7 mars. Les noms de l'Arcom (« MELENCHON JEAN LUC ») sont rapportés à ceux du Conseil (« MÉLENCHON Jean-Luc ») par une table |
| Ce que la page ne montre pas | Aucune vue par famille ni par chaîne ; les autres personnalités comptées avant le 8 mars ne sont jamais nommées ; ni le temps d'antenne ni l'entre-deux-tours |
| Première édition | À remplir à la publication |

## « À savoir »

1. Les trois règles. Source : description du jeu de données de l'Arcom sur data.gouv.fr (« La première période débute au 1er janvier 2022 et court jusqu'au 7 mars, veille du jour de la publication de la liste des candidats […] équité » ; « La seconde période débute au 8 mars 2022 et court jusqu'au 27 mars 2022 […] équité renforcée […] dans des conditions de programmation comparables » ; « La période de campagne électorale proprement dite […] débute au 28 mars 2022 […] l'égalité des temps de parole et des temps d'antenne »).
2. Ce que compte le temps de parole. Source : les colonnes « Type de temps » des fichiers (« Candidat », « Soutiens », « Total Temps de parole », « Antenne », « Total Temps d'antenne ») ; le script additionne « Total Temps de parole ».
3. L'écart. Source : listes `equity`, `enhancedEquity` et `equality` (la plus et la moins exposée de chaque période) ; recompte indépendant identique au dixième.
4. Les autres personnalités. Source : fichier du 1er janvier au 7 mars, noms hors des 12 de la décision n° 2022-187 PDR ; série `others`.

Les points en anglais disent la même chose que le français.

## Double vérification

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Total des noms, 1er janvier – 7 mars | 922,7 h (883,1 + 39,7) | 922,7 h, ligne « Total candidats » | recompte Python des fichiers, 16/12/2026 | Conforme |
| Candidature la plus et la moins exposée, 1er janvier – 7 mars | 158,6 h et 6,9 h | 158,6 h et 6,9 h | recompte Python | Conforme |
| Campagne officielle, de la moins à la plus exposée | 13,7 à 14,6 h | 13,7 à 14,6 h | recompte Python | Conforme |
| 1er janvier – 7 mars, par candidature | Macron 158,571 ; Pécresse 158,486 ; Le Pen 151,654 ; Zemmour 108,757 ; Mélenchon 102,994 ; Jadot 70,613 ; Hidalgo 55,573 ; Poutou 6,877 | 158 h 34 ; 158 h 29 ; 151 h 39 ; 108 h 45 ; 102 h 59 ; 70 h 36 ; 55 h 34 ; 6 h 52 (relevés de l'Arcom cités) | P. Poutou, J. Salingue, B. Walylo, extrait de « Un "petit" candidat face aux "grands" médias » (Libertalia, 2023), L'Anticapitaliste n° 652, 09/03/2023, https://lanticapitaliste.org/opinions/culture/un-petit-candidat-face-aux-grands-medias-0 | Conforme |
| 1er janvier – 27 mars, cumul | Macron 158,6 + 63,7 = 222,3 h ; Poutou 6,9 + 4,8 = 11,7 h | 222 h et 11 h « au 31 mars 2022 » (l'article écrit « temps d'antenne ») | Bondy Blog, 08/04/2022, https://www.bondyblog.fr/politique/presidentielle-2022/egalite-du-temps-de-parole-les-petits-candidats-invisibilises/ | Concordant, non conforme à la lettre : l'article date le relevé « au 31 mars », écrit « temps d'antenne », et tronque (11,7 h → 11 h) |
| Totaux par période | 922,7 h ; 302,3 h ; 172,7 h | 871 h (94 + 567 + 210) ; 279 h (50 + 143 + 86) ; 154 h (22 + 79 + 53), en heures entières par type de média | Arcom, « Rapport sur les campagnes électorales 2022 », p. 14, https://www.vie-publique.fr/files/rapport/pdf/287046.pdf | Écart expliqué par le calcul, pas par le texte du rapport : sans RFI, France 24, TV5Monde, Euronews et RT France, les fichiers donnent 871,4 h, 280,9 h et 155,1 h, soit les totaux du rapport à l'arrondi près (généralistes 94,2 h, chaînes d'information 567,3 h, radios avec BFM Business 210,0 h au 7 mars, soit 871,5 h par catégorie arrondie). Le rapport semble laisser de côté les services internationaux (aucune phrase du rapport ne le dit dans ce qui a été lu) ; la page les garde, comme les relevés par candidature cités par la presse |
| 28 mars – 8 avril, par candidature | 13,7 à 14,6 h | Non trouvé | rapport de l'Arcom (aucun temps par candidature), presse en accès libre | Non trouvé |

**Conclusion.** Les chiffres par candidature concordent avec les relevés de l'Arcom repris par la presse ; les totaux concordent avec le rapport de l'Arcom une fois les services internationaux retirés, par un rapprochement arithmétique, ce que dit le deuxième point « À savoir ».

**Pages consultées** : https://www.data.gouv.fr/datasets/temps-de-parole-des-candidats-election-presidentielle-2022 et son API, le 16/12/2026.

## Mises à jour

Aucune.

## Relecture

- [x] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée, et la mention qu'elle demande.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
