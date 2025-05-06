## Required

> [!CAUTION]
> Please be sure to read the [**terms**](https://github.com/iamr0s/Dhizuku/blob/main/docs/TERMS.md) of use before using this application.

### Conditions for Use

Check for this:
- Android 5.0 or above
- Exist `android.software.device_admin` feature  
  Check: 
  ```
  adb shell 'pm list features | grep device_admin'
  ```
- Does not exist any users  
  Check:
  ```
  adb shell pm list users
  ```  
  Even if it is not displayed in the GUI, system apps (such as contact apps) may have accounts.  
  In this case, you will need to uninstall the app.

## How to enable

### ADB

```
adb shell dpm set-device-owner com.rosan.dhizuku/.server.DhizukuDAReceiver
```

### Shizuku

1. Turn on **rish** or **Sui**
2. Open **Dhizuku** app
3. Activate using **Shizuku**

### Other DO

This is used for device owner transfer purposes.

Please select: `com.rosan.dhizuku/com.rosan.dhizuku.server.DhizukuDAReceiver`