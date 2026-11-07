# Lab Setup
## Emulator Rooting (AVD)

Reference: [https://8ksec.io/rooting-an-android-emulator-for-mobile-security-testing/](https://8ksec.io/rooting-an-android-emulator-for-mobile-security-testing/)

1 - Prerequisites: Ensure that `platform-tools` and `emulator` folders in the Android SDK installation are included in the `$PATH`. This is needed in order to invoke the binaries `adb` and `emulator`.

2 - Create a new device using Android Studio's Device Manager.

3 - Disable Snapshots for a **Cold Boot**. 

4 - Cold Boot the device from the Android Studio's Device Manger or from command line with the following command:

```shell
emulator -avd <device name> -no-snapshot-load
```

5 - Download the latest `rootAVD` script:

```shell
git clone https://gitlab.com/newbit/rootAVD.git
```

6 - Run the following command to list all installed AVD system images:

```shell
./rootAVD.sh ListAllAVDs
```

7 - Launch the rooting process with the following command:

```shell
./rootAVD.sh <"ramdisk.img" image from the previous command output depending on the taget device API level>
```

8 - Follow the wizard. Generally the default options works fine.

8.1 - For some recent Android versions (like API 34), the standard patch might report `“Magisk Installed: N/A”` or fail to inject properly If the script output indicates Magisk wasn’t installed, you should rerun the command with the `FAKEBOOTIMG` option:

```shell
./rootAVD.sh <"ramdisk.img" image from the previous command output depending on the taget device API level> FAKEBOOTING
```

- The script will push a file (e.g. `fakeboot.img`) into the emulator’s `/sdcard/Download` directory.
- It will then display a message like _“Install/Patch /sdcard/Download/fakeboot.img and hit Enter when done”._ At this point, **do not press Enter yet.** Instead, go to the emulator, launch the **Magisk app**, and use the **Install -> Select and Patch a File** option. Navigate to `/sdcard/Download/` and select `fakeboot.img`. Magisk will patch the image and output a modified file. Usually it says “Output file is …”. Once Magisk finishes, return to the terminal and press Enter to let rootAVD continue.
- The script will then finish the installation, replace the AVD’s ramdisk with the patched version, and automatically reboot the emulator to apply changes. You should see a success message indicating Magisk is installed.

9 - Reboot the device (cold boot).

10 - Open the Magisk application and perform all the updates.

11 - Toggle superuser capabilities in the Magisk application.

Useful Magisk plugins:

- Burp Certificate Pinning: [https://github.com/pwnlogs/cert-fixer](https://github.com/pwnlogs/cert-fixer)
- Frida Server: [https://github.com/ViRb3/magisk-frida](https://github.com/ViRb3/magisk-frida)

```shell
> adb  shell
> magisk --install-module <module zip>
```

## Patch APK with frida gadget

Reference: [https://koz.io/using-frida-on-android-without-root/](https://koz.io/using-frida-on-android-without-root/)

## \[deprecated] Burp CA Installation

**On newer Android it's not possible to remount the filesystem - an alternative for installing Burp CA is to use magisk modules**.

Extract the certificate from Burp and convert it to PEM format:

```shell
openssl x509 -inform der -in BurpCA.cer -out BurpCA.pem
```

Rename the cert to the output of the following command:

```shell
echo $(openssl x509 -inform PEM -subject_hash -in BurpCA.pem | head -1 ).0
```

Copy and set right permissions to the cert:

```shell
adb root // if not already root
abd remount
adb push <cert name> /system/etc/security/cacerts/
adb shell "chmod 644 /system/etc/security/cacerts/<cert name>"
adb shell "reboot"
```