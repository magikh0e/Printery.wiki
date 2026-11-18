## Is it really free?

Yes. GPL-3.0, no account, no ads, no paid tier. If it's saved you a failed print, there's a [Buy me a beer](https://buymeacoffee.com/magikh0e) link, and bug reports help just as much.

## Does anything get uploaded?

No. The app makes no network requests at all, except to a printer on your own network if you send it a file. It works on a machine that has never been online. Your index lives on your machine.

The website around the app is different. It uses Cloudflare Web Analytics to count page views, without cookies, so I can see what breaks and which pages people actually read. The app page at `/app/` has a stricter security policy that blocks that, so nothing you do in the app is counted.

## Why was it renamed from PrintVault?

Five other things were already called PrintVault, including a paid Windows app doing nearly the same job. Same project, same app. Your library, tags, notes and history carried over, it updated in place, and old links redirect. Some names on disk still say PrintVault on purpose; [[Installing]] explains why.

## Does it work with resin files?

Yes. `lys`, `chitubox`, `supported`, `presupported` and `unsupported` folders are all treated as packaging, so a typical resin pack collapses into one entry instead of four.

## Will it cope with thousands of models?

It draws the grid in pages rather than all at once, and reads archives by their index instead of unpacking them, so listing a 200 MB zip takes a fraction of a second. The slow part of a first scan is drawing previews, which you can put off.

## Can I slice or edit profiles from inside it?

No, and I don't plan to. It hands files to the slicer you already have and reads the gcode that comes back. Slicing properly means printer, filament and process profiles, which is a whole application your slicer already does better.

## Can I use it on two computers?

Yes, each with its own index. Export a backup on one and import it on the other. See [[Backups and moving machines]].

## Why is there a browser version and a desktop one?

They're the same file. The browser version needs nothing installed. The desktop one remembers folder access, is much faster on big or networked libraries, opens 7z and more zip formats, and can start your slicer and talk to your printer.

## Can I host it myself?

Yes, it's one HTML file. See [[Building from source]].
