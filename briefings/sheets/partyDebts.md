# `partyDebts` · Les dettes des partis politiques (saisie à la main)

**Vérifiée le 05/12/2026** : chaque valeur lue dans le rapport du producteur, recoupée à l'intérieur du même rapport (graphique, tableau et texte) ; aucune autre publication consultée (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `partyDebts`, dossier « Institutions » (`institutions`), page de type série, demande du PO du 05/12/2026 (carte `partyLenders`, arbitrage Q47 de `research/chiffres-cartes-2026-12/arbitrages.md` dans le dépôt de l'app) |
| Données | `briefings/manual/partyDebts.json`, saisi à la main le 2026-12-05 depuis le rapport d'activité 2025 de la CNCCFP |
| Sources | CNCCFP, « Rapport d’activité 2025 », https://www.vie-publique.fr/files/rapport/pdf/303850.pdf (hébergé par vie-publique.fr ; le rapport indique « Date de publication : Mai 2026 », date retenue : création du PDF, 11/05/2026), licence `citation-only` : chiffres cités avec leur source, le rapport ne donne pas de licence de réutilisation (selon le commentaire de la source CNCCFP de `presidentialRules` dans le registre de l'app, les mentions légales du site de la CNCCFP interdisent les usages commerciaux ou publicitaires ; non relu ici) |
| Séries | En euros, fin de chaque année 2020 à 2024, 5 points chacune, lues en millions d'euros au dixième : `personLoans` (emprunts auprès de personnes physiques), `totalDebts` (total des dettes), `bankLoans` (emprunts bancaires), `partyLoans` (emprunts auprès de partis politiques), `supplierDebts` (dettes fournisseurs), `otherDebts` (autres) |
| Chiffre clé | 23 100 000 € (23,1 M€) d'emprunts auprès de personnes physiques, 2024, en baisse (25,9 M€ en 2023) |
| Règles | Graphique « Détail des dettes des partis politiques 2020 à 2024 (M€) », p. 58-59 du rapport (p. 30 du PDF) : les cinq postes et le total de chaque année. Tableau « Évolution des emprunts auprès des personnes physiques », p. 60 (p. 31 du PDF) : 16,6 ; 30,9 ; 37,4 ; 25,9 ; 23,1 M€, avec le nombre de partis concernés (26, 22, 24, 21, 32) et la part dans le total des dettes (18 % ; 25,3 % ; 27,8 % ; 27,9 % ; 24,1 %), repris dans les notes et non en série. Aucun nom de parti. Le rapport ne donne pas de « total des emprunts » : aucune somme des trois postes d'emprunt n'est publiée |
| Première édition | La prochaine Release qui suit le merge de la PR de l'app |

## « À savoir »

1. Prêts de personnes physiques encadrés par la loi du 15 septembre 2017, cinq ans au plus ; sous le taux légal, vingt-quatre mois et 15 000 € par prêteur et par parti : rapport, p. 60.
2. De 21 à 32 partis, 18 % à 28 % des dettes : rapport, p. 60 (texte et tableau). Le texte de la p. 59 donne une autre fourchette, « entre 15 % et 30 % de l’endettement global des partis » ; la note suit le tableau.
3. 11,3 M€ fin 2023 chez trois partis, 6,3 M€ fin 2024, emprunts antérieurs à la loi de 2017, « en raison de remboursements et de l’absence de dépôt de comptes d’un des partis concernés » : rapport, p. 60.
4. Proposition de la CNCCFP, « Interdire aux personnes physiques étrangères ne résidant pas en France de consentir des prêts à un candidat ou à un parti politique » ; les dons sont déjà limités aux personnes de nationalité française ou résidant en France : rapport, p. 60.

## Double vérification

Faite le 05/12/2026 par un agent Claude (Opus), sur le PDF téléchargé et lu en texte (`pdftotext`), après le relevé de l'agent navigateur du même jour (`research/chiffres-cartes-2026-12/releve-navigateur-2026-12-05-passage-2.md`, fiche 7). **Aucune autre publication que ce rapport n'a été consultée** : les recoupements ci-dessous sont internes au rapport.

| Élément | Valeur du fichier | Valeur trouvée | Source | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé | 23,1 M€ (2024) | 23,1 au graphique, au tableau et dans le texte (« puis à 23,1 millions en 2024 ») | rapport, p. 58-60 | Conforme |
| `personLoans` 2020-2023 | 16,6 ; 30,9 ; 37,4 ; 25,9 | identiques au graphique et au tableau ; texte : « de 16,6 à 37,4 millions », « 25,9 millions » | rapport, p. 58-60 | Conforme |
| `totalDebts` | 92,5 ; 122,2 ; 134,5 ; 92,8 ; 95,9 | chaque part du tableau égale `personLoans` / `totalDebts` au dixième (17,9 % arrondi à « 18 % » en 2020) | rapport, p. 58-60 | Conforme |
| Somme des cinq postes | égale au total | 2020, 2021, 2022, 2024 exactes ; 2023 : 92,9 pour 92,8 | graphique | Écart expliqué (arrondis du graphique) |
| Relevé de l'agent navigateur (2024) | 40,6 ; 23,1 ; 1,4 ; 14,9 ; 15,9 ; 95,9 | identiques | fiche 7 du relevé | Conforme |

Les valeurs de 2020 à 2023 sont lues sur les étiquettes du graphique empilé (position verticale dans l'extraction du texte) ; l'ordre des postes de bas en haut suit la légende, et la somme de chaque colonne retrouve son total.

**Conclusion.** Aucun écart non expliqué ; aucun recoupement hors du rapport.

**Pages consultées** : le PDF ci-dessus, le 05/12/2026. La page https://www.vie-publique.fr/rapport/303850 répond par une page de contrôle anti-robots, non lue.

## Mises à jour

- **28/12/2026** : valeurs relues dans le rapport d'activité 2025 de la CNCCFP (vie-publique.fr), graphique p. 58 vérifié en image, tableau et texte p. 59-60 : identiques. Aucune édition plus récente trouvée (publication des comptes de l'exercice 2025 non trouvée par recherche web). Date de récupération au 28/12/2026.

## Relecture

- [ ] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source (non fait : rapport seul).
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée (aucune licence de réutilisation publiée : citation seule).
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
