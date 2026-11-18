## Settings from your gcode

Printery reads sliced gcode and keeps what it finds: print time, filament in grams, layer height, nozzle, infill, material and the profile name. It understands PrusaSlicer, OrcaSlicer, Bambu Studio, Creality Print and Cura. Creality Print and Bambu Studio bury the gcode inside their `.3mf` project files, so it looks in there too.

If you slice something after opening it from Printery, it notices the new gcode when you come back to the window and indexes it without a rescan.

## Logging a print

When a print comes off the bed, log it. The form is already filled in from the gcode, so it's a couple of clicks, and six months later you can still see what you ran and whether it worked. Log it against a spool and the grams come off that spool.

## Slicers (desktop only)

A web page can't start programs, so this part is desktop only. Add as many slicers as you like in Settings and name them however makes sense to you. Opening a model then offers each one, which helps if you use a different slicer per printer.

## Printers (desktop only)

Printers that speak Moonraker (Klipper) or OctoPrint can be added in Settings with their address and key. Then you can send sliced gcode straight to the printer and watch the job from inside the app. This is the only time Printery talks to anything on the network, and it's only ever your own printer.

## The queue

The queue adds up grams and hours so you know whether you can finish something before you start it.

On the desktop, **Start** on a queued row opens the send window with the model and the printer already picked, and the row only shows as printing once the file has actually gone across. In the browser there's nothing to send to, so the button says **Mark printing** and does just that.

After that the row looks after itself. When the printer finishes, the print is logged with its real duration and filament, the grams come off the spool you chose when you queued it, and the row closes. A row for six copies counts down one print at a time, and a print that stops early doesn't count. You can still press **Done** yourself, which closes the whole row.

## What will it cost

The cost button on a model adds up filament and an hourly running cost for however many copies you're planning, and tells you whether the spool you picked has enough left on it.

## Things you wear

If what you're about to print goes on your head, [Headfit](https://printery.magikh0e.com/headfit.html) is a separate tool for checking the fit first. Build a head from three tape measurements, drop the helmet or mask in, and see where it clears and where it doesn't. Settings has a button that opens it.
