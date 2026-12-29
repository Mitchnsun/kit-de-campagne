# `universityRankings` · Les universités dans le classement de Shanghai (saisie à la main)

**Vérifiée le 20/12/2026** : double vérification faite, ses deux écarts expliqués (arbitrages ci-dessous).

| Champ | Valeur |
| --- | --- |
| Indicateur | `universityRankings`, dossier « Éducation » (`education`), page de type série, ticket #766 de l'app |
| Données | `briefings/manual/universityRankings.json`, saisi à la main le 2026-12-20 : nombres comptés par le jeu dans les listes publiées, une API par édition |
| Sources | ShanghaiRanking Consultancy, « Academic Ranking of World Universities 2026 », https://www.shanghairanking.com/rankings/arwu/2026 ; API `https://www.shanghairanking.com/api/pub/v1/arwu/rank?version=AAAA` (une réponse par édition, 2003 à 2026, champ `data.rankings`, filtre `region` = « France ») ; méthode https://www.shanghairanking.com/methodology/arwu/2026. Édition 2026 publiée le 15/08/2026 (date donnée par le communiqué de l'Université Paris-Saclay, pas par le site du producteur) |
| Licence | Droits réservés : « copyrighted by ShanghaiRanking Consultancy » (page https://www.shanghairanking.com/about-arwu, pied de page « All Rights Reserved »). Aucune licence de réutilisation ni conditions d'usage (pages terms-of-use, disclaimer, copyright : 404). Les chiffres sont des décomptes de listes publiées, pas la reprise du classement ; à citer avec la source. Licence du registre : `citation-only`. Demande d'autorisation au producteur à envisager (jeu gratuit, achats intégrés sans accès à des données) |
| Séries | `top100` : nombre d'établissements français (`region` = « France ») au rang exact 1 à 100, 2003-2026, 24 points ; `top500` : nombre d'établissements français dont le rang ou le début de tranche est ≤ 500 (une tranche 401-500 compte), 2003-2026, 24 points |
| Chiffre clé | `top100` : 4 en 2026, stable (4 en 2025) |
| Règles | Comptage, pas rang publié. Une tranche (101-150…) commence au-dessus de 100 : jamais dans `top100`. Les listes comptent 500 établissements jusqu'en 2016 (502 à 510 avec ex æquo en 2004 et 2007), 800 en 2017, 1 000 depuis 2018. Aucun changement de méthode du producteur retenu : pas de `breaks`. Les fusions (Sorbonne Université 2018, Université Paris-Saclay et Université de Paris 2020) changent le décompte : dit dans une note |
| Première édition | La prochaine Release qui suit le merge de la PR de l'app |

Le compte se refait avec le script ci-dessous (Python 3), après `for y in $(seq 2003 2026); do curl -s -o arwu/$y.json "https://www.shanghairanking.com/api/pub/v1/arwu/rank?version=$y"; done` :

```python
import json,sys,re,glob,os
for f in sorted(glob.glob(os.path.join(sys.argv[1],'*.json'))):
    y=os.path.basename(f)[:-5]
    d=json.load(open(f))
    r=d['data']['rankings']
    fr=[x for x in r if x.get('region')=='France']
    lo=lambda x:int(re.match(r'\d+',x['ranking']).group())
    t100=[x for x in fr if lo(x)<=100 and '-' not in x['ranking']]
    t500=[x for x in fr if lo(x)<=500]
    print(y,'top100',len(t100),'top500',len(t500))
```

Résultats : `top100` 2003-2026 = 2, 4, 4, 4, 4, 3, 3, 3, 3, 3, 4, 4, 4, 3, 3, 3, 3, 5, 4, 4, 4, 4, 4, 4 ; `top500` = 22, 22, 21, 21, 23, 23, 23, 22, 21, 20, 20, 21, 22, 22, 20, 19, 21, 17, 17, 16, 18, 18, 18, 17. Meilleur établissement français : Paris 6 (Pierre-et-Marie-Curie) de 2003 à 2010 et de 2013 à 2017 (rang 35 à 65), Paris-Sud en 2011, 2012 et 2019 (37 à 40), Sorbonne Université en 2018 (36), Université Paris-Saclay depuis 2020 (rang 12 à 16 ; 13e en 2026). En 2026, 27 établissements français sont classés (rang 13, 33, 55, 57, puis tranches jusqu'à 901-1000).

## « À savoir »

1. Ce que mesure le classement : poids des six indicateurs (Alumni 10 %, Award 20 %, HiCi 20 %, N&S 20 %, PUB 20 %, PCP 10 %) et « ARWU uses six objective indicators… ». Source : https://www.shanghairanking.com/methodology/arwu/2026 et https://www.shanghairanking.com/about-arwu. Aucune critique tierce citée : la note se borne à dire que l'enseignement n'est pas mesuré, ce que la liste des indicateurs établit.
2. Paris-Saclay 13e, quatre établissements dans le top 100 (Paris-Saclay 13, PSL 33, Sorbonne Université 55, Université Paris Cité 57) et 17 dans le top 500 en 2026 : API 2026.
3. Fusions : listes 2017 (Paris 6), 2018 (Sorbonne University 36), 2019 (Paris-Sud 37, 21 dans le top 500) et 2020 (Paris-Saclay 14, University of Paris 65, 17 dans le top 500).
4. Décompte du jeu dans les listes publiées, tranches comprises : API de chaque édition.

## Double vérification

Faite le 20/12/2026 par un agent Claude (modèle Sonnet) qui cherche sur le web, sans passer par la source du script (ni l'API par édition) : communiqués du ministère, Campus France, presse spécialisée.

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé : top100 2026 | 4 | 4 (Paris-Saclay 13, PSL 33, Sorbonne Université 55, Université Paris Cité 57) | https://www.campusfrance.org/fr/classement-de-shanghai-2026-la-france-dans-le-top-10-mondial ; https://www.letudiant.fr/educpros/actualite/classement-de-shanghai-2026-la-france-se-maintient-mais-cela-ne-doit-pas-occulter-les-difficultes-des-universites-selon-leurs-presidents.html | Conforme |
| top500 2026 | 17 | 17 (4 + 13 en tranches 101-500) ; 27 classés au total | https://www.letudiant.fr/etudes/fac/classement-de-shanghai-2026-paris-saclay-psl-et-sorbonne-universite-restent-le-top-3-francais.html ; Campus France (ci-dessus) | Conforme |
| Date de publication 2026 | 15/08/2026 | 15/08/2026 (samedi 15 août ; « 24e édition ») | Campus France ; L'Etudiant Educpros (ci-dessus) | Conforme |
| top100 et top500 2025 | 4 ; 18 | 4 (Paris-Saclay 13, PSL 34, Sorbonne 43, Paris Cité 60) ; 18, « les mêmes qu'en 2024 » | https://www.vousnousils.fr/2025/08/19/classement-de-shanghai-2025-quatre-universites-francaises-dans-le-top-100-695321 ; https://education.newstank.fr/article/view/408004/shanghai-2025-paris-saclay-13e-mondiale-1-4-francais-top-100-18-top-500.html (via recherche) ; L'Etudiant 2026 (« léger recul dans le top 500 ») | Conforme |
| top100 2024, top500 2024 | 4 ; 18 | 18 en 2024 (News Tank 2025, « =  ») ; top100 2024 non lu directement | News Tank (ci-dessus) | Conforme pour top500 ; top100 non trouvé (presse 2024 non consultée) |
| top100 et top500 2020 (rupture : fusions) | 5 ; 17 | 5 (Paris-Saclay 14, PSL 36, Sorbonne 39, Université de Paris 65, Grenoble Alpes 99) ; 17 dans le top 500, 30 dans le top 1000 | https://www.letudiant.fr/educpros/actualite/la-france-se-hisse-a-la-troisieme-place-mondiale-du-classement-de-shanghai-2020-1.html ; https://www.francealumni.fr/fr/news/classement-de-shanghai-2020-la-france-se-hisse-au-3e-rang-mondial-6376 (« 17 établissements français dans le Top 500 ») | Conforme |
| top500 2020 (autre source) | 17 | 18 (« Dix-huit dans le top 500 et 30 dans le top 1000 ») | https://www.cnrs.fr/fr/actualite/classement-de-shanghai-2020-la-recherche-francaise-progresse | Écart expliqué (le CNRS est seul contre France Alumni et Campus France à 17 ; l'extrait de Campus France ne liste que 13 établissements dans le texte, aucune source ne détaille les 17) |
| top100 et top500 2019 | 3 ; 21 | 3 (« 2 dans le top 50 ») ; 21 (« 2 de plus que l'an passé », soit 19 en 2018) | https://www.enseignementsup-recherche.gouv.fr/cid144243/www.enseignementsup-recherche.gouv.fr/cid144243/publication-du-classement-de-shanghai-2019-reaction-de-frederique-vidal.html ; https://www.campusfrance.org/en/node/303077 | Conforme (et top500 2018 = 19 conforme) |
| top100 et top500 2008 | 3 ; 23 | 3 (Paris VI, Paris-Sud, ENS) ; 23 « contre 22 en 2007 » | https://www.letudiant.fr/etudes/international/classement-de-shanghai-la-france-a-la-traine-16563.html (via recherche) ; AEF (via recherche) | Conforme |
| top500 2007 | 23 | 22 (« 23 universités classées contre 22 en 2007 » ; JDD 2007 : 22) | https://www.lejdd.fr/Societe/Classement-de-Shanghai-Harvard-toujours-en-tete-la-premiere-universite-francaise-a-la-36e-place-746589-3165497 (via recherche) ; L'Etudiant 2008 | Écart (presse : 22, fichier : 23 ; le fichier note des ex æquo en 2007 qui pourraient l'expliquer, non démontré) |
| top100 et top500 2006 | 4 ; 21 | 4 ; 21 (réponse ministérielle : « sur les 500 … seuls 21 établissements français ») | https://questions.assemblee-nationale.fr/dyn/12/questions/QANR5L12QE108633.pdf (via recherche) | Conforme |
| top100 et top500 2015 | 4 ; 22 | 4 et 22 (question parlementaire, première française Paris VI 36e, édition récente non datée avec certitude) | https://www.assemblee-nationale.fr/dyn/13/questions/QANR5L13QE88791.pdf (via recherche) | Conforme sous réserve (édition non datée explicitement) |
| top100 2016 | 3 | 3 (meilleure université française 39e) | https://www.cidj.com/ (via recherche, article L'Etudiant 2026 sur le top 500) ; franceinfo « Seules trois universités françaises dans le top 100 » | Conforme (top500 2016 : « plus qu'en 2026 », pas de chiffre) |
| top100 2005 | 4 | 4 (« 3e édition : quatre universités françaises dans les 100 premières ») | https://questions.assemblee-nationale.fr/dyn/12/questions/QANR5L12QE103440.pdf (via recherche) | Conforme |
| top100 2003 | 2 | 2 (Paris VI 65e, Paris XI 72e ; ENS en 102-151) | https://amue.fr/presentation/articles/article/luniversite-de-shangai-etablit-un-classement-des-500-meilleures-universites-2003 | Conforme |
| top500 2003, 2004 ; top100 2004 | 22 ; 22 ; 4 | Aucun chiffre | Recherches : Amue, franceinfo, Assemblée nationale, Cairn, presse 2003-2004 | Non trouvé |
| Note 2 : Paris-Saclay 13e, quatre dans le top 100, 17 dans le top 500 | énoncé | énoncé (voir lignes 2026) | Campus France ; L'Etudiant | Conforme |
| Note 3 : fusions, 21 (2019) à 17 (2020) | 21 ; 17 | 21 ; 17 ; Sorbonne Université (39e en 2020, 44e en 2019) ; Paris-Saclay 14e et Université de Paris 65e en 2020 | ministère 2019 ; L'Etudiant 2020 ; France Alumni 2020 | Conforme (la fusion de 2018 non recoupée) |
| Note 1 : six indicateurs et pondérations (Alumni 10, Award 20, HiCi 20, N&S 20, PUB 20, PCP 10) | 30 % Nobel/Fields | pondérations confirmées ; page méthode du producteur, tableau Alumni 10 % + guides tiers (QS) | https://www.shanghairanking.com/methodology/arwu/2026 ; https://www.topuniversities.com/university-rankings-articles/world-university-rankings/world-university-ranking-methodologies-compared | Conforme (page du producteur lue, pas un recoupement indépendant ; guide tiers pour les pourcentages complets) |
| Licence | droits réservés, citation seule | pied de page de la page du producteur « copyright », aucune licence de réutilisation trouvée | https://www.shanghairanking.com/about-arwu | Conforme (page des conditions d'usage toujours introuvable) |

Verdicts : un « Écart » non expliqué bloque l'entrée de l'indicateur dans une édition. « Non trouvé » dit où l'on a cherché.

**Conclusion.** Chiffre clé, 2026, 2025, 2020, 2019, 2008, 2006, 2005 et 2003 conformes aux communiqués et à la presse ; deux écarts à trancher par l'orchestrateur (top500 2007 : 22 dans la presse, 23 dans le fichier ; top500 2020 : 18 chez le CNRS seul, 17 ailleurs) et trois points non trouvés (2003, 2004).

**Pages consultées** (toutes le 20/12/2026) : https://www.campusfrance.org/fr/classement-de-shanghai-2026-la-france-dans-le-top-10-mondial ; https://www.letudiant.fr/ (Educpros 2020 et 2026, article 2026) ; https://www.cnrs.fr/fr/actualite/classement-de-shanghai-2020-la-recherche-francaise-progresse ; https://www.francealumni.fr/ (2020) ; https://www.vousnousils.fr/ (2025) ; ministère 2019 (cid144243) ; https://www.shanghairanking.com/methodology/arwu/2026 et about-arwu ; recherches web (News Tank 2025, JDD, AEF, Assemblée nationale, Amue).

### Arbitrage de l'écart de 2007 (20/12/2026)

Recompté dans https://www.shanghairanking.com/api/pub/v1/arwu/rank?version=2007 : 23 établissements français, dont 5 dans la dernière tranche publiée, « 403-510 » (la liste de 2007 compte 510 établissements). La presse de 2007 en compte 22. **Écart expliqué** : la règle du fichier compte toute tranche qui commence à 500 ou avant ; elle est dite dans la fiche.

### Arbitrage de l'écart de 2020 (20/12/2026)

Recompté dans https://www.shanghairanking.com/api/pub/v1/arwu/rank?version=2020 : 17 établissements français parmi les 500 premiers, le dernier dans la tranche « 401-500 ». France Alumni et Campus France écrivent 17 ; le CNRS, seul, 18. **Écart expliqué** : le fichier garde le compte de la liste publiée.

## Mises à jour

- **28/12/2026** : les 24 éditions relues par l'API de ShanghaiRanking et recomptées : identiques ; aucune édition plus récente. Date de récupération au 28/12/2026.

## Relecture

- [ ] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script.
- [ ] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [ ] La licence de chaque source vérifiée, et la mention qu'elle demande.
- [ ] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
