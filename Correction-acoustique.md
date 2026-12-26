# Correction acoustique de la pièce (EQ UMIK)

> **En préparation : cette fonction n'est dans aucune version publiée** et n'a pas encore été essayée
> avec un micro sur un Raspberry Pi. Ce qui suit décrit le travail en cours et peut changer.

Avec un micro de mesure **miniDSP UMIK-1**, l'appareil mesurera la pièce et corrigera les
résonances des graves. Elle est prévue pour le **Raspberry Pi seulement**.

## Principe

1. Le programme joue un balayage de 20 Hz à 20 kHz et l'enregistre avec le UMIK-1.
2. Il moyenne plusieurs positions du micro (cinq par défaut), corrigées par le fichier de
   calibration du micro.
3. Il calcule jusqu'à 10 filtres, de 30 à 1000 Hz, avec des gains limités à +3 dB.
4. La correction s'applique au CD, aux web radios et à la musique USB, avant l'égaliseur.

Les bosses des graves se corrigent bien ; les creux d'une pièce ne se comblent pas. Correction
active, le son n'est plus « bit-perfect ».

## Où en est le travail

| Étape | État |
|---|---|
| Filtres sur les trois sources | Écrits, testés sans matériel |
| Calcul de la correction | Écrit, testé sur une pièce simulée |
| Mesure avec le micro, par SSH | Écrite, **pas encore essayée** sur un Raspberry |
| Mesure depuis l'écran tactile | À faire |
| Essais et publication (version visée : 4.3.0) | À faire |

## Ce qu'il faudra

- Un Raspberry Pi et un UMIK-1.
- Le fichier de calibration **0°** de votre micro, téléchargé chez miniDSP avec son numéro de série,
  nommé `umik-cal.txt` et copié à la racine de la carte SD.
- Sur un Pi Zero 2 W avec un DAC USB : un concentrateur USB, de préférence alimenté, car la carte
  n'a qu'un port USB de données.
- Le volume de l'ampli au plus bas avant la première mesure.
