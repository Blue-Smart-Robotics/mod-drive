# Matériel — BSR Drive

Conception électronique de la carte contrôleur moteur BSR Drive, réunie ici avec
le firmware et les GUI du même dépôt.

| Version | Dossier | Statut |
|---|---|---|
| **v3.8.1** | `bsr-drive-v3.8.1/` | version courante, projet KiCad 9, dossier de fabrication complet ; aucune carte encore fabriquée (décembre 2026) |
| v3.8 | commit d527d1d | **à ne pas fabriquer telle quelle** : temps mort trop court, voir le README de la v3.8.1 |
| v3.7 | `bsr-drive-v3.7/` | **à ne pas fabriquer** : superviseur, diode, mesure du bus et boîtiers faux, voir le README de la v3.8.1 |

## `bsr-drive-v3.8.1/`

Version issue de l'audit complet de la v3.7. Le `README.md` du dossier donne les
corrections, les valeurs nominales, la marche à suivre pour commander et les limites
d'emploi. Le micrologiciel adapté est dans `Firmware/`, sur la même branche.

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

**Révision du 3 novembre 2026** (apportée par Halil dans la branche `bsrdrive-hardware`,
fusionnée le 2 décembre 2026) : `PCB.PcbDoc` et `Top.SchDoc` de ce dossier sont désormais
ceux de `ODriveHardware/v3/`, la version la plus récente du routage. Par rapport à la
révision précédente (enregistrée le 28 juillet 2026), seuls changent :

- **J1, USB-C** : `UJ20-C-H-G-MSMT-4B-P16-TR` (montage mi-hauteur, 20 V, 3 A) remplacé par
  `UJ20-C-H-G-SMT-4-P16-TR` (CMS, 48 V, 5 A), nouvelle empreinte
  `SAMESKY_UJ20-C-H-G-SMT-4-P16-TR` dans `../Altium_libs/CustomFootprints.PcbLib` ;
  connecteur déplacé ;
- **nets USB** renommés `USB_DM`/`USB_DP` → `USB_N`/`USB_P` (côté connecteur `USB1_N`/`USB1_P`) ;
- **R84, R85** (22 Ω série USB) passées du dessus au dessous de la carte et déplacées ;
  R1, R3, C102 légèrement déplacées, routage USB repris.

Les 302 composants, les schémas `MotorCell`, `MotorCell_noPow`, `AuxHalfH`, le projet
`two_ax_PCB.PrjPcb` et la nomenclature Altium sont identiques (aux fins de ligne près).
`BOM.csv` a été corrigée pour J1 (prix et références fournisseur à compléter).

Restent en retard sur cette révision, à régénérer depuis Altium :
`two_ax_PCB.pdf` (schémas d'août 2026), `PCB.step` (modèle 3D exporté en mai 2026)
et les fichiers de fabrication de `ODriveHardware/v3/BSR_controller/` (gerbers et
pick-and-place du 12 mai 2026, encore avec l'ancien J1).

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
dans `BSR_CHANGELOG.md`, à la racine du dépôt. Depuis la v3.8, le pont diviseur de
mesure VBUS a le rapport 19 de l'ODrive 56 V (180k/10k), et la surveillance du
signal PWRGD des DRV8301 est retirée. Une carte v3.7 (pont 10k/1k, rapport 11)
demande l'option de compilation `-DBSR_DRIVE_V37`.

**Danger :** ne jamais relier la broche 12 d'un DRV8301 à GPIO_7 ou GPIO_8, comme le
décrivaient les anciennes versions. Cette broche est DC_CAL, pas PWRGD (broche 4) : le
courant mesuré tomberait à zéro et le moteur recevrait la pleine tension.

## `ODriveHardware/`

`ODriveHardware/v3/PCB.PcbDoc` et `Top.SchDoc` sont les mêmes fichiers que ceux de
`bsr-drive-v3.7/` (copie de travail de Halil). Toute modification du routage est à reporter
dans les deux dossiers, ou à faire dans `bsr-drive-v3.7/`, qui reste la référence.

Sources matérielles de départ : conception Altium de l'ODrive v2 et v3 (révisions v3.1 à v3.5
avec leurs nomenclatures et modèles 3D) et le projet `v3/BSR_controller`. `NOTICE` reprend l'avis de copyright et de licence MIT d'origine, à conserver.

Les bibliothèques Altium communes (`hardware/Altium_libs/`) sont celles de ce jeu de sources.
