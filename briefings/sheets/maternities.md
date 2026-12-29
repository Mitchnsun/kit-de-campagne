# `maternities` · Les maternités (saisie à la main)

**Saisie le 05/12/2026** : chaque valeur lue dans la fiche 19 de la DREES par le product owner (copie du texte et du tableau 1, 05/12/2026) ; aucune autre publication n'a été lue.

| Champ | Valeur |
| --- | --- |
| Indicateur | `maternities`, dossier « Santé » (`health`), page de type comparaison ; chiffres des cartes du PO des 04 et 05/12/2026 (`research/chiffres-cartes-2026-12/` dans le dépôt de l'app), carte `maternityClosure` |
| Données | `briefings/manual/maternities.json`, saisi à la main le 2026-12-05 |
| Sources | DREES, « Les établissements de santé en 2024 », édition 2026, fiche 19 « La naissance : les maternités » (parue le 20/05/2026, mise à jour le 30/11/2026), https://drees.solidarites-sante.gouv.fr/sites/default/files/2026-07/ES%202026%20-%20Fiche%2019%20-%20La%20naissance%20-%20les%20maternit%C3%A9s.pdf, licence `etalab-2.0` (« Sauf mention contraire, tous les contenus de ce site sont sous licence etalab-2.0 », pied de page de drees.solidarites-sante.gouv.fr, relevé des licences du 05/12/2026, entrée 43) |
| Série `maternities` | count : 1975 1 369 ; 2014 511 ; 2024 428 |
| Séries `type1`, `type2a`, `type2b`, `type3` | count, nombre d'établissements au 31 décembre par type : 2014 229, 140, 82, 60 ; 2024 147, 136, 85, 60 |
| Chiffre clé | 428 maternités, 2024, tendance down |
| Règles | 1975 vient du texte seul (le tableau 1 n'a pas cette année) ; 2014 et 2024 du texte et du tableau 1, qui concordent. La ligne de 1996 du tableau n'a pas pu être lue en entier : elle n'est pas saisie |
| Première édition | à remplir |

## Où chaque valeur est lue

- Texte, p. 143 de l'ouvrage, fiche 19 : « leur nombre a été divisé par trois depuis 1975, passant de 1 369 en 1975, à 511 en 2014, pour s'établir à 428 en 2024 (tableau 1). »
- Tableau 1, ligne « Nombre d'établissements au 31 décembre », types 1 / 2a / 2b / 3 / total : 2014 229 | 140 | 82 | 60 | 511 ; 2024 147 | 136 | 85 | 60 | 428. Champ : France métropolitaine, hors SSA. Sources du tableau : SAE 1996, 2014 et 2024, traitements DREES.
- Les totaux du tableau égalent la somme des types (229 + 140 + 82 + 60 = 511 ; 147 + 136 + 85 + 60 = 428).

## À vérifier

- Le champ du chiffre de 1975 : le texte ne le précise pas ; le tableau, lui, porte sur la France métropolitaine. Levé le 28/12/2026 : le graphique 1 montre 1975 en France métropolitaine hors SSA.

## Double vérification

Aucune autre publication n'a été lue : le texte et le tableau de la même fiche concordent pour 2014 et 2024.

## Mises à jour

- **28/12/2026** : fiche 19 relue dans un navigateur sur le PDF de la DREES (texte p. 143-144, graphique 1, tableau 1) : 1 369, 511, 428 et les quatre types identiques. Le graphique 1 place 1975 dans le champ « France métropolitaine hors SSA ». La DREES a publié le 28/10/2026 (Études et Résultats n° 1394) 445 maternités fin 2025, champ France entière, SSA compris : autre champ, non repris. La liste des maternités à fin 2025, annoncée pour décembre 2026, n’a pas été trouvée.
