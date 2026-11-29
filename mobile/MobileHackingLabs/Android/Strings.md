# Strings

## Static Analysis

After decompiling the APK, I noticed that `Activity2` is exported in the Android manifest.

![Android manifest](../../../images/mobile/mobilehackinglab/strings/android-manifest.png)

Analyzing the `Activity2` `onCreate` method, I discovered that the `getFlag()` method from the native library `libflag.so` is called after some checks.  

- **Check1  - Line 34**: code is checking the action from the calling intent is "android.intent.action.VIEW" and that u_1 value from shared preferences matches the value from the cd() function.
- **Check2 - Line 36**: data URI from the intent is checked to have "mhl" as scheme and "labs" as hostname. URI has to be in the form of "mhl://labs/someotherdata"
- **Check3 - Line 37-39**: some Base64 value after the hostname is expected.
- **Check4 -Line 43**: the decoded value from line 37 is matched against some AES encrypted value; if the values match, the `getFlag()` method from `libflag.so` is called.

![getFlag()](../../../images/mobile/mobilehackinglab/strings/get_flag.png)
  
## Passing Checks and Getting Flag

In the `MainActivity` I noticed that shared preferences are initialized by the `KLOW()` method.  
![KLOW()](../../../images/mobile/mobilehackinglab/strings/klow.png)

This method will set the correct values `Activity2` is expecting in Check1 (`u_1 == cd()`).   Since `KLOW()` it's never executed by the application, I've forced its execution with the following Frida snippet:  
﻿  
![KLOW() executed from Frida](../../../images/mobile/mobilehackinglab/strings/klow_frida.png)
  
Encryption key and IV used to encrypt/decrypt the secret for the **Check4** are hardcoded, so the decrypted value for `bqGrDKdQ8zo26HflRsGvVA==` is `mhl_secret_1337`:  

![decrypt secret](../../../images/mobile/mobilehackinglab/strings/decrypt-secret.png)

In order to pass all checks and execute `getFlag()`, an ad-hoc intent is created with the following command:  

```shell
adb shell am start -n "com.mobilehackinglab.challenge/com.mobilehackinglab.challenge.Activity2" -a "android.intent.action.VIEW" -d "mhl://labs/bWhsX3NlY3JldF8xMzM3"  
```

where `bWhsX3NlY3JldF8xMzM3` is the Base64 encoding for `mhl_secret_1337`. A "Success" toast is obtained but no flag.﻿  

![Success Toast](../../../images/mobile/mobilehackinglab/strings/success_toast.png)
﻿  
﻿Decompiling  `getFlag()` function in `libflag.so`, I noticed that the function returns the string "Success" but it performs some obfuscated operations in memory:  
﻿﻿  
﻿![getFlag() in libflag.so](../../../images/mobile/mobilehackinglab/strings/get_flag_libflag.png)
﻿  
﻿Knowing the flag is in the form MHL{...}, a pattern search in memory is done using the following Frida snippet:  
﻿
﻿![Frida solution](../../../images/mobile/mobilehackinglab/strings/frida_solution.png)
﻿  
﻿**Note**: attaching to `Toast.makeText` so it's sure the flag is present in memory since it's ran after `getFlag()`.  
﻿  
﻿Frida output is the following:  
﻿
﻿![Frida output](../../../images/mobile/mobilehackinglab/strings/frida_output.png)

Flag is `MHL{IN_THE_MEMORY}`.