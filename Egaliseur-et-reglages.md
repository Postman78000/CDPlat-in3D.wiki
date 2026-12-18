# Égaliseur et réglages

## Égaliseur

La touche **EQ** ouvre un égaliseur à 31 bandes pour la source en cours.

<img src="images/windows-egaliseur.png" alt="Égaliseur à 31 bandes (fenêtre sous Windows)">

- **PLAT** remet toutes les bandes à zéro ; **ACTIF** met l'égaliseur en ou hors service.
- **STYLES** propose des réglages tout prêts (rock, pop, jazz, classique…).
- **ENREGISTRER** garde votre réglage, **LECTURE** le relit.

## Options de lancement

| Option | Effet |
|---|---|
| `--fullscreen` | Plein écran |
| `--source cd`, `radio` ou `usb` | Source affichée au démarrage |
| `--device <chemin>` | Lecteur de CD (`/dev/sr0`, `E:`) |
| `--lang fr` ou `en` | Langue |
| `--verbose` | Journal détaillé |

## Où sont vos données

| | Linux | Windows |
|---|---|---|
| Base (CD, bibliothèque, radios) | `~/.local/share/cdplat-in3d/cdplat.db` | `%LOCALAPPDATA%\CDPlat-in3D\data\cdplat.db` |
| Cache et journal | `~/.cache/cdplat-in3d/` | `%LOCALAPPDATA%\CDPlat-in3D\cache\` |

La base survit à la désinstallation.
