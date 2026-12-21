# `disabilityFacilities` · Les places pour les personnes handicapées (saisie à la main)

**Vérifiée le 30/11/2026** : chaque valeur lue dans le document du producteur, et recoupée (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `disabilityFacilities`, dossier « Santé » (`health`), page de type série, ticket Mitchnsun/moi-president#572 (recherche du 30/11/2026) |
| Données | `briefings/manual/disabilityFacilities.json`, saisi à la main le 2026-11-30, valeurs relues à la source le 2026-12-21 |
| Sources | DREES, « Personnes en situation de handicap (indicateurs territoriaux) » (2026-12-21), https://data.drees.solidarites-sante.gouv.fr/explore/dataset/627_personnes-en-situation-de-handicap/, licence `etalab-2.0` ; DREES, « L'enquête auprès des établissements et services pour enfants et adultes handicapés (ES-Handicap) » (2025-11-19), https://data.drees.solidarites-sante.gouv.fr/explore/dataset/434_l-enquete-aupres-des-etablissements-et-services-pour-enfants-et-adultes-hand/, licence `etalab-2.0` |
| Série `adultHousing` | perThousand, 13 points, 2013 à 2025 |
| Série `childInstitutions` | perThousand, 13 points, 2013 à 2025 |
| Chiffre clé | 4.15, 2025, tendance stable |
| Règles | Les seules valeurs lues dans le document du producteur ; aucune valeur vue seulement dans la presse ou un résumé de recherche (règle du PO du 30/11/2026). La recherche : `research/dossiers-agri-handicap-2026-11/` dans le dépôt de l'app |
| Première édition | à remplir |

## « À savoir »

1. Fin 2022, l'enquête de la DREES comptait 355 520 places pour adultes et 173 740 pour enfants, services compris. Une personne peut occuper plusieurs places.
2. Les données ne disent rien des listes d'attente ni des personnes sans solution.
3. Les écarts entre départements sont très grands : certains accueillent des personnes venues d'ailleurs, d'autres en envoient au loin, jusqu'en Belgique.

## Double vérification

Taux d'équipement lus dans l'API des indicateurs territoriaux de la DREES (jeu 627, modifié le 06/10/2026) par un agent Claude (Sonnet) le 30/11/2026 ; places de 2022 sommées par l'agent dans les fichiers ES-Handicap 2022 (tableau 1), recoupées avec les Études et Résultats n° 1331 et 1332 (355 600 et 173 790, à la dizaine près).

**Conclusion.** Aucun écart non expliqué.

## Mises à jour

- **21/12/2026** : jeu 627 de la DREES, modifié le 21/12/2026, relu en entier : `childInstitutions` révisée sur ses 13 années, de +0,02 à +0,09 (2013 : 6,36 → 6,43 ; 2017 : 6,37 → 6,46 ; 2023 : 7,37 → 7,39 ; 2024 : 7,65 → 7,67 ; 2025 : 7,99 → 8,01) ; la DREES n'en donne pas la raison. `adultHousing` : inchangée.
- **01/12/2026** : valeurs relues à la source, date de récupération au 01/12/2026.
