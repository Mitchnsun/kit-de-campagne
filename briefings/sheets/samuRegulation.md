# `samuRegulation` · Le recours au Samu (saisie à la main)

**Vérifiée le 20/12/2026** : chaque valeur lue dans les classeurs de la DREES et recoupée avec le texte de ses deux publications (section « Double vérification ») ; la presse a été lue pour le contexte, pas pour les chiffres.

| Champ | Valeur |
| --- | --- |
| Indicateur | `samuRegulation`, cinquième volet de la page « Santé » (`healthCare`, dossier `health`), page de type série avec sa carte des départements ; le 15 saturé (Mitchnsun/moi-president#768, PO, 20/12/2026), carte `fifteenQueue` |
| Données | `briefings/manual/samuRegulation.json`, saisi à la main le 2026-12-20 depuis les deux classeurs ci-dessous (lus par un agent Claude, Sonnet, puis relus dans le fichier) |
| Sources | (1) DREES, « Les établissements de santé en 2024 - Édition 2026 », fiche 21 « La médecine d'urgence » (Panoramas de la DREES, 20/05/2026, p. 151 à 156), https://drees.solidarites-sante.gouv.fr/publications-communique-de-presse-documents-de-reference/panoramas-de-la-drees/260520-Etablissements-de-sant%C3%A9-en-2024, classeur https://drees.solidarites-sante.gouv.fr/sites/default/files/2026-07/ES%202026%20-%20Fiche%2021%20-%20La%20m%C3%A9decine%20d%27urgence.xlsx ; (2) DREES, Études et Résultats n° 1325, « Samu : un taux de recours en hausse à la suite de la crise sanitaire et des mesures de régulation des urgences » (L. Delort, S. Delage, 21/01/2025), https://drees.solidarites-sante.gouv.fr/publications-communique-de-presse/etudes-et-resultats/250121_ER_samu-taux-de-recours, classeur https://drees.solidarites-sante.gouv.fr/sites/default/files/2025-01/ER_SAMU_PM_MEL.xlsx ; licence `etalab-2.0` pour les deux |
| Série `regulationFiles` | count, dossiers de régulation ouverts par les Samu, France (Saint-Martin et Saint-Barthélemy compris), 2014 à 2024, 11 points ; source (1), feuille « Graphique 2 », série révisée en 2026 |
| Série `medicalRegulationFiles` | count, dont dossiers de régulation médicale, 2014 à 2024, 11 points ; source (1), même feuille |
| Série `recourseRate` | percent, dossiers de régulation pour 100 habitants, 2014 à 2022, 9 points ; source (2), feuille « Graphique 1 », arrondis au centième |
| Séries `answeredCalls`, `answeredUnderMinute` | percent, part des appels entrants décrochés, puis part des appels décrochés qui l'ont été en moins d'une minute, 2018 à 2022, 5 points chacune ; source (2), feuille « Graphique 4 » |
| Départements `departmentRecourse` | percent, dossiers de régulation pour 100 habitants en 2022, les 101 départements ; source (2), feuille « Carte 1 » (écrite en fraction dans le classeur, ici ×100 et arrondie au centième) |
| Chiffre clé | 22 055 646 dossiers, 2024, tendance up (20 720 534 en 2023) |
| Règles | Les valeurs telles que les classeurs les écrivent ; la série des dossiers est celle de 2026, qui révise 2015, 2018 et 2019 par rapport à 2025 (2015 : 14 491 661 contre 15 166 811) ; aucun taux de recours national ni départemental après 2022 n'est publié ; aucun chiffre de presse |
| Première édition | À remplir à la publication |

## Où chaque valeur est lue

- Classeur (1), feuille « Graphique 2 » : « Nombre de dossiers de régulation » 13 992 697 (2014) … 20 732 471 (2022), 20 720 534 (2023), 22 055 646 (2024) ; « Dont nombre de dossiers de régulation médicale » 10 398 875 (2014) … 17 260 554 (2024). Texte de la fiche : « En 2024, les Samu/SAS ont traité 22,1 millions de dossiers », et « 100 Samu/SAS ».
- Classeur (2), feuille « Graphique 1 » : « Taux de recours au Samu (en %) » 21,159… (2014) … 30,559… (2022) ; texte : « environ 21 DR pour 100 habitants. Ce taux de recours est passé à 31 % en 2022 ».
- Classeur (2), feuille « Graphique 4 » : part d'appels décrochés par appels entrants 90,2 (2018) … 88,2 (2022) ; part décrochée en moins d'une minute 86,0 (2018) … 80,2 (2022).
- Classeur (2), feuille « Carte 1 » : Lozère 0,7789 (77,89 %), Seine-et-Marne 0,1923 (19,23 %), Guyane 13,5 % en 2022.

## « À savoir »

1. Un dossier n'est pas un appel : un dossier par appel décroché pour un problème médical, médico-social ou de santé, les appels suivants pour le même motif dans les 24 heures rattachés. Source : (2), encadré des définitions, et (1), note de la fiche.
2. De 14,0 à 22,1 millions de dossiers entre 2014 et 2024 ; les bonds de 2020 (crise sanitaire) et de 2022 (les « mesures Braun », qui « prévoient de réguler davantage l'accès aux urgences, notamment par un appel préalable au Samu »). Source : (1) et (2), résumé et p. 3.
3. Le SAS, sur 22 sites pilotes à partir de 2021, puis « de 2023 sur l'ensemble du territoire » ; les médecins de ville assuraient 40 % de la régulation médicale en 2022, contre 33 % en 2018. Source : (2), résumé et encadré.
4. Les parts d'appels décrochés sont déclarées et en partie imputées (réponse à la question du décroché en moins d'une minute : 65 % des Samu en 2014, 88 % en 2020) ; aucune série publique du temps d'attente depuis 2023 n'a été trouvée le 20/12/2026 (constat de recherche, pas une phrase des sources). Source : (2), encadré des sources, pour le remplissage ; d'après ses « premières estimations », le taux de recours « se stabiliserait en 2023 », sans chiffre publié.

## Double vérification

Faite le 20/12/2026 par un agent Claude (Sonnet) qui a téléchargé les PDF et les classeurs, puis par un second agent Claude (Opus) qui a relu les valeurs dans le texte extrait des classeurs et des PDF.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé 2024 | 22 055 646 | « 22,1 millions de dossiers » ; « 22 millions de dossiers de régulation en 2024 » | texte de la fiche 21 (1) | Conforme |
| 2022 | 20 732 471 | « 20,7 millions de dossiers de régulation » | texte de (2) ; classeur (1) | Conforme, identique dans les deux classeurs |
| 2014 | 13 992 697 | « 13,9 millions dossiers de régulation » | texte de (2), lecture du graphique 1 | Conforme (la DREES tronque à 13,9) |
| Taux 2022 | 30,56 | « passé à 31 % en 2022 » | texte de (2) | Conforme |
| Décroché 2022 | 88,2 et 80,2 | « En 2022, 88 % des appels au Samu sont décrochés dont 80 % en moins d'une minute » | texte de (2), graphique 4 | Conforme |
| Médecins de ville | 40 % en 2022 | « passée de 33 % en 2018 à 40 % en 2022 » | résumé de (2) | Conforme |

Aucune publication d'un autre producteur n'a été lue : la DREES est la seule source publique de ces séries. Les chiffres de presse (37 millions d'appels par an selon un syndicat, 6 % de décroché en moins d'une minute un jour à Paris) n'ont pas de série publique et ne sont pas dans le fichier.

**Conclusion.** Aucun écart ; la série de 2026 révise trois années de celle de 2025, ce que disent les règles.

**Pages consultées** le 20/12/2026 : les deux pages et les deux classeurs ci-dessus, les deux PDF, et https://drees.solidarites-sante.gouv.fr/article/mentions-legales (pied de page de la page : « Sauf mention contraire, tous les contenus de ce site sont sous licence etalab-2.0 »).

## Mises à jour

- **28/12/2026** : les deux classeurs de la DREES relus dans un navigateur, depuis son site (fiche 21, feuille « Graphique 2 » ; ER 1325, feuilles « Graphique 1 », « Graphique 4 » et « Carte 1 », les 101 départements) : identiques. Aucune publication plus récente sur le Samu trouvée.
- 20/12/2026 : relecture dans un navigateur (Chrome), les classeurs lus cellule par cellule et les PDF dans la visionneuse. Relus : la feuille « Graphique 2 » de la fiche 21 (22 055 646 et 13 992 697 dossiers, 17 260 554 dossiers de régulation médicale) ; sa phrase « En 2024, les Samu/SAS ont traité 22,1 millions de dossiers de régulation, dont 17,3 millions de dossiers de régulation médicale » (p. 154) ; les 88 % et 80 % de l'ER 1325 ; la part des médecins de ville, de 33 % en 2018 à 40 % en 2022 (résumé du PDF ; la page web dit « autour de 33 % » de 2014 à 2019, puis 40 % en 2022) ; les 22 sites pilotes du SAS (encadré 1) ; la feuille « Carte 1 » (Lozère 0,7789, Seine-et-Marne 0,1923). Aucun écart.

## Relecture

- [x] Les chiffres clés et quelques points de chaque série recoupés dans le texte des publications (pas chez un autre producteur : il n'y en a pas).
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée (Licence Ouverte 2.0, citer la DREES).
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
