# Installation

Les paquets sont dans la [version 4.2.0](https://github.com/Postman78000/CDPlat-in3D/releases/tag/v4.2.0). Le fichier `SHA256SUMS.txt` donne leurs
empreintes de contrôle.

## Windows 10 et 11 (64 bits)

| Fichier | Usage |
|---|---|
| `CDPlat-in3D-4.2.0-win64-setup.exe` | Installation, avec droits administrateur |
| `CDPlat-in3D-4.2.0-win64-portable.zip` | Version portable : extraire, puis lancer `cdplayer.exe` |

Le setup n'est pas signé : Windows SmartScreen peut afficher un avertissement. Il demande le **pays**
(stations proposées en premier et langue des textes) et une **adresse e-mail de contact** pour la
recherche des pochettes en ligne.

## Debian 13 et Raspberry Pi OS

| Fichier | Système |
|---|---|
| `cdplat-in3d_4.2.0_arm64.deb` | Debian 13 ou Raspberry Pi OS 64 bits |
| `cdplat-in3d_4.2.0_armhf.deb` | Raspberry Pi OS 32 bits (Pi Zero W, Pi 1, et Pi 2 à 4 en 32 bits) |
| `cdplat-in3d_4.2.0_amd64.deb` | Debian 13, PC Intel ou AMD 64 bits |

```bash
sudo apt install ./cdplat-in3d_4.2.0_arm64.deb
cdplayer --fullscreen
```

L'installation pose les mêmes questions (pays, adresse de contact). Pour les modifier :
`sudo dpkg-reconfigure cdplat-in3d`.

Sur Raspberry Pi sans session graphique, l'interface peut écrire directement à l'écran :
`CDPLAT_IN3D_OUTPUT=framebuffer cdplayer`.

## Image de carte SD pour Raspberry Pi

Une image qui démarre directement sur le programme peut être construite depuis les sources (elle
n'est pas jointe aux versions) : voir
[le guide](https://github.com/Postman78000/CDPlat-in3D/blob/main/embarque/buildroot-rpi/README.md).
Elle ouvre SSH et FTP avec le compte `pi`, mot de passe `1234` : à n'utiliser que sur un réseau de
confiance.

## Android

Installer `CDPlat-in3D-4.2.0-android-arm64.apk` (autoriser l'installation depuis cette source). La version
Android n'a pas de lecteur de CD : elle propose les web radios et la musique.

Le style **Champagne** est affiché à l'installation ; voir [Les dix styles](Styles).
