# **Version Name 2.1.7**
Version Code 54 - _June 15 2020_
* Bug and Stability fixes.
* Update localisations.
* Update libraries.

***

# **Version Name 2.1.6**
Version Code 53 - _June 04 2020_
* Stability fixes.
* Update Polish localisation.
* Major performance improvements.
* Bug fixes.

***

# **Version Name 2.1.5**
Version Code 52 - _April 01 2020_
* UI/UX edits.
* Activity tiles: add option to choose custom drawable.
* Application tiles: add option to choose custom drawable.
* Contact tiles: add option to choose custom drawable.
* Shortcut tiles: add option to choose custom drawable.
* Add private DNS tile.
* Faster app loading.
* Major performance improvements.
* Bug fixes.


***

# **Version Name 2.1.4**
Version Code 51 - _March 10 2020_
* Hot fix for app crashing on some devices (mostly Samsung...)


***

# **Version Name 2.1.3**
Version Code 50 - _March 9 2020_
* Caffeine tile rewrite (this should work on all devices, gotta love Android fragmentation mess).
* Minor UI/UX tweaks.
* Performance and stability improvements.
* Update localisations.


***

# **Version Name 2.1.2**
Version Code 49 - _March 2 2020_
* Add Dark Theme Tile (Android Q and +).
* Caffeine tile rewrite.
* Caffeine tile: add timeout option.
* Volumes tile dialog: add action to streams drawables to mute/unmute.
* Volumes tile dialog: add minus and plus drawable to lower/raise streams.
* Add option to choose tile on/off state drawables.
* Minor UI/UX tweaks.
* Performance and stability improvements.
* Initial Bengali localisation.
* Update localisations.


***

# **Version Name 2.1.1**
Version Code 48 - _January 23 2020_
* Camera Lock tile: disable on device running Android P+ (deprecated by Google https://developers.google.com/android/work/device-admin-deprecation).
* StreetView and Maps tiles: add support for background location (android Q+).
* Remove weather tile (deprecated by google https://developers.google.com/awareness/android-api/snapshot-api-overview).
* Performance and stability improvements.
* Minor UI/UX tunings.
* Minor changes for some drawables animations.
* Localisations: add South Korean.
* Localisations: add Ukrainian.
* Update localisations.


***

# **Version Name 2.1**
Version Code 47 - _November 20 2019_
* Target Android Q (API 29).
* Add battery settings tile (Feature request).
* Screenshot tile: add option to use accessibility service to take screenshot (API 28 and up) (Feature request).
* Sleep tile: add option to use accessibility service to put the device to sleep (API 28 and up) (Feature request).
* Change battery saving tile drawable (Feature request).
* Change state for some tiles: use state active/inactive only for tiles that reflect on/off states. Use state inactive for every other tiles (Feature request).
* Add turkish localisation.
* Performance and stability improvements.
* Minor UI/UX tunings.
* Minor changes for some drawables animations.
* Update localisations.
* Update build tools and support libraries.


***

# **Version Name 2.0.9**
Version Code 46 - _June 5 2019_
* Activity tiles: fix crash on some devices (samsung mostly ...).
* Input method tile: add write secure settings dependency to show input method picker while   the app is not in the foregroung.
* Performance and stability improvements.
* Minor UI/UX tunings.
* Update localisations.
* Update build tools and support libraries.


***

# **Version Name 2.0.8**
Version Code 45 - _December 11 2018_
* Activity tiles: add option for custom label.
* Performance and stability improvements.
* Minor UI/UX tunings.
* Update localisations.
* Update build tools and support libraries.

***

# **Version Name 2.0.7**
Version Code 44 - _August 6 2018_
* Performance and stability improvements.
* Minor UI/UX tunings.
* Update localisations.
* Update build tools and support libraries.

***

# **Version Name 2.0.6**
Version Code 43 - _June 21 2018_
* Performance and stability improvements.
* Minor UI/UX tunings.
* Tune some animations.
* Add Czech localisation. 
* Update localisations.
* Update build tools and support libraries.

***

# **Version Name 2.0.5**
Version Code 41 - _March 27 2018_
* Major performance improvements.
* Battery details tile: hook a shared preference change listener to change options at runtime.
* Ringer mode: new drawable and animation.
* Ringer mode: fix vibrate not being disabled on some devices.
* Ringer mode tile: action change ringer mode, change order to normal - priorities - vibrate.
* Cellular data tile: use su command to turn data on/off.
* Alarm tile: use off drawable if no alarm is set, use state inactive if not alarm is set.
* Add Norwegian localisation. 
* Add Polish localisation.
* Update localisations.
* Update build tools and support libraries.

***

# **Version Name 2.0.4**
Version Code 40 - _December 5 2017_
* Add Always on tile [*].
* Add Dice tile.
* Add Double-tap to check tile [*].
* Add Lift to check tile [*].
* Add Notification log tile.
* Clipboard dialog: add action to delete clipboard content.
* Awareness: improve APIs calls for Maps, Street View and Weather dialogs. 
* Reminder: fix crash while editing reminder with empty label field.
* Update localisations.
* Update build tools and support libraries.

***

# **Version Name 2.0.3**
Version Code 39 - _November 19 2017_
* Add option to star tiles.
* Add Network traffic tile.
* Add Restart active tiles tile.
* Themes: add Deep Orange, Deep Purple, Red, Teal themes (Light, Dark and Black).
* Localisations: update string resources.
* Settings: add links to wiki pages.
* Target SDK 27, Android 8.1.

***

# **Version Name 2.0.2.1**
Version Code 38 - _November 27 2017_
* Bug fix.

***

# **Version Name 2.0.2**
Version Code 37 - _October 11 2017_
* Add Camera lock tile.
* Activities tile: expose all installed packages.
* Immersive mode tile: reduce memory resources on Android Oreo devices.
* Immersive mode tile: add option to stop on sleep.
* Ringer mode tile: fix delay to update icon.
* Ringer mode tile: add option to choose ringer mode to toggle.
* Stopwatch tile: add option to keep device awake.
* Text tile: add image button to quickly copy all content to clipboard.
* Fix crash on boot on some devices.
* Fix tiles not being updated on boot on some devices.
* Tune some animations.
* Bug and stability fixes.
* Add Simplified Chinese localisation.
* Full Japanese localisation.
* Initial support for Turkish localisation.
* Update localisations.

***

# **Version Name 2.0.1**
Version Code 36 - _September 28 2017_
* Add Counter tile.
* Volumes tile: add option to open volume panel.

***

# **Version Name 2.0**
Version code 35 - _September 27 2017_

**To correctly apply all the new changes, please be sure to enter again the settings layout of any active tile and review all settings. Since some tiles have drastically changed, please be sure to enter again the android frameworks quick settings editing layout to let the system correctly detect and apply the modified components. Thanks for understanding.**

* Target API 26 Android Oreo.
* Major perfomance and stability fixes.
* UI/UX partial rewrite.
* Add Activity tile (up to 5 tiles).
* Add Battery details tile.
* Add Invert colors tile [*].
* Add Memory tile.
* Add Mono audio tile [**].
* Add Notification light tile [**].
* Add Stopwatch tile.
* Add Up time tile.
* Application tile: remove logic to draw application icon, use tile icon (avoid geometrical anonymous opaque icons due to android guidelines).
* Cellular data tile: only allow devices with superuser privileges to change cellular data tile.
* Cellular data tile: add action to open data usage.
* Density tile: allow custom density.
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
* Fix Telegram link (come and check it out!).



***
[*] ADB setup or superuser privileges.

[**] superuser privileges.