# `disabilityAllowance` · L'allocation aux adultes handicapés (saisie à la main)

**Vérifiée le 30/11/2026** : chaque valeur lue dans le document du producteur, et recoupée (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `disabilityAllowance`, dossier « Pouvoir d'achat et logement » (`purchasingPower`), aussi dans « Santé » (`health`), page de type série, ticket Mitchnsun/moi-president#572 (recherche du 30/11/2026) |
| Données | `briefings/manual/disabilityAllowance.json`, saisi à la main le 2026-11-30, point 2026 de `maxAmount` ajouté le 2026-12-01 (décision du PO) |
| Sources | DREES, « Minima sociaux, RSA et prime d'activité » (2026-12-11), https://data.drees.solidarites-sante.gouv.fr/explore/dataset/336_minima-sociaux-rsa-et-prime-d-activite/, licence `etalab-2.0` ; Service-public.gouv.fr, « Allocation aux adultes handicapés (AAH) » (2026-09-14), https://www.service-public.gouv.fr/particuliers/vosdroits/F12242, licence `etalab-2.0` ; DREES, « Minima sociaux et prestations de solidarité, édition 2025, fiche 08 » (2025-12-04), https://www.drees.solidarites-sante.gouv.fr/sites/default/files/2025-12/MS2025%20-%20Fiche%2008%20-%20Les%20montants%20des%20minima%20sociaux.pdf, licence `etalab-2.0` |
| Série `recipients` | count, 12 points, 2014 à 2025 |
| Série `maxAmount` | euro, 13 points, 2014 à 2026 ; 2026 = 1033,32 € (au 1er janvier 2026, montant du 1er avril 2025), absent du fichier des barèmes de la DREES, qui s'arrête à 2025 : lu dans la fiche 08 de « Minima sociaux et prestations de solidarité », édition 2025 (DREES, https://www.drees.solidarites-sante.gouv.fr/sites/default/files/2025-12/MS2025%20-%20Fiche%2008%20-%20Les%20montants%20des%20minima%20sociaux.pdf, tableau « Allocation aux adultes handicapés (AAH) 1 033,32 1 033,32 1 033,32 1 033,32 ») |
| Chiffre clé | 1431500, 2025, tendance up |
| Règles | Les seules valeurs lues dans le document du producteur ; aucune valeur vue seulement dans la presse ou un résumé de recherche (règle du PO du 30/11/2026). La recherche : `research/dossiers-agri-handicap-2026-11/` dans le dépôt de l'app |
| Première édition | à remplir |

## « À savoir »

1. L'AAH complète les autres ressources : 1 041,59 € par mois à taux plein, depuis le 1er avril 2026, est un maximum. Le graphique donne le montant au 1er janvier : la hausse d'avril n'y apparaît que l'année suivante.
2. Depuis le 1er octobre 2023, l'AAH ne dépend plus des revenus du conjoint : le nombre d'allocataires a augmenté plus vite en 2023 et en 2024.
3. Le seuil de pauvreté, 1 337 € par mois en 2024 selon l'Insee, se calcule par unité de consommation d'un ménage : il ne se compare pas terme à terme au montant d'une allocation.

## Double vérification

Allocataires relus le 30/11/2026 dans le fichier national de la DREES (jeu 336, tableau 2, édition du 04/12/2025) : la double série de 2016 et 2017 y est (ancien système 1 090 300 et 1 129 300, nouveau 1 129 100 et 1 163 100). Montants au 1er janvier lus dans le fichier des barèmes par un agent Claude (Sonnet) ; 1 041,59 € relu sur la fiche F12242 de service-public.gouv.fr. Seuil de pauvreté lu dans l'Insee Première n° 2117 par le même agent. **Relue le 01/12/2026** : allocataires et barèmes 2014-2025 identiques à la DREES (jeu 336, modifié le 04/12/2025, aucune édition plus récente) ; 1 041,59 € depuis le 1er avril 2026 reconfirmé (service-public F12242, « Vérifié le 14 septembre 2026 » ; monparcourshandicap.gouv.fr). Point 2026 : 1 033,32 € dans la fiche 08 de la DREES (PDF), tableau des montants des minima sociaux, « 1 033 euros pour l'AAH […] au 1er avril 2025 » ; le décret n° 2025-297 du 29/03/2025 n'a pas été lu. Fichier des barèmes : https://data.drees.solidarites-sante.gouv.fr/api/v2/catalog/datasets/336_minima-sociaux-rsa-et-prime-d-activite/attachments/minima_sociaux_baremes_xlsx (feuille « Montants »).

**Conclusion.** Aucun écart non expliqué.

## Mises à jour

- **21/12/2026** : jeu 336 de la DREES, modifié le 11/12/2026 : allocataires de 2025 ajoutés, 1 431 500 (tableau 2, France) ; 2014 à 2024 relus, inchangés. Le texte de l'app passe à « fin 2025 » (Mitchnsun/moi-president#782).
- **01/12/2026** (vérification avant la 0.3.0) : relecture : allocataires et barème 2014-2025 identiques à la DREES (jeu 336, modifié le 04/12/2025, aucune édition plus récente) ; 1 041,59 € depuis le 1er avril 2026 reconfirmé (service-public F12242, monparcourshandicap.gouv.fr). Point 2026 de `maxAmount` ajouté : 1 033,32 € (DREES, fiche 08 du panorama 2025, montant du 1er avril 2025, en vigueur au 1er janvier 2026), absent du fichier des barèmes. Fichier des barèmes ajouté aux sources de la fiche.
