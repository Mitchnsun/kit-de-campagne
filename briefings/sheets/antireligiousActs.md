# `antireligiousActs` · Les actes antireligieux (saisie à la main)

**Non recoupée** : chiffres repris du relevé d'un agent navigateur du 05/12/2026 ; la page du ministère de l'Intérieur répond 403 aux scripts et n'a pas pu être rouverte par l'agent qui a saisi le fichier (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `antireligiousActs`, dossier « Sécurité et justice » (`security`), page de type comparaison, pour les Dossiers seulement, sans carte (arbitrage du PO, Q7, `research/chiffres-cartes-2026-12/` dans le dépôt de l'app) |
| Données | `briefings/manual/antireligiousActs.json`, saisi à la main le 2026-12-05 depuis le communiqué du ministère |
| Sources | Ministère de l'Intérieur, « Actes antireligieux : tendances 2025 » (2026-02-12), https://www.interieur.gouv.fr/actualites/communiques-de-presse/actes-antireligieux-tendances-2025, licence `citation-only` (la licence de la page n'a pas pu être lue) |
| Séries | `antisemitic` 1 320, `antiMuslim` 326, `antiChristian` 843 : count, 1 point chacune, 2025 |
| Répartition `byTarget` | count, 2025 : les trois mêmes chiffres, dans l'ordre du communiqué |
| Chiffre clé | 1320 (actes antisémites), 2025, tendance non calculée (une seule année saisie ; -16 % sur un an selon le ministère, dans les notes), les deux autres chiffres affichés à côté |
| Règles | Les seuls chiffres du communiqué, comme le ministère les donne ; aucune victime ni aucun acte nommé ou décrit, aucun total calculé, aucune année antérieure déduite des évolutions |
| Première édition | à remplir |

## « À savoir »

1. Sur un an, le ministère de l'Intérieur compte 16 % d'actes antisémites en moins, 88 % d'actes antimusulmans et 9 % d'actes antichrétiens en plus par rapport à 2024. Source : le communiqué (relevé du 05/12/2026).
2. Ce sont des actes recensés par le ministère de l'Intérieur : ils dépendent de ce qui est porté à sa connaissance. Source : le communiqué (« recensés »).

## Double vérification

Non faite. Le relevé de l'agent navigateur (`releve-navigateur-2026-12-05.md`, entrée 12) cite « 1 320 actes antisémites ont été recensés en 2025, soit une baisse de 16 % […] », puis, dans le même paragraphe, 326 actes antimusulmans (+88 %) et 843 actes antichrétiens (+9 %). Le 05/12/2026, WebFetch a reçu un 403 de interieur.gouv.fr : la page n'a pas été rouverte et aucun chiffre n'a été recoupé avec une autre publication (le rapport de la CNCDH, par exemple).

**Conclusion.** À recouper avant l'édition : les trois chiffres, leurs évolutions et la licence.

**Pages consultées** : aucune ouverte par l'agent de saisie (403) ; relevé du 05/12/2026.

## Mises à jour

Aucune.

## Relecture

- [ ] Les chiffres clés recoupés ailleurs que dans la source.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [ ] La licence de chaque source vérifiée, et la mention qu'elle demande.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
