# Tiles' Privacy Policy

## BIND_DEVICE_ADMIN permission
Required to use the **lock tile to securely lock the device** or the **camera lock to disable the cameras** by using the Android Device Administration API. (https://developer.android.com/guide/topics/admin/device-admin.html)

android:permission="android.permission.BIND_DEVICE_ADMIN" (https://developer.android.com/reference/android/Manifest.permission.html#BIND_DEVICE_ADMIN)

The lock tile and the camera lock tile will prompt the user to enable the device administartor if deactivated.
Once the device administrator is enabled the lock tile can be used to securely lock the device and the camera lock tile to lock the camera.
If users do not enable the device admin app, it remains on the device, but in an inactive state and the lock tile won't execute any action.

**Prompt:** To allow the tile to lock the device, please open settings and activate it as device administrator.

**Description:** Allow the lock tile to lock the device.

**Device administrator activated state summary:** Device administrator activated.

**Device administrator activate state message:** If activated, the lock tile will be allowed to lock the device.

**Device administrator deactivated state summary:** Device administrator deactivated.

**Device administrator deactivate state message:** If deactivated, the lock tile won't be allowed to lock the device.


**Device Administration on Google Developers web site**
https://developer.android.com/guide/topics/admin/device-admin.html

**android.permission.BIND_DEVICE_ADMIN on Google Developers web site**
https://developer.android.com/reference/android/Manifest.permission.html#BIND_DEVICE_ADMIN
