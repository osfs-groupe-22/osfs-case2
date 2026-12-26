
# Notes du membre A
## TEXTE POUR LE README
Nous avons mesuré le pourcentage de surface marquée par le DAB (EpCAM) avec le même seuil (0-180) sur les 9 images. À 120 et 150, une partie du marquage pâle de TRT_01 n’était pas comptée. À 180, il était mieux couvert et le fond restait en grande partie clair.

| Image | 01 | 02 | 03 |
|—|—|—|—|
| NEG | 0.0280 | 0.0000 | 0.0000 |
| POS | 61.6968 | 61.9189 | 60.2988 |
| TRT | 35.7936 | 41.1780 | 44.3064 |

Les contrôles NEG, sans anticorps, vérifient que le fond n’est pas compté : ils sont proches de 0. La surface marquée est plus faible sur les images TRT que sur les POS. Un pourcentage de surface n’est pas une quantité de protéine. Les mêmes réglages sont nécessaires pour que les différences viennent des images et non de la méthode. Les images TRT sont des dérivés numériques d’images positives : ce ne sont pas trois expériences indépendantes.

Captures : [NEG](results/ihc/IHC_NEG_01_seuil.png), [POS](results/ihc/IHC_POS_01_seuil.png), [TRT](results/ihc/IHC_TRT_01_seuil.png). [Tableau](results/ihc/ihc_results.csv)
## BROUILLON
### Essais (%Area)
| Seuil | NEG_01 | POS_01 | TRT_01 |
|—|—|—|—|
| 0-120 | 0 | 50.15 | 18.74 |
| 0-150 | 0.0035 | 55.55 | 26.62 |
| 0-180 | 0.0280 | 61.70 | 35.79 |
### Parametres
ImageJ 1.54p, Colour Deconvolution 1.7, H DAB, seuil 0-180
### Aide utilisee
IA (Claude) : etapes Fiji et Git, avis sur le seuil, brouillon du texte.
