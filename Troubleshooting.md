## The browser version won't open my folder

It needs the File System Access API, which means Chrome, Edge, Brave or Opera. Firefox and Safari don't have it. It also has to be served over `https` or from `localhost`, so opening `index.html` straight off your disk with a `file://` path won't work either. The desktop app has neither limit.

## It says it lost the connection to a folder

A browser hands out a handle to a folder rather than a path, and that handle breaks if the folder is replaced underneath it. Sync clients like OneDrive and iCloud do that all the time. Your files are fine and your index is kept. Add the folder again to reconnect.

The desktop app stores real paths, so it doesn't have this problem.

## It asks for folder access every time

That's the browser, not a bug. Browsers forget the permission between sessions. The desktop app remembers.

## One model shows up as several entries

Almost always nested version or kit folders. `Model/Version A/Kit 1/part.stl` gives one entry per kit, because Printery treats the deepest folder holding printable files as the model. Packaging folders like `supported` or `stls` are seen through, but version and kit names aren't, because sometimes they really are separate prints. Searching the model name still finds every piece. If your layout groups badly, post it in [Discussions](https://github.com/magikh0e/Printery/discussions).

## The duplicates tab says zero

Exact matching uses checksums and files aren't hashed during a normal scan. Press **Hash files** on the Duplicates tab once. See [[Duplicates and quarantine]].

## A model has no preview

Its geometry couldn't be read. The **No preview** filter on the left lists them all. If a file opens fine in your slicer but has no preview here, I'd like a copy of it, or at least its name and where it came from, in [Issues](https://github.com/magikh0e/Printery/issues).

## The first scan is slow

Most of that time is drawing previews. Turn off **Generate previews during scan** under **Settings, Scanning** and they'll be drawn later. On a network share, the desktop app is much faster, since one call lists the whole folder instead of opening every file to learn its size.

## Windows SmartScreen or macOS won't run the installer

The builds aren't code signed. On Windows choose **More info**, then **Run anyway**. On macOS right-click the app and choose **Open** the first time. See [[Installing]].

## Two PrintVault entries in Installed apps on Windows

That happens when the `.msi` and the `.exe` have both been run on the same machine. They share a folder without knowing it. Back up first (**Settings, Export backup**), uninstall both, then install one of them fresh and import the backup.

## The desktop app never offers updates

It only checks at startup, and says nothing if that check fails, so it can't nag you over a flaky network. Go to **Settings, Updates, Check for updates**. That one always gives you an answer, including the reason if it couldn't reach the update server.

## Something else

Bugs go in [Issues](https://github.com/magikh0e/Printery/issues). Questions and odd folder layouts go in [Discussions](https://github.com/magikh0e/Printery/discussions). A screenshot and what you expected to happen helps more than anything.
