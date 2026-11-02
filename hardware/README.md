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

Les bibliothèques Altium (symboles, empreintes, modèles 3D) ne sont pas dans ce
dossier : elles vivent dans le dépôt matériel d'origine, aux côtés du dossier
`ODriveHardware-master`. Les schémas et le routage s'ouvrent tout de même, les
composants y étant embarqués ; en revanche l'ajout d'un composant neuf demande
ces bibliothèques. Le PDF permet de relire les schémas sans Altium.

## Correspondance avec le firmware

Les écarts entre cette carte et la référence ODrive v3.6-56V amont sont décrits
dans `BSR_CHANGELOG.md`, à la racine du dépôt — notamment le pont diviseur de
mesure VBUS en 10k/1k (et non 18k/1k) et la surveillance du signal PWRGD des
DRV8301 sur GPIO_7 et GPIO_8.
