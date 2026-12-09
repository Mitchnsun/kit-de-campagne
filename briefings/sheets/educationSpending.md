# `educationSpending` · Dépense intérieure d'éducation (partie de la page « Éducation »)

**Vérifiée le 02/11/2026** : 199,2 Md€, +2,4 Md€ courants, +0,3 Md€ constants, 6,7 % du PIB, conformes à la NI 26.42 ; la note sur le financement précisée (« financement initial »). Double vérification commune aux trois parties de la page « Éducation » : voir `schools.md`.

**Réutilisation confirmée par la DEPP** (09/12/2026) : les conditions d'utilisation du site du ministère soumettent tout usage commercial ou promotionnel à une autorisation expresse. Le PO l'a demandée le 07/12/2026 pour les chiffres de la DEPP repris par le jeu ; la DEPP a répondu par écrit le 09/12/2026 que, service statistique ministériel, elle ouvre ses données statistiques à la libre réutilisation, à des fins commerciales ou non, et que cette restriction n'y fait pas obstacle, à quatre conditions (Code des relations entre le public et l'administration) : mentionner la source et la date de dernière mise à jour ; ne pas altérer les informations ni en dénaturer le sens ; signaler les retraitements effectués ; ne pas laisser entendre que la DEPP soutient ou cautionne le jeu. Ce sont celles de la licence `etalab-2.0` que le registre de l'app donne déjà à ses sources.

| Champ | Valeur |
| --- | --- |
| Indicateur | `educationSpending`, partie de la page composite `schools`, dossier « Éducation », ticket #32 (statut `planned`) |
| Données | `briefings/data/educationSpending.json`, écrit par `yarn briefings educationSpending` le 2026-11-02, réécrit le 2026-11-03 pour la date de publication (mêmes chiffres) |
| Source | DEPP, « En 2025, 199,2 milliards d'euros consacrés à l'éducation, soit 6,7 % du PIB », Note d'Information n° 26.42, septembre 2026 (publiée le 29/09/2026 selon Localtis, fichier daté du 23/09/2026 par son serveur), figure 1 ; Licence Ouverte |
| Séries | `spending` : DIE en milliards d'euros constants de 2025 (`base: 2025`), 1980 à 2025 ; `shareOfGdp` : part du PIB ; 2025 provisoire (« 2025p ») |
| Chiffre clé | 199,2 Md€ en 2025, en hausse (198,9 en euros de 2025 en 2024) |
| Règles | Le script refuse des euros constants d'une autre année que la dernière, et un champ autre que « France ». La RERS 2026 donnait 197,1 Md€ et 6,8 % pour 2024 (comptes provisoires, euros courants) : la NI 26.42 révise |
| Première édition | À remplir à la publication |

## Mises à jour

- **16/11/2026** (Mitchnsun/moi-president#457) : notes « À savoir » relues (revue d'un joueur, réécriture, recherches et contre-vérification par des agents Claude, modèle Sonnet, validées par le PO) ; notes (← ancien numéro) : 1 ← 1 complétée (la part du PIB, 6,7 %, tirée du titre de la publication de la DEPP déjà citée), 2 ← 3, 3 ← 2.
- **03/11/2026, relecture du PO** : la page HTML de la Note d'Information n° 26.42 (https://www.education.gouv.fr/depp/en-2025-1992-milliards-d-euros-consacres-l-education-soit-67-du-pib-506005), lue par le PO, affiche le **29/09/2026** : c'est la date de publication. Le 23/09/2026 est celle du dépôt du fichier (création 10:37, dernières modifications 14:21 et 16:54) ; la couverture dit seulement « Septembre 2026 ». Licence : voir `schools.md`.
- **09/12/2026** : la DEPP confirme par écrit la libre réutilisation de ses chiffres par le jeu (voir « Réutilisation confirmée par la DEPP »).

## Relecture

- [x] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée, et la mention qu'elle demande.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
- [ ] Relue par le PO.
