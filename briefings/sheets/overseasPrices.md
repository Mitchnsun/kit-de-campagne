# `overseasPrices` · Les prix outre-mer (saisie à la main)

**Vérifiée le 05/12/2026** : chaque valeur lue dans les deux publications de l'Insee et dans le classeur de la première ; les valeurs arrondies à l'unité recoupées avec les valeurs au dixième de l'Insee Première (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `overseasPrices`, dossier « Pouvoir d'achat et logement » (`purchasingPower`), page de type comparaison ; chiffres des cartes du PO des 04 et 05/12/2026 (`research/chiffres-cartes-2026-12/` dans le dépôt de l'app), carte `martiniqueCost` |
| Données | `briefings/manual/overseasPrices.json`, saisi à la main le 2026-12-05 |
| Sources | 1. Insee, « En Martinique, les produits alimentaires sont 40 % plus chers qu'en France métropolitaine », Insee Analyses Martinique n° 63 (11/07/2023), https://www.insee.fr/fr/statistiques/7649202, classeur https://www.insee.fr/fr/statistiques/fichier/7649202/ma_ina_63.xlsx, Licence Ouverte 2.0 ; 2. Insee, « Les prix restent plus élevés dans les DOM, en particulier pour les produits alimentaires », Insee Première n° 1958 (11/07/2023), https://www.insee.fr/fr/statistiques/7648939, Licence Ouverte 2.0. Pages en français seulement (`/en/statistiques/7649202` : 404) |
| Séries `martinique`, `guadeloupe`, `guyane` | percent, écart de Fisher de l'ensemble des prix : 2010, 2015, 2022 (source 1, figure 2) : Martinique 10, 12, 14 ; Guadeloupe 8, 13, 16 ; Guyane 13, 12, 14 |
| Ventilation `byFunction` | percent, Martinique 2022, écart de Fisher par grande fonction (source 1, figure 3), les douze lignes de l'Insee, de l'ensemble (14) aux transports (−5), alimentation 40 |
| Ventilation `byDepartment` | percent, 2022, écart de Fisher de l'ensemble (source 1, figure 1) : Guadeloupe 16, Martinique 14, Guyane 14, La Réunion 9, Mayotte 10 (hors loyers) |
| Ventilation `foodByDepartment` | percent, 2022, alimentation (source 2, texte : « +42 % entre la Guadeloupe et la France métropolitaine, +40 % pour la Martinique, +39 % pour la Guyane, +37 % pour La Réunion et +30 % pour Mayotte ») |
| Chiffre clé | +14 %, 2022, Martinique, tendance up (12 en 2015) |
| Règles | Toutes les valeurs à l'unité, comme l'Insee les arrondit dans le texte et dans la source 1 ; les valeurs au dixième de la source 2 servent au recoupement. Ni La Réunion ni Mayotte dans les séries : la source 1 ne couvre que les Antilles et la Guyane, et la page garde les valeurs à l'unité |
| Première édition | à remplir |

## Carte

`martiniqueCost` lit `byFunction` (`CARD_FIGURES`) : l'ensemble (+14 %) et l'alimentation (+40 %), choisis par le PO.

## « À savoir »

1. L'écart de Fisher est la moyenne de deux calculs : +17 % avec le panier d'un ménage de France métropolitaine, +11 % avec celui d'un ménage martiniquais (source 1, figure 1 et « Pour comprendre »).
2. Champ : hors fioul, gaz de ville et transports ferroviaires, et à Mayotte hors loyers ; santé en prix bruts « avant remboursement par la sécurité sociale et les complémentaires santé » (source 1).
3. Le panier et les structures de consommation « n'étaient pas identiques à chacune de ces dates, mais tout de même suffisamment proches pour pouvoir réaliser des comparaisons temporelles » (source 1, figure 2).
4. Les transports, −5 %, seul poste moins cher en Martinique (source 1, figure 3).

## Double vérification

Faite le 05/12/2026 par un agent Claude (Opus), pages ouvertes (curl) et classeur lu.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé, Martinique 2022 | 14 | 13,8 (Insee Première n° 1958, figure 1) ; 14 dans le classeur de la source 1 | https://www.insee.fr/fr/statistiques/7648939 | Conforme (arrondi) |
| Alimentation, Martinique 2022 | 40 | 40,2 (Insee Première, figure 3) | même page | Conforme (arrondi) |
| Guadeloupe, Guyane, La Réunion, Mayotte 2022 | 16, 14, 9, 10 | 15,8 ; 13,7 ; 8,9 ; 10,3 | même page, figure 1 | Conforme (arrondis) |
| Séries 2010 et 2015 | Martinique 10, 12 ; Guadeloupe 8, 13 ; Guyane 13, 12 | 9,7, 12,3 ; 8,3, 12,5 ; 13,0, 11,6 | même page, figure 2 | Conforme (arrondis) |
| Alimentation des cinq DOM | 42, 40, 39, 37, 30 | 41,8 ; 40,2 ; 39,4 ; 36,7 ; 30,2 | même page, figure 3 | Conforme (arrondis) |
| Postes de la Martinique | figure 3 de la source 1 | classeur `ma_ina_63.xlsx`, feuille « Figure 3 » | source 1 | Conforme (même publication) |

Les postes de la Martinique autres que l'alimentation n'ont été lus que dans la source 1 (page et classeur), pas dans une autre publication.

**Conclusion.** Aucun écart : l'Insee Analyses arrondit à l'unité les valeurs au dixième de l'Insee Première.

**Pages consultées** le 05/12/2026 : les deux pages et le classeur ci-dessus.

## Mises à jour

Aucune. La prochaine enquête de comparaison spatiale des prix de l'Insee n'est pas datée dans les pages lues.

## Relecture

- [x] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source principale (Insee Première).
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée (Licence Ouverte 2.0 de l'Insee : citer la source et la date).
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
