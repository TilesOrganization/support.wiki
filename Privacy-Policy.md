# Tiles' Privacy Policy

## BIND_DEVICE_ADMIN permission
Required to use the **lock tile to securely lock the device** or the **camera lock to disable the cameras** by using the Android Device Administration API. (https://developer.android.com/guide/topics/admin/device-admin.html)

The lock tile and the camera lock tile will prompt the user to enable the device administrator, if deactivated.

Once the device administrator is enabled the lock tile can be used to securely lock the device and the camera lock tile to disable the cameras.

**The device administrator can be activated and deactivated anytime to grant or revoke the device admin permission.**

The lock tile and the camera lock tile settings layouts both provide a switch to reflect the current state (enabled or disabled) of the device administrator. 

If the Device Administrator is disabled, tapping the switch opens the Android Device Administrator layout to ask to confirm.

If the Device Administrator is enabled, tapping the switch disables it.


**If the device administrator is disabled, the lock tile and the camera lock tile are not able to execute any action.**

***

### Lock tile
**Prompt:** To allow the tile to lock the device, please open settings and activate it as device administrator.

**Device administrator activated state summary:** Activated. The tile is allowed to lock the device.

**Device administrator deactivate state summary:** Deactivated. The tile is not allowed to lock the device.

***

### Camera lock tile
**Prompt:** To allow the tile to lock the camera, please open settings and activate it as device administrator.

**Device administrator activated state summary:** Activated. The tile is not allowed to lock the camera.

**Device administrator deactivate state summary:** Deactivated. The tile is not allowed to lock the camera.

***

**Device Administration on Google Developers web site**
https://developer.android.com/guide/topics/admin/device-admin.html

**android.permission.BIND_DEVICE_ADMIN on Google Developers web site**
https://developer.android.com/reference/android/Manifest.permission.html#BIND_DEVICE_ADMIN

