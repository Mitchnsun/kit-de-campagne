# `antiLgbtOffences` · Les infractions anti-LGBT+ (saisie à la main)

**Non recoupée** : chiffres repris du relevé d'un agent navigateur du 05/12/2026 ; la page du SSMSI répond 403 aux scripts et n'a pas pu être rouverte par l'agent qui a saisi le fichier (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `antiLgbtOffences`, dossier « Sécurité et justice » (`security`), page de type comparaison, arbitrage du PO du 05/12/2026 (Q45, `research/chiffres-cartes-2026-12/` dans le dépôt de l'app) |
| Données | `briefings/manual/antiLgbtOffences.json`, saisi à la main le 2026-12-05 depuis l'Info rapide n° 65 du SSMSI (PDF, p. 1) |
| Sources | SSMSI, « Info rapide n° 65 » (2026-05-13), https://statistiques.interieur.gouv.fr/ssmsi/publications/les-infractions-anti-lgbt-enregistrees-par-les-services-de-securite-en-tres-legere, licence `etalab-2.0` : « Sauf mention explicite de propriété intellectuelle détenue par des tiers, les contenus de ce site sont proposés sous licence etalab-2.0 » (pied de page de statistiques.interieur.gouv.fr, lu au navigateur le 05/12/2026 ; relevé des licences, entrée 4) |
| Série `crimesOffences` | count, 1 point, 2025 : crimes ou délits anti-LGBT+ enregistrés par la police et la gendarmerie, ensemble du territoire français |
| Répartition `byKind` | count, 2025 : crimes ou délits 3 200, contraventions 1 800 (arrondis à la centaine par le SSMSI, note 2) |
| Chiffre clé | 3200, 2025, tendance non calculée (une seule année saisie ; +4 % sur un an selon le SSMSI, dans les notes) |
| Règles | Les seules valeurs lues dans la publication du producteur ; aucune année antérieure saisie, la série depuis 2016 n'ayant pas été lue |
| Première édition | à remplir |

## « À savoir »

1. En 2025, la police et la gendarmerie ont enregistré 4 900 infractions anti-LGBT+ sur l'ensemble du territoire français, en hausse de 2 % sur un an ; les crimes ou délits ont augmenté de 4 %. Source : Info rapide n° 65, p. 1 (relevé du 05/12/2026).
2. Le SSMSI arrondit ces chiffres à la centaine : les crimes ou délits et les contraventions n'ajoutent donc pas exactement le total. Source : même page, note 2.
3. Ces chiffres ne comptent que les infractions enregistrées par la police et la gendarmerie, pas celles qui ne leur sont pas signalées. Source : la définition même du champ (« infractions enregistrées par les services de sécurité »).

## Double vérification

Non faite. Le relevé de l'agent navigateur (`releve-navigateur-2026-12-05-passage-2.md`, entrée 10) cite le PDF : « dont 3 200 crimes2 ou délits et 1 800 contraventions », année 2025, +4 % pour les crimes et délits, 4 900 infractions au total (+2 %). Le 05/12/2026, WebFetch a reçu un 403 de statistiques.interieur.gouv.fr : la page n'a pas été rouverte et aucun chiffre n'a été recoupé avec une autre publication. Le titre complet de la publication et sa licence restent à lire sur la page.

**Conclusion.** À recouper avant l'édition : chiffre clé, total, évolutions, titre et licence.

**Pages consultées** : aucune ouverte par l'agent de saisie (403) ; relevé du 05/12/2026.

## Mises à jour

- **28/12/2026** : page du SSMSI et PDF de l’Info rapide n° 65 (p. 1 et 2) lus au navigateur (la page répond encore 403 à curl) : 4 900 infractions (+2 %), 3 200 crimes ou délits (+4 %), 1 800 contraventions, publication du 13/05/2026 : identiques ; aucune édition plus récente trouvée. La page signale qu’en octobre 2026 le SSMSI a révisé sa méthode de calcul des taux de plainte (enquête VRS), que le fichier ne cite pas.

## Relecture

- [ ] Les chiffres clés recoupés ailleurs que dans la source.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [ ] La licence de chaque source vérifiée, et la mention qu'elle demande.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
