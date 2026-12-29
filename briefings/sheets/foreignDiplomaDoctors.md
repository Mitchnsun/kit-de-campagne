# `foreignDiplomaDoctors` · Les médecins diplômés à l'étranger (saisie à la main)

**Vérifiée le 05/12/2026** : chaque valeur lue dans le PDF de l'Ordre, et recoupée avec le communiqué du même producteur (section « Double vérification ») ; aucune autre publication n'a été lue.

| Champ | Valeur |
| --- | --- |
| Indicateur | `foreignDiplomaDoctors`, dossier « Santé » (`health`), aussi dans « Immigration » (`immigration`), page de type comparaison ; chiffres des cartes du PO des 04 et 05/12/2026 (`research/chiffres-cartes-2026-12/` dans le dépôt de l'app), carte `foreignDoctors` |
| Données | `briefings/manual/foreignDiplomaDoctors.json`, saisi à la main le 2026-12-05 |
| Sources | Conseil national de l'Ordre des médecins, « Atlas de la démographie médicale en France, situation au 1er janvier 2026, tome 1 » (communiqué du 31/03/2026 ; PDF créé le 27/03/2026), https://www.conseil-national.medecin.fr/sites/default/files/CNOM-ATLAS-DEMOGRAPHIE-2026-TOME-1.pdf, licence `citation-only` |
| Série `foreignShare` | percent, médecins en activité régulière diplômés à l'étranger : 2010 7,2 ; 2025 14,6 ; 2026 15,2 |
| Séries `euShare`, `nonEuShare` | percent, diplôme d'un autre pays de l'UE / hors UE : 2010 3,1 et 4,1 ; 2025 6,0 et 8,6 ; 2026 6,0 et 9,2 |
| Ventilation `bySpecialty` | percent, 2026 : spécialistes chirurgicaux 23,9 ; spécialistes médicaux 19,6 ; médecine générale 7,5 ; ensemble 15,2 |
| Chiffre clé | 15,2 %, 2026 (au 1er janvier), tendance up |
| Règles | Champ : les médecins **en activité régulière** inscrits à l'Ordre (205 214 au 1er janvier 2026), jamais l'ensemble des actifs (14,2 %, 34 950 médecins, figure 10, p. 74 : un autre champ, dans les notes). Seules les valeurs lues dans le PDF |
| Première édition | à remplir |

## Où chaque valeur est lue

- 7,2 % (2010) et 15,2 % (2026), 9,2 % hors UE : texte p. 134 du PDF (pages comptées dans le fichier), « alors qu'en 2010 les médecins à diplômes étrangers comptaient pour 7,2% des médecins en activité régulière, ils représentent désormais 15,2% en 2026 (Figure 20). Au 1er janvier 2026, les médecins diplômés à l'étranger ont principalement obtenu leur diplôme en dehors de l'UE (9,2%). »
- Les parts UE / hors UE de 2010, 2025 et 2026 : étiquettes de la figure 20 (p. 135, une image, lue rendue à 250 dpi) : 2010 « UE 3,1% », « Hors UE 4,1% », « France 92,9% » ; 2025 « UE 6,0% », « Hors UE 8,6% », « France 85,4% » ; 2026 « UE 6,0% », « Hors UE 9,2% », « France 84,7% ».
- **14,6 % en 2025 est un calcul** : la figure ne l'écrit pas ; c'est 6,0 + 8,6, soit aussi 100 − 85,4. Les deux calculs concordent.
- 23,9 %, 19,6 %, 7,5 % : texte p. 136, « au 1er janvier 2026, les médecins à diplômes étrangers représentent 23,9% des spécialistes chirurgicaux en activité régulière et 19,6% des spécialistes médicaux en activité régulière. Chez les généralistes en activité régulière, la proportion des médecins à diplômes étrangers est de 7,5% ».
- Effectifs (notes) : p. 130, « Au 1er janvier 2026 ce sont 31 303 médecins en activité régulière qui ont obtenu leur diplôme à l'étranger [...] en 2010 [...] 14 274 » ; p. 80, « 205 214 médecins en activité régulière » (tableau 10 : 200 045 en 2010).

## Licence

Les conditions générales d'utilisation du site de l'Ordre (https://www.conseil-national.medecin.fr/conditions-generales-dutilisation, article 7, lues le 05/12/2026) n'autorisent la reproduction que pour un « usage personnel, à visée informationnelle, et en tout hypothèse non commercial », et précisent : « les contenus du Site web peuvent être cités sous réserve de mentionner la source ». Aucune licence ouverte. Le fichier ne reprend que des chiffres cités avec leur source, comme les autres producteurs non ouverts du registre (`citation-only`). **À signaler au PO** : la reproduction hors usage non commercial demande l'autorisation expresse de l'Ordre ; la citation de chiffres sourcés est permise.

## « À savoir »

1. L'activité régulière est celle que les médecins déclarent pleine, hors remplacements et contrats courts (p. 8 : « hors activité intermittente ») ; parmi tous les actifs, 14,2 % (p. 74, figure 10). Source : le PDF.
2. 31 303 des 205 214 médecins en activité régulière, contre 14 274 en 2010. Source : le PDF, p. 80 et 130.
3. Les praticiens à diplôme étranger sans autorisation de plein exercice ne sont pas inscrits (p. 7 : « Sont à noter cependant et principalement comme exceptions [...] les médecins praticiens à diplôme étranger n'ayant pas encore obtenu une autorisation de plein exercice »). Source : le PDF.
4. Premiers pays du diplôme : Roumanie, Italie, Belgique dans l'UE ; Algérie, Tunisie, Syrie hors UE (p. 136 et 137, figures 22 et 23). Source : le PDF.

## Double vérification

Faite le 05/12/2026 par un agent Claude (Opus), PDF ouvert (curl, pdftotext, figure 20 rendue en image).

| Élément | Valeur du fichier | Valeur trouvée | Source (URL) | Verdict |
| --- | --- | --- | --- | --- |
| Chiffre clé 2026 | 15,2 % | 31 303 / 205 214 = 15,25 % | même PDF, p. 80 et 130 | Conforme (calcul sur les effectifs) |
| 2010 | 7,2 % | 14 274 / 200 045 = 7,14 % ; figure 20 : 3,1 + 4,1 = 7,2 | même PDF | Écart expliqué : l'Atlas écrit 7,2 % (somme des parts arrondies de la figure) ; le fichier garde la valeur écrite |
| Champ | activité régulière | Le communiqué de l'Ordre du 31/03/2026 donne 14,2 % « des médecins inscrits au Tableau » en activité, tous modes confondus | https://www.conseil-national.medecin.fr/publications/communiques-presse/progression-nombre-medecins-rendez | Conforme : autre champ, dit dans les notes |
| Hors UE 2026 | 9,2 % | texte p. 134 et figure 20 | même PDF | Conforme |

Aucune publication d'un autre producteur (DREES, Insee) n'a été lue : la double vérification ne repose que sur l'Ordre (PDF et communiqué).

**Conclusion.** Aucun écart non expliqué ; 2025 (14,6 %) est un calcul sur la figure, dit ici.

**Pages consultées** le 05/12/2026 : le PDF ci-dessus ; https://www.conseil-national.medecin.fr/lordre-medecins/conseil-national-lordre/demographie-medicale ; le communiqué ci-dessus ; les CGU ci-dessus.

## Mises à jour

- **28/12/2026** : Atlas 2026, tome 1, relu (PDF de l’Ordre, figure 20 rendue en image) : séries, ventilation, effectifs et pays identiques. Aucune édition plus récente sur la page de démographie médicale.

## Relecture

- [x] Les chiffres clés et quelques points de chaque série recoupés ailleurs que dans la source du script (dans les effectifs du même PDF et le communiqué du producteur ; pas chez un autre producteur).
- [x] Chaque « À savoir » soutenu par une source, en français et en anglais.
- [x] La licence de chaque source vérifiée, et la mention qu'elle demande (citer la source).
- [x] Aucune donnée interne du jeu, aucun sondage d'intention de vote pour 2027.
