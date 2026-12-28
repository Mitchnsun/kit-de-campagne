# `antireligiousActs` · Les actes antireligieux (saisie à la main)

**Non recoupée** : chiffres repris du relevé d'un agent navigateur du 05/12/2026 ; la page du ministère de l'Intérieur répond 403 aux scripts et n'a pas pu être rouverte par l'agent qui a saisi le fichier (section « Double vérification »).

**Réutilisation autorisée par le ministère de l'Intérieur** (10/12/2026) : les conditions d'utilisation du site du ministère interdisent « toute utilisation à des fins commerciale ou publicitaire ». Le PO a demandé le 07/12/2026 l'autorisation de reprendre les chiffres du ministère cités par sept pages du jeu (`socialHousing`, `foreignNationalsJustice`, `antireligiousActs`, `asylumProtection`, `removals`, `permitReasons`, `electedOfficialsAttacks`) ; la DICOM (délégation à l'information et à la communication du ministère) a répondu par écrit le 10/12/2026 : « La DICOM vous autorise à reprendre ces chiffres publiés par le MI en mentionnant le "ministère de l'Intérieur" comme source. » Le producteur de chaque source du ministère, dans ce fichier et dans le registre de l'app, commence par « Ministère de l'Intérieur » : la mention demandée est déjà faite.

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

- **28/12/2026** : communiqué du 12/02/2026 relu au navigateur (la page répond encore 403 à curl) : 1 320, 326 et 843 actes, -16 %, +88 % et +9 % : identiques. Publication plus récente du ministère, « Bilan des actes antireligieux 2025 » (PDF, mai 2026), https://www.interieur.gouv.fr/sites/minint/files/medias/documents/2026-05/Bilan%20actes%20anti%20religieux_2025.pdf : mêmes chiffres pour 2025 (p. 12, 18 et 23), avec des graphiques depuis 2010 ; la source du fichier reste le communiqué.
- **10/12/2026** : le ministère de l'Intérieur (DICOM) autorise par écrit la reprise de ses chiffres, en le citant comme source (voir « Réutilisation autorisée par le ministère de l'Intérieur »).

## Relecture

- [ ] Les chiffres clés recoupés ailleurs que dans la source.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée, et la mention qu'elle demande : autorisation écrite de la DICOM du 10/12/2026, source citée « ministère de l'Intérieur ».
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
