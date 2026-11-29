# Face Props

Des lunettes, un chapeau ou d'autres accessoires qui suivent le visage, sous forme d'une **source Navigateur OBS**.
La détection du visage (MediaPipe Face Landmarker) tourne dans la page, sans plugin OBS.
La page charge MediaPipe et son modèle depuis Internet au démarrage.

## Lancer

```sh
./serve.sh          # → http://localhost:8000/
```

Ouvre l'adresse dans Chrome : un panneau permet de choisir la source, le rendu et les accessoires, puis
affiche l'**URL à coller dans OBS**.

Dans OBS : *Sources → + → Navigateur*, colle l'URL, et règle largeur et hauteur sur la résolution de la vidéo
(par ex. 1280 × 720). Pour régler la page dans OBS : clic droit → *Interagir*, puis touche **H** pour afficher le panneau.

## Sources

| `src`    | Quoi | Remarque |
|----------|------|----------|
| `webcam` | une caméra, y compris **la caméra virtuelle d'OBS** (`device=OBS`) | dans OBS, lancer OBS avec `--enable-media-stream` (voir plus bas) |
| `file`   | une vidéo posée dans `videos/` (`file=videos/clip.mp4`) | rien de spécial |

Caméra dans OBS sur macOS :
```sh
open -a OBS --args --enable-media-stream
```
Sous Windows : ajouter `--enable-media-stream` à la cible du raccourci d'OBS.

Avec la caméra virtuelle d'OBS, envoie dans la caméra virtuelle une scène qui **ne contient pas** cette page,
sinon la page se filme en boucle.

## Paramètres d'URL

| Paramètre | Valeurs | Défaut |
|-----------|---------|--------|
| `src` | `webcam`, `file` | `webcam` |
| `device` | partie du nom de la caméra | caméra par défaut |
| `file` | chemin relatif de la vidéo | — |
| `mode` | `composite` (vidéo + accessoires), `overlay` (accessoires seuls, fond transparent) | `composite` |
| `mirror` | `1`, `0` | `1` pour une webcam |
| `audio` | `1` = son de la vidéo | coupé |
| `props` | ids séparés par des virgules | tous |
| `faces` | nombre de visages suivis | `1` |
| `smooth` | lissage de 0 à 0.95 | `0.5` |
| `ui` | `1` = panneau visible | visible hors OBS |
| `bg` | `transparent` = fond transparent hors OBS | transparent dans OBS |
| `debug` | `1` = points du visage, nombre de visages, images/s | — |

## Ajouter un accessoire

Pose une image (PNG transparent ou SVG) dans `props/` et ajoute une entrée dans `props/props.json` :

```json
{ "id": "moustache", "label": "Moustache", "file": "moustache.png",
  "anchor": 164, "width": 0.6, "offset": [0, 0], "pivot": [0.5, 0.3] }
```

- `anchor` : `"eyes"` (milieu des yeux) ou le numéro d'un point du maillage MediaPipe (10 = haut du front,
  164 = sous le nez, 152 = menton).
- `width` : largeur de l'image en largeurs de visage.
- `offset` : `[droite, haut]` en largeurs de visage, dans le repère de la tête.
- `pivot` : le point de l'image (0–1) posé sur l'ancre.
