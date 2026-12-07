# ANDROID-OS : ta NumWorks devient un téléphone

**ANDROID-OS remplace l'écran d'accueil de la calculatrice NumWorks (n0110,
n0115 ou n0120) par l'écran d'accueil d'un téléphone** : icônes rondes, gros
widget de l'heure, barre de recherche, volet de notifications, tiroir
d'applis et quatre styles de couleurs façon Material.

![Aperçu de ANDROID-OS](docs/accueil.png)

<p align="center"><img src="docs/bureau.gif" alt="Navigation dans ANDROID-OS" width="480"></p>

> Au démarrage, quatre points de couleur rebondissent sur l'écran noir, puis
> « ANDROID-OS » apparaît.

## Ce que fait ANDROID-OS

### L'écran d'accueil (touche 1)

- **Le widget « En un coup d'œil »** : l'heure en grand (ou « Bonjour ! ») et
  le nombre de notifications.
- **8 applis** sur l'écran d'accueil, et **le dock** en dessous : Calculs,
  Grapheur, Python, Réglages.
- **La barre de recherche** : OK ouvre le tiroir d'applis.
- **OK sur une appli** : elle s'ouvre avec une **animation de cercle** qui
  part de son icône et remplit l'écran.

### Le volet de notifications (▲ depuis la première ligne, ou touche 3)

Il descend du haut de l'écran :

- **Réglages rapides** : Wi-Fi, Bluetooth, **Lampe**, Avion, Calme,
  Rotation. **La lampe allume pour de vrai la LED de la calculatrice en
  blanc** (elle s'éteint quand tu ouvres une appli).
- **Les notifications** : « Python : ta boucle tourne encore, while True
  depuis 3 h 12... », « Maman : T'as fait tes devoirs ? », « NumStore :
  nouveau jeu dispo »… OK pour les balayer une par une.

<p align="center"><img src="docs/volet.gif" alt="Le volet de notifications" width="480"></p>

### Le tiroir d'applis (touche 2)

Toutes les applis et **tes jeux `.nwa`**, 5 par ligne, sur une feuille qui
monte du bas de l'écran.

### Fond d'écran et style (touche 4)

Sauge, Lavande, Corail ou Océan : le fond d'écran, les sélections et le
widget changent de couleur.

## Images

| | | |
| --- | --- | --- |
| ![Démarrage](docs/boot_points.png) | ![Logo](docs/demarrage.png) | ![Dock](docs/dock.png) |
| ![Tiroir](docs/tiroir.png) | ![Volet](docs/volet.png) | ![Lampe](docs/lampe.png) |
| ![Notification balayée](docs/notif_effacee.png) | ![Ouverture](docs/ouverture.png) | ![Styles](docs/styles.png) |
| ![Lavande](docs/accueil_lavande.png) | ![Océan](docs/accueil_ocean.png) | |

## Touches

| Touche | Action |
| --- | --- |
| ◀ ▶ ▲ ▼ | se déplacer (▲ en haut : widget de l'heure, puis volet) |
| OK ou EXE | ouvrir l'appli, le tiroir, activer un réglage, balayer une notification |
| 1, 2, 3, 4 | Accueil, Tiroir, Volet, Style |
| Retour | fermer le tiroir ou le volet |

## Installation

### 1. Obtenir ANDROID-OS

Depuis juillet 2021, le code d'Epsilon (le logiciel de la NumWorks) n'est plus
sous licence libre. ANDROID-OS ne publie donc **aucun code ni aucun firmware
de NumWorks** : seulement un **patch** (`patches/android-os-epsilon.patch`) et
son propre code. Le firmware se compile à partir des sources officielles de
NumWorks, dans ton compte GitHub ou sur ton Mac.

**Sans rien compiler (Mac ou Windows)**

1. En haut de cette page : **Use this template** > **Create a new
   repository**, coche **Private** (obligatoire : la compilation refuse de
   tourner dans un dépôt public, pour que le firmware ne soit pas
   téléchargeable par tous).
2. Facultatif : ajoute tes jeux `.nwa` dans le dossier `games/` de ta copie
   privée (*Add file* > *Upload files*). Chaque jeu apparaît sur
   l'accueil.
3. Dans ta copie : onglet **Actions** > **Build ANDROID-OS** > **Run
   workflow**.
4. Environ 30 minutes plus tard (un firmware par modèle), en bas de la page
   de la compilation, télécharge **ANDROID-OS-Mac** ou **ANDROID-OS-Windows**
   et décompresse-le (deux fois pour la version Mac : GitHub met le zip dans
   un zip).

**En compilant sur ton Mac**

```bash
brew install make dfu-util libusb
brew install --cask gcc-arm-embedded
git clone https://github.com/derim00/android-os.git && cd android-os
./scripts/build-firmware.sh
```

Le script télécharge Epsilon au commit indiqué dans `EPSILON_COMMIT`,
applique le patch, compile, prépare les jeux de `games/` et remplit le
dossier `installer/`.

### 2. Installer sur la calculatrice

**Sur Mac**

1. Une seule fois : `brew install libusb dfu-util` (et
   `brew install --cask gcc-arm-embedded` pour ajouter d'autres jeux).
2. Double-clique sur **`Installer ANDROID-OS.command`** (la première fois :
   clic droit > **Ouvrir**). La page de l'installateur s'ouvre
   (http://127.0.0.1:8787).

**Sur Windows** (rien à installer : ni Python, ni pilote)

1. Décompresse **ANDROID-OS-Windows** (clic droit > *Extraire tout*).
2. Double-clique sur **`Installer ANDROID-OS.exe`** (si SmartScreen
   s'affiche : *Informations complémentaires* > *Exécuter quand même*).
   Laisse la fenêtre noire ouverte, ferme-la à la fin pour quitter.

**Ensuite, sur les deux**

3. Branche la calculatrice en USB et appuie sur **Reset** au dos : elle
   redémarre sur le système officiel.
4. Quand le voyant passe au vert, glisse tes jeux `.nwa` dans la page si tu
   veux, puis clique sur **Installer ANDROID-OS**.

Seul le **slot B** est écrit : le système officiel (slot A) n'est jamais
modifié.

## À savoir

- **Calculatrice** : NumWorks **n0110**, **n0115** ou **n0120**, logiciel
  officiel **26.4.1** dans le slot A. L'installateur choisit tout seul le
  firmware du modèle branché.
- **Un seul système dans le slot B** : ANDROID-OS remplace TEL AVIV OS, AERO-OS,
  PS5-OS… (et inversement). Les installateurs peuvent tourner en même temps
  (ANDROID-OS utilise le port 8787).
- **Heure** : la NumWorks n'a pas d'horloge interne ; va sur le widget de l'heure (▲ depuis la première ligne), OK, puis ▲▼ pour les heures et ◀▶ pour les minutes. Sans heure réglée, le widget dit « Bonjour ! ». L'heure, les notifications balayées et le style restent jusqu'au redémarrage.
- **Mode examen** : les jeux sont refusés, et Python, Éléments ou Équations
  suivent les règles de l'examen comme d'habitude.
- **Accents** : la police de la NumWorks n'a pas de lettres accentuées ; les
  textes s'affichent sans accents.
- **Home et On/Off** : le correctif du plantage Home / On-Off de Windows-OS
  est repris. Home ramène toujours à l'accueil.
- **Jeux** : seulement des applis `.nwa` dont tu as le droit de te servir, et
  uniquement dans ta copie privée : jamais dans un dépôt public.

## Comment c'est fait

| Fichier (dans le patch) | Rôle |
| --- | --- |
| `apps/home/ds/shell.cpp` | tout l'écran d'accueil : démarrage, widget, grille et dock, volet (réglages rapides, lampe sur la LED, notifications), tiroir, styles, animation de cercle |
| `apps/home/ds/base.inc` | la liste des applis et des jeux, l'horloge, les petits outils communs |
| `apps/home/ds/gfx.cpp` | rendu par bandes en RAM (repris de mes autres systèmes), images avec transparence, texte, formes arrondies, traits antialiasés |
| `apps/home/ds/gen_icons.py` + `iconlib.py` | dessine les icônes rondes des applis, le logo et les symboles des réglages rapides dans `ds_icons.h` |
| `apps/home/controller.cpp` | relie l'accueil à Escher et dessine les animations directement à l'écran |
| `escher/include/escher/palette.h`, `theme/light_theme.h` | la couleur de toute la calculatrice |
| `escher/src/run_loop.cpp` | animations : l'appli d'accueil peut demander une image toutes les 40 ms |
| `scripts/photos.py` | transforme la séance photo du simulateur (`DS_SHOTS=dossier`) en PNG et GIF |

## Licence

Le code de ANDROID-OS est sous licence **CC BY-NC-SA 4.0** (voir `LICENSE`).
Epsilon reste la propriété de NumWorks et n'est pas inclus dans ce dépôt.
Les icônes, les logos et les images sont des dessins originaux. ANDROID-OS est un projet de fan non officiel, sans lien avec Google ni avec NumWorks : il imite seulement le style d'un écran d'accueil de téléphone, sans aucun logo ni image officiels.
