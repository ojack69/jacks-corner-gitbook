# Lab Setup

## iOS Device

Get iOS device id:

```shell
idevice_id
```

Get iOS device info:

```shell
ideviceinfo
```

List installed apps:

```shell
brew install ideviceinstaller
ideviceinstaller -l
```

Install IPA:

```shell
ideviceinstaller -i <ipa>
```

Uninstall app:

```shell
ideviceinstaller --uninstall <app bundle name>
```

## Screen Mirroring

`ioscpy` is cool tool that allows mirroring a jailbroken iPhone screen, much like `scrcpy` for Android:

- [ioscpy](https://github.com/lautarovculic/ioscpy)

## SSH through USB

Using `iproxy` it's possible to SSH to the mobile device via USB (no need to be in the same network):

```shell
iproxy 2222 22
```

Install `iproxy` with `brew`:

```shell
brew install libusbmux
```

### iPhone SSHFS

It's possible to locally mount the iPhone file system via ssh using `sshfs`:

1. Install macFUSE and sshfs from [here](https://macfuse.github.io)
2. Enable support for third party kernel extensions following [this guide](https://github.com/macfuse/macfuse/wiki/Getting-Started###enabling-support-for-third-party-kernel-extensions-apple-silicon-macs)
3. Connect the device with the USB cable (recommended for better performance)
4. Run `iproxy 2222 22`
5. Run `sshfs -p 2222 mobile@localhost:/ <mount point>`
6. When tasks are finished, unmount the device with `umount <mount point>`

## Install IPA/APP on non-Jailbreaken device

Manually:

1. Install [Sideloadly](https://sideloadly.io/###download)
2. If it's blocked as malware, allow running from Settings -> Privacy and Security
3. Insert AppleID and the password
4. Drag and drop IPA
5. Click on start

Using `ios-deploy`:

```shell
ios-deploy -b <.app path> --debug -W
```

## Install IPA/APP on simulator 

**Method 1:**

1. Rename `.ipa` to `.zip`
2. Unzip
3. Drag and drop the “.app” within “Payload” folder to the simulator 

**Method 2**:

 Use `xcrun`:
  
 ```shell
 xcrun simctl install booted <appname>.<app or ipa>
 ```

## Extract and Decrypt IPA

It's possible to extract an IPA using [frida-ios-dump](https://github.com/AloneMonkey/frida-ios-dump)

- it's pretty outdated - might not work.
- requires jailbroken device


```shell
### Requires local port forwarding
iproxy 2222 22

### List installed apps
python dump.py -l

### Extract the IPA
python dump.py [-u <mobile username>] [-P <mobile password>] <Display Name>|<Bundle Identifier> 
```

Take a look to:

- https://github.com/ChiChou/bagbak?tab=readme-ov-file
- https://github.com/paradiseduo/appdecrypt

When dealing with unencrypted IPAs, it's possible to extract them manually as follows:

1 - SSH to the device and go to:

```
/var/containers/Bundle/Application/<bundle id>
```

1.1 - Get bundle ID manually:

```shell
find /var/containers/Bundle/Application -name "<app name>.app" | cut -d "/" -f 6
```

1.1 - Get application bundle full path with `objection`:

```shell
objection -g <app identifier> explore
> ios bundles list_bundles --full-path
```

2 - Re-bundle the IPA as follows:

```shell
mkdir Payload
cp -r <app name>.app Payload
zip -r <app name>.ipa Payload
```

3 - Copy the IPA to the machine:

```shell
scp <mobile user>:<mobile password>:/var/containers/Bundle/Application/<app name>.ipa <output directory>
```

4 - Cleanup on the mobile device:

```shell
rm -rf Payload <app name>.ipa
```

## Patch IPA with frida gadget

This is useful when testing on a non jailbroken device or on a simulator.

Install [insert_dylib](https://github.com/tyilo/insert_dylib):

```shell
git clone https://github.com/Tyilo/insert_dylib  
cd insert_dylib  
xcodebuild  
cp build/Release/insert_dylib /usr/local/bin/insert_dylib
```

### Patch IPA with frida gadget - Objection

From `xcode`, locate the provisioning profiles:

1. Open `xcode`
2. Settings > Accounts
3. Select the account and click on "Download Manual Profiles"
4. Profiles will be stored at `~/Library/Developer/Xcode/UserData/Provisioning\ Profiles`

Get signing identity:

```shell
applesign -L
### or
security find-identity -p codesigning -v
```

Patch the IPA with `obsidian`:

```shell
objection patchipa --source <ipa path> --codesign-signature <signing identity> -P <provisioning profile path> [-V <frida version | default to last>]
```

**ATTENTION**: if the ipa is to be ran on a simulator, by default objection will NOT download the iOS simulator build for the gadget dylib. 

1. After running `objection patchipa`, download the correct dylib from https://github.com/frida/frida/releases/.
2. Replace the `FridaGadget.dylib` in the `~/.objection/ios` with the downloaded dylib (renamed exactly to `FridaGadget.dylib`)
3. Re-run `objection patchipa` - this time `objection` will use the correct dylib

**ATTENTION** (again): For some reason, if the app still crashes, try **re-signing** it as follows:

1. Unzip the patched ipa: `unzip <patched ipa>`
2. Run: `codesign --force --sign - --deep Payload/<appname>.app`
3. Install the .app or re-bundle the Payload folder into a .ipa zip

Launch the app and connect to it with `obsidian` or `frida`:

```shell
### Objection
objection -h localhost -N explore

### Frida
frida -H localhost Gadget
```

### Patch IPA with frida gadget - Manual

Unzip the .ipa:

```shell
unzip <appname>.ipa
```

Patch the Mach-O binary with `insert_dylib`:

```shell
insert_dylib --all-yes @executable_path/frida-gadget.dylib Payload/<appname>.app/<appname> Payload/<appname>.app/<appname>.patched
```

Replace the Mach-O binary:

```shell
mv Payload/<appname>.app/<appname>.patched Payload/<appname>.app/<appname>
```

Copy the frida gadget dylib into the .app root folder (due to `@executable_path/frida-gadget.dylib`):

```shell
cp frida-gadget.dylib Payload/<appname>.app/
```

Re-sign the app:

```shell
codesign --force --sign - --deep Payload/<appname>.app
```

Install the .app or re-bundle the Payload folder into a .ipa.

It's possible to re-sign an ipa using `applesign`:

```shell
applesign -i <signing identity> -m <provisioning file> <.ipa to re-sign>
```

## Jailbreaking

Following resources provide an exhaustive list of available jailbreaks:

- https://theapplewiki.com/wiki/Jailbreak
- https://ios.cfw.guide/get-started/ 

## Proxy Configuration

### SSL Certificate Installation

1. Set burp as proxy: Settings -> Wifi -> `<Current WIFI connection>` -> Configure Proxy
2. Download the certicate from `http://burp`
3. Settings -> VPN & Device Management -> Click on downloaded profile (the certificate) -> Install the profile
4. Settings -> General -> About -> Trusted Certificates -> "Enable full trust for root certificates" for PortSwigger CA

### Simulator Proxy

The simulator uses the host's system-wide proxy; it's possible to restrict proxy to particular hostnames as follows. This is useful when testing on simulator, avoiding to intercept all the system network traffic on Burp.

1 - Create a `.pac` script like the following:

```pac
function FindProxyForURL(url, host) {
    PROXY = "PROXY localhost:8080"
	
	// Match only interesting hostname, e.g. *.test.com
    if (shExpMatch(host,"*.test.com")) {
        return PROXY;
    }
    
    // Everything else directly!
    return "DIRECT";
}
```

2 - Run a python web server in the same folder of the `.pac` script:

```shell
python3 -m http.server
```

3 - Configure the proxy on the MacOS settings:

1. Settings > Network > Wi-Fi (or the network being used) > Current Connection's details > Proxies Tab
2. Toggle "Automatic proxy configuration" and set the URL to `http://localhost:8000/<pac script>.pac`

## Issues and Troubleshooting

### 1. IPA crashes without logs on simulator

1. Check that the app is compiled for the correct architecture [Check Architecture](#check-architecture)
2. Check that the app is compiled for simulator [Check target build platform](#check-target-build-platform)
3. Check that the simulator's iOS version is at least the minimum supported OS version [Plist content](#plist-content)
4. Verify that there are no absolute paths from the building machine in the RPATH [Check runtime paths](#check-runtime-paths)
	1. If some path is found, remove it with the following command: `install_name_tool -delete_rpath "<absolute path>" <appname>.app/<appname>`
	2. Re-sign the application with following command: `codesign --force --sign - --deep <appname>.app`
	3. Uninstall and re-install the IPA/APP [Install IPA/APP on simulator](#install-ipaapp-on-simulator)


### 2. Objection 

PROBLEM: Crashes with error `frida.core.RPCException: ReferenceError: 'ObjC' is not defined`:

-  REASON: Frida server has a version still not supported by objection

SOLUTION 1  - UPGRADE OBJECTION TO DEV VERSION (until pull request is not merged): 

1. Clone the objection repository: `git clone https://github.com/sensepost/objection.git`
2. Fetch this [pull request](https://github.com/sensepost/objection/pull/734): `git fetch origin pull/734/head:objection-pr734`
3. Switch to the newly created branch: `git switch objection-pr734`
4. Install node agent: `npm install && npm run build`
5. Install objection (e.g. using pipx): `pipx install ./`

SOLUTION 2 - DOWNGRADE FRIDA ON THE iOS DEVICE

1. On the iPhone, get a compatible frida (server) version deb package (e.g for objection 1.11, compatible frida is 16.5.2): `wget https://github.com/frida/frida/releases/download/16.5.2/frida_16.5.2_iphoneos-arm64.deb`
2. On the iPhone, downgrade frida: `dpkg -i frida_16.5.2_iphoneos-arm64.deb`
3. On the mac, downgrade frida (client) in the objection virtual environment: `python -m pip uninstall frida frida-tools && python -m pip install frida==16.5.2 frida-tools`
