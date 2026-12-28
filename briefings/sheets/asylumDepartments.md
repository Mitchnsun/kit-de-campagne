# `asylumDepartments` · Demandes d'asile par département (saisi à la main)

**Vérifiée le 07/12/2026** : totaux de l'Ofpra recoupés avec l'annexe 1 de son rapport d'activité 2025, population de la France recoupée avec la somme des départements ; aucun écart. Les taux sont calculés : aucun producteur ne les publie (voir « Règles »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `asylumDepartments`, dossier « Immigration » (`immigration`), page de type carte, ticket Mitchnsun/moi-president#142 (PO, 07/12/2026 : une page à part, la carte des premières demandes pour 100 000 habitants) |
| Données | `briefings/manual/asylumDepartments.json`, saisi le 2026-12-07 par un calcul à partir du fichier de l'Ofpra et de l'API Melodi de l'Insee. Le script de `immigrationAsylum` ne lit pas ce fichier : data.gouv.fr coupe la connexion depuis les conteneurs où tournent les agents. Le fichier a été relevé par un agent navigateur et transmis par le PO |
| Sources | 1. Ofpra, « Demandes d'asile et de statut d'apatride déposées devant l'Ofpra » (data.gouv.fr, fichier `ofpra-demandes-dept-2025.csv` créé et modifié le 12/08/2026), page https://www.data.gouv.fr/datasets/demandes-dasile-et-de-statut-dapatride-deposees-devant-lofpra, fichier stable https://www.data.gouv.fr/api/1/datasets/r/fa264d46-1a63-4cee-ab90-e9fdf1953891 (6 599 octets, 121 lignes de données, SHA-1 `d289d895c211b6ada3808ca4079bb7313b5601d6`, identique à celui de la page), Licence Ouverte 2.0 ; documentation `documentation-ofpra-demandes.pdf` mise à jour le 04/08/2026. 2. Insee, « Estimations localisées de population - séries longues » (`DS_ESTIMATION_POPULATION`, modifié le 05/08/2026 selon le catalogue Melodi), https://catalogue-donnees.insee.fr/fr/catalogue/recherche/DS_ESTIMATION_POPULATION, API https://api.insee.fr/melodi/data/DS_ESTIMATION_POPULATION?GEO=DEP&TIME_PERIOD=2025&SEX=_T&AGE=_T&EP_MEASURE=POP_JAN_1ST, Licence Ouverte 2.0 |
| Séries | `firstApplications` : premières demandes déposées à l'Ofpra, 2025 (111 343 ; le chiffre clé). `reexaminations` : réexamens, 2025 (33 713, sous le chiffre clé). Une seule année : le fichier de l'Ofpra par département est celui de 2025 |
| Départements | `firstApplicationsRate` : premières demandes de 2025 pour 1 000 habitants au 1er janvier 2025, arrondies à 4 décimales, affichées pour 100 000 habitants (`departmentUnits` de l'app) ; 99 départements. Exemples : Guyane 3 664 pour 297 455 habitants, 1 231,8 ; Mayotte 1 492 pour 329 208, 453,2 ; Paris 7 705 pour 2 065 560, 373,0 ; Seine-Saint-Denis 2 947 pour 1 731 789, 170,2 ; La Réunion 54 pour 904 180, 6,0 |
| Chiffre clé | 111 343 premières demandes, période « 2025 », sans tendance (une seule année) |
| Règles | Lignes de niveau « Département » seulement (les lignes « Total » et « Région » sont des agrégats, à ne pas additionner). Jointure par code : certains noms ont perdu leur apostrophe (« Côte-d Or »). Hors carte : la Corse, regroupée sous « Autres départements » de sa région (2 premières demandes, 2 réexamens ; ni `2A` ni `2B`), Saint-Martin (code `9715`, 113 premières demandes, hors des 101 départements des cartes) et « N/D » (229 premières demandes, 259 réexamens). Somme des 99 départements : 110 999 ; avec Saint-Martin, N/D et la Corse : 111 343, le total du fichier. Population : estimation provisoire au 1er janvier 2025 (`POP_JAN_1ST`), France 68 851 996, égale à la somme des 101 départements ; taux national 161,7, arrondi à 162 dans les notes |
| Première édition | À remplir à la publication |

## « À savoir »

1. Ce que compte la carte : les premières demandes déposées à l'Ofpra en 2025, selon le département de résidence du demandeur, pour 100 000 habitants ; les mineurs déposent en leur nom et sont comptés ; réexamens et réouvertures hors carte. Source : fichier de l'Ofpra (onglet « Description » de data.gouv.fr : « réparties selon le département de résidence du demandeur ») ; documentation de l'Ofpra, p. 3 (« Tous les mineurs sont ainsi comptabilisés dans les données présentées ici ») ; Insee, Melodi (« Les estimations de population au 1er janvier de l'année N sont des données provisoires »).
2. L'Ofpra compte les demandes déposées chez lui, hors Dublin (162 pour 100 000) ; Eurostat compte aussi les procédures Dublin (169 pour 100 000, page `asylumProtection`). Source : documentation de l'Ofpra, p. 3 (le total diffère de celui du ministère, qui inclut les demandeurs sous procédure Dublin) ; fiche `asylumProtection` (« Primo-demandeurs pour 100 000 habitants », 169).
3. Hors carte : la Corse, Saint-Martin et « N/D » ; l'Ofpra ne définit ni « N/D » ni le « département de résidence ». Source : documentation de l'Ofpra, p. 6 (« Les départements ou collectivités situées Outre-mer totalisant moins de 5 premières demandes sont regroupés sous le libellé « Autres départements » » ; la Corse y figure pourtant, dans sa région) ; relevé de l'agent navigateur du 07/12/2026 (aucune définition trouvée).

## Double vérification

Faite le 07/12/2026 par un agent Claude, sans repasser par le fichier de l'Ofpra pour les totaux.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Premières demandes 2025 | 111 343 | 111 343 (annexe 1 du rapport d'activité 2025, relevée dans la fiche `asylumProtection`) | https://www.ofpra.gouv.fr/sites/default/files/2026-07/Rapport%20d%27activit%C3%A9%202025%20Ofpra.pdf | Conforme |
| Réexamens 2025 | 33 713 | 33 713 (même annexe) | idem | Conforme |
| Total 2025 | 111 343 + 33 713 + 214 = 145 270 | « 145 270 demandes enregistrées en 2025 » | idem | Conforme |
| Population de la France au 1er janvier 2025 | 68 851 996 (somme des départements) | 68 851 996 (`GEO=FRANCE`, « France ») ; Eurostat 68 882 600 | API Melodi ; fiche `asylumProtection` | Conforme ; l'écart avec Eurostat tient aux révisions de l'estimation |
| Taux national | 161,7 | 169,1 chez Eurostat, qui compte aussi les procédures Dublin (116 475 primo-demandeurs) | fiche `asylumProtection` | Écart expliqué (note 2) |

**Conclusion.** Les totaux de l'Ofpra et la population sont conformes ; les taux par département sont un calcul de l'app, dit dans le titre de la carte et dans la note 1.

**Pages consultées** : le fichier et sa documentation par l'agent navigateur du PO le 07/12/2026 ; l'API Melodi le 07/12/2026.

## Mises à jour

- **28/12/2026** : fichier de l’Ofpra retéléchargé sur data.gouv.fr (même SHA-1, jeu modifié le 12/08/2026) et API Melodi de l’Insee réinterrogée (modifiée le 05/08/2026) : 111 343, 33 713 et les taux des 99 départements recalculés : identiques. Eurostat : 116 475 primo-demandeurs en 2025, inchangé.

## Relecture

- [x] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée, et la mention qu'elle demande (Licence Ouverte 2.0 sur la page data.gouv.fr du fichier, relevée par l'agent navigateur ; Insee : Licence Ouverte 2.0).
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
