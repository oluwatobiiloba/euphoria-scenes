# Scenes for Euphoria

The gallery of [Euphoria](https://github.com/oluwatobiiloba/euphoria), classic music players as a live Mac wallpaper.
Euphoria reads it when someone opens **Scenes…** in its menu.

- `catalogue.signed` lists the scenes. Its first line is a signature, and the list has the fingerprint of every pack and
  preview. Euphoria accepts nothing that doesn't match, so these files can't be changed by hand.
- `packs/` holds the scenes as Euphoria downloads them, and `previews/` a picture of each.
- `scenes/` holds what they are made from: a `scene.json` and pictures. A scene only describes a player. It has no code.

`Tools/scene.sh` in Euphoria's repository checks a scene, packs it and adds it here, and `Tools/scenes.md` there
explains how to make one.
