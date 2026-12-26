# Prise en main

Un seul appareil à l'écran, avec trois sources : **CD**, **RADIO** et **USB**.

<img src="images/champagne-cd.png" alt="Vue d’ensemble, style Champagne">

| Zone (style Champagne) | Rôle |
|---|---|
| Haut gauche | Choix de la source |
| Haut droite | Roue crantée (configuration) et marche/arrêt |
| Grand afficheur | Titre, artiste, album, pochette, spectre, progression |
| Droite | Liste des plages, mémoires des radios ou titres à suivre |
| Bas | Transport, fonctions, coupure du son et volume |

Les autres styles proposent les mêmes fonctions, placées à leur façon.

## Configuration (roue crantée)

Selon le système et la source, elle propose : le style de la façade, la rotation de l'écran, la
sortie sonore, le réseau Wi-Fi, le Bluetooth, la télécommande et les sources de la musique USB.

- **Sortie sonore** (Linux) : automatique, jack, DAC USB, DAC GPIO (I2S) ou HDMI.
- **Wi-Fi** (Linux) : choix du réseau à l'écran.

Sur Raspberry Pi, l'appareil s'arrête 5 secondes après l'extinction par la touche marche/arrêt.

## Paysage et portrait

La disposition suit la forme de l'écran ou de la fenêtre.

<img src="images/champagne-portrait.png" alt="Disposition en portrait" width="320">

## À la souris, au doigt ou au clavier

- **Cliquer ou toucher** une touche pour l'activer.
- **Appui long** sur une partie sans touche (fond ou afficheur) : choix du style.

| Clavier | Action |
|---|---|
| Espace | Lecture / pause |
| Ctrl+Tab | Source suivante |
| Ctrl+Q | Quitter |
| `+` et `-` | Volume |
| `M` | Coupure du son |
| Touches multimédia | Lecture, plage suivante ou précédente, arrêt |
