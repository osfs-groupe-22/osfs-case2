### 3.1 Immunofluorescence

**Méthode.** Fiji (ImageJ 1.54p), Split Channels, moyenne sur l'image entière, sans seuil.

| Condition | Moyenne du rouge (0-255) | Moyenne du bleu (0-255) |
|---|---:|---:|
| Négatif | 1.5784 | 25.9858 |
| Positif non traité | 64.0450 | 25.9858 |
| Traité | 28.8132 | 25.9858 |

**Pertinence des mesures des laboratoires.** EpCAM est en rouge et les noyaux en bleu. Westhaven a mesuré le rouge : nous retrouvons ses valeurs. Northbridge a mesuré le bleu (les noyaux) au lieu du rouge. On le voit car sa valeur est 25.9858 dans les trois conditions, même le négatif. Donc il ne peut pas conclure sur EpCAM. Le rouge baisse de 55.01 % entre positif et traité.

### 3.2 Test d'un choix méthodologique : DAB ou hématoxyline

**Principe du test.** Nous testons le choix de Westhaven. L'image et le seuil (0-150) restent identiques, seul le colorant change.

| Image | DAB, seuil 0-150 (%) | Hématoxyline, seuil 0-150 (%) |
|---|---:|---:|
| IHC_POS_01 | 55.5510 | 13.4600 |
| IHC_NEG_01 | 0.0035 | 23.4716 |

**Ce que le test montre.** Sur l'image négative, le DAB donne 0.0035 % et l'hématoxyline donne 23.47 %. Pourtant, cette image n'a pas reçu d'anticorps primaire. Cela démontre que Westhaven a mesuré les noyaux et non EpCAM. Le choix de Westhaven ne mesure donc pas EpCAM. Nos valeurs diffèrent un peu de celles des laboratoires, peut-être à cause d'une version différente de l'outil, qu'ils n'indiquent pas.

**Limites.** Nos résultats ne s'appliquent pas à de vrais patients, car les images traitées sont des simulations. De plus, nous avons une seule image de fluorescence par condition.

Amélioration proposée. Fiji devrait signaler si on choisit une couleur qui ne correspond pas au marqueur étudié.