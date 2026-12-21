# `compensationBenefit` · La prestation de compensation du handicap (saisie à la main)

**Vérifiée le 30/11/2026, relue le 01/12/2026** : chaque valeur lue dans le document du producteur, et recoupée (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `compensationBenefit`, dossier « Santé » (`health`), aussi dans « Pouvoir d'achat et logement » (`purchasingPower`), page de type série, ticket Mitchnsun/moi-president#572 (recherche du 30/11/2026) |
| Données | `briefings/manual/compensationBenefit.json`, saisi à la main le 2026-11-30 |
| Sources | DREES, « Les bénéficiaires de l'aide sociale départementale aux personnes âgées ou handicapées » (2026-09-03), https://data.drees.solidarites-sante.gouv.fr/explore/dataset/les-beneficiaires-de-l-aide-sociale-departementale-aux-personnes-agees-ou-handic/, licence `etalab-2.0` ; CNSA, « Les chiffres clés de l'aide à l'autonomie 2026 » (2026-06-30), https://www.cnsa.fr/sites/default/files/2026-06/PUB-CNSA-CC2026-WEB-ACCESS.pdf, licence `citation-only` |
| Série `pch` | count, 13 points, 2013 à 2025 ; 2025 = 468 633 bénéficiaires (droits ouverts au 31/12), provisoire (« 2025 (p) », feuille « Tab1-ph », cellule Q10 du fichier `paph_les_beneficiaires_de_l_aide_sociale_departementale_en_2025_donnees_provisoires_xlsx`, jeu modifié le 03/09/2026) ; définitifs annoncés pour décembre 2026 |
| Série `apa` | count, 12 points, 2013 à 2024 ; 2023 et 2024 révisées par la DREES (1365344 et 1386822, au lieu de 1367256 et 1392676 ; feuille « Tab1-pa », ligne 15 « dont APA » du fichier des données provisoires 2025) ; 2025 « nd » (rupture de série à compter de 2025, LFSS 2024, art. 79) |
| Chiffre clé | 468633, 2025 (provisoire), tendance up (436740 en 2024) |
| Règles | Les seules valeurs lues dans le document du producteur ; aucune valeur vue seulement dans la presse ou un résumé de recherche (règle du PO du 30/11/2026). La recherche : `research/dossiers-agri-handicap-2026-11/` dans le dépôt de l'app |
| Première édition | à remplir |

## « À savoir »

1. La PCH, versée par les départements, finance l'aide humaine, les aides techniques, l'aménagement du logement ou du véhicule. L'aide humaine attribuée était de 867 € par mois en moyenne en 2024, selon la CNSA.
2. La PCH a remplacé l'allocation compensatrice pour tierce personne (ACTP) en 2006 : 41 008 personnes avaient encore l'ACTP fin 2024.
3. L'APA concerne les personnes âgées dépendantes : les deux publics ne s'additionnent pas.

## Double vérification

Séries relues dans le fichier des séries longues de la DREES (feuille « Données nationales », mise à jour le 03/09/2026) par un agent Claude (Sonnet) le 30/11/2026 ; recoupées avec la CNSA (Chiffres clés 2026 : « de 255 000 en 2014 à 437 000 en 2024 », relu le 30/11/2026). 867 € lu dans le même PDF de la CNSA par l'agent.

**Conclusion.** Aucun écart non expliqué.

## Mises à jour

- **21/12/2026** : sources relues, aucune valeur changée : jeu de la DREES (https://data.drees.solidarites-sante.gouv.fr/explore/dataset/les-beneficiaires-de-l-aide-sociale-departementale-aux-personnes-agees-ou-handic/, modifié le 03/09/2026 ; fichier provisoire 2025, feuilles « Tab1-pa » ligne 15 et « Tab1-ph » ligne 10 : PCH 2013 à 2025 et APA 2013 à 2024 conformes ; séries longues, « Données nationales » : ACTP 41 008 fin 2024) et CNSA, Chiffres clés 2026 (https://www.cnsa.fr/sites/default/files/2026-06/PUB-CNSA-CC2026-WEB-ACCESS.pdf : 867 € par mois, de 255 000 en 2014 à 437 000 en 2024). Les données définitives 2025 ne sont pas dans le jeu à ce jour (aucun nouveau fichier).
- **01/12/2026** (vérification avant la 0.3.0) : APA 2023 et 2024 révisée (1 365 344 et 1 386 822, fichier des données provisoires 2025 de la DREES, septembre 2026) ; PCH 2025 saisie avec le statut provisoire : 468 633 (chiffre clé 436 740 → 468 633) ; l'ACTP 2025 (39 007, provisoire) n'est pas écrite dans les notes ; définitifs annoncés pour décembre 2026.
