# `october7Attack` · L'attaque du 7 octobre 2023 en Israël (saisi à la main)

| Champ | Valeur |
| --- | --- |
| Indicateur | `october7Attack`, second onglet de `gazaWarToll`, dossier « Défense et Europe », page de comparaison (PO, 27/11/2026) |
| Données | `briefings/manual/october7Attack.json`, saisi à la main le 2026-11-27, valeurs relues à la source le 2026-12-01 |
| Source | Commission internationale indépendante chargée d'enquêter dans le Territoire palestinien occupé, y compris Jérusalem-Est, et en Israël, rapport A/HRC/56/26, 14/06/2024, § 9, page 3 (français https://documents.un.org/doc/undoc/gen/g24/086/65/pdf/g2408665.pdf, anglais https://documents.un.org/doc/undoc/gen/g24/086/64/pdf/g2408664.pdf). Le paragraphe cite « des sources israéliennes » : le ministère des Affaires étrangères d'Israël (note 12) et le site de l'Institut national d'assurance d'Israël pour les civils (note 11). Citation seule. Pour `hostages` : rapport A/HRC/62/22, daté du 8 mai 2026 (« Distr. générale », page 1), § 69, page 14 en français, page 13 en anglais (français https://documents.un.org/doc/undoc/gen/g26/067/73/pdf/g2606773.pdf, anglais https://documents.un.org/doc/undoc/gen/g26/067/72/pdf/g2606772.pdf). Citation seule |
| Séries | `killed` 1 200 (« plus de 1 200 ») ; `civiliansKilled` 809 (« au moins ») ; `militaryKilled` 314 ; `hospitalised` 14 970 ; `hostages` 251 (A/HRC/62/22, § 69 ; le rapport de 2024 disait « au moins 252 », dont 90 femmes et 36 enfants) ; tous datés du 2023-10-07 |
| Règles | La source primaire israélienne (gov.il) refuse les scripts (403) : les chiffres sont ceux que cite l'ONU. Lue dans un navigateur le 27/11/2026, la page du troisième anniversaire de la Sécurité sociale israélienne (https://www.btl.gov.il/English%20Homepage/About/PressReleases/Pages/Oct7-info2026.aspx) compte « 778 people » tués le jour même, des civils, hors forces de sécurité et équipes locales d'intervention : un autre périmètre que les 809 civils de la commission, dit dans une note de la page, non saisi comme série. Elle ne donne ni les militaires tués ni le total des otages. Les otages restant retenus au 26 mai 2024 (128) ne sont pas saisis. Aucune victime nommée, aucun acte décrit. Jamais additionnés à `gazaCasualties`. Le chiffre de l'OCHA (« Over 1,200 », 1 162 identifiés, ~5 400 blessés selon des médias israéliens citant des sources officielles) n'est pas saisi |

## Relecture

- [ ] Relue par le PO.

## Double vérification

- `hostages` 251, lu dans les deux PDF (`pdftotext`, 01/12/2026). FR, § 69 : « Concernant les attaques du 7 octobre 2023, la Commission a indiqué dans un rapport précédent qu’au moins 809 civils avaient été tués ce jour-là, dont au moins 280 femmes et 68 ressortissants étrangers, et que 251 personnes avaient été prises en otage. » EN, § 69 : « In relation to the attacks of 7 October 2023, the Commission noted in a previous report that at least 809 civilians were killed that day, including at least 280 women and 68 foreign nationals, while 251 persons were taken hostage. » Le paragraphe ne dit pas « au moins » pour les otages et ne donne ni femmes ni enfants parmi eux (seulement « (y compris des enfants) » dans la phrase suivante).

## Mises à jour

- **01/12/2026** : `hostages` passe de 252 (A/HRC/56/26, § 9) à 251 (A/HRC/62/22, § 69), rapport le plus récent de la commission, sur décision du PO ; les autres séries restent sur A/HRC/56/26. Les notes 4 et 5 sont fusionnées en une seule (texte validé par le PO) ; valeurs relues à la source, date de récupération au 01/12/2026.
- **22/12/2026** : toutes les valeurs relues à la source le 21/12/2026 : identiques. Date de récupération au 21/12/2026.
