- Android 5.0 or above
- Exist `android.software.device_admin` feature.  
  Check: 
  ```
  adb shell 'pm list features | grep device_admin'
  ```
- Does not exist any users.  
  Check:
  ```
  adb shell pm list users
  ```