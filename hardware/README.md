# Matériel — BSR Drive

Conception électronique de la carte contrôleur moteur BSR Drive, réunie ici avec
le firmware et les GUI du même dépôt.

| Version | Dossier | Statut |
|---|---|---|
| **v3.8.1** | `bsr-drive-v3.8.1/` | version courante, projet KiCad 9, dossier de fabrication complet ; aucune carte encore fabriquée (décembre 2026) |

Le `README.md` du dossier donne les corrections apportées par cette version, les valeurs
nominales, la marche à suivre pour commander et les limites d'emploi.

Les versions précédentes ont été retirées le 29 décembre 2026 : v3.7 et ses sources Altium,
sources ODrive v2 et v3. Elles restent dans l'historique du dépôt, au commit `d1c1d892`, et
ne doivent pas être fabriquées. La v3.8 (commit `d527d1d`) non plus.

## Correspondance avec le firmware

Les écarts avec la référence ODrive v3.6-56V amont sont décrits dans `BSR_CHANGELOG.md`,
à la racine du dépôt. Depuis la v3.8, le pont diviseur de mesure VBUS a le rapport 19 de
l'ODrive 56 V (180k/10k), et la surveillance du signal PWRGD des DRV8301 est retirée. Une
carte v3.7 (pont 10k/1k, rapport 11) demande l'option de compilation
`-DBSR_DRIVE_V37`.

**Danger :** ne jamais relier la broche 12 d'un DRV8301 à GPIO_7 ou GPIO_8, comme le
décrivaient les anciennes versions. Cette broche est DC_CAL, pas PWRGD (broche 4) : le
courant mesuré tomberait à zéro et le moteur recevrait la pleine tension.

## Licence

La BSR Drive est dérivée de l'ODrive v3 d'Oskar Weigl, sous licence MIT. L'avis d'origine
est dans `bsr-drive-v3.8.1/LICENCE_ODrive_MIT.txt` ; il doit rester dans toute copie.
