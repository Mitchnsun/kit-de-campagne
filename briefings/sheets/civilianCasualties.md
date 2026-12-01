# `civilianCasualties` · Victimes civiles en Ukraine (saisi à la main)

**Vérifiée le 01/12/2026** : le PDF d'octobre 2026 a été ouvert et chaque chiffre contrôlé, sommes comprises ; la presse ne donne pas les cumuls (section « Double vérification »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `civilianCasualties`, dossier « Défense et Europe » (`defence`), page de type comparaison, ticket #349 de l'app |
| Données | `briefings/manual/civilianCasualties.json`, saisi à la main le 2026-12-01 depuis la mise à jour d'octobre 2026 de « Protection of Civilians in Armed Conflict » |
| Sources | Mission de surveillance des droits de l'homme des Nations unies en Ukraine (HRMMU), HCDH, « Protection of Civilians in Armed Conflict — October 2026 », publié le 23/11/2026 (liste des publications), page https://ukraine.un.org/en/326512-protection-civilians-armed-conflict-%E2%80%94-october-2026, PDF https://ukraine.un.org/en/download/221181/326512 (5 pages), aucune licence indiquée (« © Copyright 2026 United Nations in Ukraine »), citation seule |
| Séries | `killed`, `injured`, `casualties` : depuis le 24 février 2022, un point (2026-10) : 17 994 ; 57 854 ; 75 848 (page 4, « Civilian casualties since 24 February 2022 ») ; `killedByYear`, `injuredByYear` : par année, 2022 à 2026 (2026 : janvier à octobre), 5 points chacune (tués 8 423 ; 1 975 ; 2 089 ; 2 550 ; 2 957 ; blessés 12 670 ; 6 651 ; 9 139 ; 12 176 ; 17 218) (page « 1. By year ») |
| Chiffre clé | 17 994 civils tués depuis le 24 février 2022 (octobre 2026), sans tendance saisie ; à côté, les blessés et le total |
| Règles | Saisie à la main. Le PDF ne porte pas la mention « au moins » sur ces cumuls (elle est sur les chiffres du mois) ; la page dit « minimum vérifié » et reprend la réserve de l'ONU. Le PDF ne dit pas « au 30 septembre » : c'est la mise à jour d'octobre 2026, avec les chiffres de janvier à octobre pour 2026. Les chiffres par année ne sont pas écrits en toutes lettres dans le texte extrait : le graphique « By year » donne les deux colonnes, rapprochées par somme (tués 8 423 + 1 975 + 2 089 + 2 550 + 2 957 = 17 994 ; blessés 12 670 + 6 651 + 9 139 + 12 176 + 17 218 = 57 854) et par le total 17 994 + 57 854 = 75 848 ; les 17 218 blessés de 2026 sont lus sur l'image du graphique, la somme les confirme |
| Première édition | À remplir à la publication |

## « À savoir »

1. 17 994 tués, 57 854 blessés, 75 848 en tout depuis le 24 février 2022, publiés le 23/11/2026. Source : PDF, page 4, « Civilian casualties since 24 February 2022 » ; liste des publications (« 23 November 2026 »).
2. Réserve de l'ONU : « The actual extent of civilian harm – both casualties and infrastructure damage – is likely considerably higher as many reports of civilian harm, particularly from the period immediately after the full-scale armed attack of 24 February 2022, have not been possible to verify due to the large number of reports and the lack of access to relevant areas. » Source : PDF, page « The UN Human Rights Monitoring Mission in Ukraine ».
3. Seuls les civils, cas vérifiés selon la norme « reasonable grounds to believe » ; chiffres révisables (note 4 du PDF, page 5 : la hausse d'une mise à jour peut venir de cas antérieurs confirmés). Source : PDF, pages 4 et 5.
4. Octobre 2026 : 12 tués et 18 blessés en territoire occupé inclus dans les chiffres vérifiés ; des déclarations russes, pour l'essentiel non vérifiées, dont les chiffres ne sont pas repris dans la note (décision du PO). Source : PDF, page 2 (« Summary »).

Les quatre points en anglais disent la même chose que le français ; le deuxième cite la réserve de l'ONU en anglais, entre guillemets.

## Double vérification

Faite le 01/12/2026 par un agent Claude : le PDF d'octobre 2026 ouvert à la source, ses sommes recalculées, comparé au PDF de septembre.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Tués depuis 2022 | 17 994 | 17 994 | PDF d'octobre (p. 4, encadré) | Conforme |
| Blessés depuis 2022 | 57 854 | 57 854 | PDF d'octobre (p. 4) | Conforme |
| Total | 75 848 | 75 848 (17 994 + 57 854) | PDF d'octobre (p. 4) | Conforme |
| Par année | voir « Séries » | sommes des colonnes égales aux cumuls ; 2026 janvier-octobre : 2 957 et 17 218 | PDF d'octobre, « 1. By year » (graphique) | Conforme |
| Octobre 2026 seul | — | 372 tués, 1 981 blessés, 2 353 en tout | PDF d'octobre (p. 2) | Cohérent |
| Révisions de l'ONU | 2024 : 2 088 ; 9 138. 2025 : 2 549 | 2024 : 2 089 ; 9 139. 2025 : 2 550 | PDF d'octobre, comparé à celui de septembre | Corrigé |
| Septembre | 17 605 ; 55 846 ; 73 451 | septembre révisé : 328 → 334 tués, 2 105 → 2 130 blessés (« By months ») | PDF d'octobre | Révisé |

**Conclusion.** Chaque chiffre est celui du PDF de l'ONU et ses sommes sont cohérentes ; la presse ne reprend pas les cumuls.

**Pages consultées** le 01/12/2026 : le PDF d'octobre 2026, la liste des publications de l'ONU en Ukraine.

## Réserves

- Ce sont des minimums vérifiés, non un recensement.
- Aucune licence n'est indiquée : les chiffres sont cités avec leur source, sans redistribuer le fichier.

## Mises à jour

- **01/12/2026** (vérification avant la 0.3.0) : mise à jour d'octobre 2026 de « Protection of Civilians in Armed Conflict » (publiée le 23/11/2026) : 17 994 tués, 57 854 blessés, 75 848 en tout ; par année, 2024 (2 089 ; 9 139) et 2025 (2 550) révisés par l'ONU, 2026 janvier à octobre 2 957 et 17 218 ; notes 1 et 4 réécrites, sans tendance ni déclarations russes chiffrées.
- **16/11/2026** (Mitchnsun/moi-president#457) : notes « À savoir » relues (revue d'un joueur, réécriture, recherches et contre-vérification par des agents Claude, modèle Sonnet, validées par le PO) ; ordre inchangé ; notes 2 et 4 réécrites.

## Relecture

- [x] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script. Il n'y a pas de script : le PDF a été rouvert, la presse recoupe le mois et l'année 2026.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée, et la mention qu'elle demande : aucune licence indiquée, « © United Nations in Ukraine » ; citation seule.
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
- [ ] Relue par le PO.
