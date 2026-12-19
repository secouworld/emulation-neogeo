# MAME

[Accueil](../../README.md) · [Hub emulateurs](https://github.com/secouworld/emulateurs/blob/main/README.md) · [Index](https://github.com/secouworld/emulateurs/blob/main/INDEX.md) · [Guides](https://github.com/secouworld/emulateurs/blob/main/docs/GUIDES.md)

> Fiche légale : aucune ROM, aucun BIOS, aucun lien vers des sources piratées. Utilisez uniquement du contenu dont vous possédez les droits.

## Présentation

- **Famille :** Arcade
- **Systèmes émulés :** Bornes d'arcade, ordinateurs et consoles historiques
- **Licence :** GPL-2.0+ / BSD-3-Clause (selon les fichiers) (à vérifier sur le dépôt avant redistribution)
- **Version :** toujours la dernière stable sur [la page Releases/Téléchargements](https://github.com/mamedev/mame) du projet officiel (non figée ici pour éviter les informations périmées)
- **Plateformes :** Windows, Linux, macOS

## Liens officiels

- Site : <https://www.mamedev.org/>
- Code : <https://github.com/mamedev/mame>

## Guide de configuration

1. Lancer une première fois pour générer `mame.ini` (`mame -createconfig`).
2. Les ROM doivent correspondre à la version du set MAME utilisé (non-merged, split ou merged).
3. Régler `rompath`, `artpath`, `samplepath` dans `mame.ini`.
4. Les `Inputs` se configurent via le menu Tab en jeu.

## Manettes

Brancher la manette avant de lancer l'émulateur, la mapper dans les paramètres d'entrée, puis enregistrer un profil. Voir [guide des manettes](https://github.com/secouworld/emulateurs/blob/main/docs/guides/manettes.md).

## Shaders et options

Commencer sans shader, puis tester mise à l'échelle entière, filtre CRT ou scanlines si l'émulateur le permet. Voir [guide des shaders](https://github.com/secouworld/emulateurs/blob/main/docs/guides/shaders.md).

## Dumper ses propres jeux et BIOS

Les ROM d'arcade que vous possédez peuvent être dumpées à partir de vos cartes ; voir [guide de dump](https://github.com/secouworld/emulateurs/blob/main/docs/guides/dumper-ses-jeux.md). Voir aussi le [guide de dump](https://github.com/secouworld/emulateurs/blob/main/docs/guides/dumper-ses-jeux.md) et le [guide BIOS](https://github.com/secouworld/emulateurs/blob/main/docs/guides/bios-firmware.md).

## Dépôt thématique

Voir [secouworld/emulation-arcade](https://github.com/secouworld/emulation-arcade).
