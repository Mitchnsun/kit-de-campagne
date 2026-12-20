# `plasticPackaging` · Les emballages plastiques

**Vérifiée le 20/12/2026** : double vérification sur le web (presse spécialisée et texte de la directive), un écart de 0,1 point expliqué (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `plasticPackaging`, dossier « Écologie » (`ecology`), page de type série, recherche « eau et plastique » du 20/12/2026 |
| Données | `briefings/data/plasticPackaging.json`, écrit par `yarn briefings plasticPackaging` le 2026-12-20 |
| Sources | Eurostat, « Packaging waste by waste management operations » (`env_waspac`), https://ec.europa.eu/eurostat/databrowser/view/env_waspac/default/table?lang=fr ; API https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/env_waspac?format=JSON&lang=fr&geo=FR&geo=EU27_2020&waste=W150102&wst_oper=RCY&unit=RT_TGT2025 (puis `wst_oper=GEN` et `RCY` avec `unit=T`) ; politique de réutilisation d'Eurostat (mention de la source) |
| Séries | Emballages en matières plastiques (`W150102`), 2005 à 2024, 20 points chacune : `franceRate` et `europeanUnionRate` (taux de recyclage, unité `RT_TGT2025`, celle des objectifs de la directive, en %), `generated` (déchets produits, en tonnes) et `recycled` (recyclés, en tonnes), France ; rupture (`b`) : France 2024 (`franceRate`, `generated`) ; le drapeau `i` d'Eurostat (voir le texte explicatif) sur l'UE 2023-2024 et la France avant 2012 n'est pas repris ; mise à jour d'Eurostat du 10/11/2026 |
| Chiffre clé | 27,4 % en 2024, en hausse (25,7 % en 2023) ; l'UE à côté, 42,3 % |
| Règles | Les années depuis 2005 ; le script échoue sur un autre jeu de données (début du libellé), une réponse manquante, une année manquante, un territoire absent, une série qui ne couvre pas les années du taux de la France ou une valeur hors de 0 à 100 % (taux) ou hors des bornes en tonnes |
| Première édition | La prochaine édition du kit |

## « À savoir »

1. 27,4 % et 42,3 % en 2024 : lus dans `briefings/data/plasticPackaging.json`.
2. Directive (UE) 2018/852 du 30 mai 2018, article 6, paragraphe 1 : « 50 % en poids pour le plastique » d'ici le 31 décembre 2025 et « 55 % en poids pour le plastique » d'ici le 31 décembre 2030, lus sur EUR-Lex le 20/12/2026 : https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX:32018L0852 .
3. 2 304 349 t produites et 630 652 t recyclées en 2024 (2,30 et 0,63 million de tonnes) : lus dans le fichier.
4. Le taux de recyclage de la directive et la rupture de 2024 : réponse de l'API d'Eurostat (unité `RT_TGT2025`, drapeau `b`).

## Double vérification

Faite le 20/12/2026 par un agent Claude (modèle Sonnet) qui cherche sur le web, sans passer par le script.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| France, taux de recyclage 2024 | 27,4 % | 27,4 % (parmi les plus bas de l'UE) | ESM Magazine, 28/10/2026, reprenant Eurostat, https://www.esmmagazine.com/packaging-design/eu-plastic-packaging-waste-and-recycling-rates-rise-in-2024-eurostat-324656 | Conforme (même source de fond : Eurostat) |
| UE, taux de recyclage 2024 | 42,3 % | 42,4 % | Idem | Écart expliqué : 0,1 point ; l'article est antérieur à la mise à jour d'Eurostat du 10/11/2026, qui porte la valeur de l'UE 2024 avec le drapeau `i` ; non confirmé par une seconde lecture d'Eurostat |
| UE, taux 2023 | 41,6 % | 41,6 % | Idem | Conforme |
| Plastique par habitant, UE 2024 | 35,93 kg | 35,9 kg | Idem | Conforme |
| Objectifs de la directive | 50 % en 2025, 55 % en 2030 | 50 % en 2025, 55 % en 2030 | EUR-Lex, directive (UE) 2018/852, article 6 | Conforme |
| Taux de la France selon une autre définition | | Autour de 22 % avec les nouvelles règles de calcul, selon un article de presse | Recherche web du 20/12/2026 | Non trouvé de publication officielle : seule la définition d'Eurostat est reprise |

**Conclusion.** Le chiffre clé de la France et les objectifs sont recoupés ; seul le taux de l'UE diffère de 0,1 point d'une lecture de presse antérieure à la dernière mise à jour d'Eurostat.

**Pages consultées** le 20/12/2026 : celles du tableau ; l'API d'Eurostat pour `env_waspac`.

## Mises à jour

Aucune.

## Relecture

- [x] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée, et la mention qu'elle demande : celle des autres jeux d'Eurostat du kit.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.

## Relecture au navigateur (20/12/2026)

Relu dans l'API JSON d'Eurostat (mise à jour du jeu de données : 10/11/2026) : en 2024, l'UE-27 à 42,3 % (drapeau « i ») et la France à 27,4 % (drapeau « b », rupture de série) ; la France à 25,7 % en 2023. Les 42,4 % de la presse ne correspondent pas à la valeur publiée. Le communiqué du ministère du 04/09/2026 attribue 25,7 % à 2024 : c'est la valeur de 2023 chez Eurostat.
