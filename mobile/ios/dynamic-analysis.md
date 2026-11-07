# Dynamic Analysis

## Jailbreak Detection Bypass

Useful resources:

- https://codeshare.frida.re
- https://jlippold.github.io/tweakCompatible/package.html###!/com.ryleyangus.libertylite/details/0.2.10
- https://github.com/jjolano/shadow

Try bypassing Jailbreak detection with `objection`:

```objection
> ios jailbreak disable
```

Simulate a Jailbroken device with `objection` - useful to check if the app has Jailbreak detection checks when testing in non-Jailbroken environment:

```objection
> ios jailbreak simulate
```

## SSL Pinning Bypass

Bypass SSL pinning with `objection`:

```objection
> ios sslpinning disable
```

Bypass SSL pinning with [ssl-kill-switch3](https://github.com/NyaMisty/ssl-kill-switch3):

1. Download the .deb packaged depending on Jailbreak type (rootless or rootful)
2. Run `dpkg -i <.deb>` to install the tweak
3. In `Setting > SSL Killswitch 3` toggle SSL pinning
4. Each time SSL pinning is toggled, close and re-open the application for the change to take effect.

Check hooked classes and methods for SSL Pinning bypass with `objection`:

```objection
> ios hooking list classes | grep NSURL
> ios hooking list methods -c NSURLSession
```

## TouchID Bypass

Trace biometrics usage (LocalAuthentication.framework) with `frida-trace`:

```shell
frida-trace -U -m "*[LAContext *]" -p <PID>
```

Bypass TouchID authentication with `objection`:

```shell
> ios ui biometrics_bypass
```

## UIPasteboard

Monitor UIPasteboard inputs with `objection`:

```objection
> ios pasteboard monitor
```

## Local Data Storage

Check `Info.plist` at path: `/var/containers/Bundle/Application/<bundle id>`

Check local storage at path: `/var/mobile/Containers/Data/Application/<data id>`

Data id can be found as follows:

```shell
grep -RiaoH '<app name>' /var/mobile/Containers/Data/Application 2>/dev/null | head -n 1 | cut -d / -f 7
```

Enumerate all possible application databases:

```shell
find /var/mobile/Containers/Data/Application/<data id> -name "*.sqlite*" -or -name "*.db"
```

Search for JWT (e.g in the Data folder):

```shell
grep -RiahE '^ey([a-zA-Z0-9_=]+)\.([a-zA-Z0-9_=]+)\.([a-zA-Z0-9_\-\+\/=]*)' /var/mobile/Containers/Data/Application/<data id> 
```

When dealing with simulators, replace `/var/mobile` with `~/Library/Developer/CoreSimulator/Devices/<simulator UDID>/data`.

### UserDefaults

Values stored in the `NSUserDefaults` are generally located at: `/var/mobile/Containers/Data/Application/<data id>/Library/Preferences/<app identifier>.plist`

When using **suite names** (e.g. `initWithSuiteName:` or App Groups), the file is stored in the _App Group container_ under `Library/Preferences/` instead of the main container.

`NSUserDefaults` is generally used to store small pieces of application information, typically settings. 

Get `NSUserDefaults` with `objection`:

```shell
### Open the app with objection (will be DEPRECATED)
objection -g <app identifier> explore

### Get user defaults content
> ios nsuserdefaults get
```

### Shared Credentials Storage

The manager of a shared credentials cache.

Dump `NSUrlCredentialsStorage` with `objection`:

```shell
> ios nsurlcredentialstorage dump
```

### Keychain

Dump device keychain content with [Keychain-Dumper](https://github.com/ptoomey3/Keychain-Dumper):

```shell
wget https://raw.githubusercontent.com/ptoomey3/Keychain-Dumper/refs/heads/master/updateEntitlements.sh
sed -i '' 's/KEYCHAIN_DUMPER_FOLDER=\/usr\/bin/KEYCHAIN_DUMPER_FOLDER=\/var\/jb\/usr\/bin/g' updateEntitlements.sh

scp keychain_dumper mobile@<deviceip>:/var/jb/usr/bin/
scp updateEntitlements.sh

### SSH on iOS device
chmod +w /var/jb/usr/bin/keychain_dumper
chmod +w /var/jb/usr/bin/updateEntitlements.sh
chmod +r /private/var/Keychains/keychain-2.db

/var/jb/usr/bin/updateEntitlements.sh
/var/jb/usr/bin/keychain_dumper > result.txt
```

**Note**: Some keychain entries are available regardless of whether the iOS is locked or not, while other entries will only be accessible if the iOS device is unlocked.

Check if keychain is being used somewhere in the application:

```shell
strings <binary> | grep -i SecItem
```

Dump application's keychain content with `objection`:

```shell
### Open the app with objection (will be DEPRECATED)
objection -g <app identifier> explore

### Get user defaults content
> ios keychain dump
```

### CoreData

Core data is saved as .sqlite or as .store database at the following path: `/var/mobile/Containers/Data/Application/<data id>/Library/Application Support`

**Note**: when copying the .sqlite database, remember to copy also the '-shm' and '-wal' files! Otherwise, the db would be empty.

### Cache

Cache data is stored at path: `/var/mobile/Containers/Data/Application/<data id>/Library/Caches

### Keyboard Cache

Several options, such as autocorrect and spell check, are available to users to simplify keyboard input and are cached by default in `.dat` files in `/private/var/mobile/Library/Keyboard/` and its subdirectories.

### Yap Database

Data is stored in the `database2` table. The column containing the data is a blob containing a serialized `NSKeyedArchiver` object.
Use the following script to dump the YapDatabase.sqlite decoded content:

```python
###!/usr/bin/env python3
import argparse
import sqlite3
import plistlib

def main():
    parser = argparse.ArgumentParser(
        description="Query a YapDatabase SQLite file and try to decode plist blobs."
    )
    parser.add_argument("db", help="Path to YapDatabase.sqlite file")
    args = parser.parse_args()

    conn = sqlite3.connect(args.db)
    cur = conn.cursor()
    try:
        cur.execute("SELECT * FROM database2")
    except sqlite3.Error as e:
        print(f"[!] SQL error: {e}")
        return

    rows = cur.fetchall()
    for row in rows:
        decoded = []
        for col in row:
            if isinstance(col, bytes):
                try:
                    decoded_obj = plistlib.loads(col)
                    decoded.append(decoded_obj)
                except Exception:
                    decoded.append(f"<binary {len(col)} bytes>")
            else:
                decoded.append(col)
        print(decoded)

    conn.close()

if __name__ == "__main__":
    main()

```

## Background Screenshot

By default, a screenshot is saved when the application goes into the background:

- Screenshots are stored inside the app's container at`/var/mobile/Containers/Data/Application/$APP_ID/Library/SplashBoard/Snapshots/sceneID:$APP_NAME-default/`.

## Backups

Create encrypted backup of the iOS device:

```shell
idevicebackup2 encryption on "<password>"
idevicebackup2 backup --full <output directory>
```

Restore a backup:

```shell
idevicebackup2 restore --system --settings --password "<password>" <backup directory>
```

Get backup information:

```shell
idevicebackup2 info <backup directory>
```

## Crypto

Monitor cryptographic functions such as encryption, decryption, and hashing as they are executed in real time with `objection`:

```shell
ios monitor crypto
```

## Inter-Process-Communication

### Universal Links & URL Schemes

Check what universal links are allowed by looking for the entitlement `com.apple.developer.associated-domains`.

Validate Apple App Site Association (AASA) - Universal Links with [yurl](https://github.com/chayev/yurl):

```shell
yurl aasa validate <domain>
```

URL schemes are registered in the `Info.plist` in the `CFBundleURLTypes` property.

- Deeplinks handler are usually Scenes. Those are generally registered in the `UIApplicationSceneManifest` property in the `Info.plist`.

Enumerate possible Universal Links or app links using URL Schemes:

```shell
strings <binary> | grep "://"
```

Open a link on an iOS device (ssh to to device) using `uiopen`:

```shell
uiopen <link>
```

Open a link on an iOS simulator:

```shell
xcrun simctl openurl booted '<INSERT_URL_HERE>'
```

Trace `openURL` usage with `frida-trace`:

```shell
frida-trace -U -m "*[* *openURL*]" -p <app PID>
```

## App Extensions

Grep for `NSExtensionPointIdentifier` among all files inside the app bundle (IPA or installed app):

```shell
grep -nr NSExtensionPointIdentifier <app folder>
```


Look for `NSExtensionActivationRule` property in the `Info.plist`. That key specifies the data being supported as well as e.g. maximum of items supported

Hook `NSExtensionContext - inputItems` in the data originating app.

## Input Validation

In web views' form fields, try inject some of these payloads:

```html
<!-- XSS -->
<script>alert(1)</script> <!-- or any xss payload -->

<!-- Open Mail App -->
<a href="mailto:no-one@testemail?subject=look at this website&body=Hi,I found this website and thought you might like it http://evil.com">Open email app</a>

<!-- Open Phone App -->
<a href="tel:+1-847-555-5555">Open phone app</a>
```

## Memory Analysis

Dump memory with `objection`:

```objection
> memory dump all <output directory>
```

Search string in memory with `objection`:

```objection
> memory search Password --string
```

Search bytes in memory with `objection`:

```objection
> memory search "<space-separated bytes>" 

### Simple example: "50 61 73 73 77 6f 72 64" // Password
### Placeholder example: "50 ?? 73 73 77 ?? ?? 64" //P?ssw??d
```

Dump memory with [fridump3](https://github.com/rootbsd/fridump3):

```shell
python3 fridump3.py -u -s -o <output dir>
```


## Network Traffic Analysis

Since iOS 5, devices have included a **Remote Virtual Interface (RVI)** facility. An RVI allows to forward packets from a connected iOS device to a virtual network interface on the Mac.

Create a RVI for a connected device with `rvictl`; after running this command a new network interface is added (such as`rvi0`):

```shell
rvictl -s <device UDID>
```

The device UDID can be found by using `xcrun`:

```shell
xcrun xctrace list devices
# OR only booted simulators
xcrun simctl list | grep "Booted"
```

Capture network traffic with `tcpdump`:

```shell
sudo tcpdump -i <rvi interface> -w <outut .pcap>
```

Remove the RVI interface with `rvictl`:

```shell
rvictl -x <device UDID>
```

On linux, use the alternative [rvi_capture](https://github.com/gh2o/rvi_capture):

```shell
python rvi_capture.py --udid <UDID> <out .pcap>
```

## Hooking

Trace ObjC methods invocations with `frida-trace`:

```shell
frida-trace -U -m "<return type>[<class name> <method name>]" -p <PID>
```

where:

- `return type`: `-` for instance method, `+` for class method, `*` for any
- `class name`: name of the class or `*` for any
- `method name`: name of the method or `*` for any

Search loaded classes with `objection`:

```objection
> ios hooking search classes <keyword>
```

Search loaded methods with `objection`:

```objection
> ios hooking search methods <keyword>
```

List Loaded Classes with `objection`:

```objection
> ios hooking list classes
```

Explore Methods of a Class with `objection`:

```objection
> ios hooking list class_methods <class>
```

Hook all class' methods with `objection`:

```objection
> ios hooking watch class "<class name>"
```

Hook Methods with `objection`:

```objection
> ios hooking watch method "+[<class> <method>]" --dump-args --dump-return
```

Objection will print out details whenever this method is called during the app’s execution.

Patch a method at runtime with `objection`:

```objection
> ios hooking set return_value "+[<class> <method>]" false
```

## Logging

 For both devices and simulators, it's possible to use `Console`.

### Logging on device

Use `idevicesyslog`:

```shell
brew install libimobiledevice
idevicesyslog | grep MyApp
```

### Logging on simulator

Logs are located at:

```
~/Library/Logs/CoreSimulator/<DEVICE ID>/system.log
```
  
Where `<DEVICE ID>` can be found on the `Simulator` app.

Alternatively, it's possible to get logs with `xcrun`:

```shell
xcrun simctl spawn booted log stream --predicate 'eventMessage contains "<app package>"' --level debug
```


### Todo

- https://github.com/GhidraEnjoyr/iOS-Reverse-Engineering?tab=readme-ov-file###basics-of-ios
- lldb debug