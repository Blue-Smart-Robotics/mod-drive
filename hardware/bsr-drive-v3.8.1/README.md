# BSR Drive v3.8.1

Commande deux moteurs, 12 à 56 V continus, 140,5 x 50 mm, 4 couches, cuivre 70 µm. Projet KiCad 9, issu d'un audit complet de la v3.7 (commit a53723c).

**Statut au 28 décembre 2026 : conception terminée, aucune carte v3.8.1 n'a encore été fabriquée.** Remplace la v3.8 (commit d527d1d), à ne pas fabriquer telle quelle. Toutes les valeurs ci-dessous sont calculées ou simulées. La mise en vente suppose la réussite des essais du dossier `6_essais` et le marquage CE.

![Carte équipée, vue 3D](images/vue_3d.png)

| Dessus, carte équipée | Dessous, carte équipée |
|---|---|
| ![Dessus de la carte équipée](images/dessus_3d.png) | ![Dessous de la carte équipée](images/dessous_3d.png) |

Rendus KiCad 9.0.9 du projet `4_projet_kicad`. Manquent J9 (modèle SolidWorks seulement) et les borniers Phoenix J14, J19, J23 (sans modèle, hors nomenclature d'assemblage). Vues du circuit nu, sans composants : `images/dessus.png`, `images/dessous.png`.

## Pourquoi une v3.8.1

La v3.8 gardait un défaut hérité de la v3.7 : le temps mort de 150 ns du DRV8301 est trop court pour vider les grilles de deux transistors en parallèle à travers leur résistance. Si celui du micrologiciel ne s'y ajoute pas, les deux transistors d'un demi-pont conduisent ensemble à chaque commutation. Les fiches de TI se contredisent sur cette addition : celle du DRV8301 l'annonce en mode 6 PWM, celles du DRV8301-Q1, du DRV8302 et du DRV8303 l'excluent.

| | v3.8 | v3.8.1 |
|---|---|---|
| Énergie perdue par cycle à 35 A (simulation sévère) | 1 115 µJ ; 344 µJ si les deux temps morts s'ajoutent | 97 µJ dans les deux cas |
| Résistance de grille | 10 Ω | 15 Ω, avec une diode d'ouverture rapide en parallèle (D6 à D17) |
| Temps mort du DRV8301 (R21, R39) | 33 kΩ, 150 ns | 47 kΩ, 190 ns |
| Trous de J2 et J3 | 0,90 mm | 1,00 mm, pour des broches carrées de 0,64 mm |
| Prise USB J1 : cuivre des pastilles au trou des ergots | 0,165 mm | 0,25 mm (coins de quatre pastilles coupés) |

**D6 à D17 : PMEG2010BELD, pas PMEG3005EL.** Chaque ouverture y fait passer une pointe de 2 A (simulation). La PMEG3005EL, retenue d'abord, n'est garantie que pour 1 A en répétitif ; la PMEG2010BELD l'est pour 3 A, sur les mêmes pastilles.

À part un passage de masse de 0,19 mm supprimé au dos, le reste des Gerbers est identique (`7_controles/Differences_avec_v3.8.txt`). Une v3.8 déjà commandée se rattrape par le micrologiciel seul : `TIM_1_8_DEADTIME_CLOCKS` de 20 à 70 dans `Firmware/Board/v3/Inc/main.h`.

## Ce que la v3.8 corrigeait déjà

La v3.7 ne doit pas être fabriquée avec sa nomenclature :

- **B6** : superviseur à 4,63 V sur une alimentation de 3,3 V, donc processeur en reset permanent ;
- **D1** : diode de 40 V sur un nœud qui monte à 56 V ;
- **R6, R7** : mesure du bus limitée à 36,3 V, donc protection de surtension inopérante ;
- **15 pièces** dont le boîtier ne correspond pas à l'empreinte (onze 2,2 µF, C104, SW1, D4, D5).

La v3.8 corrige ces points et refait l'étage de puissance, les masses et tout le routage. Contour, trous et connecteurs restent ceux de la v3.7. La liste complète des changements, pièce par pièce, est dans l'onglet « Changements v3.7 à v3.8.1 » de `2_assemblage/BSR_Drive_v3.8.1_nomenclature.xlsx`.

> **Danger, v3.7 comprise.** Ne jamais poser le fil volant « PWRGD » que décrivaient les anciens commentaires du micrologiciel. Il part de la broche 12 du DRV8301, qui est DC_CAL et non PWRGD (broche 4). Le courant mesuré tomberait à zéro et la boucle de courant pousserait le moteur à pleine tension.

## Contenu

| Dossier | Pour quoi faire |
|---|---|
| `1_fabrication` | Gerbers et perçages (zip à téléverser), netlist IPC-D-356 pour le test électrique, notes en anglais pour le fabricant |
| `2_assemblage` | Classeur de nomenclature, fichier d'achat CSV, fichier de placement CSV, plan de montage |
| `3_schema` | Schéma en PDF ; en STEP, le circuit nu et la carte équipée (`BSR_Drive_v3.8.1_carte_equipee.step`, tous les composants sauf J9) |
| `4_projet_kicad` | Projet KiCad 9 complet, avec ses bibliothèques et tous ses modèles 3D : ceux de la bibliothèque KiCad 9.0.9 sont copiés dans `BSR_Drive.3dshapes` (chemins `${KIPRJMOD}`, aucune bibliothèque à installer), les autres sont intégrés au fichier de la carte. Seul J9 manque, disponible seulement au format SolidWorks. Contrôlé aussi avec KiCad 10 |
| `6_essais` | Procédure d'essai des premiers exemplaires, 36 essais à cocher |
| `7_controles` | Rapports des contrôles faits sur ces fichiers |

Le micrologiciel adapté est dans `Firmware/`, sur la même branche. Certains documents citent un dossier `5_micrologiciel` : c'est le correctif à appliquer à une copie de la v3.7, déjà appliqué ici.

## Commander les 5 premières cartes

1. Envoyer au fabricant le zip des Gerbers et le PDF des notes. Lui faire confirmer par écrit : cuivre 70 µm sur les quatre couches, isolement de 0,20 mm dans ce cuivre, anneaux de 0,15 mm, vias bouchés à la résine et recouverts, empilage, **vernis vert** avec ses barrettes entre les broches de U2, U4, U5, U7 et J1 (0,20 mm d'écart : dans une autre couleur, PCBWay les perd [sous 0,22 mm](https://www.pcbway.com/helpcenter/soldermask_issues/Soldermask_bridge.html)).
2. Faire confirmer par le fournisseur la référence exacte de J9 (XT60 à 4 contacts de signal) et l'ordre de ses contacts, plan coté en main. Faire de même pour les cotes des condensateurs EEE-FN1J101P, des borniers Phoenix 1704936 et 1868076, de L1 et de L2.
3. À l'assembleur : fichier d'achat, fichier de placement, plan de montage. Vérifier avec lui, sur son écran, le sens de chaque pièce polarisée.
4. Compiler le micrologiciel de cette branche, puis suivre la procédure d'essai dans l'ordre.

## Micrologiciel

Par rapport à la v3.7 : rapport de mesure du bus de 19 au lieu de 11, seuil de surintensité abaissé, surveillance PWRGD retirée, limites de température de l'étage de puissance à 90 et 105 °C.

**Une carte v3.7 demande l'option `-DBSR_DRIVE_V37`**, sans quoi la tension du bus lue est fausse d'un facteur 1,7.

## Valeurs nominales calculées

| Grandeur | Valeur |
|---|---|
| Tension du bus | 12 à 56 V (13S au plus), coupure à 59,9 V |
| Courant total de la batterie | 45 A au plus en continu (limite du connecteur J9) |
| Courant par phase, air forcé 3 m/s | 25 A efficaces sur les deux moteurs à 25 °C, 20 A à 40 °C |
| Courant par phase, air calme à 25 °C | 9 A efficaces sur un moteur, 5 A sur deux moteurs |
| Hauteur sous la carte | 12,5 mm (condensateurs hybrides) au lieu de 13,5 mm en v3.7, cotes nominales |

## Ce que la carte ne protège pas

- **Inversion de polarité** : destruction immédiate.
- **Branchement à chaud** : pas de précharge. Au-dessus de 50 V, ou avec plus de 1 m de câble, utiliser un connecteur anti-étincelle ou une résistance de précharge de 10 Ω. En direct, le pic dépasse les 65 V que le DRV8301 supporte.
- **Court-circuit de la batterie** : pas de fusible sur la carte. En mettre un de 50 à 60 A près de la batterie.
- **Récupération d'énergie** : une alimentation de laboratoire n'absorbe pas l'énergie de freinage. Brancher une résistance de freinage sur J23 et l'activer dans la configuration.
- **Arrêt de sécurité (STO)** : absent. Une coupure sûre doit être faite en dehors de la carte.
- **Décharges électrostatiques** : J3 (GPIO, SPI) n'est pas protégé.
- **Masse** : ne jamais débrancher le seul fil − de la batterie, le courant reviendrait par l'USB ou les GPIO. Isoler l'USB si l'ordinateur est relié à la terre.
- **CAN** : le transceiver supporte 58 V sur ses broches, mais l'écrêteur D3 (24 V) est sacrifié si le bus touche le 56 V.

## Montage mécanique

Vis M3 à tête de 5,7 mm au plus, sans rondelle ; entretoises rondes de 5,5 mm ou six pans de 5 mm. Cosses M3 de 6 mm de large au plus, serrées à 1,0 N·m.

## Licence

Matériel dérivé de l'ODrive v3 (© 2016 Oskar Weigl, licence MIT). `LICENCE_ODrive_MIT.txt` doit rester avec les fichiers de conception. Le nom ODrive ne doit pas servir à désigner le produit.
