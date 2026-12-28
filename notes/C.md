# Notes du membre C


### 6. Qualité des données et nettoyage

| Problème | Lignes concernées | Décision | Justification |
|---|---|---|---|
| Doublons | Northbridge IHC_NEG_01, Westhaven IHC_NEG_02 | Copie retirée | Éviter le double comptage d'un même champ lors du calcul des moyennes et réplicats |
| Valeur manquante | Northbridge IHC_NEG_02 | Ligne retirée | Absence de mesure exploitable dans l'export nettoyé ; aucune imputation effectuée |
| Valeur impossible (140 %) | Westhaven IHC_TRT_03 | Ligne retirée | Pourcentage de surface hors bornes physiques (0–100 %), faussant la moyenne traitée (54.53 % → 11.80 % ; rapport : 15.82 %) |

Avant d'effectuer la comparaison, nous avons trouvé et supprimé des doublons, une valeur manquante et une valeur impossible, sans remplacer aucune valeur. L'effectif des données des laboratoires est passé de 34 à 30 lignes. Ce nettoyage change surtout la moyenne traitée de Westhaven, qui passe de 54.53 % à 11.80 % après exclusion de IHC_TRT_03 (leur rapport annonçait 15.82 %). Ainsi, leur moyenne traitée (n = 2) est en baisse par rapport à leur témoin positif non traité (15.48 %), soit −23.76 %, ce qui contredit leur conclusion selon laquelle l'IHC ne confirme pas la diminution.

**Preuves :** [données brutes](measurements_raw.csv), [données nettoyées](results/measurements_clean.csv)

### 7. Comparaison des résultats

| Équipe | Négatif, moyenne (n) | Positif, moyenne (n) | Traité, moyenne (n) | Variation relative positif vers traité (%) |
|---|---:|---:|---:|---:|
| Northbridge | 0.00 (2) | 55.51 (3) | 30.68 (3) | −44.72 |
| Westhaven | 35.61 (3) | 15.48 (3) | 11.80 (2) | −23.76 |
| Independent (nous) | 0.01 (3) | 61.30 (3) | 40.43 (3) | −34.06 |

![Comparaison IHC par équipe et par condition](results/figures/ihc_comparison.png)

**IHC.** Northbridge, Westhaven et notre équipe obtiennent respectivement une variation de −44.72 %, −23.76 % et −34.06 %. L'écart vient principalement de Westhaven ; cela s'explique certainement par le fait qu'ils font la déconvolution H-DAB mais ne quantifient que la composante hématoxyline, comme le révèle leur pourcentage de témoin négatif très élevé à 35.61 %. Limite : peu de réplicats (n = 2 ou 3 selon les conditions) et valeurs manquantes ou écartées (IHC_NEG_02 manquante chez Northbridge; IHC_TRT_03 exclue chez Westhaven, valeur impossible de 140 %).

| Condition | Northbridge | Westhaven | Independent (nous) |
|---|---:|---:|---:|
| Négatif | 25.99 | 1.58 | 1.58 |
| Positif non traité | 25.99 | 64.05 | 64.05 |
| Traité | 25.99 | 28.81 | 28.81 |

**Immunofluorescence.** Westhaven et nous obtenons respectivement 64.05 avant le traitement et 28.81 après, tandis que Northbridge obtient 25.99 avant et après. Northbridge mesure l'intensité moyenne du canal bleu (et non du canal rouge) comme signal EpCAM. Or, ce canal montre les noyaux cellulaires, dont le signal est identique dans les trois images, ce qui explique que rien ne semble changer. La valeur à considérer est 64.05 avant et 28.81 après (−55.0 %), car elle porte sur le canal rouge et concorde entre deux équipes. Limite : il n'y a qu'une seule image par condition (n = 1), donc aucune évaluation de la variabilité statistique n'est possible.

| Équipe | Avant (%) | Après (%) |
|---|---:|---:|
| Northbridge | 91.23 | 50.91 |
| Westhaven | 92.48 | 64.29 |
| Independent (nous) | 93.15 | 47.37 |

![Viabilité apparente avant et après traitement](results/figures/viability_comparison.png)

**Viabilité apparente.** Elle est de 91.23 % avant et 50.91 % après chez Northbridge, de 92.48 % avant et 64.29 % après chez Westhaven et de 93.15 % avant et 47.37 % après pour nous. L'écart de Westhaven provient certainement de l'absence de filtre sur la taille minimale (0 px², contre 200 px² chez Northbridge), entraînant un comptage plus important. Limite : une seule image par temps.

**Fichiers :** [toutes les mesures](results/comparison_all.csv), [synthèse IHC](results/ihc_summary.csv), [synthèse viabilité](results/viability_summary.csv)

## BROUILLON

### Aide utilisee (IA, tutoriel, personne)

Claude (IA) : Quelques code Python, structure et relecture du texte, certaines phrases reformulées. 
