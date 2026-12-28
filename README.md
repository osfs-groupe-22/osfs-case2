# Audit d'imagerie ASTER : CASE 2

## 1. Objectif et contributions

**Dossier attribué :** CASE 2, groupe 22.

Deux laboratoires, Northbridge et Westhaven, ont analysé les mêmes images simulées de cancer colorectal et arrivent à des conclusions différentes. Notre objectif est de refaire les mesures du marqueur EpCAM et de la viabilité sur les 14 images, puis de déterminer quelles affirmations sont soutenues par les données.

| Pseudonyme | Contribution |
|---|---|
| Membre-A | Mesures IHC, choix du seuil |
| Membre-B | Comptage vivant/mort, évaluation FAIR |
| Membre-C | Contrôle qualité, analyse Python, comparaison des résultats |
| Membre-D | Dépôt Git, immunofluorescence, test méthodologique, assemblage du rapport |

## 2. Immunohistochimie (IHC)

**Méthode et paramètres.** Nous avons mesuré le pourcentage de surface marquée par le DAB (EpCAM) avec le même seuil sur les 9 images.

| Paramètre | Valeur |
|---|---|
| Logiciel | Fiji, ImageJ 1.54p |
| Déconvolution | Colour Deconvolution 1.7, vecteurs H DAB, composante DAB (Colour_2) |
| Seuil, identique pour les 9 images | 0-180 |
| Zone mesurée | Image entière (1 482 752 pixels) |

**Choix du seuil.** À 120 et 150, une partie du marquage pâle de TRT_01 n'était pas comptée. À 180, il était mieux couvert et le fond restait en grande partie clair.

| Seuil essayé | NEG_01 (%) | POS_01 (%) | TRT_01 (%) |
|---|---:|---:|---:|
| 0-120 | 0 | 50.15 | 18.74 |
| 0-150 | 0.0035 | 55.55 | 26.62 |
| **0-180 (retenu)** | 0.0280 | 61.70 | 35.79 |

**Résultats.**

| Condition | Image 01 (%) | Image 02 (%) | Image 03 (%) |
|---|---:|---:|---:|
| Négatif | 0.0280 | 0.0000 | 0.0000 |
| Positif non traité | 61.6968 | 61.9189 | 60.2988 |
| Traité | 35.7936 | 41.1780 | 44.3064 |

**Rôle des contrôles et comparaison.** Les contrôles négatifs, sans anticorps primaire, vérifient que le fond n'est pas compté : ils sont proches de 0. La surface marquée est plus faible sur les images traitées que sur les positives. Un pourcentage de surface n'est pas une quantité de protéine. Les mêmes réglages sont nécessaires pour que les différences viennent des images et non de la méthode.

**Preuves :** [mesures Fiji](results/ihc/ihc_results.csv), captures du seuil [négatif](results/ihc/IHC_NEG_01_seuil.png), [positif](results/ihc/IHC_POS_01_seuil.png), [traité](results/ihc/IHC_TRT_01_seuil.png)

## 3. Immunofluorescence et test méthodologique

### 3.1 Immunofluorescence

**Méthode.** Fiji (ImageJ 1.54p), Split Channels, moyenne sur l'image entière, sans seuil.

| Condition | Moyenne du rouge (0-255) | Moyenne du bleu (0-255) |
|---|---:|---:|
| Négatif | 1.5784 | 25.9858 |
| Positif non traité | 64.0450 | 25.9858 |
| Traité | 28.8132 | 25.9858 |

**Pertinence des mesures des laboratoires.** EpCAM est en rouge et les noyaux en bleu. Westhaven a mesuré le rouge : nous retrouvons ses valeurs. Northbridge a mesuré le bleu (les noyaux) au lieu du rouge. On le voit car sa valeur est 25.9858 dans les trois conditions, même le négatif. Donc il ne peut pas conclure sur EpCAM. Le rouge baisse de 55.01 % entre positif et traité.

**Preuves :** [mesures Fiji](results/if/if_results.csv), [canal rouge](results/if/IF_POS_01_rouge.png)

### 3.2 Test d'un choix méthodologique : DAB ou hématoxyline

**Principe du test.** Nous testons le choix de Westhaven. L'image et le seuil (0-150) restent identiques, seul le colorant change.

| Image | DAB, seuil 0-150 (%) | Hématoxyline, seuil 0-150 (%) |
|---|---:|---:|
| IHC_POS_01 | 55.5510 | 13.4600 |
| IHC_NEG_01 | 0.0035 | 23.4716 |

**Ce que le test montre.** Sur l'image négative, le DAB donne 0.0035 % et l'hématoxyline donne 23.47 %. Pourtant, cette image n'a pas reçu d'anticorps primaire. Cela démontre que Westhaven a mesuré les noyaux et non EpCAM. Nos valeurs diffèrent un peu de celles des laboratoires, peut-être à cause d'une version différente de l'outil, qu'ils n'indiquent pas.

**Amélioration proposée.** Fiji devrait signaler si on choisit une couleur qui ne correspond pas au marqueur étudié.

**Preuves :** [mesures Fiji](results/methode/dab_vs_hematoxyline.csv), captures [DAB](results/methode/IHC_POS_01_dab.png) et [hématoxyline](results/methode/IHC_POS_01_hematoxyline.png)

## 4. Comptage vivant/mort

**Méthode.** Avec Fiji (ImageJ 1.54p), les canaux ont été séparés : le vert correspond aux cellules vivantes et le rouge aux cellules mortes. Un seuil a été appliqué, suivi de Fill Holes et Watershed, puis les objets ont été comptés avec Analyze Particles, avec les mêmes réglages pour toutes les images.

| Paramètre | Valeur |
|---|---|
| Seuil vert / seuil rouge | 80-255 / 80-255 |
| Taille minimale | 500 pixels², sans maximum |
| Circularité | 0.00-1.00 |
| Fill Holes et Watershed | Oui |
| Objets du bord exclus | Non |

| Champ | Vivantes (Fiji) | Mortes (Fiji) | Vivantes (à l'œil) | Mortes (à l'œil) |
|---|---:|---:|---:|---:|
| Avant | 68 | 5 | 67 | 5 |
| Après | 27 | 30 | 29 | 30 |

**Fiabilité de la méthode.** La taille minimale a été choisie après un essai sans limite sur l'image avant, qui donnait 148 objets verts au lieu de 68. Un comptage manuel avec l'outil Multi-point a servi de contrôle. Les écarts sont de 1 cellule verte avant et de 2 après ; ils sont liés aux cellules collées entre elles. Nous avons retenu les résultats automatiques pour les calculs.

**Preuves :** [résumé des comptages](results/viabilite/comptage_automatique_fiji/Summary_viabilite.csv), [réglages](results/viabilite/comptage_automatique_fiji/VIAB_reglages.png), tableaux avant [vert](results/viabilite/comptage_automatique_fiji/BEFORE/VIAB_BEFORE_green.csv) et [rouge](results/viabilite/comptage_automatique_fiji/BEFORE/VIAB_BEFORE_red.csv), après [vert](results/viabilite/comptage_automatique_fiji/AFTER/VIAB_AFTER_green.csv) et [rouge](results/viabilite/comptage_automatique_fiji/AFTER/VIAB_AFTER_red.csv), [contours](results/viabilite/comptage_automatique_fiji/BEFORE/VIAB_BEFORE_contours.png), [essai sans taille minimale](results/viabilite/areas_test.csv), [comptages manuels](results/viabilite/comptage_manuel_fiji/)

## 5. Évaluation FAIR du dossier reçu

| Principe | Évaluation et exemple | Amélioration proposée |
|---|---|---|
| Facile à trouver | Les noms sont faciles à identifier, comme `measurements_raw.csv`. Il manque des métadonnées détaillées et un DOI. | Ajouter une description des fichiers, des mots-clés et un DOI. |
| Accessible | Images, rapports et mesures CSV sont fournis. Aucun dépôt de conservation à long terme ni condition d'accès ne sont précisés. | Déposer les données dans un dépôt scientifique reconnu et préciser les conditions d'accès. |
| Interopérable | Le CSV a des colonnes organisées (`lab`, `image`, `condition`, `metric`, `value`). Les unités et les définitions des mesures ne sont pas assez détaillées. | Ajouter un dictionnaire de données : variable, unité, valeurs possibles. |
| Réutilisable | Les rapports décrivent certaines méthodes, mais les paramètres diffèrent entre les deux laboratoires, ce qui peut influencer les résultats et leur reproductibilité. | Documenter les paramètres, les versions des logiciels et les procédures, et ajouter une licence. |

Les données répondent à certains principes FAIR, mais elles pourraient être mieux documentées. Partager le colorant, le canal, le seuil et la taille minimale, avec un protocole commun, est important en Open Science : d'autres chercheurs peuvent alors vérifier les résultats et reproduire les analyses.

**Conséquence.** Comme les deux laboratoires ne donnent pas la version de leur logiciel, un autre chercheur aura du mal à reproduire les mêmes résultats.

## 6. Qualité des données et nettoyage

Avant la comparaison, nous avons trouvé et supprimé des doublons, une valeur manquante et une valeur impossible, sans remplacer aucune valeur.

| Problème | Lignes concernées | Décision | Lignes restantes |
|---|---|---|---:|
| Export de départ | | | 34 |
| Doublons | Northbridge IHC_NEG_01 ; Westhaven IHC_NEG_02 | Garder une seule ligne de chaque | 32 |
| Valeur manquante | Northbridge IHC_NEG_02 | Écarter, sans inventer de valeur | 31 |
| Valeur impossible | Westhaven IHC_TRT_03 = 140 % | Écarter : un pourcentage de surface ne dépasse pas 100 | 30 |

**Conséquences.** Ce nettoyage change surtout la moyenne traitée de Westhaven, qui passe de 54.53 % à 11.80 % après exclusion de IHC_TRT_03 (leur rapport annonçait 15.82 %). Leur moyenne traitée (n = 2) est donc en baisse par rapport à leur positif non traité (15.48 %), soit −23.76 %, alors que leur rapport annonçait une hausse de 2.25 %. Cette baisse n'est pas fiable : elle vient de l'image retirée et le colorant mesuré n'est pas le bon, donc la comparaison n'a plus de sens.

**Preuves :** [données brutes](measurements_raw.csv), [données nettoyées](results/measurements_clean.csv)

## 7. Comparaison des résultats

**IHC**

| Équipe | Négatif, moyenne (n) | Positif, moyenne (n) | Traité, moyenne (n) | Variation relative positif vers traité (%) |
|---|---:|---:|---:|---:|
| Northbridge | 0.00 (2) | 55.51 (3) | 30.68 (3) | −44.72 |
| Westhaven | 35.61 (3) | 15.48 (3) | 11.80 (2) | −23.76 |
| Independent (nous) | 0.01 (3) | 61.30 (3) | 40.43 (3) | −34.06 |

*Variation relative = 100 × (traité − positif) ÷ positif.*

![Comparaison IHC par équipe et par condition](results/figures/ihc_comparison.png)

L'écart vient principalement de Westhaven : ils font la déconvolution H-DAB mais ne quantifient que la composante hématoxyline, comme le révèle leur témoin négatif très élevé (35.61 %). Avec Northbridge, le seuil diffère (0-150 contre 0-180 pour nous) : à 0-150, notre essai donne 55.55 % pour POS_01 et 26.62 % pour TRT_01, contre 55.69 % et 26.83 % chez eux.

**Immunofluorescence**

| Condition | Northbridge | Westhaven | Independent (nous) |
|---|---:|---:|---:|
| Négatif | 25.99 | 1.58 | 1.58 |
| Positif non traité | 25.99 | 64.05 | 64.05 |
| Traité | 25.99 | 28.81 | 28.81 |

Northbridge mesure le canal bleu, dont le signal est identique dans les trois images, ce qui explique que rien ne semble changer. La valeur à considérer est 64.05 pour le positif et 28.81 pour le traité, car elle porte sur le canal rouge et concorde entre deux équipes.

**Viabilité apparente**

| Équipe | Avant (%) | Après (%) |
|---|---:|---:|
| Northbridge | 91.23 | 50.91 |
| Westhaven | 92.48 | 64.29 |
| Independent (nous) | 93.15 | 47.37 |

*Viabilité apparente = 100 × vivantes ÷ (vivantes + mortes).*

![Viabilité apparente avant et après traitement](results/figures/viability_comparison.png)

La viabilité apparente diminue après traitement. L'écart de Westhaven provient de l'absence de filtre sur la taille minimale (0 pixel², contre 200 chez Northbridge et 500 pour nous), qui entraîne un comptage plus important.

**Fichiers :** [toutes les mesures](results/comparison_all.csv), [synthèse IHC](results/ihc_summary.csv), [synthèse viabilité](results/viability_summary.csv)

## 8. Verdict scientifique

| Affirmation | Décision | Preuve principale |
|---|---|---|
| Northbridge : le marquage IHC baisse après traitement | Soutenue | Nos mesures DAB : 61.30 % vers 40.43 % (−34.06 %) |
| Northbridge : la fluorescence ne montre pas de changement | Non soutenue | Canal bleu mesuré ; canal rouge : 64.05 vers 28.81 (−55.01 %) |
| Westhaven : l'IHC ne confirme pas la baisse | Non soutenue | Hématoxyline mesurée ; témoin négatif à 35.61 % |
| Westhaven : sans taille minimale, le comptage est exhaustif | Non soutenue | Avant : 148 objets verts sans limite, 68 avec 500 pixels², 67 à l'œil |

Pour l'IHC, Northbridge est le plus fiable, car il a mesuré EpCAM (le DAB). Pour la fluorescence, c'est Westhaven, car il a mesuré le canal rouge. Westhaven ne peut pas conclure sur l'IHC à cause de son erreur : il a mesuré l'hématoxyline.

Sur ces images, le marquage EpCAM et la viabilité apparente baissent après traitement. Mais les images sont simulées : on ne peut pas affirmer que le traitement marche chez de vrais patients.

## 9. Limites

Les images traitées sont des dérivés numériques d'images positives : ce ne sont pas des expériences indépendantes, et nos résultats ne s'appliquent pas à de vrais patients. Nous avons peu d'images : 2 ou 3 par condition en IHC, une seule en fluorescence et par temps en viabilité, où la variabilité ne peut donc pas être évaluée. Les images ne sont pas calibrées.

## 10. Reproduire ce travail

Logiciels : Fiji (ImageJ 1.54p), Python 3 avec pandas et matplotlib (Google Colab ou Jupyter).

1. Mesurer les images du dossier `images/` avec les paramètres des parties 2 à 4.
2. Reporter les valeurs dans [fiji_results.csv](fiji_results.csv).
3. Exécuter [analysis_starter.ipynb](analysis_starter.ipynb) dans l'ordre. Il lit aussi [measurements_raw.csv](measurements_raw.csv).
4. Comparer les fichiers obtenus à ceux du dossier `results/`.

Rapports examinés : [Northbridge](NORTHBRIDGE_REPORT.md) et [Westhaven](WESTHAVEN_MEMO.md).

## 11. Assistance technique et IA

Nous avons utilisé Claude (Anthropic) pour : les étapes Fiji et Git, un avis sur le seuil IHC et la taille minimale, le code Python et la réexécution du notebook, l'aide à la rédaction des textes du groupe, la vérification des calculs et l'assemblage de ce README. Les mesures Fiji et les comptages ont été réalisés par le groupe.
