## Add a folder

Press **Add Folder** and pick the top of your print library. In the browser that asks permission to read that one directory and nothing else. The desktop app does the same thing without having to ask again next time.

Printery then walks the folder and builds an index. A first scan of a few hundred models takes a minute or two, and most of that is drawing a preview for each model. If you'd rather it finished fast and drew previews later, turn off **Generate previews during scan** under **Settings, Scanning**.

Nothing gets moved or renamed, and nothing leaves your machine.

If you just want to look around first, the demo at https://printery.magikh0e.com/app/?demo fills the app with an invented library. It runs in memory, can't see a real library in the same browser, and disappears when you close the tab.

## How it decides what a model is

A model is usually a folder, not a file. A download with eight STLs, a readme, two renders and the 3mf you sliced is one thing you printed, so it shows up as one card with all of those attached.

Folders that describe packaging rather than the thing itself are seen through: `supported`, `unsupported`, `presupported`, `stls`, `files`, `parts`, `lys` and `chitubox` attach to the model above them. That's why `Model/supported/32mm.stl` comes out as one entry rather than two.

A zip you never extracted is still a model. Printery reads what's inside without unpacking it, so its contents are searchable. The desktop app does the same with 7z.

The weak spot is deeply nested version and kit folders. `Model/Version A/Kit 1/part.stl` gives one entry per kit rather than one per model. Searching the model name still finds every piece, because folder names become tags. If your library is laid out like that, tell me in [Discussions](https://github.com/magikh0e/Printery/discussions), because real layouts are how this gets better.

## Finding things again

Search covers model names, tags, creators, file names, and the contents of zips you haven't extracted.

Tags describe a model, collections group them. Auto-tagging makes tags from folder names, but only folders holding more than one model, since a folder with one model in it is just that model's own folder.

To tag several at once, hold Ctrl (⌘ on a Mac) and click each one. A bar appears at the top with a button to edit them together.

The quick filters down the left are the ones I use most:

- **Never printed**, for the backlog you forgot about
- **Untagged**, for what still needs sorting
- **Archives**, for zips you haven't opened
- **No preview**, for models whose geometry couldn't be read

## Next

- Clearing out copies: [[Duplicates and quarantine]]
- Logging prints and sending to a printer: [[Slicers, printers and the queue]]
- Keeping your tags and notes safe: [[Backups and moving machines]]
