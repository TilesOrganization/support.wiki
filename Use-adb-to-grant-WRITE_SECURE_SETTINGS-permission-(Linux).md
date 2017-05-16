Download the official package for your OS from the [Android Developer Web site](https://developer.android.com/studio/releases/platform-tools.html).

Open a terminal session and follow 3 steps:

**Check if the device is connected**  
Enter this command in a terminal session:
```
adb devices
```

_This is how the output should look like:_
![](https://github.com/TilesOrganization/support/blob/master/adb_process/adb_process_01.png)

**Grant WRITE_SECURE_SETTINGS permission**  
Enter this command in a terminal session:
```
adb shell pm grant com.rascarlo.quick.settings.tiles android.permission.WRITE_SECURE_SETTINGS
```

_This is how the output should look like:_
![](https://github.com/TilesOrganization/support/blob/master/adb_process/adb_process_02.png)

**Check granted and requested permissions**  
Enter this command in a terminal session:
```
adb shell dumpsys package com.rascarlo.quick.settings.tiles | grep permission
```

_This is how the output should look like:_
![](https://github.com/TilesOrganization/support/blob/master/adb_process/adb_process_03.png)
If you see **android.permission.WRITE_SECURE_SETTINGS: granted=true** in the install permissions list, you are done.

**SDK Platform Tools**  is available for Windows, mac and Linux [here] (https://developer.android.com/studio/releases/platform-tools.html)  

**WRITE_SECURE_SETTINGS** permission documentation is available [here](https://developer.android.com/reference/android/Manifest.permission.html#WRITE_SECURE_SETTINGS)

**Android Device Bridge (adb)** documentation is available [here] (https://developer.android.com/studio/command-line/adb.html)