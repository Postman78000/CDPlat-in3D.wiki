# Dépannage

| Symptôme | À essayer |
|---|---|
| L'afficheur reste noir | L'appareil est éteint : touche marche/arrêt |
| Pas de son | Roue crantée, **Sortie sonore** : choisir la sortie branchée (Linux) |
| Le CD n'est pas reconnu | `cd_probe` affiche la table des matières du disque ; sous Windows, une session Bureau à distance bloque l'accès au lecteur |
| Une station reste muette | Si elle est en AAC, le système doit avoir un décodeur AAC (sous Windows « N », installer le Media Feature Pack) |
| Pas de pochettes pour la clé USB | Saisir l'adresse e-mail de contact quand l'application la demande (source USB, après la mise en marche) |
| Le Raspberry Pi ne détecte pas une dalle tactile USB alimentée dès le démarrage | La brancher au Raspberry avant de mettre son alimentation |

Outils de diagnostic fournis : `cd_probe`, `usb_probe`, `webradio_probe`.

Pour signaler un problème ou demander une évolution :
[ouvrir une issue](https://github.com/Postman78000/CDPlat-in3D/issues/new/choose).
