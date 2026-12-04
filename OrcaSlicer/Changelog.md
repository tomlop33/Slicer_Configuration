# Changelog — Profils Namma OrcaSlicer

## 04/12/2026 — version 01.01.07.00 (en cours, non livrée)

Corrections demandées par la vérification des profils d'OrcaSlicer (`orca_profile_tool.py check`), pour l'intégration du bundle dans OrcaSlicer (PR OrcaSlicer/OrcaSlicer#18144).

### Modifications

- **Granulé générique EVA 3DP25 renommé** `Namma Granulé Générique @Namma EVA <500|1000> - 3DP25 - 3.0 nozzle` (fichiers, `Namma.json`, `default_materials` des machine_model 3DP25). OrcaSlicer exige qu'un même nom de filament (`Namma Granulé`) ait le même `filament_type` partout : celui de l'ANA 300G est en PETG, le générique EVA en ABS.
- **Limites machine des ANA 300, 300 HT et 300G** (9 variantes buse) : les tableaux `machine_max_*` passent de 2 à 4 valeurs (mêmes valeurs répétées). Avec 2 extrudeurs, OrcaSlicer attend 2 valeurs (normal / silencieux) par extrudeur. Aucun effet à l'impression (`emit_machine_limits_to_gcode` = 0).

## 01/12/2026 — version 01.01.06.00 (modifications du 01/12/2026)

Bundle : `Namma 01_12_2026.zip` (`Namma.json` + `Namma/`, plus le guide `Installation_profils_OrcaSlicer_NAMMA_2.0.pdf` et les notes de version clients `Nouveautés 01_12_2026.txt`). Il remplace `Namma 25_11_2026.zip`.

### Modifications

- **Start G-code ANA et Lucy : paramètres `K` / `L` omis si la note filament est vide.** Un filament non Namma (ex. `Generic PLA @System`) n'a pas de `filament_notes`, et la macro recevait alors `K""` / `L""`. Les paramètres ne sont désormais envoyés que si la note n'est pas vide :
  - `fdm_ana_common` : `{if is_extruder_used[i] && filament_notes[i] != ""}` pour K (tête 1) et L (tête 2) ;
  - `fdm_lucy_common` : `{if filament_notes[0] != ""}` pour K ;
  - Modes Copie / Miroir (ANA 300, 300 V2, 600) : K et L ensemble, sous `{if filament_notes[0] != ""}`.
  - Testé le 01/12/2026 sous OrcaSlicer 2.5.3 (Generic PLA sur une tête, filament Namma sur l'autre).

## 25/11/2026 — version 01.01.05.00 (modifications du 25/11/2026)

Bundle : `Namma 25_11_2026.zip` (`Namma.json` + `Namma/`, plus le guide `Installation_profils_OrcaSlicer_NAMMA_2.0.pdf` et les notes de version clients `Nouveautés 25_11_2026.txt`). Il remplace `Namma 24_11_2026.zip`.

### Nouveautés

- **EVA 500 / 1000 tête 3DP25 : profils granulés**, repris des profils de développement validés sur machine.
  - Cinq filaments : `Namma N-ABS-CF Granulé`, `Namma N-PC-ABS-GF Granulé`, `Namma N-PLA Granulé`, `Namma N-PETG Granulé` et `Namma Granulé` (générique).
  - Base commune `fdm_filament_granule` (GFLA028) :
    - diamètre 2.85, `pellet_flow_coefficient` 0.156755 ;
    - **flow 0.7**, débit max 120 mm³/s ;
    - **buse à 0**, car la température est réglée sur la machine et non par le slicer ;
    - pas de pression d'avance ;
    - rétraction 0.1 mm, z-hop de 2 mm en pente.
  - Bases matière :
    - `fdm_filament_abs_cf_granule` (GFLA029) : réglages du profil de dev ABS-CF, soit plateau 105 °C, ventilation coupée, type ABS.
    - `fdm_filament_pc_abs_gf_granule` (GFLA030, type PC) et `fdm_filament_generic_granule` (GFLA033, couleur `#FF6D00`) en héritent. Le PC-ABS-GF reprend donc pour l'instant la densité et la plage de température de l'ABS-CF.
    - `fdm_filament_pla_granule` (GFLA031) et `fdm_filament_petg_granule` (GFLA032) reprennent les propriétés matière des bases N-PLA et N-PETG : densité, plateau, ventilation, plage de température. Les températures de buse, la pression d'avance et le flow sont ceux de la base granulé.
  - Process `1.50mm Standard @Namma EVA <500|1000> 3.0 nozzle` : couche de 1.5 mm, largeurs de 150 % (4.5 mm), vitesses de 50 mm/s, accélérations machine, remplissage rectiligne à 98 % et bordure de 20 mm. C'est le nouveau process par défaut des EVA 3DP25. Le N-ABS-CF Granulé devient le filament par défaut.
  - Start G-code des EVA 3DP25 : la ligne `G10 P0 S{nozzle_temperature[0]}` est retirée, pour ne pas mettre la tête à 0 °C.

### Suppressions

- **Filaments 3DP25 en bobine supprimés** (26 profils) : N-PLA, N-PLX, N-ABS, N-ABS-INDUS, N-ASA, N-PETG, N-PETG-CF, N-PETG-GF, N-PC, N-PAHT CF, N-PPA CF, N-PPS CF et N-TPU, sur EVA 500 et EVA 1000. La tête 3DP25 n'accepte que des granulés.

## 24/11/2026 — version 01.01.04.00 (modifications du 03/11 au 24/11/2026)

Bundle : `Namma 24_11_2026.zip` (`Namma.json` + `Namma/`, plus le guide `Installation_profils_OrcaSlicer_NAMMA_2.0.pdf` et les notes de version clients `Nouveautés 24_11_2026.txt`). Il remplace `Namma 02_11_2026.zip`.

### Nouveautés

- **Guide d'installation client** (`Installation_profils_OrcaSlicer_NAMMA_2.0.pdf`) ajouté au dépôt et livré dans le zip.
- **ANA 600 : modes Copie et Miroir** pour les buses 0.4, 0.6, 0.8 et 1.0 (8 nouvelles variantes machine, créées sur le modèle de l'ANA 300 V2). Le start G-code passe `T2` (Copie) ou `T3` (Miroir) à `start_print_ANA.g`. Zone d'impression : 295 × 600 mm en Copie et 200 × 600 mm en Miroir, d'après les décalages d'outil du firmware 600 (`G10 P2 U-300` / `G10 P3 U-600`). Tous les process et filaments de l'ANA 600 sont déclarés compatibles avec ces variantes.

### Modifications

- **Débit volumétrique max en buse 0.4 limité à 15 mm³/s** (ANA, Lucy et EVA 3DF05) : N-PLA, N-PLX, N-ABS, N-ABS-INDUS, N-ASA, N-PETG, N-EASY FOOD et N-EASY V0 passent de 20 à 15 en 0.4. Ils gardent 20 en 0.6 et 0.8. Les autres matières étaient déjà à 15 ou moins.
- **Accélérations des profils Speed de l'ANA 600** (0.24mm Speed en buse 0.4, 0.30mm Speed en buse 0.6) : limitées à 120 % de celles des profils Quality. Par défaut 3000 (au lieu de 4000), paroi externe 1800 (au lieu de 2000), paroi interne 3000 (au lieu de 5000), remplissage 4200 (au lieu de 6000), remplissage plein interne 3000 (au lieu de 6000), déplacement 6000 (au lieu de 7000) mm/s². Surface supérieure (1500) et première couche (1000) inchangées.

### Installation / à savoir

- **Mise à jour** (version `01.01.04.00`) : même procédure que pour la version 01.01.00.00, décrite dans le guide PDF. Le changement de version déclenche la réinstallation automatique au démarrage.
- Les largeurs Copie / Miroir de l'ANA 600 (295 / 200 mm) restent à vérifier sur machine.

## 02/11/2026 — version 01.01.03.00 (modifications du 22/10 au 30/10/2026)

Bundle : `Namma 02_11_2026.zip` (`Namma.json` + `Namma/`). Il remplace `Namma 22_10_2026.zip`.

### Modifications

- **Flow ratio et pression d'avance calibrés en buse 0.4** (ANA 300, ANA 300G, Lucy 300, ANA 300 HT, ANA 300 V2, ANA 600, modes Copie/Miroir et EVA 500/1000 3DF05) :

  | Matière | Flow ratio | Pression d'avance |
  |---|---|---|
  | N-PLA | 1 | 0.04 |
  | N-PLX | 0.98 | 0.045 |
  | N-ABS | 0.98 | 0.02 |
  | N-ABS-INDUS | 0.97 | 0.025 |
  | N-ASA | 0.98 | 0.02 |
  | N-PAHT CF | 0.94 | 0.025 |
  | N-TPU | 1.08 | 0 |
  | N-PPS CF | 0.97 | 0.01 |
  | N-PETG | 0.99 | 0.03 |
  | N-PETG-CF | 0.95 | 0.03 |
  | N-PETG-GF | 0.99 | 0.04 |
  | N-PETG-GF UV (repris du PETG-GF) | 0.99 | 0.04 |
  | N-PETG-ESD | 1.05 | 0.065 |
  | N-PEEK (ANA 300 HT) | 0.99 | 0.045 |
  | N-PEI (ANA 300 HT) | 0.96 | 0.055 |
  | N-PPA CF | 0.9 | 0.03 |
  | N-PC | 0.95 | 0.035 |
  | N-PVA | 0.98 | 0.035 |
  | N-BVOH | 1 | 0.03 |
  | N-EASY FOOD | 0.98 | 0.03 |
  | N-EASY V0 | 0.98 | 0.03 |
  | N-Soluble 90 / 111 / 150 | 1 | 0.03 |
- **Flow ratio par matière, sur toutes les machines et toutes les buses** (ANA, Lucy et EVA) : le flow ne dépend que de la matière. Les valeurs du tableau ci-dessus sont donc dans les bases `fdm_filament_<matière>`, et les surcharges par machine ou par buse sont supprimées. N-ABS-INDUS a 0.97 dans sa nouvelle base (voir ci-dessous). La pression d'avance reste par buse : les valeurs ci-dessus ne concernent que la 0.4 des ANA et de la Lucy.
- N-EASY FOOD, N-EASY V0 et N-PVA héritent de `fdm_filament_pla` : ils gardent leur flow de 0.98, désormais écrit dans leur base.
- **Flow des solubles** (N-Soluble 90, 111 et 150) : 1 partout. L'ANA 300 (et donc l'ANA 300G et la Lucy) était à 0.92 en buse 0.4 et à 0.95 en buse 0.6.

- **End G-code des EVA** (`fdm_eva_common`) : il éteint maintenant la tête T0 (`M568 P0 A0 R0 S0`), et aussi la tête T1 sur les EVA 3DF05 (2 têtes). Il coupe ensuite le plateau et la chambre comme avant, et se termine par `M0`.
- **Pression d'avance des buses 0.6 et 0.8** (ANA, Lucy et EVA 3DF05, toutes matières) : valeurs **provisoires** calculées à partir de la buse 0.4, **0.7 ×** en 0.6 et **0.5 ×** en 0.8 (par exemple N-PLA 0.04 → 0.028 et 0.02). Les anciennes valeurs (souvent 0.04, parfois plus élevées qu'en 0.4) n'étaient pas calibrées. La pression d'avance du N-TPU (0 partout) est désormais dans `fdm_filament_tpu`.
- **Ventilateur de pièce max** : 20 % (au lieu de 40) pour N-PPS CF, N-PPA CF et N-PEEK.

### Nettoyage

- **Nouvelle base `fdm_filament_abs_indus`** (hérite de `fdm_filament_abs`) : elle regroupe la couleur, la note Duet, les températures de buse (270 °C) et le flow (0.97) de N-ABS-INDUS, qui étaient répétés dans 16 profils (modèles ANA et EVA). Les réglages effectifs ne changent pas.
- **`silent_mode` retiré** de `fdm_ana_common`, `fdm_lucy_common` et `fdm_eva_common` : OrcaSlicer 2.5 beta a supprimé cette option, et notre valeur (`0`) était celle par défaut des versions précédentes.

### Installation / à savoir
- **Mise à jour** (version `01.01.03.00`) : même procédure que pour la version 01.01.00.00 (voir ci-dessous). Le changement de version déclenche la réinstallation automatique au démarrage.
- Les pressions d'avance des buses 0.6 et 0.8 sont **provisoires** (voir `A_tester.md`).

## 22/10/2026 — version 01.01.02.00 (modifications du 12/10 au 21/10/2026)

Bundle : `Namma 22_10_2026.zip` (`Namma.json` + `Namma/`). Il remplace `Namma 09_10_2026.zip`.

> Certains réglages (`top_surface_expansion`, ordre « Best of all ») n'existent que depuis **OrcaSlicer 2.5** : les versions antérieures les ignorent ou reviennent à la valeur par défaut.

### Modifications
- **Débit max** (`filament_max_volumetric_speed`) : N-PETG-CF, N-PETG-GF, N-PETG-GF UV et N-PETG-ESD passent à 15 mm³/s (au lieu de 20), sur ANA, Lucy et EVA 3DF05. Les EVA 3DF09 et 3DP25 restent à 75 mm³/s.
- **N-PEI** (ANA 300 HT) : plateau à 160 °C (au lieu de 220 °C, qui dépassait la température de ramollissement de 181 °C). La fiche technique Namma N-PEI 9085 indique une plage de 140 à 220 °C (essais réalisés à 140 °C). OrcaSlicer n'affiche plus l'avertissement « ouvrir la porte » en PEI.
  - Réglages alignés sur la fiche technique : ventilateur de pièce coupé (0 %, surplombs et ponts compris, au lieu de 10-40 %), débit max 5.4 mm³/s (au lieu de 10, soit environ 60 mm/s en buse 0.4 et couche 0.2, pour une vitesse conseillée de 30 à 60 mm/s), buse à 360 °C (au lieu de 355 °C, température des essais mécaniques).
- **Process, tous les profils** (`fdm_process_common`) :
  - « Precise wall » (`precise_outer_wall`) désactivé.
  - « Precise Z height » (`precise_z_height`) activé.
  - « Top surface expansion » (`top_surface_expansion`) à 10 mm. Ce réglage n'existe que depuis OrcaSlicer 2.5 : les versions antérieures l'ignorent.
  - « Align directions to model » (`align_infill_direction_to_model`) activé.
  - Lissage du débit d'extrusion (100 mm³/s², inchangé) appliqué seulement aux parois externes et aux surplombs (`extrusion_rate_smoothing_external_perimeter_only`). Option disponible depuis OrcaSlicer 2.4.
  - Générateur de parois Arachne : « Wall distribution count » à 2 (au lieu de 1).
  - Ponts : débit à 1.1 en externe et en interne (au lieu de 1.35), densité à 110 % en externe et en interne (au lieu de 100 %). OrcaSlicer multiplie le débit interne par le débit externe : le débit réel des ponts internes est donc de 1.21 (au lieu de 1.82).
  - Parois supplémentaires sur les surplombs (`extra_perimeters_on_overhangs`) activées.
  - Ordre dans la couche (`print_order`) : « Best of all (shortest path) » (au lieu de Default). Valeur ajoutée dans OrcaSlicer 2.5 : les versions antérieures reviennent à Default.
- **Start G-code ANA et Lucy** : l'appel à `start_print_ANA.g` / `start_print_Lucy.g` transmet le diamètre de buse de T0 et T1 (`D` / `F`) et le filament découpé de T0 et T1 (`K` / `L`, valeur de `filament_notes`). Sur les ANA, `K` et `L` ne sont envoyés que pour les têtes utilisées. En modes Copie et Miroir, les deux têtes reçoivent la buse et le filament de T0. La Lucy reçoit seulement `D` et `K`.
- **Notes des filaments** (`filament_notes`) : chaque matière contient le nom de son filament dans le firmware Duet (dossiers `0:/filaments/` du dépôt `01_common`), par exemple `N-ABS INDUS`, `N-PETG_CF` ou `Granule`. Ce nom servira à vérifier que le filament chargé dans la machine correspond à celui du découpage.
- **Refroidissement, toutes les matières** : vitesse minimale d'impression (`slow_down_min_speed`) à 5 mm/s (au lieu de 10 mm/s), et seuil de ventilation des surplombs (`overhang_fan_threshold`) à 50 % (au lieu de 25 %, 95 % ou 0 % selon la matière). Les deux valeurs sont définies une seule fois, dans `fdm_filament_common`.
- **Type de saut en Z** (toutes les machines) : Auto Lift pour toutes les matières. Les ANA et la Lucy étaient en Normal Lift, sauf N-PC, N-PPA CF et N-PPS CF en Slope Lift. Les EVA étaient en Slope Lift pour la plupart des matières, et en Normal Lift pour N-PLX, N-PETG-CF, N-PETG-GF et N-TPU. Le type est défini une seule fois par machine (`fdm_*_common`). Avec l'arc fitting désactivé, OrcaSlicer écrit la spirale en segments G1, sans G2/G3.
- **Vitesses des profils Strength** :
  - ANA 300, ANA 300G et Lucy 300 (vis à billes) : les Strength 0.6 et 0.8, et le Strength 0.4 de la Lucy, reprennent les vitesses du Standard de même buse (paroi intérieure 125 mm/s, remplissage 100, gap fill 80, dessus 85, support 80). Ils étaient plus rapides que le Standard sur le remplissage et plus lents sur les parois.
  - EVA 500 et 1000 (buses 0.4, 0.6 et 0.8) : les Strength reprennent les vitesses du Standard (déplacements 150 mm/s au lieu de 500, remplissage 100, plein interne 100, gap fill 50, dessus 90, support 60). Ils étaient plus rapides que les profils Speed.
  - ANA 300 HT, ANA 300 V2 et ANA 600 (courroie) : inchangés.
- **Vitesses des buses 0.6, 0.8 et 1.0 sur les machines à courroie** (ANA 300 HT, ANA 300 V2, ANA 600) : le dessus passe à 100 mm/s (au lieu de 150) et le remplissage à 150 mm/s (au lieu de 100), comme en buse 0.4. Cela concerne les profils Quality 0.6 et 0.8, Standard et Strength 0.8, Standard 1.0 de l'ANA 600, et le dessus du Speed 0.6.
- **Température de chambre** : N-ABS, N-ABS-INDUS, N-ASA, N-PC, N-PPA CF, N-PPS CF et N-Soluble 150 passent à 60 °C (au lieu de 65 °C), en minimale comme en cible. Cela s'applique à toutes les machines, ANA 300 HT et EVA comprises, sauf là où la HT a sa propre valeur (PC, PPA CF, PPS CF, Soluble 150).
  - ANA 300 HT : N-ABS, N-ABS-INDUS et N-ASA à 65 °C, N-PAHT CF à 75 °C (au lieu de 60 °C).
- **Ponts épais internes** (`thick_internal_bridges`, tous les process) : désactivés. Les ponts internes sont maintenant imprimés à la hauteur de couche, comme les ponts externes.
- **N-PC** : température de ramollissement (`temperature_vitrification`) à 140 °C au lieu de 110 °C, plus proche de la transition vitreuse réelle du PC. OrcaSlicer n'affiche plus l'avertissement « ouvrir la porte » avec le plateau à 120 °C.
- **Ventilation** :
  - N-PEEK et N-PEI : surplombs et ponts à 40 % au lieu de 100 %, comme leur ventilation maximale.
  - N-PETG-CF, N-PETG-GF, N-PETG-GF UV et N-PETG-ESD : alignés sur le PETG. Ventilation 10-60 % (au lieu de 35-100 %), seuil des surplombs 25 % (au lieu de 95 %), durée de couche pour la ventilation 30 s (au lieu de 60), ralentissement sous 3 s (au lieu de 8), et moins d'arrêts et de redémarrages du ventilateur. Ils reprenaient jusqu'ici les réglages de base, faits pour un PLA.
  - N-Soluble 111 : surplombs et ponts à 60 % au lieu de 100 %.
  - N-Soluble 150 : surplombs et ponts à 20 % au lieu de 100 %.
- **Vitesse de rétraction et de dérétraction** (ANA, ANA 300G et Lucy ; les EVA restent à 30 mm/s) : 35 mm/s au lieu de 30 mm/s.
- **Distance d'essuyage** (toutes les machines) : N-PLA, N-PVA, N-EASY FOOD, N-EASY V0, N-ABS, N-ABS-INDUS, N-ASA, N-PETG, N-PAHT CF, N-PC et Granulé étaient à 0 mm, ce qui rendait l'essuyage inactif. Ils reprennent les 2 mm de `fdm_filament_common`, comme toutes les autres matières.
- **Rétraction** (ANA, ANA 300G et Lucy ; les EVA ne changent pas) : N-PLA, N-PVA, N-EASY FOOD, N-EASY V0, N-ABS, N-ABS-INDUS, N-ASA, N-PETG, N-PAHT CF et Granulé reprennent les réglages de la machine. La longueur passe à 0.8 mm (au lieu de 0.5 mm, ou 0.7 mm pour PLA, PVA et EASY), et le saut en Z est de 0.4 mm en Normal Lift (au lieu de Slope Lift).
- **Températures de buse** (première couche et couches suivantes identiques) :
  - N-ABS : 280 °C (au lieu de 255).
  - N-ABS-INDUS : 270 °C (au lieu de 255, hérité de l'ABS).
  - N-PLA et N-PLX : 220 °C, plage 200-240 °C (le PLA était à 190-230 °C).
  - N-PETG-CF : 260 °C (au lieu de 255), plage 240-270 °C inchangée.
  - N-PETG-GF : 265 °C (au lieu de 260), plage 250-275 °C (au lieu de 250-270).
  - N-PPA CF : 300 °C (au lieu de 290).
  - N-PPS CF : 320 °C (au lieu de 330).
  - N-PC : 330 °C (au lieu de 280), plage 310-350 °C (au lieu de 270-290).

### Corrections
- **Nettoyage** : 20 clés inconnues d'OrcaSlicer (reprises de Bambu Studio) retirées de `fdm_filament_common`, ainsi que la clé `version` de `fdm_process_common`. Aucun effet sur les réglages.

### Installation / à savoir
- **Mise à jour** (version `01.01.02.00`) : même procédure que pour la version 01.01.00.00 (voir ci-dessous). Le changement de version déclenche la réinstallation automatique au démarrage.

## 09/10/2026 — version 01.01.01.00

Bundle : `Namma 09_10_2026.zip` (`Namma.json` + `Namma/`). Il remplace `Namma 06_10_2026.zip`.

### Corrections
- **Plantage de l'écran de sélection des imprimantes** (« type must be string, but is null ») : `nozzle_diameter` est rétabli dans les 8 variantes buse 0.4 (ANA 300, ANA 300 V2, ANA 300 HT, ANA 300G, ANA 600, Lucy 300, EVA 500 / 1000 - 3DF05). L'allègement du 06/10 l'avait retiré, alors qu'OrcaSlicer lit cette clé sans suivre l'héritage.

### Installation / à savoir
- **Mise à jour** (version `01.01.01.00`) : même procédure que pour la version 01.01.00.00 (voir ci-dessous). Le changement de version déclenche la réinstallation automatique au démarrage, y compris pour les postes qui ont déjà installé le bundle du 06/10.

## 06/10/2026 — version 01.01.00.00 (modifications du 02/10 au 06/10/2026)

Bundle : `Namma 06_10_2026.zip` (`Namma.json` + `Namma/`).

> Profils testés avec OrcaSlicer **2.4.2**. Le paramètre `chamber_minimal_temperature` utilisé dans le start G-code nécessite **OrcaSlicer 2.4.1 minimum**.

### Nouveautés

#### Machines
- **Namma ANA 300G** (buses 0.4 / 0.6 / 0.8) : la tête 1 utilise du filament, la tête 2 des granulés. Elle reprend la base de l'ANA 300, sans mode Copie / Miroir. La vignette est fournie.
- **Namma ANA 300 HT 0.8 nozzle** : les 3 profils process (0.24 Quality, 0.32 Standard, 0.32 Strength) et les 24 filaments HT qui la ciblaient deviennent utilisables.
- **Namma ANA 600 1.0 nozzle** : elle est désormais déclarée et chargée. Elle hérite de `fdm_ana_common` (2 têtes, G-code ANA), comme les autres ANA 600.

#### Filaments
- **Namma Granulé** (ANA 300G, buses 0.4 / 0.6 / 0.8), sur base PETG : flow 0.7, débit max 15 mm³/s, pressure advance 0.04, buse 240 °C (plage recommandée 190 à 275 °C), retrait XY 100 % (aucune compensation). C'est le filament par défaut de la tête 2.
- **Namma N-Soluble 90 / 111 / 150**, en remplacement de N-Soluble :

  | Profil | Buse | Ventilation | Plateau | Chambre |
  |---|---|---|---|---|
  | N-Soluble 90 | 230 °C | 80 % | 70 °C | — |
  | N-Soluble 111 | 240 °C | 40 % | 95 °C | 60 °C |
  | N-Soluble 150 | 285 °C | 10 % | 110 °C | 65 °C (90 °C sur ANA 300 HT) |

- **Profils 0.8 nozzle dédiés** pour les 20 matières de l'ANA 300, partagés avec l'ANA 300G 0.8 et la Lucy 300 0.8.
- **Une couleur par matière** (`default_filament_colour`), appliquée quand on choisit un filament. Les deux têtes des machines IDEX ont aussi des couleurs d'extrudeur différentes.

### Modifications

#### Process (toutes machines)
- **Jupe et bordure** : `skirt_loops` à 0, `brim_type` à `no_brim`.
- **Largeurs de ligne en % de la buse**, définies une seule fois dans `fdm_process_common` :

  | Ligne | Largeur |
  |---|---|
  | Default | 112.5 % |
  | First layer | 125 % |
  | Outer wall | = Default |
  | **Inner wall** | **125 %** |
  | Top surface | 80 % (100 % pour les EVA 0.96 / 2.00 / 2.40 mm) |
  | Sparse infill | 125 % |
  | Internal solid infill | 120 % |
  | Support / Bridge | 100 % |

- **Remplissage** : motif par défaut **Cubic** au lieu de Grid, et `minimum_sparse_infill_area` à 70 mm².
- **Épaisseur minimale du dessus et du fond** : 1 mm (Quality / Standard / Speed) et 1.5 mm (Strength).
- **Ponts** : `bridge_flow` et `internal_bridge_flow` à 1.35 sur tous les profils.
- **Supports activés par défaut** :

  | Réglage | Valeur |
  |---|---|
  | Type | Tree (auto) |
  | Style | Tree Hybrid |
  | Angle seuil | 40° |
  | Densité première couche | 100 % |
  | Parois de support | 1 |
  | Espacement du motif de base | 4 mm |
  | Interface | Rectilinear interlaced, espacement 0.25 mm |
  | Expansion | 2 mm |
  | Distance XY à l'objet | 0.5 mm |
  | Écart en première couche | 0.4 mm |

- **Tour de purge** : Prime volume à 40 mm³ au lieu de 100, Extra flow for purging à 150 % au lieu de 100 %.

#### Filaments
- **Température de chambre** (`chamber_minimal_temperature` = `chamber_temperature`), limitée à 65 °C, ou 90 °C sur l'ANA 300 HT :

  | Matière | Autres machines | ANA 300 HT |
  |---|---|---|
  | ABS, ABS-INDUS, ASA | 65 °C | 65 °C |
  | PC | 65 °C | 80 °C |
  | PPA CF | 65 °C | 80 °C |
  | PPS CF | 65 °C | 90 °C |
  | PAHT CF | 60 °C | 60 °C |
  | PEEK, PEI | — | 90 °C |
  | Autres matières | 0 | 0 |

  `activate_chamber_temp_control` est à 0 : la chambre est gérée par la macro de démarrage, sans `M191` d'OrcaSlicer.
- **BVOH, PVA, Soluble** : « Matériau soluble » et « Filament de support » sont cochés.
- **PEEK, PEI** : ventilation de 10 à 40 %, vitesse d'impression minimale 5 mm/s.
- **Tous les filaments** : « Don't slow down outer walls » est activé.
- **Max volumetric speed (ANA / Lucy)**, adapté à la Mosquito, à l'extrudeur LGX Pro et à une buse en acier trempé :

  | Matières | Débit |
  |---|---|
  | PLA, PLX, ABS, ABS-INDUS, ASA, PETG, PETG-CF / GF / GF UV / ESD, EASY FOOD, EASY V0 | 20 mm³/s |
  | PC, PAHT CF, PPA CF, PPS CF, PEEK, PEI | 10 mm³/s |
  | PVA, BVOH, Soluble 90 / 111 / 150 | 15 mm³/s |
  | TPU | 3 / 4 / 5 mm³/s en buse 0.4 / 0.6 / 0.8 |

  La valeur par défaut de `fdm_filament_common` passe de 5 à 20 mm³/s. Les EVA 3DF05 héritent des mêmes valeurs, sauf le TPU qui reste à 3.5. Les EVA grosses buses gardent 75.

#### Machines / G-code
- **Limites de hauteur de couche** : le minimum est à 0.08 mm sur toutes les machines. Il était à 0.016 ou 0.024 mm sur les buses autres que 0.4, ce qui n'est pas imprimable. Le maximum en buse 0.4 passe de 0.30 à 0.32 mm. Les autres buses restent à 80 % de leur diamètre.
- **Start G-code ANA et Lucy** : le paramètre `C` (température minimale de chambre) est passé à `start_print_ANA.g` / `start_print_Lucy.g`. Sur les ANA, c'est le maximum des têtes **réellement utilisées** dans l'impression.
- **Modes Copie / Miroir (ANA 300, ANA 300 V2)** : `X` / `Y` (coin minimum de la première couche) sont passés à la macro pour la ligne de purge.
- **End G-code EVA** : extinction du plateau et de la chauffe de chambre en fin d'impression.
- **Filaments par défaut** :
  - ANA 300 HT : N-ABS + **N-ASA** ;
  - ANA 300G : N-ABS + Granulé ;
  - `default_materials` des modèles couvre maintenant toutes les buses. Les profils par défaut sont ainsi cochés à la configuration et ne sont plus remplacés par Generic PLA / ABS.

### Corrections
- **Identifiants uniques** : nouveaux `setting_id` pour l'ANA 300 0.8 (`NMANA30008`), l'ANA 300 HT 0.4 / 0.6 (`NMANA300HT04/06`) et les EVA 500 (`NMEVA500…`). Nouveaux `model_id` des EVA 500 (`EVA500…`), qui étaient partagés avec les EVA 1000.
- **Buse en acier trempé** (`hardened_steel`) déclarée sur toutes les machines, au lieu du laiton.
- **Températures de ramollissement** : TPU à 60 °C (la valeur était vide), N-Soluble 90 / 111 / 150 à 90 / 111 / 150 °C (au lieu de 203).
- **N-PPS CF** : plage de buse recommandée jusqu'à 350 °C (elle s'arrêtait à 320 alors que la buse est à 330), et type renommé `PPS-CF`.
- **N-ASA** : ventilation de 15 à 50 % alignée sur l'ABS (elle était à 0 %).
- **Nettoyage** : suppression de 4 bases jamais utilisées (`fdm_process_common_lucy_ana`, `fdm_process_single_0.20`, `fdm_process_single_0.40_nozzle_0.8`, `fdm_machine_common`).
- **Bases machine** : `nozzle_diameter` contient une valeur par extrudeur (ANA / EVA : 2, Lucy : 1). Avant, il contenait la liste des buses, ce qui décrivait une machine à 3 ou 5 têtes.
- **ANA 600 1.0** : `nozzle_diameter` était mal formé (`"1.0,1.0"`), le filament par défaut `Generic PLA @System` était inexistant, et il manquait la hauteur de couche max (0.8) et le profil process par défaut.
- **Lucy 300 0.8** : elle n'avait aucun filament compatible. Elle partage maintenant les filaments ANA 300 0.8.
- **EVA 0.96 / 2.00 / 2.40 mm** : correction des erreurs de découpage « Too small line width » et `Flow::with_spacing()`, avec le dessus à 100 %.
- **Clé invalide** `chamber_minimal_temperatures` dans `fdm_filament_common` : remplacée par les clés correctes.
- **Allègement des profils** : 1 564 lignes qui répétaient la valeur héritée sont supprimées (`filament_vendor`, `enable_pressure_advance`, vitesses…). 23 valeurs communes à tous les enfants d'une base sont remontées dans la base. Le total passe de 9 856 à 8 144 lignes (-17 %), et la configuration effective des 567 profils sélectionnables est strictement identique.
- **Formatage** : tous les JSON passent à une ligne par paramètre, en UTF-8 sans BOM. Le contenu est inchangé.

### Installation / à savoir
- **Installation / mise à jour** (version `01.01.00.00`) : OrcaSlicer fermé, dézipper le bundle et copier `Namma.json` et le dossier `Namma/` dans `C:\Program Files\OrcaSlicer\resources\profiles\` (droits administrateur, remplacer les fichiers existants). Au démarrage suivant, OrcaSlicer installe automatiquement la nouvelle version. Ensuite, *Aide → Assistant de configuration* pour cocher les machines, buses et filaments voulus.
- **Points en attente de tests** (pression d'avance, flow ratio…) : voir `A_tester.md`.
- **Vignettes** : elles sont fournies dans le dossier `Namma/` et s'installent avec lui.
- **Première sélection d'une machine** : OrcaSlicer peut proposer *Generic PLA* sur la tête 1. Choisir le filament Namma une fois ; il est ensuite mémorisé.
- **Granulé** : OrcaSlicer ne peut pas réserver un filament à une seule tête. Sur l'ANA 300G, il faut choisir Granulé sur la tête 2.
