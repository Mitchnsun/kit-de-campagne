# `distanceSelling` · La vente à distance (saisi à la main)

**Vérifiée le 24/12/2026** : double vérification sur le web, aucun écart numérique.

| Champ | Valeur |
| --- | --- |
| Indicateur | `distanceSelling`, dossier « Pouvoir d'achat et logement » (`purchasingPower`), volet « Vente à distance » de la page composite `householdBudget` (voir `householdBudget.md`), page de type série, ticket #390 de l'app ; décision du PO du 24/12/2026 |
| Données | `briefings/manual/distanceSelling.json`, saisi le 2026-12-24 : l'ensemble des produits depuis le PDF (tableau 3.2), les deux autres séries par script depuis le tableur (onglets « Tab5 » et « Tab6 ») |
| Sources | 1. Insee, « La situation du commerce en 2025 (éd. juin) », Documents de travail n° DT2026-08, https://www.insee.fr/fr/statistiques/9004484 (18/06/2026). 2. Insee, « Le compte du commerce en 2025 », Insee Première n° 2111, https://www.insee.fr/fr/statistiques/9008999 (18/06/2026). Licence Ouverte 2.0, en français |
| Séries | Parts en % des ventes au détail, hors automobiles, pièces détachées et réparation, 2019 à 2025, 7 points chacune. `allRetail` : « Ventes à distance et autres formes de commerce » (2025 : 8,3). `nonFood` : « Ventes à distance », produits non alimentaires et tabac (9,3). `food` : « Ventes à distance », produits alimentaires hors tabac (4,6). 2024 semi-définitif, 2025 provisoire |
| Chiffre clé | 8,3 % des ventes au détail en 2025 (provisoire), stable |
| Règles | Un chiffre annuel, prochaine édition en juin 2027. Le chiffre de la Fevad (12 %) est écarté : une fédération du secteur, dont les mentions légales interdisent la réutilisation sans accord écrit |
| Première édition | À remplir à la publication |

Liens avec le jeu : les cartes `winterSales` et `blackFriday`, dont la ligne « En vrai » montre le chiffre clé.

## « À savoir »

1. Le champ : les ventes en ligne de tous les acteurs du commerce, enseignes à magasins comprises, sans les achats auprès d'entreprises domiciliées à l'étranger. Source : DT2026-08, chapitre III, § 5 (« on retrace dans cette partie les ventes en ligne de l'ensemble des acteurs du commerce (format omnicanal comme « pure player »). Les achats en ligne effectués auprès d'entreprises domiciliées à l'étranger sont en revanche exclus »).
2. Le bond de la crise sanitaire, puis la stabilité depuis 2023, à lire avec prudence : la part des ventes en ligne des magasins n'est connue que jusqu'en 2023. Sources : Insee Première n° 2111 (8,3 % après 7,0 % en 2019 ; +2,1 points de 2019 à 2021, −0,9 de 2021 à 2023, +0,1 depuis) ; DT2026-08.
3. L'ensemble des produits compte aussi les autres formes de vente hors magasin (à domicile, par automate), les deux autres séries non. Source : DT2026-08, note 2 du tableau 3.2 et tableaux 5 et 6.

## Double vérification

Faite le 24/12/2026 par un agent Claude (modèle Sonnet) qui retélécharge les originaux et compare chaque point par script, puis relit chaque phrase des notes en français et en anglais.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé | 8,3 % (2025 p) | 8,3 % | https://www.insee.fr/fr/statistiques/9008999 | Conforme |
| `allRetail`, 2019, 2021, 2023 | 7,0 / 9,1 / 8,2 % | 7,0 % et les écarts en points | https://www.insee.fr/fr/statistiques/9008999 | Conforme |
| `food` et `nonFood`, 2025 | 4,6 / 9,3 % | 4,6 / 9,3 % | https://www.insee.fr/fr/statistiques/2015133 | Conforme |
| Autres points | voir le fichier | identiques | https://www.insee.fr/fr/statistiques/9004484 | Conforme, avec réserve : une seule publication |

**Conclusion.** Aucun écart ; la page dit ce que le chiffre compte et ce qu'il laisse de côté.

## Mises à jour

Aucune.

## Relecture

- [x] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source de la saisie.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée, et la mention qu'elle demande : Insee, Licence Ouverte 2.0, mention « Source : Insee » et date de dernière mise à jour (https://www.insee.fr/fr/information/2008466).
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
- [ ] Relue par le PO.
