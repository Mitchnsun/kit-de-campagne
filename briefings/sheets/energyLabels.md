# `energyLabels` · Les passoires thermiques

**Vérifiée le 25/11/2026** : chiffres relus dans les fichiers XLSX et la publication du SDES par l'agent principal, après la recherche d'un agent Claude (modèle Sonnet) ; un second producteur n'a pas été ouvert (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `energyLabels`, volet de « Le logement » (`housing`), dossier « Pouvoir d'achat et logement » (`purchasingPower`), page de type série, ticket #541 de l'app |
| Données | `briefings/manual/energyLabels.json`, saisi à la main le 2026-11-25, 2026 ajouté le 2026-12-21, depuis trois fichiers XLSX du SDES |
| Sources | SDES-ONRE, « Le parc de logements par classe de performance énergétique au 1er janvier 2026 », publié le 09/12/2026, https://www.statistiques.developpement-durable.gouv.fr/le-parc-de-logements-par-classe-de-performance-energetique-au-1er-janvier-2026 , fichier https://www.statistiques.developpement-durable.gouv.fr/media/9934/download?inline (feuille `Ensemble`, colonnes « DPE 2026 Résidences principales ») et publication https://www.statistiques.developpement-durable.gouv.fr/media/9936/download?inline ; SDES-ONRE, « Le parc de logements par classe de performance énergétique au 1er janvier 2025 », publié le 12/11/2025, https://www.statistiques.developpement-durable.gouv.fr/le-parc-de-logements-par-classe-de-performance-energetique-au-1er-janvier-2025 , fichier https://www.statistiques.developpement-durable.gouv.fr/media/8810/download?inline (feuille `Ensemble`, colonnes « DPE 2024 » et « DPE 2025 Résidences principales ») et publication https://www.statistiques.developpement-durable.gouv.fr/media/8813/download?inline ; SDES-ONRE, « … au 1er janvier 2023 », publié le 20/11/2023, https://www.statistiques.developpement-durable.gouv.fr/le-parc-de-logements-par-classe-de-performance-energetique-au-1er-janvier-2023 , fichier https://www.statistiques.developpement-durable.gouv.fr/media/6806/download?inline (feuille `Ensemble`, colonnes « DPE 2023 Résidences principales ») ; licence ouverte (mentions légales du site, décret n° 2017-638), https://www.statistiques.developpement-durable.gouv.fr/mentions-legales |
| Séries | Résidences principales, France métropolitaine, au 1er janvier 2023, 2024, 2025 et 2026, rupture en 2026 (`breaks` : coefficient de l'électricité) : `poorShare` (part des étiquettes F et G, ligne « Passoires », en %, arrondie au dixième), `poorCount` (leur nombre, en milliers dans le fichier, arrondi au millier), `labelA` à `labelG` (part de chaque étiquette, en %, arrondie au dixième ; les sept font 99,8 à 100,0 % à l'arrondi) |
| Chiffre clé | 10,0 % au 1er janvier 2026 (0,10005 dans le fichier), en baisse (12,7 % en 2025), surtout par la réforme du coefficient de l'électricité ; le nombre à côté, 3 112 000 (3 111,9 milliers) |
| Règles | 2024 et 2025 lus dans l'édition 2025, qui donne les deux ; 2023 dans l'édition 2023 ; le 1er janvier 2022 de l'édition 2023 (données révisées, Fidéli 2020) n'est pas repris. 2026 lu dans l'édition 2026 ; sa rupture est dans `breaks` et dans la note 2 |
| Première édition | La prochaine édition du kit |

## « À savoir »

1. 10,0 % et 12,7 %, environ 3,1 millions : fichier de l'édition 2026 et sa publication, p. 1. « Estimation » : même page (DPE de l'Ademe de juillet 2025 à juin 2026, extrapolés au parc avec Fidéli).
2. Publication de 2026, p. 1 : « Près de 88 % de la baisse des passoires énergétiques est imputable à la révision du coefficient d'énergie primaire de l'électricité de 2,3 à 1,9. » ; encadré 1 : « le changement de coefficient fait sortir 700 000 logements des passoires énergétiques ». Arrêté du 13 août 2025, NOR ATDL2519132A.
3. Publication de 2026, encadré 2 : à 1,7, « le nombre de passoires parmi les résidences principales baisserait d'environ 294 000 » (9,1 %) ; arrêté du 19 août 2026, NOR VLOL2617030A, en vigueur le 1er janvier 2027. Publication de 2025, p. 1 : « Près de 40 % de la baisse par rapport au 1er janvier 2024 est imputable à la réforme du calcul du DPE pour les petites surfaces ».
4. Publication de 2026, encadré 1, tableau 1 : maisons 12,1 %, appartements 7,4 %, parc privé 10,0 %, parc social 5,6 %.

## Double vérification

Faite le 25/11/2026 : la recherche d'un agent Claude (modèle Sonnet, rapport `research/briefings-quiz-2026-11/verification-regles.md` de l'app), puis la relecture des cellules et du PDF par l'agent principal.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Passoires 2025 | 12,7 % | 12,7 % (« 12,7 % ») | Page de l'édition 2025 et sa publication | Conforme |
| Passoires 2024 | 13,9 % ; 4 242 000 | 4 242 milliers, 13,9 % | Édition 2024 (fichier `/media/7941`) | Conforme |
| Passoires 2023 | 15,7 % ; 4 751 000 | baisse de 836 000 depuis 2023 (4 751 − 3 915) | Publication de 2025, p. 1 | Conforme |
| Un autre producteur (Ademe, Anah) | | Non ouvert | | Non trouvé : le SDES est la source statistique de référence, l'Ademe fournit les DPE bruts |

**Conclusion.** Les chiffres sont ceux du SDES, cohérents d'une édition à l'autre et avec le texte de la publication.

**Pages consultées** le 25/11/2026 : celles du tableau.

## Mises à jour

- **21/12/2026** : édition au 1er janvier 2026 (SDES, 09/12/2026) : point 2026 ajouté aux neuf séries, avec une rupture ; les valeurs de 2025 y sont inchangées. Chiffre clé : 10,0 %. Les quatre notes réécrites. Source ajoutée en tête (registre de l'app : Mitchnsun/moi-president#782).
- **01/12/2026** : valeurs relues à la source, date de récupération au 01/12/2026.

## Relecture

- [x] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée, et la mention qu'elle demande.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
