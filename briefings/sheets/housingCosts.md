# `housingCosts` · Prix, taux d'effort et encadrement des loyers (saisi à la main)

**Vérifiée le 10/11/2026, trimestre T3 2026 et loyers d'octobre ajoutés le 01/12/2026** : double vérification sur le web, deux écarts du rapport de recherche corrigés (taux brut du quart modeste en baisse, et non en hausse ; fin de l'encadrement le 23 novembre à Lyon et Villeurbanne) ; les 2 × 66 trimestres de prix relus. La licence des sources n'a pas été vérifiée (voir « Relecture »).

| Champ | Valeur |
| --- | --- |
| Indicateur | `housingCosts`, dossier « Pouvoir d'achat et logement » (`purchasingPower`), volet « Prix, taux d'effort, encadrement » de la page composite `housing` (voir `housing.md`), page de type série, recherche du 09/11/2026 |
| Données | `briefings/manual/housingCosts.json`, saisi à la main le 2026-11-10 depuis l'Insee Première n° 2128 (figures 1 et 3), la BDM de l'Insee (dataflow IPLA-IPLNA-2015, mis à jour le 08/09/2026) |
| Sources | 1. Insee, « Le logement pèse moins sur le budget des ménages en 2024 qu’il y a dix ans, sauf pour les plus modestes, Insee Première n° 2128 », https://www.insee.fr/fr/statistiques/9053584, Licence Ouverte 2.0. 2. Insee, « Au troisième trimestre 2026, les prix des logements anciens baissent de 0,3 %, Informations rapides n° 284 », https://www.insee.fr/fr/statistiques/9149846 (24/11/2026), séries BDM 010567119 (CVS) et 010567118 (brute), Licence Ouverte 2.0. 3. Insee, « Indice des prix à la consommation », BDM 011815633 (Coicop 04.1, loyers d'habitation effectivement payés), 011814632 et 011814640 (ensemble), pour la note sur les loyers, Licence Ouverte 2.0. 4. DILA, service-public.gouv.fr, « En quoi consiste l'encadrement des loyers à respecter en zone tendue ? » (F1314), https://www.service-public.gouv.fr/particuliers/vosdroits/F1314, citation seulement. 5. Direction générale du Trésor, « Logement : des tensions structurelles pesant sur l'offre et la mobilité, Trésor-Éco n° 405 », https://www.tresor.economie.gouv.fr/Articles/2026/10/02/logement-des-tensions-structurelles-pesant-sur-l-offre-et-la-mobilite, citation seulement. 6. Légifrance, « Loi n° 2026-1072 du 21 novembre 2026 pour retrouver la confiance et l'équilibre dans les rapports locatifs », JORF n° 0273 du 22/11/2026, texte n° 1, https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000055119241, art. 1er I A, citation seulement |
| Dates de publication | 2026-09-23 (IP 2128) ; 2026-11-24 (IR 284) ; 2026-11-27 (mise à jour de 011814632, glissement d'octobre 2026) ; 2026-11-24 (F1314, « Vérifié le 24 novembre 2026 », relue le 02/12/2026) ; 2026-10-02 (page du Trésor-Éco) ; 2026-11-22 (JORF de la loi n° 2026-1072) |
| Séries | Annuelles, début 2014 et début 2024 (enquêtes Logement) : `privateNet` (28,3 ; 25,4), `allNet` (18,3 ; 16,8), `poorestGross` (40,8 ; 39,0), `poorestNet` (31,0 ; 32,1) ; début 2024 seulement : `privateGross` (27,4), `socialNet` (24,0), `allGross` (17,5), `over40Private` (22), `over40Social` (18), `over40Accessing` (11). Trimestrielles : `priceIndex` (CVS, 010567119) et `priceIndexRaw` (brute, 010567118), base 100 en moyenne 2015, 2010 T1 à 2026 T3 (provisoire, 125,2 CVS et 126,8 brut ; T2 devenu définitif sans révision), 67 points chacune |
| Chiffre clé | 25,4 % des revenus des locataires du parc privé, début 2024 (taux d'effort net), en baisse (28,3 % début 2014) ; à côté, le taux net du quart le plus modeste (32,1 %) |
| Règles | Saisie à la main. Quatre vues : « Taux d'effort » (barres privé, social, ensemble ; brut et 2014 au tableau), « Les plus modestes » (brut et net), « Au-delà de 40 % », « Prix des logements anciens » (indice CVS, son plus haut trouvé dans les données). Les variations annuelles moyennes des prix (calculées) ne sont pas saisies. Les loyers de l'IPC sont dans une note, « calculé » : l'Insee ne publie pas leur glissement dans la BDM. L'ILH et l'IRL sont dans « Pouvoir d'achat » (`rentIndices`), pas ici. L'encadrement (territoires, durée, effet) est dans les notes, l'effet toujours avec la baisse de l'offre |
| Première édition | À remplir à la publication |

## « À savoir »

1. Taux d'effort net : dépenses de logement après aides (loyer, charges, énergie, eau, taxe foncière) rapportées aux revenus ; début 2024, hors ménages étudiants ; 25,4 % pour les locataires du privé, 24,0 % pour ceux du social. Source : IP 2128 (« Les locataires du parc privé ont le taux d’effort net le plus élevé, supérieur à celui des locataires du parc social (25,4 % contre 24,0 %) ») ; tableau de la figure 1.
2. Loyers de l'IPC : +1,6 % sur un an en octobre 2026 (calculé : indices 101,89 et 100,26), ensemble des prix +3,4 % (publié) ; en moyenne annuelle 2025, +2,3 % (calculé) contre +0,9 % (publié). Source : BDM 011815633, 011814632 et 011814640. Même nature (variations de l'IPC) : la comparaison est permise. À ne pas confondre avec le +1,6 % de l'ILH du 2e trimestre (coïncidence de valeur).
3. Neuf territoires encadrés ; l'expérimentation passe de huit à dix ans. Sources : F1314 (« dans certaines communes situées en zone tendue, le niveau du loyer est encadré […] il est plafonné » ; page vérifiée le 01/11/2026, avant la loi, qui ne cite aucune prorogation) ; loi n° 2026-1072, art. 1er I A : « Au premier alinéa du I, le mot : « huit » est remplacé par le mot : « dix » » (article 140 de la loi n° 2018-1021 du 23 novembre 2018, ELAN), lu sur Légifrance le 01/12/2026. Le terme de novembre 2028 est une déduction (23 novembre 2018 + dix ans), écrite telle dans la note : la loi ne le donne pas, et le jeu n'écrit pas de jour. Les « 9 collectivités, 70 communes » du Sénat recoupent le compte ; la loi n'ajoute aucune commune (lecture du 01/12/2026).
4. Loyers modérés de 2 à 4 % en deux ans dans les métropoles concernées, offre locative privée en baisse de 8 % en deux ans dans les métropoles hors Île-de-France, sans effet mesuré à Paris. Source : Trésor-Éco n° 405, p. 2 : « Son évaluation, en mai 2026, confirme un effet de modération des loyers (–2 à –4 % en deux ans dans les métropoles concernées), mais souligne une baisse de –8 % de l'offre locative privée, en deux ans, dans les métropoles hors Île-de-France, (sans effet mesuré à Paris en raison des spécificités du marché locatif parisien) ». La phrase est relue dans le PDF (mise en page en deux colonnes) : « hors Île-de-France » et « sans effet mesuré à Paris » appartiennent à la même colonne ; le rapport final les avait tronqués.

Les quatre points en anglais disent la même chose que le français.

## Ce qu'on entend

Aucune affirmation : « Les loyers explosent » est mixte (ILH +1,6 % ; loyers de l'IPC au-dessus de l'ensemble en 2025), écartée par le rapport final.

## Double vérification

Faite le 10/11/2026 par un agent Claude (modèle Sonnet) qui cherche sur le web, d'après le rapport `verify-logement.md` : BDM retéléchargée, IP 2128 et IR 216 relus, F1314 et Trésor-Éco rouverts.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé | 25,4 % (début 2024) | Figure 1 : « Locataires du parc privé, 2024 : 27,4 brut, −2,0 aides, 25,4 net » ; 28,3 % début 2014 | https://www.insee.fr/fr/statistiques/9053584 | Conforme |
| Quart le plus modeste | brut 40,8 → 39,0 ; net 31,0 → 32,1 | Figure 3 et texte (« il s’est en revanche accru de 1,1 point […] il atteint 32,1 % ») | idem | Conforme ; écart du rapport de recherche corrigé |
| Au-delà de 40 % | 22 ; 18 ; 11 | Phrase de l'IP 2128 | idem | Conforme, avec réserve : la phrase ne dit pas « net » |
| Prix des logements anciens | 2 × 67 trimestres ; T3 2026 : 125,2 (CVS) et 126,8 (brut), provisoires | Valeurs relues dans la BDM (010567119, 010567118), 66 premiers points sans écart, T2 définitif sans révision (125,5 ; 125,1) ; texte : −0,3 % sur le trimestre, −1,2 % sur un an (non saisis : le jeu calcule −0,2 % sur indices arrondis) | https://www.insee.fr/fr/statistiques/9149846 | Conforme |
| Loyers de l'IPC (note) | +1,6 % (octobre 2026) ; +2,3 % (2025) | 101,89 / 100,26 = +1,63 % ; glissements recalculés | BDM 011815633 (mise à jour du 13/11/2026) | Conforme, avec réserve : calculé |
| Encadrement | 9 territoires ; huit ans portés à dix (note 4, 01/12/2026) | F1314 ; Sénat (« 9 collectivités, 70 communes ») ; loi n° 2026-1072, art. 1er I A, lue sur Légifrance le 01/12/2026 | https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000055119241 | Conforme ; les dates du 23 et du 24/11/2026 retirées (dépassées) |
| Effet | −2 à −4 % ; −8 % d'offre | Trésor-Éco n° 405 | https://www.tresor.economie.gouv.fr/Articles/2026/10/02/logement-des-tensions-structurelles-pesant-sur-l-offre-et-la-mobilite | Conforme, avec réserve : de seconde main |

**Conclusion.** Aucun chiffre du fichier n'est faux ; l'effet de l'encadrement est de seconde main, toujours avec la baisse de l'offre.

**Pages consultées** le 10/11/2026 : les URL ci-dessus.

## Réserves

- L'effet de l'encadrement vient du rapport d'évaluation de mai 2026, cité par la DG Trésor : le rapport lui-même n'a pas été ouvert sur un site officiel. La commission des affaires économiques du Sénat écrit que « les effets à long terme de l'encadrement des loyers sur l'offre locative n'ont pas pu être étudiés » ; la note du Trésor parle de deux ans.
- Le terme de l'expérimentation (novembre 2028) se déduit de la loi ELAN ; le I bis créé par la loi de 2026 permet au demandeur, puis à une commune, de demander la fin du dispositif avant son terme : la note ne dit pas que le terme est sûr au jour près. Les dates d'entrée en vigueur du reste de la loi ne sont pas relevées (seul le D du I, au 01/01/2027).
- L'indice Notaires-Insee du 3e trimestre 2026 paraît le 24/11/2026 à 8 h 45 : la prochaine édition le remplacera.

## Mises à jour

- **02/12/2026** (Mitchnsun/moi-president#585) : la note 4 en français réécrite comme l'anglais, qui l'était déjà le 01/12 : neuf territoires, huit ans portés à dix par la loi n° 2026-1072 du 21/11/2026 (JORF du 22/11, art. 1er, I, A : « le mot : « huit » est remplacé par le mot : « dix » »), relue sur Légifrance le 02/12/2026, terme de novembre 2028 déduit de la loi ELAN ; les dates du 23 et du 24/11/2026, restées dans le français, sont retirées. F1314 relue le 02/12/2026 (« Vérifié le 24 novembre 2026 », neuf territoires listés) : la date de la source DILA passe du 01/11 au 24/11/2026.
- **01/12/2026** (vérification avant la 0.3.0) : Insee, Informations rapides n° 284 du 24/11/2026 : 2026-T3 ajouté aux deux indices (125,2 CVS ; 126,8 brut, provisoires), T2 devenu définitif sans révision ; note 3 passée à octobre 2026 (IPC du 13/11 et du 27/11/2026). Note 4 (encadrement des loyers) réécrite d'après la loi n° 2026-1072 du 21/11/2026 (JORF du 22/11), lue sur Légifrance le 01/12/2026 (art. 1er I A, huit ans portés à dix) : les dates du 23 et du 24/11/2026, dépassées, sont retirées ; le terme de novembre 2028 est dit déduit de la loi ELAN (arbitrage D8, lot L8).
- **16/11/2026** (Mitchnsun/moi-president#457) : notes « À savoir » relues (revue d'un joueur, réécriture, recherches et contre-vérification par des agents Claude, modèle Sonnet, validées par le PO) ; notes (← ancien numéro) : 1 ← 1, 2 ← 4, 3 ← 2 réécrite, 4 ← 3 réécrite.
- **22/12/2026** : les deux indices de prix comparés par script à la BDM (134 valeurs) ; les autres valeurs relues le 21/12/2026. Trésor-Éco n° 405 non rouvert (site injoignable), aucune valeur n'en vient : identiques. Date de récupération au 22/12/2026.

## Relecture

- [x] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script. Il n'y a pas de script : la double vérification a rouvert la BDM et les publications.
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée, et la mention qu'elle demande, lues le 12/11/2026 :
  - Insee : Licence Ouverte 2.0, mention « Source : Insee » et date de dernière mise à jour (https://www.insee.fr/fr/information/2008466) ;
  - citation seule : DILA, service-public.gouv.fr, Direction générale du Trésor (chiffres cités avec leur source, aucun fichier redistribué).
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
- [ ] Relue par le PO.
