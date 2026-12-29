# `debateAudience` · L'audience du débat d'entre-deux-tours (saisie à la main)

**Vérifiée le 05/12/2026** : chaque valeur lue dans les communiqués de France Télévisions qui citent Médiamétrie ; aucune autre publication ne donne le même périmètre (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `debateAudience`, dossier « Institutions » (`institutions`), page de type série, demande du PO du 05/12/2026 (arbitrage Q44 de `research/chiffres-cartes-2026-12/arbitrages.md` dans le dépôt de l'app : « plus de 14 millions de téléspectateurs », sans nommer de chaîne) |
| Données | `briefings/manual/debateAudience.json`, saisi à la main le 2026-12-05 |
| Sources | 1. France Télévisions, communiqué de presse du 21/04/2022 « Information audience », https://www.francetvpro.fr/contenu-de-presse/32846055 : « a rassemblé au global 14,1 millions de téléspectateurs avec 61,4% de PdA 4+ », « dont 6,6 millions sur France 2 (29% de PdA 4+) et 7,4 millions sur TF1 (32,4% de PdA 4+) », « Source médiamétrie - médiamat ind 4 ans et + », de 21.00 à 23.50, débat aussi « retransmis sur les chaînes info » (deux chaînes). 2. France Télévisions, communiqué de presse du 04/05/2017 « Plus de 15.1 millions de téléspectateurs au rendez-vous sur France 2 et TF1 », https://www.francetvpro.fr/contenu-de-presse/10428 : « a rassemblé au global plus de 15.1* millions de téléspectateurs, en moyenne, avec 60% de PdA », « *Source Médiamétrie », « dont 7 millions sur France 2 (27.8 % de PdA) et 8.1 millions sur TF1 (32.2% de PdA) », de 21H à 23H35. Licence `citation-only` pour les deux : le site de presse (francetvpro.fr) et les mentions légales de francetelevisions.fr ne donnent aucune condition de réutilisation de leurs contenus ; les chiffres sont des mesures de Médiamétrie (société privée) cités avec leur source. À faire valider par le PO |
| Séries | `viewers` : téléspectateurs de France 2 et TF1 réunies pendant le débat d'entre-deux-tours, 2017 et 2022, 2 points |
| Chiffre clé | 14 100 000 (14,1 millions), 2022, en baisse (15,1 millions en 2017) |
| Règles | Seuls les chiffres des communiqués, qui comptent France 2 + TF1 (« au global ») ; jamais les totaux de toutes les chaînes, publiés par la seule presse et discordants (16,4 ou 16,5 M en 2017, 15,5 ou 15,6 M en 2022, selon le relevé de l'agent navigateur). Aucun nom de candidat ; les noms des chaînes et des présentateurs restent hors du fichier et des notes, sauf France 2 et TF1, nommées comme dans la source. Le « plus de » de 2017 est dit dans la note du graphique |
| Première édition | La prochaine Release qui suit le merge de la PR de l'app |

## « À savoir »

1. 7 et 8,1 millions en 2017, 6,6 et 7,4 millions en 2022, sur France 2 et TF1 : les deux communiqués.
2. 60 % de part d'audience en 2017, 61,4 % en 2022 : les deux communiqués.
3. Deux chaînes d'information diffusaient aussi le débat en 2022 : communiqué de 2022 ; totaux discordants de la presse : relevé de l'agent navigateur du 05/12/2026 (`research/chiffres-cartes-2026-12/releve-navigateur-2026-12-05-passage-2.md`, fiche 1).

## Double vérification

Faite le 05/12/2026 par un agent Claude (Opus), qui a rouvert les deux communiqués (téléchargés et lus en texte, puis relus avec un second outil de lecture) après le relevé de l'agent navigateur du même jour. **Aucune autre publication n'a été consultée** : le relevé n'a trouvé aucun communiqué de Médiamétrie sur ces débats, et la presse donne un autre périmètre (toutes chaînes).

| Élément | Valeur du fichier | Valeur trouvée | Source | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé | 14 100 000 (2022) | 14,1 millions ; 6,6 + 7,4 = 14,0 | communiqué de 2022 | Conforme (somme des chaînes arrondie) |
| 2017 | 15 100 000 | « plus de 15.1 » millions ; 7 + 8,1 = 15,1 | communiqué de 2017 | Conforme |
| Relevé de l'agent navigateur | 15,1 et 14,1 | identiques | fiche 1 du relevé | Conforme |

**Conclusion.** Aucun écart non expliqué ; aucun recoupement hors des communiqués.

**Pages consultées** : les deux communiqués, https://www.francetelevisions.fr/mentions-legales, le 05/12/2026.

## Mises à jour

- **28/12/2026** : les deux communiqués de France Télévisions relus (francetvpro.fr, contenus 32846055 et 10428) : totaux, chaînes, parts d’audience et dates identiques.

## Relecture

- [ ] Les chiffres clés recoupés ailleurs que dans la source (non fait : pas d'autre publication du même périmètre).
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée (aucune condition publiée : citation seule, à valider par le PO).
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
