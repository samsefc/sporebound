# Cahier des Charges — Projet *SPOREBOUND* *(nom de code)*

> **Pitch en une phrase :** Un jeu de plateforme-action 2D organique sombre et ultra-exigeant, taillé pour la **Steam Deck**, où le sol est optionnel : tu enchaînes **pogo sur ennemis** (*Hollow Knight*) et **parades aériennes** (*Nine Sols*) contre la montre, dans des épreuves chirurgicales et une séquence d'évasion continue (*Metroid 2D*), avec une difficulté modulable à la carte.

---

## 1. Piliers de Design

1. **La plateforme EST le combat** : on ne « farm » pas des PV sur des ennemis — les ennemis, projectiles et pièges servent de tremplins, de resets et d'accélérateurs.
2. **Lisibilité chirurgicale dans le noir** : ambiance cavernes organiques sombres, mais **zéro ambiguïté** sur ce qui est solide, pogoable, parable ou mortel (même sur l'écran 7" de la Steam Deck).
3. **Flow instantané & zéro friction** : mort → respawn en `< 200 ms`, bouton de redémarrage instantané en un clic, zéro temps de chargement entre deux essais.
4. **Difficulté choisie et infinie** : accessible en difficulté de base pour apprendre les parcours, puis scalable à l'extrême via des **Pactes de difficulté** cumulables et des rangs chronométrés.

---

## 2. Boucle de Mouvement & *Game Feel*

### Diagramme de la boucle aérienne

```mermaid
flowchart LR
    A["Saut / Wall-Jump"] --> B["Dash aérien (1 charge)"]
    B --> C{"Contact aérien"}
    C -->|"Frappe bas sur cible Cyan"| D["POGO : Rebond + Reset Dash"]
    C -->|"Parry timing sur cible Or"| E["AIR PARRY : Hitstop + Super Boost + Reset Complet + Bonus Chrono"]
    D --> B
    E --> B
    C -->|"Impact Rouge / Chute"| F["Mort instantanée (<200ms respawn)"]
```

### Paramètres physiques cibles *(référence 60/90 FPS, échelle 1 tuile = 32 px)*

| Mécanique | Spécification | Pourquoi c'est crucial |
| :--- | :--- | :--- |
| **Course au sol** | Vitesse max `320 px/s`, accélération très vive (`0.06 s`), arrêt quasi-net (`0.05 s`) | Précision millimétrée sur les micro-plateformes |
| **Saut variable** | Hauteur min `2.2` tuiles / max `4.2` tuiles (relâcher coupe la montée à `50%`) | Permet de doser chaque trajectoire sous plafond bas |
| **Gravité asymétrique** | Chute `1.45×` plus rapide que la montée, vitesse terminale plafonnée (`620 px/s`) | Sensation « lourde et nerveuse » à la *Hollow Knight* |
| **Aides invisibles** | *Coyote Time* `100 ms`, *Jump Buffer* `120 ms`, *Corner Correction* `4 px` sur les rebords | Élimine les morts frustrantes sans réduire la difficulté |
| **Wall-Slide & Wall-Jump** | Glissade lente contrôlée (`110 px/s`), impulsion diagonale franche + reset d'inertie | Indispensable pour les cheminées verticales |
| **Dash directionnel** | 8 directions (ou 4/horizontal + diagonal), durée `140 ms`, distance `4.5` tuiles, `1` charge aérienne | Sert à corriger une trajectoire ou foncer sur une cible |
| **Pogo (Frappe bas)** | Hitbox généreuse sous le joueur, propulsion verticale fixe (`3.6` tuiles), **réinitialise le Dash**, *hitstop* `35 ms` | Cœur du gameplay *Path of Pain* |
| **Air Parry (*Nine Sols*)** | Fenêtre active `140 ms`, cooldown raté `320 ms`. Si réussi : *hitstop* `65 ms`, invulnérabilité `200 ms`, **reset Dash + Saut**, gros boost directionnel (`4.8` tuiles) + **`+0.5 s` au chrono** | Récompense la prise de risque maximale |

---

## 3. Contrôles & Ergonomie Steam Deck

Cible matérielle : **Steam Deck (SteamOS / Linux x86_64)**, résolution native **1280×800 (16:10)**, compatible **60 Hz (LCD) et 90 Hz (OLED)**, 100% hors-ligne.

| Action | Manette Steam Deck (défaut) | Clavier (secours PC) | Retour Haptique (Deck) |
| :--- | :--- | :--- | :--- |
| Déplacement / Visée | D-Pad ou Stick gauche | Flèches / WASD | — |
| Saut | `A` | `Espace` / `Z` | — |
| Attaque / Pogo (Bas + Attaque) | `X` *(ou `RB`)* | `J` / `X` | Vibration courte légère (Pogo réussi) |
| Parade aérienne (Air Parry) | `LB` *(ou `B`)* | `K` / `C` | **Choc sec distinct** (Parry réussi) |
| Dash | `RT` *(ou `R2`)* | `Shift` / `L` | Micro-impulsion directionnelle |
| **Restart instantané** | `Select (View)` ou `Y` | `R` | — |
| Pause / Modificateurs | `Start (Menu)` | `Échap` | — |

> [!TIP]
> Prévoir un **remapping complet** des touches dans le menu Pause : les joueurs de *Hollow Knight* et *Nine Sols* ont souvent des préférences très fortes entre `D-Pad` et `Stick` ou entre `LB` et `RB`.

---

## 4. Direction Artistique & Lisibilité (« Organique Sombre Lisible »)

L'univers évoque un **sanctuaire souterrain bio-mécanique / fongique** en décomposition (racines, carapaces, spores lumineuses, brume profonde).

### Règle stricte des 3 couleurs de gameplay

Pour garantir une lecture instantanée à pleine vitesse sur écran 7 pouces, l'arrière-plan reste très sombre et désaturé, tandis que **seuls les éléments interactifs portent de la lumière vive** :

| Rôle visuel | Palette (Hex indicatif) | Utilisation |
| :--- | :--- | :--- |
| **Fond / Parallaxe (3 plans)** | `#0B0E14` → `#131A22` → `#1A242D` | Cavernes, racines lointaines, spores flottantes très douces |
| **Terrain solide** | `#232D36` + contour haut `#4A6572` | Plateformes et murs bien délimités (rim-light subtile) |
| **Joueur & Cibles POGO** | **Blanc / Cyan bioluminescent** (`#E8F9FF` / `#5CE1E6`) | Silhouette du héros, carapaces, lames, drones rebondissables |
| **Cibles AIR PARRY** | **Or / Ambre lumineux** (`#FFC857` / `#FF9F1C`) | Orbes d'énergie, attaques ennemies parables (avec flash pré-impact `180 ms` avant) |
| **Danger mortel pur** | **Cramoisi / Magenta acide** (`#FF2E63`) | Pics corrompus, lasers, corruption montante (ne jamais toucher) |

### Audio minimaliste à fort impact (SFX)
Même sans grosse bande-son au départ, **5 sons doivent être irréprochables** pour le timing :
1. **Pogo** : claquement chitineux sec + harmonique montante (monte en pitch sur les combos de pogo consécutifs).
2. **Air Parry réussi** : *clang* cristallin/métallique puissant + souffle grave (feedback immédiat de réussite).
3. **Pré-flash Parry** : petit *ping* aigu `150 ms` avant le tir/coup pour aider le timing à l'oreille.
4. **Dash** : sifflement bref.
5. **Chrono critique (< 5 s)** : battement sourd rythmé.

---

## 5. Boîte à Outils de Level Design (Bestiaire & Pièges V1)

Pas besoin de 50 ennemis : **6 entités combinables** suffisent à créer des parcours d'une richesse énorme.

1. **Drone Chitineux (Cyan)** : ennemi volant stationnaire ou en patrouille linéaire. **Pogoable à l'infini** (légèrement repoussé puis revient en place).
2. **Spore-Sentinelle (Or)** : organisme accroché aux murs/plafonds qui tire à cadence régulière un **orbe doré lent** qu'on peut **parer en plein vol** pour traverser un gouffre.
3. **Roue d'Épines (Cyan + cœur sombre)** : piège rotatif façon *White Palace* — mortel si touché avec le corps, **pogoable** par le dessus.
4. **Capuchon Fongique Fragile** : plateforme organique qui tremble et s'effondre `0.45 s` après contact (réapparaît après `2.5 s`).
5. **Porte-Sphincter Chronométrée** : s'ouvre en frappant un bulbe ou en passant un checkpoint, puis se referme progressivement → force la vitesse.
6. **Marée Corrompue (Rouge)** *(Mode Évasion)* : mur/sol de corruption qui monte ou poursuit le joueur en continu.

---

## 6. Modes de Jeu & Contenu de la V1

### A. Salle de Calibrage (Le Sanctuaire)
- Zone sans chrono ni mort punitive avec 1 drone, 1 sentinelle, 1 mur à wall-jump et 1 roue d'épines.
- Permet de tester la physique, le remapping manette et les sensations en 30 secondes.

### B. Mode Épreuves (*Gauntlets* chronométrés — 5 parcours en V1)
Chaque parcours dure entre **25 et 75 secondes**, avec **4 paliers de médaille** (Bronze / Argent / Or / **Rang S+**) et un **fantôme** de ton meilleur run :
1. **Épreuve 01 — « Les Racines »** *(25–35 s)* : sauts précis, wall-jumps et premiers pogos sur drones.
2. **Épreuve 02 — « L'Essaim »** *(35–45 s)* : long gouffre sans sol, traversée uniquement par enchaînements Pogo + Dash.
3. **Épreuve 03 — « L'Éclat »** *(35–45 s)* : introduction des Sentinelles et de l'**Air Parry** pour gagner de la hauteur et du temps.
4. **Épreuve 04 — « La Fosse des Lames »** *(45–60 s)* : inspiration directe *Path of Pain* (roues d'épines, plateformes fragiles, portes chronométrées).
5. **Épreuve 05 — « Le Cœur Vide »** *(60–75 s)* : examen final combinant toutes les mécaniques à haute vitesse.

### C. Mode Évasion (*The Ascent* — façon fin de *Metroid*)
- Un **run continu de 2 à 3 minutes** qui traverse une tour/caverne verticale et horizontale pendant que la **Marée Corrompue** monte derrière toi + compte à rebours global.
- Des embranchements « Risque / Récompense » : chemin sûr plus lent vs raccourci aérien via **Air Parry** qui te fait gagner du temps.

---

## 7. Système de Difficulté Modulable (Les « Pactes »)

Avant de lancer n'importe quelle Épreuve ou le Mode Évasion, le joueur peut activer **0 à 6 Pactes cumulables** (inspiration *Hades* / *Hollow Knight Bindings*). Chaque Pacte actif augmente le **Niveau de Tourment** et le multiplicateur de rang :

| Pacte | Effet en jeu | Difficulté |
| :--- | :--- | :---: |
| **Carapace Fendue** | **1 PV** (mort au moindre dégât, zéro erreur) | +2 |
| **Souffle Court** | Chrono cible réduit de **-15%** (et Marée Corrompue `+15%` plus rapide) | +2 |
| **Lien du Vide** | Le **Dash ne se recharge plus au sol** — uniquement via Pogo ou Air Parry | +2 |
| **Sol Putride** | Toutes les plateformes normales deviennent fragiles (`0.6 s`) | +2 |
| **Essaim Furieux** | Cadence des tirs & vitesse des drones augmentées de `+25%` | +1 |
| **Sans Filet** | Tous les checkpoints intermédiaires sont supprimés | +3 |

> [!NOTE]
> Par défaut (0 Pacte), le joueur dispose de **3 PV** (un dégât te replace au dernier sol sûr avec une petite pénalité de temps, sauf chute mortelle), ce qui permet d'apprendre un parcours avant d'activer **Carapace Fendue** et **Sans Filet**.

---

## 8. Architecture Technique & Déploiement Steam Deck

### Stack recommandée : **Godot 4.3+ (GDScript)**
- **Pourquoi Godot ?** Gratuit, open-source, léger, physique 2D native ultra-précise, shaders 2D intégrés (pour la bioluminescence et la brume), gestion manette/haptique native, et **export Linux x86_64 natif** en un clic pour Steam Deck (+ export HTML5/Web en bonus).
- **Rendu V1** : 2D vectorielle / procédurale + shaders de glow/particules (garantit une DA cohérente et ultra-fluide à 90 FPS sans bloquer sur des centaines de sprites dessinés à la main).

### Arborescence du projet

```text
sporebound/
├── project.godot
├── autoload/
│   ├── GameState.gd          # Pactes actifs, records, fantômes, sauvegarde locale JSON
│   ├── AudioManager.gd       # SFX procéduraux / bank + variations de pitch
│   └── HapticsManager.gd     # Vibrations Steam Deck (pogo, parry, mort)
├── entities/
│   ├── player/               # Player.tscn, PlayerController.gd (machine à états propre)
│   ├── enemies/              # DroneChitineux, SporeSentinelle, OrbeParry
│   └── hazards/              # RoueEpines, PlateformeFragile, PorteChrono, MareeCorrompue
├── levels/
│   ├── Dojo.tscn
│   ├── Gauntlet_01..05.tscn
│   └── Escape_Ascent.tscn
├── ui/
│   ├── MainMenu.tscn         # Navigation 100% manette
│   ├── PactSelector.tscn     # Activation des 6 Pactes + affichage du rang
│   ├── HUD.tscn              # Chrono, PV, indicateur Dash/Parry, médaille visée
│   └── ResultScreen.tscn     # Temps, médaille, écart PB, bouton Retry immédiat
└── shaders/
    ├── biolum_glow.gdshader
    └── organic_fog.gdshader
```

### Déploiement sur Steam Deck (procédure simple)
1. Exporter le projet Godot avec le preset **Linux (x86_64)** → produit `Sporebound.x86_64` + `Sporebound.pck`.
2. Transférer le dossier sur la Steam Deck (via clé USB, Warpinator, ou SSH/SFTP en Mode Bureau).
3. Clic droit sur `Sporebound.x86_64` → **Ajouter à Steam**.
4. Retourner en **Mode Gaming**, lancer le jeu → manette reconnue nativement en 1280×800 à 60/90 FPS.

---

## 9. Plan d'Exécution (Feuille de route validée)

### Étape 1 — Prototype Web *(Validation du Game Feel)*
- **Livrable** : prototype HTML5 Canvas autonome jouable immédiatement dans le navigateur (clavier + **manette via Gamepad API**).
- **Contenu** : physique complète (saut variable, *coyote time*, *wall-jump*, *dash*, **Pogo** + reset dash, **Air Parry** + *hitstop* + bonus chrono), SFX synthétisés (Web Audio API), rendu organique sombre bioluminescent (règle des 3 couleurs), **Salle Dojo + 1 à 2 parcours *timed*** et aperçu des Pactes.
- **Objectif** : tester manette en main et calibrer la sensation de saut/pogo/parry avant de produire tout le contenu.

### Étape 2 — Première Version Jouable *(V1 Complète)*
- **Contenu** : ajout des **6 entités de level design**, des **5 parcours *Gauntlet*** progressifs, du **Mode Évasion** (Marée Corrompue + chrono global), des **6 Pactes cumulables**, des médailles (`Bronze` → `S+`), du fantôme du meilleur run et de la sauvegarde locale.
- **Objectif** : un jeu complet, rejouable et équilibré de bout en bout.

### Étape 3 — Vrai Prototype Natif Steam Deck *(Godot 4)*
- **Livrable** : projet **Godot 4.3+** reprenant les paramètres physiques validés, avec shaders bioluminescents, **vibrations haptiques natives Steam Deck**, UI 100% manette (1280×800 à 60/90 FPS) et export binaire **Linux `x86_64`** prêt à copier sur la Deck.

---

### Derniers détails optionnels (non bloquants)
- **Le nom** : *Sporebound* reste notre nom de code tant que tu n'en choisis pas un autre.
- **Les PV par défaut** : `3 PV` en normal + `1 PV` via le Pacte *Carapace Fendue* (modifiable en 1 ligne si tu préfères `1 PV` dès le départ).
