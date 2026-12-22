# `aesh` · Les AESH (saisie à la main)

**Vérifiée le 30/11/2026** : chaque valeur lue dans le document du producteur, et recoupée (section « Double vérification »).

**Réutilisation refusée par l'IGAS** (09/12/2026) : le volet citait aussi le rapport de l'IGAS et de l'IGÉSR « Rôle et missions des AESH dans l'école inclusive, aujourd'hui et demain » (20/05/2026, licence `citation-only`) pour une note « À savoir » : 8 à 10 % des élèves notifiés n'ont pas, chaque année, l'accompagnement prévu. Les conditions du site de l'IGAS renvoient toute reproduction au-delà d'un usage personnel à son service éditorial ; le PO lui a demandé l'autorisation le 07/12/2026. L'IGAS l'a refusée par écrit le 09/12/2026, pour ce rapport et pour toute autre de ses publications. La note et la source étaient en production : la note dans le `aesh.json` des éditions `kit-france-2612-0005` à `0007`, que l'app 0.3.1 (sur l'App Store depuis le 04/12/2026, `minAppVersion` 0.3.0) télécharge ; la source dans le registre de l'app 0.3.1 elle-même, qui l'affiche sous la page quel que soit le fichier du kit. La note quitte le jeu avec la prochaine édition des Dossiers, la source avec la prochaine version de l'app. La note et la source sont retirées du volet ; aucun chiffre de l'IGAS ne doit revenir dans le kit sans son accord écrit.

**Réutilisation confirmée par la DEPP** (09/12/2026) : les conditions d'utilisation du site du ministère soumettent tout usage commercial ou promotionnel à une autorisation expresse. Le PO l'a demandée le 07/12/2026 pour les chiffres de la DEPP repris par le jeu ; la DEPP a répondu par écrit le 09/12/2026 que, service statistique ministériel, elle ouvre ses données statistiques à la libre réutilisation, à des fins commerciales ou non, et que cette restriction n'y fait pas obstacle, à quatre conditions (Code des relations entre le public et l'administration) : mentionner la source et la date de dernière mise à jour ; ne pas altérer les informations ni en dénaturer le sens ; signaler les retraitements effectués ; ne pas laisser entendre que la DEPP soutient ou cautionne le jeu. Ce sont celles de la licence `etalab-2.0` que le registre de l'app donne déjà à ses sources.

| Champ | Valeur |
| --- | --- |
| Indicateur | `aesh`, dossier « Éducation » (`education`), aussi dans « Travail et retraites » (`work`), page de type série, ticket Mitchnsun/moi-president#572 (recherche du 30/11/2026) |
| Données | `briefings/manual/aesh.json`, saisi à la main le 2026-11-30 |
| Sources | DEPP, « Panorama statistique des personnels de l'enseignement scolaire 2025-2026, chapitre 12 » (2026-09-24), https://www.education.gouv.fr/sites/default/files/document/panoramachapitre-12-521104.pdf, licence `etalab-2.0` |
| Série `headcount` | count, 6 points, 2020 à 2025 |
| Série `permanentShare` | percent, 6 points, 2020 à 2025 |
| Chiffre clé | 138185, 2025, tendance up |
| Règles | Les seules valeurs lues dans le document du producteur ; aucune valeur vue seulement dans la presse ou un résumé de recherche (règle du PO du 30/11/2026). La recherche : `research/dossiers-agri-handicap-2026-11/` dans le dépôt de l'app |
| Première édition | à remplir |

## « À savoir »

1. 97,7 % des AESH travaillent à temps incomplet, 63,7 % d'un temps plein en moyenne. Leur salaire net moyen était de 1 090 € par mois en 2024, 1 710 € en équivalent temps plein.
2. Le saut des CDI en 2023 vient d'un décret qui accorde le CDI après trois ans de contrat au lieu de six.
3. Le ministère ne publie pas de série des élèves notifiés sans accompagnement. Selon un rapport des inspections générales publié en mai 2026, 8 à 10 % des élèves notifiés n'ont pas, chaque année, l'accompagnement prévu.

## Double vérification

Effectifs, CDI, quotité et salaire relus le 30/11/2026 dans le PDF du chapitre 12 du panorama de la DEPP (figures 12.3 et 12.8). Les 48 726 élèves sans AESH de la rentrée 2025 viennent de la Dgesco par la presse (Localtis) : aucune publication du ministère ne les porte, ils ne sont pas sur la page.

**Conclusion.** Aucun écart non expliqué.

## Mises à jour

- **01/12/2026** : passe de vérification ; valeurs relues dans le Panorama 2025-2026, aucun écart.
- **09/12/2026** : la DEPP confirme par écrit la libre réutilisation de ses chiffres par le jeu (voir « Réutilisation confirmée par la DEPP »).
- **09/12/2026** : l'IGAS refuse la reprise de ses publications ; la note « À savoir » n° 3 et la source IGAS-IGÉSR retirées (voir « Réutilisation refusée par l'IGAS »).
- **22/12/2026** : série complète relue à la source et comparée par script, années anciennes comprises : identiques. Date de récupération au 21/12/2026.
