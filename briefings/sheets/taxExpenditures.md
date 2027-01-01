# `taxExpenditures` · Les niches fiscales (saisi à la main)

**Vérifiée le 31/12/2026** : la série de la Cour des comptes a été confrontée à une autre de ses publications ; un écart de 0,1 Md€ en 2021, dit dans la section « Double vérification ». La relecture par une personne reste à faire.

| Champ | Valeur |
| --- | --- |
| Indicateur | `taxExpenditures`, dossier « Économie et fiscalité » (`economy`), page de type série, demande du PO du 31/12/2026 |
| Données | `briefings/manual/taxExpenditures.json`, saisi à la main le 2026-12-31 depuis la note de la Cour des comptes, l'annexe au projet de loi de finances pour 2027 et l'analyse de l'exécution budgétaire 2025 |
| Sources | 1. Cour des comptes, « Les dépenses fiscales : maîtriser leur nombre et leur coût », note thématique, https://www.ccomptes.fr/fr/publications/note-thematique-les-depenses-fiscales, PDF https://www.ccomptes.fr/sites/default/files/2026-11/20261109-note-structurelle-Depenses-fiscales.pdf (09/11/2026), citation seule. 2. Direction du budget, « Évaluation des voies et moyens, tome II, Dépenses fiscales, annexe au projet de loi de finances pour 2027 », page https://www.budget.gouv.fr/documentation/les-documents-annexes-au-plf/evaluations-voies-moyens-tome-2, PDF https://www.budget.gouv.fr/documentation/file-download/34342 (05/10/2026), Licence Ouverte 2.0. 3. Cour des comptes, « Le budget de l'État en 2025 – Résultats et gestion – Dépenses fiscales », https://www.ccomptes.fr/sites/default/files/2026-04/NEB-2026-Depenses-fiscales.pdf (22/04/2026), citation seule. Toutes en français seulement |
| Séries | Toutes annuelles, en milliards d'euros courants. `total` : coût à périmètre constant, toute la TVA comptée, 2005 à 2025, 21 points, 2025 `provisional` (source 1, graphique n° 3, p. 14, courbe « Périmètre initial »). `government` : périmètre du Gouvernement, la seule part de TVA de l'État, 2022 à 2027, 6 points, 2026 et 2027 `projection` (2022 à 2024 : source 3 ; 2025 à 2027 : source 2, p. 15 à 18). `researchCredit`, `homeEmployment`, `pensionAllowance`, `dutreil`, `profitSharing` : les cinq niches les plus coûteuses en 2025, même périmètre (source 2, p. 17-18) |
| Chiffre clé | 105,6 Md€ en 2025 à périmètre constant, une estimation, en hausse (103,1 Md€ en 2024) ; à côté, 91,7 Md€ selon le Gouvernement |
| Règles | Saisie à la main. Les deux périmètres ne sont jamais dans la même vue. Le coût de 2025 (`total`) est l'estimation du projet de loi de finances pour 2026, que la Cour reprend. La prévision de 2026 à périmètre constant (100,9 Md€, même source) n'est pas saisie : l'annexe pour 2027 l'a dépassée, sans donner de total à ce périmètre. La courbe « hors CICE » n'est pas saisie : le graphique ne donne pas ses valeurs |
| Première édition | À remplir à la publication |

## « À savoir »

1. La hausse sur vingt ans. Source : note, p. 7 (« passé de 54,6 Md€ en 2005 à 105,6 Md€ en 2025, à périmètre constant et en euros courants » ; « En euros constants, la progression reste particulièrement forte (+ 42 %) » ; « passée de 3 % à 3,5 % »). Les 93 % sont calculés (105,6 / 54,6). La Cour écrit « quasi-doublement » dans son texte et « a doublé » dans ses chiffres clés.
2. Les deux comptes. Source : note, p. 14, note 9 (« la seule part de TVA revenant à l'État » ; « Ce changement de périmètre, que la Cour conteste, a pour effet de réduire en apparence le montant des dépenses fiscales ») ; annexe pour 2027, p. 11 et p. 15 (total 2025 : 91 664 M€).
3. Le CICE. Source : note, p. 13-14 (« le principal moteur de leur hausse » entre 2014 et 2019 ; sa transformation « a mécaniquement réduit le périmètre affiché des dépenses fiscales d'environ 20 Md€, sans modifier la dépense publique totale »).
4. Ce que le coût ne dit pas. Source : note, p. 26 (« en supposant un comportement stable des agents économiques ») et p. 11 (des « conventions évolutives et parfois arbitraires » ; « le quotient familial figurait dans ce classement jusqu'en 1997 »). « Ne rapporterait pas forcément son coût » est notre lecture de cette hypothèse.

Les quatre points en anglais disent la même chose que le français.

## Ce qu'on entend

Aucune affirmation. « Le coût des niches a doublé en vingt ans » est confirmé en euros courants (+93 %) et seulement nuancé par la hausse des prix : une affirmation que les chiffres ne démentent pas n'a pas sa place ici.

## Double vérification

Faite le 31/12/2026 par un agent Claude : PDF téléchargés et lus avec `pdftotext`, le graphique n° 3 relu sur la page rendue en image.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| `total`, 2018 à 2025 | 99,0 ; 99,9 ; 92,7 ; 89,6 ; 95,3 ; 95,2 ; 103,1 ; 105,6 | 99,0 ; 99,9 ; 92,7 ; 89,5 ; 95,3 ; 95,2 ; 103,1 ; 105,6 (tableau n° 3, ancienne convention TVA) | source 3 | Conforme ; 2021 diffère de 0,1 Md€, la valeur de la note, plus récente, est gardée |
| `total`, 2005 à 2017 | 54,6 à 93,4 | 54,6, 72,9, 72,1 et 85,1 aussi au graphique n° 1 de la même note | source 1 | Conforme, sans autre publication pour ces années |
| `government`, 2025 | 91,664 | 91,83 au projet de loi de finances pour 2026 | source 3 | Conforme : révisé en baisse par l'annexe pour 2027, chiffrage définitif |
| Les cinq niches | 7,273 ; 6,879 ; 5,347 ; 3,8 ; 3,077 | 8,068 ; 7,029 ; 5,322 ; 4,0 ; 2,890 au projet de loi de finances pour 2026, même ordre | source 1, tableau n° 1 | Conforme : l'annexe pour 2027 est plus récente |

**Conclusion.** Aucun écart non expliqué, sauf l'arrondi de 2021.

## Réserves

- Au périmètre constant, 2005 à 2017 ne repose que sur la note de la Cour.
- Avec toute la TVA, les taux réduits de la restauration et des travaux dans les logements entreraient sans doute parmi les cinq premières niches : l'annexe pour 2027 ne compte que la part de l'État (2,3 Md€ chacun). La page le dit.
- La page de la Direction du budget refuse les scripts : sa date (05/10/2026) a été relevée dans un navigateur le 31/12/2026.
- La loi n° 2026-1330 du 30 décembre 2026 de finances pour 2027 plafonne l'abattement des pensions à 1 000 € (article 7) : la prévision de 2027 (`government`) est celle du projet de loi, déposé avant.
- La Cour compte 474 dispositifs en 2025, l'annexe pour 2027 en compte 459 : aucun des deux nombres n'est sur la page.

## Mises à jour

Aucune.
