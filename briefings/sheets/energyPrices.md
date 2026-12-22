# `energyPrices` · Prix de l'énergie (partie de la page « Pouvoir d'achat »)

**Vérifiée le 02/11/2026** : glissement annuel et indices conformes au fichier de données de l'IPC de l'Insee. Les prix moyens concordent avec l'Insee tel que d'autres sites le republient, mais n'ont pas pu être contrôlés à la source sans la BDM. Notes corrigées : prix attribués à l'Insee et non au ministère, la cause des mois manquants de 2020 n'est pas avancée. Double vérification commune aux trois parties : voir `costOfLiving.md`.

| Champ | Valeur |
| --- | --- |
| Indicateur | `energyPrices`, partie de la page composite `costOfLiving`, dossier « Pouvoir d'achat » (aussi dans « Écologie et énergie » par sa page), ticket #28 (statut `planned`) |
| Données | `briefings/data/energyPrices.json`, écrit par `yarn briefings energyPrices` le 2026-12-21 |
| Sources | Insee, Indice des prix à la consommation, résultats définitifs de novembre 2026 publiés le 11/12/2026 (Informations rapides n° 297) ; Insee, Prix moyens mensuels de vente au détail en métropole, mis à jour le 11/12/2026 ; séries de la BDM ; Licence Ouverte (Insee) |
| Séries | `energyAnnualChange` : glissement annuel de l'IPC de l'énergie (BDM 011813866) ; `electricityIndex`, `gasIndex`, `fuelIndex` : indices base 2025 de l'électricité (04.5.1), du gaz (04.5.2), des carburants et lubrifiants pour véhicules personnels (07.2.2), mensuels depuis janvier 2000 (BDM 011815807, 011815822, 011816628) ; `dieselPrice`, `unleadedPrice` : prix moyens du gazole et du SP95-E10, le litre ; `heatingOilPrice` : fioul domestique, 1 000 litres livrés à domicile ; mensuels depuis janvier 2021 (BDM 000442588, 010596132, 000442573) |
| Chiffre clé | Prix de l'énergie en novembre 2026 : +18,6 % sur un an, en baisse (+24,1 % en octobre) |
| Première édition | À remplir à la publication |

À actualiser : chaque mois, avec les résultats définitifs de l'IPC (novembre 2026 le 11/12/2026). Les prix moyens de l'Insee manquent certains mois de 2020 (décembre pour le gazole et le SP95-E10, cinq mois pour le fioul) : le kit les prend à partir de janvier 2021.

Écart connu : les prix hebdomadaires du ministère de la Transition écologique diffèrent de ceux de l'Insee (gazole 2,3255 contre 2,34 en septembre 2026), et le fioul du ministère vaut pour des livraisons de 2 000 à 4 999 litres. Le kit ne cite que l'Insee.

## Mises à jour

- **22/12/2026** : point 1 des « À savoir » réécrit pour novembre 2026, données relancées par script le 21/12/2026 (Insee, Informations rapides n° 297, paru le 11/12/2026, https://www.insee.fr/fr/statistiques/9189458, lue sur la page : énergie +18,6 % après +24,1 %, produits pétroliers +24,5 %, gazole +28,3 %, gaz +31,4 %, électricité +4,2 %).
- **16/11/2026** (Mitchnsun/moi-president#457) : notes « À savoir » relues (revue d'un joueur, réécriture, recherches et contre-vérification par des agents Claude, modèle Sonnet, validées par le PO) ; notes (← ancien numéro) : 1 nouvelle, 2 ← 1, 3 ← 2, 4 ← 3 + 4 ; mention d'éditeur retirée (« ceux du kit ») ; fait ajouté (note 1) : Insee, Informations rapides n° 247, 15 octobre 2026, « En septembre 2026, les prix à la consommation augmentent de 3,1 % sur un an », https://www.insee.fr/fr/statistiques/9080209, seconde vérification : conforme.
- **01/12/2026** (lot L2 de la passe 0.3.0) : `yarn briefings energyPrices` relancé pour octobre 2026 ; le glissement annuel de l'énergie passe de 21,3 % à 24,1 % ; point 1 des « À savoir » réécrit pour octobre (Insee, Informations rapides n° 271, paru le 13/11/2026, https://www.insee.fr/fr/statistiques/9131332, lue sur la page : produits pétroliers +38,5 %, gazole +46,7 %, gaz +27,1 %, électricité +2,7 %) ; chiffres relus dans l'API BDM (011813866 : 24,1 en octobre, 21,3 en septembre ; six autres séries), l'estimation provisoire de novembre (19,2) non reprise ; date de la source : 13/11/2026, celle du dernier chiffre repris, non le 27/11 (le script lit la page de l'IPC, `CPI_RELEASES`). Le tableau de double vérification de septembre n'est pas refait pour octobre (prix du ministère non relus).

## Relecture

- [x] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée, et la mention qu'elle demande.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
- [ ] Relue par le PO.
