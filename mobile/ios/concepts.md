# Concepts

Reference: https://help.apple.com/pdf/security/en_GB/apple-platform-security-guide-b.pdf

## Architecture

![ios-architecture-extended](../../images/mobile/cheatsheet/ios-architecture-extended.png)


- **Core OS:**
	- **Kernel**: Unix-based. Manages the system's resources (memory and CPU) and handles communication between hardware and software.
	- **Device Drivers**: Interfaces with the hardware components.
	- **Security Frameworks**: handles encryption, certificates and secure storage.
	- **File System**: Manages the file system structure.
- **Core Services**:
	- **Foundation Framework**: Provides basic data types, collections and other utility classes.
	- **Core Data**: Manages the model layer in the MVC architecture, handling object graphs and persistence.
	- **Core Location**: Provides location-based services using GPS. WiFi and cellular data
	- **Networking**: Offers APIs for network communication, including HTTP and Bluetooth.
	- **CloudKit**: Provides cloud storage and data synchronization services.
	- **WebKit**: Integrate web content into app's native content.
- **Media**:
	- **Core Graphics**: Handles 2D rendering and animations.
	- **Core Animation**: Provides smooth and efficient animations.
	- **AVFoundation**: Manages audio and video playback.
	- **Core Image**: Allows image processing and filters.
	- **Metal and OpenGL ES**: Provide support for high-performance 3D graphics rendering
- **Cocoa (Application)**:
	- **UIKit**: Provides the building blocks for constructing the user interface, such as buttons, labels, and table views.
	- **Event Handling**: Manages touch, motion and remote control events.
	- **Push Notifications**: Handles the reception and processing of remote notifications.
	- **Social Media Integration**: Offers built-in services for integrating with social networks.

### Operating System

![ios-os-architecture](../../images/mobile/cheatsheet/ios-os-architecture.png)


The core operating system is Darwin OS and it's the foundation for all specific iDevices OS (MacOS, iOS, tvOS, watchOS, visionOS, etc.).

The **XNU** kernel ("X is Not Unix") it's a hybrid kernel combining **BSD** kernel and **Mach** microkernel features.

- **BSD**: File Systems, Unix utilities and network capabilities
- **Mach**: IPC, Memory management, Device drivers and I/O kit

On iOS drivers are located at: `/System/Library/Extensions`

**Mach-O (Mach object)**: file format for executables, object code, shared libraries, dynamically loaded code, and core dumps.

## Security Components

Hardware Security Components:

- **Effaceable Storage**: A dedicated area of NAND storage, used to store cryptographic keys, that can be addressed directly and wiped securely. While it doesn’t provide protection if an attacker has physical possession of a device, keys held in Effaceable Storage can be used as part of a key hierarchy to facilitate fast wipe and forward security.
- **Boot Progress Register (BPR)**: A set of system-on-chip (SoC) hardware flags that software can use to track the boot modes the device has entered, such as Device Firmware Update (DFU) mode and Recovery mode. After a Boot Progress Register flag is set, it can’t be  cleared. This allows later software to get a trusted indicator of the state of the system.
- **Boot ROM**: The very first code executed by a device’s processor when it first boots. As an integral part of the processor, it can’t be altered by either Apple or an attacker.
	- **Chain of Trust**: Each stage of the boot process is cryptographically signed and verified by the previous stage, ensuring that only authenticated and unaltered code is executed.
- **iBoot**: The stage 2 boot loader for all Apple devices. Code that loads XNU as part of the secure boot chain. Depending on the system-on-chip (SoC) generation, iBoot may be loaded by the Low-Level Bootloader or directly by the Boot ROM.
- **Low-Level Bootloader (LLB)**: On a Mac with a two-stage boot architecture, the LLB contains the code that’s invoked by the Boot ROM, and that in turn loads iBoot, as part of the secure boot chain.
- **Data Vault**: A mechanism — enforced by the kernel — to protect against unauthorised access to data regardless of whether the requesting app is itself sandboxed.
- **Device Firmware Upgrade (DFU) mode**: A mode in which a device’s Boot ROM code waits to be recovered via USB. The screen is black when in DFU mode, but upon connecting to a computer with the Finder or iTunes, the following prompt is presented: “The Finder (or iTunes) has detected an iPhone (or iPad) in Recovery mode. The user must restore this iPhone (or iPad) before it can be used with the Finder (or iTunes).”
- **Secure Enclave**: The Secure Enclave is a component on Apple system on a chip (SoC) that’s included on all recent devices that provides the foundation for the secure generation and storage of the keys necessary for encrypting data at rest, and it protects and evaluates the biometric data for Optic ID, Face ID and Touch ID.
- **xART**: An abbreviation for eXtended Anti-Replay Technology. A set of services that provide encrypted, authenticated persistent storage for the Secure Enclave with anti-replay capabilities based on the physical storage architecture. See Secure Storage Component.
- **XNU**: The kernel at the heart of the Apple operating systems. It’s assumed to be trusted, and it enforces security measures such as code signing, sandboxing, entitlement checking and Address Space Layout Randomisation (ASLR).

Software Security Components:
- **App Sandbox**: It's an isolated environment. Each app runs in its own sandboxed environment, limiting its interactions with other apps and the operating systems. An application must request permission to access resources like the camera, microphone, location data, or contacts (managed by iOS's privacy controls)
- **Automatic Security Updates**: Apple regularly releases security updates that are easily deployable to users, ensuring that devices remain protected against the latests threats. For critical vulnerability, Apple can enfore updates to ensure that all users are protected.
- **Code Signing**: All iOS apps must be signed with a valid Apple-issued certificate. This prevents unauthorized code from running on the device. The signature is also validate at runtime, protecting against code injection or modification.
- **Privacy Features**: Users are prompted to grant or deny permissions to applications that need to access sensitive information such as location, photos and contacts. Application must declare why they need access to certain data. 
- **Secure Boot Chain**: 
	- **Boot Loader Verification**: The boot loader, responsible for loading the kernel, is cryptographically verified by the Boot ROM.
	- **Kernel Integrity**: The iOS kernel is signed and verified before it is allowed to execute, preventing unauthorized modifications.
- **Tracking Prevention**: Application must ask for permission before tracking users accross apps and websites (App Tracking Transparency - ATT). iOS provides reports to users showing which apps have accessed sensitive information or attempted to track them.
- **XProtect**: On devices with macOS, an antivirus technology for the signature-based detection and removal of malware.

General Exploit Mitigations:

- **Address Space Layout Randomizaion - ASLR**: Randomizes memory addresses used by the system and app process to prevent attacker from predicting target locations in memory, making it harder to execute certain types of attacks (e.g. buffer overflows).
- **Data Execution Prevention (DEP)**: Ensures that certain areas of memory are marked as non-executable, preventing malicious code from being executed from these locations.
- **Pointer Authentication Codes (PAC)**: PAC adds cryptographic signatures to pointers in memory, making it difficult for attackers to manipulate them without detection.
- **Stack Canaries**: small random values (canary) placed before the stack return pointer. If the canary is altered, the app can detect and prevent buffer overflow attacks.
- **System Integrity Protection (SIP)**: Limits the capabilities of the root user to protect system integrity, reducing the attack surface available to malware and attackers.
### Data Protection

![ios-filesystem](../../images/mobile/cheatsheet/ios-filesystem.png)

**Data Protection** is a technology used to protect data stored in flash storage on the devices; it's implemented by constructing and managing a hierarchy of keys and builds on the hardware encryption technologies built into Apple devices. 

Data Protection is controlled on a **per-file basis** by assigning each file to a **class**; every time a file on the data volume is created, **Data Protection** creates a new 256-bit key
(the **file key**) and gives it to the hardware AES Engine, which uses the key to encrypt
the file as it’s being written to flash storage. 

The accessibility of the file is determined according to whether the class keys have been unlocked:

- The **file key** is stored in the **file metadata**.
- **File metadata** is encrypted with the mean of the **file system key**. This key is kept in **Effaceable Storage** to facilitate fast wipe rather than confidentiality and it's protected by the hardware UID.
- When a file is opened, its **metadata** is decrypted with the **file system key**, revealing the wrapped **file key** and a notation on which class protects it. 
- The per-file (or per-extent) key is unwrapped with the **class key** and then supplied to the hardware AES Engine, which decrypts the file as it’s read from flash storage.
- The **class key** is protected with the hardware UID and, for some classes, the user’s passcode.

When a new file is created on devices supporting Data Protection, it’s assigned a **class** by the app that creates it. Each class uses different policies to determine when the data is accessible:

- **Complete Protection (NSFileProtectionComplete)**: The **class key** is protected with a key derived from the user passcode or password and the device UID. Shortly after the user locks a device (10 seconds, if the Require Password setting is Immediately), the decrypted class key is discarded, rendering all data in this class inaccessible until the user enters the passcode again or unlocks (logs in to) the device using Optic ID, Face ID or Touch ID.
- **Protected Unless Open (NSFileProtectionCompleteUnlessOpen)**: It's used when some files needs to be written while the device is locked or the user is logged out (e.g. a file downloading in the background). The file is decrypted when the device is unlocked but it remains accessible even though the device is then locked. This behaviour is achieved by using asymmetric elliptic curve cryptography (ECDH over Curve25519). The **file key** is protected by a key derived using One-Pass Diffie-Hellman Key Agreement. As soon as the file is closed, the **file key** is wiped from memory. To open the file again, the shared secret is re-created using the Protected Unless Open class’s private key and the file’s ephemeral public key, which are used to unwrap the **file key** that is then used to decrypt the file.
- **Protected Until First User Authentication (NSFileProtectionCompleteUntilFirstUserAuthentication)**: This class behaves in the same way as Complete Protection, except that the decrypted class key isn’t removed from memory when the device is locked or the user logged out. 
- **No Protection (NSFileProtectionNone)**: This class key is protected only with the UID and is kept in Effaceable Storage. Since all the keys needed to decrypt files in this class are stored on the device. The only benefit with this encryption is the fast remote wipe. This isn’t supported in macOS.

**If a file isn’t assigned a Data Protection class, it is still stored in encrypted form (as is all data on an iOS device).**

## Inter-Process Communication - IPC

**Universal Links**: Deep-linking mechanism that allows users to open specific content within an app from a standard web link.

**URL Schemes**: Apps can open other apps or send data by specifying a custom URL scheme.

**UIPasteboard**: enables sharing data within applications. There are two types of pasteboard:

- **Systemwide Pasteboard**: Sharing data with any application.
- **Custom Pasteboard**: Sharing data with app having same team ID.

An application can possibly prevent to copy sensitive data to the clipboard.

**App Groups and Shared Containers**: Allow apps from the same developer to share files and data securely.

**XPC Services**: Lightweight services that allow apps to communicate with separate processes. It's a low level inter-process communication mechanism.

##  Plist and Entitlements

The entitlement `com.apple.developer.associated-domains` allows an app to securely associate with specific domains.

- `applinks:` → Universal Links
- `webcredentials:` → Shared Web Credentials
- `appclips:` → App Clip invocation

URL schemes are registered in the Info.plist in the `CFBundleURLTypes` property. It's necessary to distinguish `CFBundleURLTypes` from `LSApplicationQueriesSchemes`.

- `CFBundleURLTypes`: Declares **which custom URL schemes your app can _handle_**. Other apps (or Safari) can open your app via `UIApplication openURL:` or universal links.
- `LSApplicationQueriesSchemes`: Declares **which custom URL schemes your app is _allowed to query_**. Needed when you want to check if another app is installed before opening it.
## Keychain

It's an encrypted container or sandbox where every application can store sensitive pieces of information and only an authorised app can retrieve the its content.

- iOS generates its own password for the keychain. This password is stored encrypted on the device: it's encrypted with AES using a key generate by applying PBKDF2 on the user's passcode to which is added a salt (generally, the device's UID - this makes impossible for another device to decrypt the Keychain password).

Keychains can use **access control lists (ACLs)** to set policies for accessibility and authentication requirements. Items can establish conditions that require user presence by specifying that they can’t be accessed unless authenticated using Optic ID, Face ID or Touch ID, or by entering the device’s passcode or password. 

- Access to items can also be limited by specifying that Optic ID, Face ID or Touch ID enrolment hasn’t changed since the item was added. This limitation helps prevent an attacker from adding their own fingerprint to access a keychain item. 
- ACLs are evaluated inside the Secure Enclave and are released to the kernel only if their specified constraints are met.

Following the access control flags:

- **kSecAccessControlDevicePasscode**: Item is accessible after the user enters the device passcode.
- **kSecAccessControlBiometryAny**: Item is accessible using any enrolled biometric (Touch ID or Face ID); adding or removing biometrics does not invalidate the item.
- **kSecAccessControlBiometryCurrentSet**: Item is accessible using the current biometric set (Touch ID or Face ID); adding or removing a biometric invalidates the item.
- **kSecAccessControlUserPresence**: Item is accessible after user presence is confirmed (biometric or passcode); falls back to passcode if biometric is unavailable.
- **kSecAccessControlApplicationPassword**: Item requires an application‑specific password provided by your app.
- **kSecAccessControlPrivateKeyUsage**: Item is accessible only when used for private key operations.
- **kSecAccessControlWatch**: Item is accessible when an authenticated Apple Watch is nearby (watchOS 6 or later).

The accessibility of a Keychain item is determined by the `kSecAttrAccessible` key set when adding (`SecItemAdd`) or updating (`SecItemUpdate`) it. The following configurable accessibility values for [kSecAttrAccessible](https://developer.apple.com/documentation/security/item-attribute-keys-and-values###1679100) are the Keychain Data Protection classes:

- `kSecAttrAccessibleAlways`: The data in the Keychain item can always be accessed, regardless of whether the device is locked.
- `kSecAttrAccessibleAlwaysThisDeviceOnly`: The data in the Keychain item can always be accessed, regardless of whether the device is locked. The data won't be included in an iCloud or local backup.
- `kSecAttrAccessibleAfterFirstUnlock`: The data in the Keychain item can't be accessed after a restart until the device has been unlocked once by the user.
- `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`: The data in the Keychain item can't be accessed after a restart until the device has been unlocked once by the user. Items with this attribute do not migrate to a new device. Thus, after restoring from a backup of a different device, these items will not be present.
- `kSecAttrAccessibleWhenUnlocked`: The data in the Keychain item can be accessed only while the device is unlocked by the user.
- `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`: The data in the Keychain item can be accessed only while the device is unlocked by the user. The data won't be included in an iCloud or local backup.
- `kSecAttrAccessibleWhenPasscodeSetThisDeviceOnly`: The data in the Keychain can be accessed only when the device is unlocked. This protection class is only available if a passcode is set on the device. The data won't be included in an iCloud or local backup.


## App Extensions

App Extensions allow to create custom functionalities and content that can be integrated into existing system applications.

When developing an **application extension**, the extension's **extension point** must be declared in your app's `Info.plist` using the `NSExtension` dictionary. Within this dictionary, the `NSExtensionPointIdentifier` key specifies the type of extension you're implementing.

Common Extension Point Identifiers (for `NSExtensionPointIdentifier`):

- **com.apple.widget-extension**: Home Screen or Notification Center widgets (using WidgetKit).
- **com.apple.share-services**: Share extensions (e.g., share content to your app from other apps).
- **com.apple.ui-services**: Action extensions (e.g., modify or view content from another app).
- **com.apple.keyboard-service**: Custom keyboard extensions.
- **com.apple.intents-service**: SiriKit Intent extensions (handle voice commands).
- **com.apple.callkit.call-directory**: Call Directory extensions (block or identify callers).
- **com.apple.watchkit**: WatchKit extensions for watchOS apps.
- **com.apple.fileprovider-ui**: UI for File Provider extensions (used in Files app integration).
- **com.apple.document-manager**: Document Picker extensions (import/export documents).
- **com.apple.photo-editing**: Photo editing extensions for the Photos app.
- **com.apple.messages-app**: iMessage app extensions.
- **com.apple.sticker-pack**: Static sticker packs for iMessage.    
- **com.apple.keyboard.quicktype.preview**: QuickType keyboard preview extensions.
- **com.apple.intents-ui-service**: Custom UI for SiriKit intents.

## WebViews

There are three types of web view:

- `UIWebView`: It's deprecate starting from iOS 12. **JavaScript cannot be disabled**.
- `WKWebView`: 
	- JavaScript is enabled by default but can be disabled by mean of the `javaScriptEnabled` property.
	- `javaScriptCanOpenWindowsAutomatically` property can be used to control whether JavaScript is allowed to open windows or not on the web view.
	- `hasOnlySecureContent` property can be used to verify that resources are received using an encrypted connection.
	- This webview does not support alerts!
- `SFSafariViewController`:
	- JavaScript cannot be disabled.
	- Shares cookies and website data with Safari.
	- The user's activity and interaction are not visible to the app.

A **JavaScript-to-native bridge** lets JavaScript running inside a `WKWebView` call into native Swift/Objective-C code, and optionally lets native code call back into JS.  
This is usually implemented with `WKScriptMessageHandler` (for JS → native) and `evaluateJavaScript(_:completionHandler:)` (for native → JS).  
It’s the mechanism behind hybrid frameworks (Cordova, React Native, etc.) to access iOS APIs (e.g. camera, storage).

## IPA

IPA structure:

- **Info.plist** – Contains app metadata like bundle identifier, version, permissions, and configurations.
- **\_CodeSignature/** – Holds cryptographic signatures ensuring the app hasn’t been tampered with.
- **Asset.car** – Compiled asset catalog containing images, icons, and UI resources.
- **Frameworks/** – Bundled dynamic frameworks or libraries used by the app.
- **Core Data/** – Used to save application's permanent data for offline usage, to cache temporary data, etc.
- **PkgInfo** – Legacy file indicating the app package type and creator code.
- The application **Mach-O** binary.

`Info.plist` interesting keywords:

- `UsageDescription`: App Permissions ("Purpose Strings")
- `CFBundleSupportedPlatforms`: Contains the list of supported platforms (e.g. iPhone, simulator, iPad, etc.)
- `UIRequiredDeviceCapabilities`: Contains the supported architectures (e.g. armv7, arm64, x86-x64, etc.)
- `CFBundleShortVersionString`: App bundle version
- `CFBundleURLTypes`: Custom URL schemes. 
	- It also contains an entry for `CFBundleURLName` which is a unique identifier for the applications.
- `UTExportedTypeDeclarations`: Exported custom document types
- `UTImportedTypeDeclarations`: Imported custom document types
- `NSAppTransportSecurity`: App Transport Security (e.g. HTTP or HTTPS). 
	- `NSAllowsArbitraryLoads`: when enabled, it disables the App Transport Security (ATS) restrictions for all domains not specified in the `NSExceptionDomains` dictionary. This allows unsecured HTTP connections.
- `UIMainStoryboardFile`: Contains the main file of the application (the first file that is ran).