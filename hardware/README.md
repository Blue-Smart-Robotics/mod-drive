# Matériel — BSR Drive

Conception électronique de la carte contrôleur moteur BSR Drive, réunie ici avec
le firmware et les GUI du même dépôt.

## `bsr-drive-v3.7/`

Projet Altium `two_ax_PCB`, contrôleur deux axes dérivé de l'ODrive v3.

Architecture d'après la BOM : STM32F405RGT6 (microcontrôleur), deux DRV8301
(drivers de grille + shunts de courant, un par axe), MAX803 (superviseur
d'alimentation), protections ESD ESDA6V1BC6 et perles de ferrite sur les
entrées. 67 lignes de nomenclature, avec fabricants, références constructeur
et prix fournisseur.

| Fichier | Rôle |
|---|---|
| `two_ax_PCB.PrjPcb` | projet Altium |
| `PCB.PcbDoc` | routage du circuit imprimé |
| `Top.SchDoc` | schéma de plus haut niveau |
| `MotorCell.SchDoc` | étage de puissance d'un axe |
| `MotorCell_noPow.SchDoc` | variante du même étage, sans la partie puissance |
| `AuxHalfH.SchDoc` | demi-pont auxiliaire |
| `two_ax_PCB.BomDoc` | nomenclature Altium |
| `BOM.csv` | nomenclature exportée, avec références et prix |
| `two_ax_PCB.pdf` | schémas complets au format PDF, lisibles sans Altium |

`PCB.step` est le modèle 3D de la carte, pour l'intégration mécanique. Attention :
il a été exporté depuis une copie antérieure du routage (juin 2026), alors que le
`PCB.PcbDoc` de ce dossier est la révision d'août 2026. Il peut donc ne pas
refléter le placement le plus récent.

## Bibliothèques

L'arborescence reproduit les chemins relatifs attendus par `two_ax_PCB.PrjPcb`,
pour qu'Altium retrouve ses bibliothèques après clonage :

- `../Altium_libs/` — `CustomComponents.SchLib` et `CustomFootprints.PcbLib`
  (symboles et empreintes maison, référencés en `..\Altium_libs\`), plus
  `Miscellaneous Connectors.IntLib`, `RC0603FR-073K3L.IntLib` et
  `RESC1607X60N.PcbLib`.
- `STMicroelectronics STM32 F4.IntLib` dans ce dossier, avec les sources
  `.SchLib` / `.PcbLib` dans le sous-dossier du même nom.

Une bibliothèque reste manquante : le projet référence `XT60 (2+4).PcbLib` trois
niveaux au-dessus de lui (`..\..\..\`), et ce fichier n'existe dans aucune des
deux copies du projet — il devait se trouver sur le poste d'origine. Altium
signalera cette bibliothèque absente. Le connecteur XT60 étant déjà placé, le
routage s'ouvre normalement ; seule la modification de cette empreinte la
réclamerait.

## Correspondance avec le firmware

Les écarts entre cette carte et la référence ODrive v3.6-56V amont sont décrits
dans `BSR_CHANGELOG.md`, à la racine du dépôt — notamment le pont diviseur de
mesure VBUS en 10k/1k (et non 18k/1k) et la surveillance du signal PWRGD des
DRV8301 sur GPIO_7 et GPIO_8.

## `ODriveHardware/`

Sources matérielles de départ : conception Altium de l'ODrive v2 et v3 (révisions v3.1 à v3.5
avec leurs nomenclatures et modèles 3D) et le projet `v3/BSR_controller`. `NOTICE` reprend l'avis de copyright et de licence MIT d'origine, à conserver.

Les bibliothèques Altium communes (`hardware/Altium_libs/`) sont celles de ce jeu de sources.
