## What needs backing up

Your model files stay exactly where they are, and Printery never changes them. What it does keep is the index: tags, collections, notes, ratings, print history, spools and the queue. That lives in the app's own database on your machine, and it's the only part that can be lost.

Clearing site data in the browser clears that index, though not a single model. The desktop app and the browser keep separate indexes, even when they point at the same folder.

## Automatic backups

Both versions write a backup into your library on their own, in a `_PrintVault_backups` folder inside the first folder you added. Weekly by default, and they keep the last five. If nothing has changed since the last one, it skips it rather than writing the same file again.

You can change it to daily or off, or press **Back up now**, under **Settings, Backup**.

I put them in the library on purpose. A backup sitting next to the thing it describes gets copied wherever the library goes, and doesn't get lost in a Downloads folder.

## Exporting by hand

**Settings, Export backup** saves the same JSON file wherever you like. **Prints as CSV** exports your print log if you want it in a spreadsheet.

## Restoring, or moving to another machine

**Settings, Import backup** on the other machine, or in the other version.

The backup matches models by folder name and relative path, not by internal ids, so it works on a new computer, after re-adding the folder, or with the library on a different drive letter. You can even restore before you scan: the tags and notes wait in the database until the files turn up.

Backups exported under the old PrintVault name restore just the same.

## Two computers at once

That works, but each one keeps its own index. The files are shared already if the folder is. To carry tags and history across, export on one and import on the other.
