# Static Analysis

- [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF)
- [Semgrep Android Rules](https://github.com/mindedsecurity/semgrep-rules-android-security)
- [GDA - Android Reversing Tool](https://github.com/charles2gan/GDA-android-reversing-Tool)

Reverse Engineer APK:

```shell
jadx -d <absolute output path> <absolute target apk>

jadx -d <absolute output path> <absolute target apk> --deobf // Try de-obfuscate

apktool d <apk> // Get Dalvik Bytecode

apktool b <decompiled directory> -o <output apk> // Re-build Dalvik Bytecode
```

Sign an APK:

```shell
// Generate a new key in the specified keystore 

keytool -genkey -v -keystore my-release-key.keystore -alias alias_name -keyalg RSA -keysize 2048 -validity 10000

// Sign the apk with the keystore containing the generated key

jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.keystore <apk file> <alias>
```

Dump APK useful information:

```shell
aapt dump badging base.apk

aapt list -a base.apk
aapt list -a base.apk | grep minSdkVersion # Convert hex value to decimal with echo $((16#<hex value>))
```

Smali References:
 
 - [http://pallergabor.uw.hu/androidblog/dalvik_opcodes.html](http://pallergabor.uw.hu/androidblog/dalvik_opcodes.html)
 - [https://github.com/JesusFreke/smali/wiki/Registers](https://github.com/JesusFreke/smali/wiki/Registers)

## Manifest

### Main Activity 

Locate Main Activity in manifest, it's declared like following snippet:

```xml
<activity android:label="@string/app_name" android:name="com.package.MainActivity">
	<intent-filter>
		<action android:name="android.intent.action.MAIN"/>
		<category android:name="android.intent.category.LAUNCHER"/>
	</intent-filter>
</activity>
```

### Exported Components 

Locate exported activities, services, broadcast receivers, etc., having the `android:exported` set to `true`:

```xml
<activity android:exported="true" android:label="@string/title_activity_post_login" android:name="com.package.SomeExportedActivity"/>
```

Exported activity, service, broadcast receiver, etc.) can be launched by components of other applications:

- If `true`, any app can access the activity and launch it by its exact class name.
- If `false`, only components of the same application, applications with the same user ID, or privileged system components can launch the activity.

In API level 16 and lower the default value is `true`

Mitigation: Always explicitly set the `android:exported` attribute.

When an app targets Android 11 (API level 30) or higher and queries for information about the other apps that are installed on a device, the system filters this information by default.

When other applications are not visible to yours, use the `<queries>` tag in the manifest in order to make them visible ([reference](https://developer.android.com/training/package-visibility)):

```xml
<queries>  
    <package android:name="<target application package name>" />    
</queries>
```

**Note: an activity with an intent-filter is automatically exported by default !**

### HTTP Enabled

HTTP is enabled if the property  `android:usesCleartextTraffic` is set to `true`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest ...>
    <uses-permission android:name="android.permission.INTERNET" />
    <application
        ...
        android:usesCleartextTraffic="true"
        ...>
        ...
    </application>
</manifest>
```

If the application uses a separated network security configuration file specified by the property  `android:networkSecurityConfig`, check if that file has the property `cleartextTrafficPermitted` set to `true`:

```xml

<!-- AndroidManifest.xml -->
<?xml version="1.0" encoding="utf-8"?>
<manifest ...>
    <uses-permission android:name="android.permission.INTERNET" />
    <application
        ...
        android:networkSecurityConfig="@xml/network_security_config"
        ...>
        ...
    </application>
</manifest>

<!-- network_security_config.xml -->
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">...</domain>
    </domain-config>
</network-security-config>
```

### Intent Filters

Intent filters are used to declare the capability of an activity to respond to particular intents eventually requested explicitly or implicitly from other apps.
Intent filters are declared in the `<intent-filter>` tags:

```xml
<manifest ... >
...
	<application ...>
		<activityandroid:name="com.example.project.ComposeEmailActivity">
			<intent-filter>
				<action android:name="android.intent.action.SEND"/>
				<data android:type="*/*"/>
				<category android:name="android.intent.category.DEFAULT"/>
			</intent-filter>
		</activity>
	</application>
</manifest>
```

### Reference

Updated at: 29/04/2023

| Element                    | Parent                                                                                                    | Description                                                                                                                                                                                                                              |
| -------------------------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `<action>`                 | `<intent-filter>`                                                                                         | Adds an action to a filters intent.                                                                                                                                                                                                      |
| `<activity>`               | `<application>`                                                                                           | Declares a component of the activity.                                                                                                                                                                                                    |
| `<activity-alias>`         | `<activity>`                                                                                              | Declares an alias for the activity.                                                                                                                                                                                                      |
| `<application>`            | `<manifest>`                                                                                              | It is the application declaration.                                                                                                                                                                                                       |
| `<category>`               | `<intent-filter>`                                                                                         | Adds a category name to an intent filter.                                                                                                                                                                                                |
| `<compatible-screens>`     | `<manifest>`                                                                                              | Specifies each screen setting that the application supports.                                                                                                                                                                             |
| `<data>`                   | `<intent-filter>`                                                                                         | Adds a data specification to an intent filter.                                                                                                                                                                                           |
| `<grant-uri-permission>`   | `<provider>`                                                                                              | Specifies the subsets of application data that the parent content provider is allowed to access.                                                                                                                                         |
| `<instrumentation>`        | `<manifest>`                                                                                              | Declares an Instrumentation class that lets you monitor an application's interaction with the system.                                                                                                                                    |
| `<intent-filter>`          | `<activity>`<br>`<activity-alias>`<br>`<service>`<br>`<receiver>`<br>`<provider>`                         | Specifies what types of intents an activity, service, or broadcast receiver can respond to.                                                                                                                                              |
| `<layout>`                 | `<activity>`                                                                                              | Contains attributes that affect how an activity behaves in multi-window mode.                                                                                                                                                            |
| `<manifest>`               | `<activity>`                                                                                              | It is the root element of the AndroidManifest.xml file.                                                                                                                                                                                  |
| `<meta-data>`              | `<activity>`<br> `<activity-alias>`<br> `<application>`<br> `<provider>`<br> `<receiver>`<br> `<service>` | A name-value pair for an item of additional, arbitrary data that can be supplied to the parent component.                                                                                                                                |
| `<path-permission>`        | `<provider>`                                                                                              | Defines the path and required permissions for a specific subset of data within a content provider.                                                                                                                                       |
| `<permission>`             | `<manifest>`                                                                                              | Declares a security permission used to limit access to specific components or features of this or other applications.                                                                                                                    |
| `<permission-group>`       | `<manifest>`                                                                                              | Declares a name for a logical grouping of related permissions. This element doesn't declare a permission itself, only a category in which permissions can be placed.                                                                     |
| `<permission-tree>`        | `<manifest>`                                                                                              | Declares the base name for a tree of permissions.                                                                                                                                                                                        |
| `<profileable>`            | `<application>`                                                                                           | Specifies how profilers can access this application.                                                                                                                                                                                     |
| `<property>`               | `<activity>`<br>`<activity-alias>`<br>`<application>`<br>`<provider>`<br>`<receiver>`<br>`<service>`      | A name-value pair for an item of additional, arbitrary data that can be supplied to the parent component.                                                                                                                                |
| `<provider>`               | `<application>`                                                                                           | Declares a content provider component.                                                                                                                                                                                                   |
| `<queries>`                | `<manifest>`                                                                                              | Specifies the set of other apps that an app intends to interact with.                                                                                                                                                                    |
| `<receiver>`               | `<application>`                                                                                           | Declares a broadcast receiver.                                                                                                                                                                                                           |
| `<service>`                | `<application>`                                                                                           | Declares a service.                                                                                                                                                                                                                      |
| `<supports-gl-texture>`    | `<manifest>`                                                                                              | Declares a single GL texture compression format that the app supports.                                                                                                                                                                   |
| `<supports-screens>`       | `<manifest>`                                                                                              | Lets you specify the screen sizes your application supports and enable screen compatibility mode for screens larger than what your application supports.                                                                                 |
| `<uses-configuration>`     | `<manifest>`                                                                                              | Indicates the hardware and software features the application requires.                                                                                                                                                                   |
| `<uses-feature>`           | `<manifest>`                                                                                              | Declares a single hardware or software feature that is used by the application.                                                                                                                                                          |
| `<uses-library>`           | `<manifest>`                                                                                              | Specifies a shared library that the application must be linked against.                                                                                                                                                                  |
| `<uses-native-library>`    | `<application>`                                                                                           | Specifies a vendor-provided shared native library that the application must be linked against. This element tells the system to make the native library accessible for the package.                                                      |
| `<uses-permission>`        | `<manifest>`                                                                                              | Specifies a system permission that the user must grant for the app to operate correctly.                                                                                                                                                 |
| `<uses-permission-sdk-23>` | `<manifest>`                                                                                              | Specifies that an app wants a particular permission, but only if the app is installed on a device running Android 6.0 (API level 23) or higher. If the device runs API level 22 or lower, the app doesn't want the specified permission. |
| `<uses-sdk>`               | `<manifest>`                                                                                              | Lets you express an application's compatibility with one or more versions of the Android platform by means of an API level integer.                                                                                                      |


## Bypass Provider Restrictions

Reference: https://blog.oversecured.com/Gaining-access-to-arbitrary-Content-Providers/

Each time an Intent is passed in any way between apps on Android, the system automatically checks the flags `FLAG_GRANT_READ_URI_PERMISSION`, `FLAG_GRANT_WRITE_URI_PERMISSION`, etc.

When a content provider has the `android:grantUriPermissions` set to `true`, it could be possible to exploit an unsafe code that redirects user controllable intents, allowing to access restricted content providers.

An example of unsafe code is the following:

```java
public void onActivityResult(int requestCode, int resultCode, Intent evilIntent) {
	...
	setResult(resultCode, evilIntent);
}
```

## Backup

`adb backup` command can also be used for extracting application package backup as follows:

```shell
// get backup
adb backup <package name> 

// Extract backup*
dd if=backup.ab bs=1 skip=24 | python -c "import zlib,sys;sys.stdout.write(zlib.decompress(sys.stdin.read()))" > backup.tar

/// alternative using openssl
dd if=backup.ab bs=1 skip=24 | openssl zlib -d
```

Note:

- First 24 bytes contains the header of the backup, so they're skipped

**Warning** -  [adb backup is deprecated since Android 12](https://developer.android.com/about/versions/12/behavior-changes-12#adb-backup-restrictions):

```quote
For apps that target Android 12 (API level 31) or higher, when a user runs the adb backup command, app data is excluded from any other system data that is exported from the device.

If your testing or development workflows rely on app data using adb backup, you can now opt in to exporting your app's data by setting android:debuggable to true in your app's manifest file.
```

-`adb backup` on Android 12 only work if `targetSDK` is lower than 31 or the app is marked as `debuggable=true`.

For Android 12 or higher, create a backup as follows:

```shell
# Create the backup
adb shell bmgr enable true
adb shell bmgr transport com.android.localtransport/.LocalTransport
adb shell settings put secure backup_local_transport_parameters 'is_encrypted=true'
adb shell bmgr backupnow '<package name>'

# Copy and extract the backup
adb root 
adb pull /data/data/com.android.localtransport/files/1/_full/'<package name>' '<package name>.ab' 
tar xvf <package name>.ab
```

## LFI & Path Traversal

When dealing with WebViews with `WebSettings.setAllowFileAccessFromFileURLs(true)`, it could be possible to exfiltrate files using XHR requests to `file:///file_to_exfiltrate` abusing other vulnerabilities such as XSS.

The use of `getLastPathSegment()` from the `Uri` class without any validation or sanitization is unsafe as it could lead to path traversal by URL encoding the URI:

 - Example: `content://oversecured.ovaa.theftoverwrite/..%2F..%2F..%2Fdata%2Fdata%2Foversecured.ovaa%2Fshared_prefs%2Flogin_data.xml`

When using `intent.setData` with a URI with `file://` protocol, from Android Nougat a FileUriExposedException will be received; this could be overcame with the following code:

```java
// See: https://stackoverflow.com/questions/38200282/android-os-fileuriexposedexception-file-storage-emulated-0-test-txt-exposed
StrictMode.setVmPolicy(StrictMode.VmPolicy.LAX);
```

## Secrets Extraction

Extract URIs, endpoints and secrets using [apkleaks](https://github.com/dwisiswant0/apkleaks)

```shell
apkleaks -f <apk to scan> -o <output result path>
```

\[Bug Bounty] Spray found API keys across targets with `nuclei`:

```shell
nuclei -t nuclei-templates/http/token-spray -var token=<found api key>
```

## App Links

Validate Android assetlinks.json with [yurl](https://github.com/chayev/yurl):

```shell
yurl assetlink validate <domain>
```

## WebViews

`@JavascriptInterface` annotation defines a Java function that  provides the facility to create any method as the javascript Interface which means that method can be used by web components to communicate with Android.