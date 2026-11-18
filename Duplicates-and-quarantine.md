## The four tabs

Duplicates are really four different questions, so they get four tabs.

**Exact** means byte for byte identical, proven by SHA-256. One copy really is redundant. Files aren't hashed during a normal scan, because reading every byte of a big library is slow, so press **Hash files** once and the matches appear. If this tab says zero and you know you have copies, that's almost always why.

**Same name and size** is a strong hint that hasn't been proven yet. Hash them to be sure.

**Same model** is the same thing downloaded twice under different names, or the same part supported and unsupported. This one needs your judgement. Not everything in it is waste.

**Archives** are zip, 7z or rar files sitting next to the folder they were already extracted into. Usually safe to remove. Rar is a guess, because nothing in Printery can read one.

One thing to check before removing anything: if you keep a second copy of your library on a NAS or in a synced folder, both copies show up here as duplicates of each other. That's your backup working, not waste. Look at the paths first.

## Quarantine

By default, removing a duplicate or deleting a model doesn't destroy anything. The files move into a `_PrintVault_quarantine` folder inside your library, keeping their original paths, and scans skip that folder so they don't come back as new models. The folder kept the old name for the same reason the installers did.

**Settings, Show what is in quarantine** lists everything in there and puts files back where they came from. A restore refuses to overwrite anything that has taken the old path in the meantime.

When you're sure, you can empty that folder yourself, in your file manager.

## Deleting outright

You can switch to deleting outright in Settings. I'd leave it alone. Deletes then bypass the recycle bin entirely, because a browser has no way to use it, and Printery can't bring anything back. Removing several files at once asks you to type the word out for that reason.
