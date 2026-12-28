# `ransomware` · Les rançongiciels (saisie à la main)

**Lue à la source le 05/12/2026** : chaque valeur lue dans le PDF de l'ANSSI ; aucune recoupée dans une autre publication (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `ransomware`, dossier « Sécurité et justice » (`security`), page de type comparaison, arbitrage du PO du 05/12/2026 (Q45, `research/chiffres-cartes-2026-12/` dans le dépôt de l'app) |
| Données | `briefings/manual/ransomware.json`, saisi à la main le 2026-12-05 depuis le « Panorama de la cybermenace 2025 » (CERTFR-2026-CTI-002) |
| Sources | ANSSI, « Panorama de la cybermenace 2025 » (2026-03-11), https://www.cert.ssi.gouv.fr/uploads/CERTFR-2026-CTI-002.pdf, licence `etalab-2.0` (« Publié sous licence Ouverte/Open Licence (Etalab — V2.0) », dernière page du PDF) |
| Série `compromises` | count, 2 points, 2024 à 2025 : compromissions par rançongiciel portées à la connaissance de l'ANSSI (141 et 128, les cumuls annuels que le graphique de la p. 9 imprime) |
| Répartitions `victims2025`, `victims2024` | percent : victimes selon le type d'entité, lues sur le graphique en anneaux de la p. 10 (anneau extérieur 2025, intérieur 2024) ; les ministères, 4 % en 2024, n'ont pas de part en 2025 |
| Chiffre clé | 128, 2025, tendance down (141 en 2024) |
| Règles | Les seules valeurs imprimées dans le PDF ; aucune valeur lue à l'œil sur une courbe |
| Première édition | à remplir |

## « À savoir »

1. Les PME, TPE et ETI restent les plus touchées : 48 % des victimes en 2025. La part des collectivités territoriales recule à 11 %, contre 17 % en 2024, celle des établissements de santé monte à 8 %. Source : PDF, p. 10 (graphique) et p. 11 (« La part des collectivités territoriales (11 %) a en revanche légèrement diminué », « établissements de santé (8 %) »).
2. L'ANSSI ne compte que les compromissions portées à sa connaissance, notamment par les signalements de ses bénéficiaires : pas toutes les attaques du pays. Source : PDF, p. 7 (« la vision de l'ANSSI consolidée par les signalements émis par ses bénéficiaires, et ne sont pas nécessairement représentatifs de l'ensemble des événements de sécurité »).
3. Une compromission par rançongiciel bloque l'accès aux fichiers de la victime, le plus souvent en les chiffrant, et l'attaquant exige une rançon pour les rendre. Source : PDF, p. 11, note 8.

## Double vérification

Faite le 05/12/2026 par un agent Claude (Opus) dans le PDF de l'ANSSI lui-même, pas dans une autre publication : p. 11, « En 2025, 128 compromissions par rançongiciel ont été portées à la connaissance de l'ANSSI. Ce nombre est légèrement en baisse par rapport à l'année 2024 » ; p. 9, les cumuls 141 (2024) et 128 (2025) imprimés au bout des courbes ; p. 10, les parts de chaque anneau, dans l'ordre de la légende. Les chiffres concordent avec le relevé de l'agent navigateur du 05/12/2026 (128 ; 11 % contre 17 %). Le chiffre de 2024 n'a pas été recoupé avec le Panorama 2024.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé | 128 (2025) | 128 | https://www.cert.ssi.gouv.fr/uploads/CERTFR-2026-CTI-002.pdf, p. 11 et p. 9 | Conforme (même publication) |
| 2024 | 141 | 141 | même PDF, p. 9 | Conforme (même publication) |
| Collectivités | 11 % (2025), 17 % (2024) | 11 %, 17 % | même PDF, p. 10 et p. 11 | Conforme (même publication) |

**Conclusion.** Aucun écart ; le recoupement avec une autre publication reste à faire.

**Pages consultées** : le PDF ci-dessus, le 05/12/2026.

## Mises à jour

- **28/12/2026** : PDF de l’ANSSI relu (p. 7, 9, 10 et 11) : 141 et 128 compromissions, parts 2024 et 2025 des deux anneaux : identiques.

## Relecture

- [ ] Les chiffres clés recoupés ailleurs que dans la source.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée, et la mention qu'elle demande.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
