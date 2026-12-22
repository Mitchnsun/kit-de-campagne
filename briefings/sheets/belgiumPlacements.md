# `belgiumPlacements` · Les Français handicapés en Belgique (saisie à la main)

**Vérifiée le 30/11/2026** : chaque valeur lue dans le document du producteur, et recoupée (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `belgiumPlacements`, dossier « Santé » (`health`), page de type comparaison, ticket Mitchnsun/moi-president#572 (recherche du 30/11/2026) |
| Données | `briefings/manual/belgiumPlacements.json`, saisi à la main le 2026-11-30, valeurs relues à la source le 2026-12-01 |
| Sources | Cour des comptes, « L'accueil des Français en situation de handicap en Wallonie » (2024-09-18), https://www.ccomptes.fr/sites/default/files/2024-09/20240918-Accueil-francais-en-situation-de-handicap-en-Wallonie_0.pdf, licence `citation-only` |
| Série `insured` | count, 2 points, 2013 à 2021 |
| Chiffre clé | 4115, 2021, tendance up |
| Règles | Les seules valeurs lues dans le document du producteur ; aucune valeur vue seulement dans la presse ou un résumé de recherche (règle du PO du 30/11/2026). La recherche : `research/dossiers-agri-handicap-2026-11/` dans le dépôt de l'app |
| Première édition | à remplir |

## « À savoir »

1. Aucune série officielle ne suit ces départs : les chiffres viennent des établissements wallons. La Cour des comptes évalue leur coût pour les finances publiques françaises à environ 0,5 milliard d'euros par an.
2. Depuis le 28 février 2021, un moratoire gèle les places pour adultes que l'assurance maladie finance en tout ou en partie (maisons d'accueil spécialisées, foyers d'accueil médicalisés) : les foyers de vie, payés par les départements, n'en relèvent pas. Les places pour enfants sont plafonnées depuis 2015.
3. Le premier chiffre ne compte que les assurés pris en charge par l'assurance maladie, le second les adultes et les enfants accueillis : ils ne se comparent pas.

## Double vérification

Chiffres relus le 30/11/2026 dans le PDF du rapport de la Cour des comptes (p. de synthèse et note 7 : « 1 472 assurés […] en 2013 et 4 115 neuf ans plus tard » ; « 8 200 Français (environ 7 000 adultes et 1 200 enfants, adolescents et jeunes adultes) » ; « 0,5 Md€ par an »), recoupés avec le relevé de l'agent Claude (Sonnet). Le moratoire du 28/02/2021 est dans le même rapport ; sa portée (les seules orientations d'adultes financées en tout ou en partie par l'assurance maladie, hors foyers de vie, et le plafond des places pour enfants depuis 2015) relue p. 46-47 le 01/12/2026, après une revue automatique de la pull request du kit (Codex).

**Conclusion.** Aucun écart non expliqué.

## Mises à jour

- 01/12/2026 : la note sur le moratoire précise sa portée (rapport de la Cour des comptes, p. 47) ; valeurs relues à la source, date de récupération au 01/12/2026.
- **22/12/2026** : toutes les valeurs relues à la source le 21/12/2026 : identiques. Date de récupération au 21/12/2026.
