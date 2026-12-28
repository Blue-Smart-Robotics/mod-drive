# Contrôles faits sur la v3.8.1

Tous les contrôles ci-dessous portent sur les fichiers de ce dossier. La v3.7 est passée par les mêmes, comme point de comparaison. « Calcul » et « simulation » ne remplacent pas une mesure : la dernière partie dit ce qui reste à mesurer.

## Fichiers et fabrication

| Contrôle | Méthode | v3.7 | v3.8.1 | Rapport |
|---|---|---|---|---|
| Règles de dessin et accord schéma/carte | KiCad 9.0.8 et 10.0.8, toutes sévérités, écart mini 0,20 mm | 894 violations enregistrées par Altium | 0 erreur, 0 avertissement, 0 liaison manquante | `KiCad_controle_carte.txt`, `KiCad10_controle_carte.txt` |
| Règles électriques du schéma | KiCad 9.0.8 et 10.0.8 | 29 erreurs après import | 0 erreur, 2 avertissements voulus (retour de mesure de la phase A) | `KiCad_controle_schema.txt`, `KiCad10_controle_schema.txt` |
| Passages étroits du cuivre | Fusion puis érosion du cuivre de chaque alimentation | non fait | aucun sous 0,20 mm, comme pour KiCad | `Passages_etroits.txt` |
| Relecture indépendante des Gerbers et perçages | Lecture sans KiCad, équipotentielles reconstruites et comparées au schéma : 954 pastilles, 204 équipotentielles | non fait (fichiers périmés) | 0 court-circuit, 0 coupure | `Gerbers_relecture.txt` |
| Comparaison avec la v3.8 | Gerbers et perçages superposés, couche par couche | | seuls changent les 12 cellules de grille, dessus, et le diamètre des 26 trous de J2 et J3 | `Differences_avec_v3.8.txt` |
| Cohérence schéma, carte, achats, placement | Comparaison composant par composant | 15 pièces qui ne se montent pas (boîtier différent des pastilles) | 0 différence sur 256 composants | `Coherence.txt` |
| Limites publiées de JLCPCB (4 couches) | Mesure de chaque piste, trou et anneau | 9 paires de trous trop proches, dont 2 superposées ; cuivre interne jusqu'au bord | respectées ; anneau de 0,15 mm au minimum admis | `Limites_fabricant.txt` |
| Cuivre au bord des trous non métallisés | Relecture des Gerbers | 0,165 mm aux ergots de J1 | 0,25 mm au moins | `Gerbers_relecture.txt` |
| Pâte à braser | Surface des fenêtres lue dans les Gerbers | 100 % sous les DRV8301, sur 18 trous ouverts | 56 % sous les DRV8301, 43 % sous les drains | `Pate_a_braser.txt` |
| Vias percés dans une pastille | Comptage | 305 dans 58 pastilles | 288 dans 17 pastilles thermiques, à boucher et recouvrir | `Vias_dans_pastilles.txt` |

## Composants et mécanique

| Contrôle | Méthode | v3.7 | v3.8.1 | Rapport |
|---|---|---|---|---|
| Brochage des circuits | 209 broches comparées aux fiches techniques | PWRGD, DC_CAL, SS_TR, BOOT1 mal traités | conformes, 9 écarts expliqués | `Brochages.txt` |
| Boîtier de chaque référence | Code de taille décodé, comparé à l'empreinte | 15 pièces d'une autre taille | 256 pièces, 0 écart | `Boitiers.txt` |
| Empreintes | Superposition aux empreintes officielles de KiCad | SW1, C104, D4, D5 et onze 2,2 µF ne vont pas avec leur pièce | conformes ; à confirmer sur plan : J9, borniers Phoenix, L1, L2 | `Empreintes.txt` |
| Sens des pièces polarisées | Netlist et empreintes officielles, dont les 12 diodes de grille | conforme | conforme | `Polarites.txt` |
| Tension et puissance de chaque composant | 177 composants, bus à 60 V | D1 à 40 V sur un nœud à 56 V, D4 et D5 trop justes | aucun au-delà de 80 % en tension ni 60 % en puissance, sauf C11 à C18 : 63 V pour 56 V (89 %) | `Tenues.txt` |
| Circuits, transistors, diodes, bobinages, connecteurs | 41 grandeurs face à leur limite | non fait | aucune au-delà ; sans réserve : DRV8301 à 59,9 V pour 60 au seuil de coupure, J9 à 45 A | `Tenues_actifs.txt` |
| Encombrement | 37 401 paires de corps | R80 touche U2 | 0 collision, 0,20 mm au moins entre corps | `Encombrement.txt` |
| Place des vis | Distance entre l'axe et chaque corps ou pastille | 14 pièces sous les têtes de vis | aucune (reste le cuivre verni de NT1) | `Visserie.txt` |
| Aptitude au montage | Équilibre thermique, bords, masse des pièces | 12 petits composants déséquilibrés | 11, dont C28 et LED1 à surveiller ; refondre la face dessous en dernier | `Assemblage.txt` |
| Interchangeabilité | Contour, trous, connecteurs | référence | identique, hauteur dessous 12,5 au lieu de 13,5 mm | `Mecanique.txt` |

## Électrique

| Contrôle | Méthode | v3.7 | v3.8.1 | Rapport |
|---|---|---|---|---|
| Isolement 56 V | Distances entre groupes de potentiel, IPC-2221 | 0,20 mm, conforme | 0,20 mm sous vernis pour 0,13 demandé, conforme | `Isolement.txt` |
| Boucles de commutation | Éléments partiels sur le cuivre réel, validé à 1,5 % près | 2,1 à 4,8 nH | 0,8 à 2,6 nH | `Boucles.txt` |
| Temps mort et commutation | ngspice, 56 V, 35 à 100 A | conduction simultanée : 2 500 µJ par cycle à 35 A si les deux temps morts ne s'ajoutent pas (v3.8 : 1 115 µJ) | 97 à 100 µJ à 35 A ; 71 V au plus à 60 A, 76 V à 100 A (transistor de 80 V) | `Commutation.txt` |
| Chute de tension | Réseau résistif 4 couches, 44 A | 63 + 70 mV sur M0, via à 3,4 A | 67 + 64 mV, via à 2,6 A | `Chute_de_tension.txt` |
| Mesure de courant | Réseau résistif autour des shunts | −0,9 à −3,2 % | 0,0 à +0,5 % | `Mesure_de_courant.txt` |
| Ondulation du bus | Modulation vectorielle, partage entre condensateurs | 15,8 A à 25 A par phase, 4 A admissibles | 3,5 A par hybride pour 4,6 admissibles | `Ondulation_bus.txt` |
| Branchement à chaud | Circuit RLC | 65 V au plus à 56 V | 56 à 75 V à 56 V, 63 V au plus à 50 V avec 1 m de câble : anti-étincelle au-delà | `Branchement_batterie.txt` |
| Découplage | Longueur jusqu'au via le plus proche | médiane 1,71 mm | médiane 0,34 mm | `Decouplage.txt` |
| Diaphonie | Longueurs parallèles entre lignes sensibles et lignes qui commutent | 35 mm sur les sorties de mesure de courant | 26 mm ; le reste sur des lignes lentes et filtrées | `Diaphonie.txt` |
| Plans de référence | Longueur des signaux rapides sans plan ni masse en face | 345 mm | 309 mm | `Plans_de_reference.txt` |
| Abaisseur 5 V | Boucle d'asservissement, 144 cas | identique | marge de phase 82°, 39° au pire | `Abaisseur_5V.txt` |

## Thermique

| Contrôle | Méthode | v3.7 | v3.8.1 | Rapport |
|---|---|---|---|---|
| Température de la carte | Réseau thermique 4 couches | 124 °C à 15 A en air calme | 113 °C | `Thermique.txt` |
| Température de chaque composant face à sa limite | Même modèle, 246 composants | céramiques X5R (85 °C) à côté des DRV8301 | céramiques X7R (125 °C) | `Temperature_composants.txt` |
| Courant admissible | Le plus fort courant où tout composant reste sous sa limite | non calculé | 25 A eff. par phase sur deux moteurs, ventilé ; 9 A sur un moteur en air calme | `Courant_admissible.txt` |

## Micrologiciel

Le correctif, inchangé depuis la v3.8, s'applique sans conflit sur le commit a53723c et le résultat se compile : 96 fichiers, 0 échec (`Micrologiciel.txt`).

## Ce qu'aucun de ces contrôles ne peut dire

À mesurer sur les prototypes (dossier 6) : temps mort réel, surtensions réelles, températures, bruit de la mesure de courant, stabilité des boucles, tenue aux courts-circuits, émissions et immunité électromagnétiques, vibrations, endurance.

Temps mort réel : les fiches de TI se contredisent. Celle du DRV8301 dit qu'en mode 6 PWM, celui du micrologiciel, il s'ajoute à celui du processeur ; celles du DRV8301-Q1, du DRV8302 et du DRV8303 disent le contraire. La simulation couvre les deux cas ; l'essai 20 tranche.

À confirmer sur les fiches ou par les fournisseurs : référence et contacts de J9, cotes et résistance interne des condensateurs EEE-FN1J101P, plans des borniers Phoenix 1704936 et 1868076, terre d'accueil de L1, plage de température de SW1, de J1 et de B6, écart mini et anneau mini en cuivre de 70 µm chez le fabricant choisi, disponibilité des références.

Contrôle non lancé : l'outil de vérification JLCPCB de BoardRepo, qui demande d'y déposer la carte. Les limites qu'il publie ont été appliquées ici. Non faits non plus : simulation électromagnétique complète, calcul de fiabilité prévisionnelle, relecture entière du micrologiciel.
