# Release 2.0. 
_September 27 2017_

* Target API 26 Android Oreo.
* Major perfomance and stability fixes.
* UI/UX partial rewrite.
* Add Activity tile (up to 5 tiles).
* Add Battery details tile.
* Add Invert color tile [*****].
* Add Memory tile.
* Add Mono audio tile [******].
* Add Notification light tile [******].
* Add Stopwatch tile.
* Add Up time tile.
* Application tile: remove logic to draw application icon, use tile icon (avoid geometrical anonymous opaque icons due to android guidelines).
* Cellular data tile: only allow devices with superuser priviliges to change cellular data tile.
* Cellular data tile: add action to open data usage.
* Density: tile: allow custom density.
* Files tile is now storage tile.
* Maps tile: allow any maps application to process the broadcasted action.
* Media volume tile: display media volume percentage as tile label.
* Orientation lock tile: add option to choose rotation.
* Screen on tile is now Caffeine tile.
* Shortcut tile: remove logic to draw application icon, use tile icon (avoid geometrical anonymous opaque icons due to android guidelines).
* Timer tile: add option to start or open timer.
* Remove sleep time tile.
* Add scheduled restart of tiles.
* Remove day night theme.
* Add white, dark, black and terminal (give it a go!) themes.
* Add Croatian localisation.
* Update localisations.
* Add adaptive icons.
* Update support libraries.
* Update awareness library.

[*****] ADB setup or superuser priviliges.
[******] superuser priviliges.