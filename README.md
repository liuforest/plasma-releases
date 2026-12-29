# Plasma is now Spectrin

This app goes on as **Spectrin**. The downloads are in [spectrin-releases](https://github.com/liuforest/spectrin-releases).

Plasma does not update to Spectrin by itself, because macOS sees another app. To install it, run this in Terminal:

```sh
curl -fsSL https://github.com/liuforest/spectrin-releases/releases/latest/download/install.sh | sh
```

Plasma keeps its notes in `~/Library/Application Support/Plasma`. Spectrin looks for them in `~/Library/Application Support/Spectrin`. To take them along, quit both apps, make a backup and copy the folder under the new name before you start Spectrin for the first time.

The versions of Plasma up to 0.146.0 stay here. There will be no new ones.
