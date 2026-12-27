# PARTIE 1 — ANALYSE DE LA VIABILITÉ

## 1. Méthode de comptage

Nous avons utilisé le logiciel Fiji (ImageJ, version 1.54p) pour analyser les images VIAB_BEFORE.tif et VIAB_AFTER.tif.

**Étapes :**

- Les canaux ont été séparés : le vert correspond aux cellules vivantes et le rouge aux cellules mortes.
- Un seuil de 80 à 255 a été appliqué, suivi des opérations Fill Holes et Watershed.
- Les objets ont été comptés avec Analyze Particles (taille minimale 500 pixels², circularité 0.00-1.00), avec les mêmes réglages pour toutes les images.
- La taille minimale a été choisie après un essai sans limite sur l’image BEFORE (Green), qui donnait 148 cellules green d'après "areas_test.csv" au lieu de 68.
- Un comptage manuel avec l’outil Multi-point a servi de contrôle.
- En l’absence de calibration, les surfaces sont exprimées en pixels².

## 2. Résultats du comptage automatique

| Condition | Cellules vivantes (Green) | Cellules mortes (Red) |
|:---|---:|---:|
| BEFORE | 68 | 5 |
| AFTER | 27 | 30 |

## 3. Vérification manuelle

Un comptage manuel a été effectué avec l'outil Multi-point.

| Condition | Cellules vivantes (Green) | Cellules mortes (Red) |
|:---|---:|---:|
| BEFORE | 67 | 5 |
| AFTER | 29 | 30 |

- Les écarts entre les deux méthodes sont de 1 cellule pour BEFORE Green et de 2 cellules pour AFTER Green. Les différences observées sont liées aux cellules collées entre elles.

- Nous avons retenu les résultats automatiques pour les calculs.

## 4. Viabilité apparente

Viabilité (%) = [Green / (Green + Red)] × 100

- BEFORE : 93,15 %
- AFTER : 47,37 %

Une diminution de la viabilité apparente est observée après traitement.

## 5. Limites

Les images étant non calibrées, les surfaces sont exprimées en pixels² et non en µm². De légères différences entre les méthodes automatique et manuelle peuvent résulter de la segmentation.

## 6. Note

Les fichiers CSV et les captures des analyses sont disponibles dans `results/viabilite/`.

---

# PARTIE 2 – ÉVALUATION DES DONNÉES SELON LES PRINCIPES FAIR

Les principes FAIR permettent d'évaluer si les données scientifiques sont faciles à trouver, accessibles, interopérables et réutilisables.

| Principe | Évaluation et exemple | Amélioration proposée |
|:---|:---|:---|
| Findable (Facile à trouver) | Les fichiers sont bien organisés et possèdent des noms faciles à identifier, comme measurements_raw.csv. Cependant, il manque certaines métadonnées détaillées et un DOI. | Ajouter une description des fichiers, des mots-clés et un identifiant permanent (DOI). |
| Accessible (Accessible) | Les images, les rapports des laboratoires et les mesures CSV sont fournis sous forme de fichiers. Cependant, aucun dépôt garantissant leur conservation à long terme ni aucune condition d'accès ne sont précisés. | Déposer les données dans un dépôt scientifique reconnu et préciser les conditions d'accès. |
| Interoperable (Interopérable) | Le fichier CSV possède une structure organisée avec les colonnes lab, image, condition, metric et value. Cependant, les unités et les définitions des mesures ne sont pas suffisamment détaillées. | Ajouter un dictionnaire de données définissant chaque variable, son unité et ses valeurs possibles. |
| Reusable (Réutilisable) | Les rapports des laboratoires décrivent certaines méthodes de mesure. Cependant, les différences de paramètres d'analyse entre les deux laboratoires peuvent influencer les résultats et leur reproductibilité. | Documenter les paramètres, les versions des logiciels, les procédures d'analyse et ajouter une licence de réutilisation. |

## Conclusion

Dans l'ensemble, les données répondent à certains principes FAIR, mais elles pourraient être mieux documentées et organisées. L'ajout de métadonnées, la précision des paramètres utilisés sur Fiji et la prise en compte de l'absence d'une échelle de référence permettraient de mieux comprendre les résultats et de faciliter leur réutilisation.

Le partage de données bien documentées (colorant, canal, seuil et taille minimale) ainsi qu'un protocole commun est important en Open science, car il permet à d'autres chercheurs de vérifier les résultats, de reproduire les analyses et de s'appuyer sur ce travail pour de futures recherches.

---

## AIDE UTILISÉE

J’ai utilisé Claude (Anthropic) comme assistant pour comprendre certaines étapes Fiji et commandes Git, aider à déterminer la taille minimale des cellules et améliorer la rédaction à partir de ses propositions.

J’ai réalisé moi-même les manipulations dans Fiji et les comptages, automatiques et manuels, l'analyse, le calcul de viabilité, la rédaction initiale ainsi que la manipulation Git. J’ai vérifié les résultats et je reste responsable du contenu final.
