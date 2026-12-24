# `householdPurchasingPower` · Le pouvoir d'achat (saisi à la main)

**Vérifiée le 24/12/2026** : double vérification sur le web, aucun écart numérique.

| Champ | Valeur |
| --- | --- |
| Indicateur | `householdPurchasingPower`, dossier « Pouvoir d'achat et logement » (`purchasingPower`), volet « Pouvoir d'achat » de la page composite `householdBudget` (voir `householdBudget.md`), page de type série ; décision du PO du 24/12/2026 |
| Données | `briefings/manual/householdPurchasingPower.json`, saisi par script le 2026-12-24 depuis le tableur de l'Insee (onglet « Figure 1 »), au millième comme l'Insee le publie ; 2026 depuis la note de conjoncture, au dixième |
| Sources | 1. Insee, « Revenu disponible brut et pouvoir d’achat », https://www.insee.fr/fr/statistiques/2830244 (29/05/2026), tableur https://www.insee.fr/fr/statistiques/fichier/2830244/econ-gen-revenu-dispo-pouv-achat-2.xlsx. 2. Insee, « Embellie passagère, morosité persistante », note de conjoncture du 16/12/2026, https://www.insee.fr/fr/statistiques/9204521, p. 67. Licence Ouverte 2.0, en français |
| Séries | `perUnit` : pouvoir d'achat du revenu disponible brut par unité de consommation, évolution annuelle en %, 1960 à 2026, 67 points. `total` : pouvoir d'achat du revenu disponible brut de l'ensemble des ménages, 67 points. 2024 semi-définitif, 2025 provisoire, 2026 prévision (statut `projection`) |
| Chiffre clé | −0,7 % en 2025 (provisoire), après +2,2 % en 2024 ; à côté, −0,4 % pour l'ensemble des ménages. Jamais la prévision de 2026 (PO, 17/11/2026) |
| Règles | La prévision de 2026 (−0,4 % par unité de consommation, −0,1 % au total) est affichée comme telle (PO, 24/12/2026). À remplacer par les comptes annuels de 2026 quand l'Insee les publiera (fin mai 2027), ou par la prévision d'une note plus récente |
| Première édition | À remplir à la publication |

## « À savoir »

1. La définition du pouvoir d'achat du revenu disponible brut et de l'unité de consommation. Sources : https://www.insee.fr/fr/metadonnees/definition/c1458 et https://www.insee.fr/fr/metadonnees/definition/c2130.
2. Une moyenne ; le recul de 2025 vient surtout des dividendes, +0,5 % hors revenus du patrimoine pour l'ensemble des ménages. Source : note de conjoncture, fiche « Revenus des ménages » (« s'expliquait essentiellement par le recul des revenus distribués des sociétés » ; « hors revenus du patrimoine, le pouvoir d'achat a augmenté de 0,5 % en 2025 »).
3. La prévision de 2026 et ses causes. Source : la même fiche (« la perte de pouvoir d'achat proviendrait de la surprise inflationniste et de la baisse de l'emploi salarié » ; « bien plus partagé par l'ensemble des ménages en 2026 qu'en 2025 »).

## Double vérification

Faite le 24/12/2026 par un agent Claude (modèle Sonnet) qui retélécharge les originaux et compare chaque point par script, puis relit chaque phrase des notes en français et en anglais.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé | −0,688 % (2025 p) | −0,7 % | Insee Première n° 2105, https://www.insee.fr/fr/statistiques/8996855 ; note de conjoncture | Conforme |
| `total`, 1960-2025 | 66 points | identiques au dixième | https://www.insee.fr/fr/statistiques/2385829 et https://www.insee.fr/fr/statistiques/8988849 | Conforme |
| `perUnit`, 2014-2025 | 12 points | identiques au dixième | https://www.insee.fr/fr/statistiques/8988849 | Conforme |
| `perUnit`, 1960-2013 | 54 points | une seule publication ; recalculés à partir du total et du nombre d'unités de consommation du même tableur, à moins de 0,001 | https://www.insee.fr/fr/statistiques/2830244 | Conforme, avec réserve |
| Prévision de 2026 | −0,4 % et −0,1 % | −0,4 % et −0,1 % | note de conjoncture, p. 67 | Conforme |

**Conclusion.** Aucun écart ; seule la prévision de 2026 n'est pas un résultat, et la page le dit.

## Mises à jour

Aucune.

## Relecture

- [x] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source de la saisie.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée, et la mention qu'elle demande : Insee, Licence Ouverte 2.0, mention « Source : Insee » et date de dernière mise à jour (https://www.insee.fr/fr/information/2008466).
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
- [ ] Relue par le PO.
