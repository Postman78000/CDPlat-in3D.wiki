# Installation

Les paquets sont dans la [pré-version 4.0.0](https://github.com/Postman78000/CDPlat-in3D/releases/tag/v4.0.0). Le fichier `SHA256SUMS.txt` donne leurs
empreintes de contrôle.

## Windows 10 et 11 (64 bits)

| Fichier | Usage |
|---|---|
| `CDPlat-in3D-4.0.0-win64-setup.exe` | Installation, avec droits administrateur |
| `CDPlat-in3D-4.0.0-win64-portable.zip` | Version portable : extraire, puis lancer `cdplayer.exe` |

Le setup n'est pas signé : Windows SmartScreen peut afficher un avertissement. Il demande le **pays**
(stations proposées en premier et langue des textes) et une **adresse e-mail de contact** pour la
recherche des pochettes en ligne.

## Debian 13 et Raspberry Pi OS 64 bits

```bash
sudo apt install ./cdplat-in3d_4.0.0_arm64.deb
cdplayer --fullscreen
```

L'installation pose les mêmes questions (pays, adresse de contact). Pour les modifier :
`sudo dpkg-reconfigure cdplat-in3d`.

Sur Raspberry Pi sans session graphique, l'interface peut écrire directement à l'écran :
`CDPLAT_IN3D_OUTPUT=framebuffer cdplayer`.

## Android

Installer `CDPlat-in3D-4.0.0-android-arm64.apk` (autoriser l'installation depuis cette source). La version
Android n'a pas de lecteur de CD : elle propose les web radios et la musique.

Le style **Champagne** est affiché à l'installation ; voir [Les dix styles](Styles).
