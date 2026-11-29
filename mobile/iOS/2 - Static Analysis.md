# Static Analysis 

`otool` reversing cheatsheet:

```shell
### View architectures in a universal (fat) binary
otool -f <binary>

### Print Mach-O header
otool -h <binary>

### Print detailed Mach-O header
otool -Hv <binary>

### List shared libraries linked to the binary
otool -L <binary>

### List all Mach-O load commands
otool -l <binary>

### Dump contents of a specific section (e.g., __text in __TEXT)
otool -s __TEXT __text <binary>

### Print all sections of a given segment
otool -v -s __DATA __objc_classlist <binary>

### Show symbol table
otool -Iv <binary>

### List Objective-C class names
otool -o <binary>

### List Objective-C methods
otool -ov <binary> | grep method

### Disassemble instructions in the __TEXT,__text section
otool -tV <binary>

### Disassemble ARM64 binary explicitly
otool -tV --arch arm64 <binary>
```


Check if **PIE (Position Independent Executable)** enabled during build:

```shell
otool -hv <app-binary> | grep PIE
```

Check if **Stack Canaries** enabled during build:

```shell
otool -I -v <app-binary> | grep stack_chk
```

Check if **ARC (Automatic Reference Counting)** enabled during build:

```shell
otool -I -v <app-binary> | grep objc_release
```

Check if the binary is **Encrypted**:

```shell
otool -arch all -Vl <app-binary> | grep -A5 LC_ENCRYPT
```

Vulnerable and insecure functions usage:

```shell
### Insecure Algorithms
otool -I -v <app-binary> | grep "_CC_MD5"
otool -I -v <app-binary> | grep "_CC_SHA1"

### Insecure functions/methods
otool -I -v <app-binary> | grep "_random"
otool -I -v <app-binary> | grep "__srand"
otool -I -v <app-binary> | grep "_rand"
otool -I -v <app-binary> | grep "_gets"
otool -I -v <app-binary> | grep "_memcpy"
otool -I -v <app-binary> | grep "_strncpy"
otool -I -v <app-binary> | grep "_strlen"
otool -I -v <app-binary> | grep "_vsnprintf"
otool -I -v <app-binary> | grep "_sscanf"
otool -I -v <app-binary> | grep "_strtok"
otool -I -v <app-binary> | grep "_alloca"
otool -I -v <app-binary> | grep "_sprintf"
otool -I -v <app-binary> | grep "_printf"
otool -I -v <app-binary> | grep "_vsprintf"
```

Search vulnerable and insecure functions usage recursively:

```shell
for f in $(find ./ -type f); do res=$(otool -I "$f"); if [[ ! "$res" =~ "is not an object file" ]]; then echo "\n=== Analyzing: $f ==="; otool -I -v "$f" | grep -E "_fopen|_sscanf|_strlen" ; fi; done
```

Find method/function usage with `radare2`:

```shell
### Open binary with auto-analysis
r2 -A MyAppBinary

### Search for a method/function string inside the binary
/ methodName

### List all symbols (functions, imports, exports)
is

### Filter symbols by keyword
is~methodName

### List all analyzed functions
afl

### Filter analyzed functions by keyword
afl~methodName

### Get cross-references (xrefs) to a function/symbol by address
axt 0xADDRESS

### Get cross-references (xrefs) to a function/symbol by name
axt sym.methodName

### Disassemble function at given address
pdf @ 0xADDRESS

### Search for Objective-C selectors (methods ending with :)
/C myMethod:

### Find xrefs to objc_msgSend (indirect ObjC method calls)
/C objc_msgSend
```

String searching and dumping with `radare2`:

```shell
### Search for string
/ <string to search>

### Search for byte sequence
/x <byte sequence to search> ###eg: /x 68656c6c6f20776f726c64

### List all strings in binary
iz

### Filter strings by keyword
iz~keyword

### Dump string at a given address
ps @ 0xADDRESS

### Dump null-terminated string at a given address
psz @ 0xADDRESS

### From shell, dump all strings without entering r2
r2 -q -c iz MyAppBinary

```

Search byte sequence with `otool`:

```shell
otool -tVv MyAppBinary | grep -A4 -B4 "<byte sequence>"
```

Check Architecture with `lipo`:

```shell
lipo -info Payload/MyApp.app/MyApp
```

Check target build platform with `otool`:

```shell
otool -l <appname>.app/<appname> | grep -A3 LC_BUILD_VERSION
```

- `platform 2` = iOS (real device) 
- `platform 7` = iOS Simulator
- (Others: `1` macOS, `3` tvOS, `5` watchOS, etc.)

Check build platform using `vtool`:

```shell
vtool -show-build <appname>.app/<appname> 
```

 Check linked libraries with `otool`:

```shell
otool -L <appname>.app/<appname>
```

Check runtime paths (`@rpath`) with `otool`:

```shell
otool -l <appname>.app/<appname> | grep -A2 RPATH
```

Get code signature format using `codesign`:

```shell
codesign -dv <.app path>
```

Get code signature format using `ipsw`:

```shell
ipsw macho info --sig <Binary>
```

- Check the field `Version` - Version `ExecSeg` corresponds to version`0x20400`.4

Check code signature format using [rcodesign](https://gregoryszorc.com/docs/apple-codesign/0.17.0/apple_codesign_getting_started.html):

```shell
rcodesign print-signature-info <binary>
```

Check entitlements with `codesign`:

```shell
codesign -dvvvv --entitlements :- Payload/MyApp.app/MyApp
```

Extract a bunch of binary information such as architecture, linked libraries, rpath, signature, etc:

```shell
ipsw macho info <binary>
```

- `@executable_path`: or a standard iOS app, this always points to the root of the `.app` bundle
- `@loader_path`: if the main app binary is loading a plugin, `@loader_path` is the same as `@executable_path`. If a dynamic framework located in `<app>.app/Frameworks/<Framework>.framework` is loading another sub-library, `@loader_path` points to `<app>.app/Frameworks/<Framework>.framework`.

Check entitlements with `ipsw`:

```shell
ipsw ent --input <binary> --key <entitlement>
ipsw macho info -e <binary>
```

- If the entitlement `get-task-allow` is set to `true`, the application should be debuggable.

Check if built with debug symbols using `objdump`:

```shell
# On MacOS
objdump --syms <binary> | grep "d  "

# On Linux - GNU objdump does not support mach-o binaries
llvm-objdump --macho --syms <binary> | grep "d  "  
```

Check if built with debug symbols using `nm`:

```shell
# Compare the symbols from a plain call to nm with the output of a call to nm -a. The latter also prints the debug symbols.

# On MacOS
diff <(nm <binary>) <(nm -a <binary>)

# On Linux
diff <(llvm-nm <binary>) <(llvm-nm -a <binary>) 
```

Previous commands may return the following result:

- `0000000005614542      d  *UND* .hidden radr://5614542`

This is a residual marker from the debugging symbols stripping process.

Get Plist content with `plutil`:

```shell
plutil -p Info.plist
```
  
Get `MinimumOSVersion` with `plutil`:

```shell
plutil -p Info.plist | grep MinimumOSVersion
```

Get binary information with `objection`:

```shell
objection -g <app identifier> run "ios info binary"
```

Get binary info with [ipsw](https://github.com/blacktop/ipsw):

```shell
ipsw macho info <binary>
```

Disassemble binary with `ipsw`:

```shell
ipsw macho disass <binary> --symbol _main
```

Search string into binary with `ipsw`:

```shell
ipsw macho search <binary> --string "<string to search>"
```

Get the `@rpath` with `ipsw`:

```shell
ipsw macho info <binary> | grep LC_RPATH | cut -d " " -f 17 
```

Get dynamically loaded libraries with `ipsw`:

```shell
ipsw macho info <binary> | grep LC_LOAD_DYLIB | cut -d " " -f 17 
```

Dump Objective-C classes with `ipsw`:

```shell
### Raw dump
ipsw class-dump <binary>
### Demangled dump
ipsw class-dump --demangle <binary>
### Dump ObjC headers
ipsw class-dump --headers -o <output dir> <binary>
```

Dump Swift classes with `ipsw`:

```shell
ipsw swift-dump <binary>
ipsw swift-dump --demangle <binary>
### Create separate header files for each Swift type/protocol/extension
ipsw swift-dump --headers -o <output dir> <binary>
```

Check if WebViews are being used:

```shell
strings <binary> | grep -i "UIWebView"
strings <binary> | grep -i "WKWebView"
strings <binary> | grep -i "SFSafariViewController"
```

Check if obfuscation is implemented: 

```shell
ipsw swift-dump <binary> | grep -E 'Controller|Repository|Service|ViewModel' 
# ObjC Can be noisy
ipsw class-dump <binary> | grep -E 'Controller|Repository|Service|ViewModel' 

# Filter out common third-party/native ObjC classes
grep -vE '(\[|@|@"||@"<|@_|@protocol |@interface )(NSNumber|NSMutableDictionary|NSMapTable|UIImage|UIView|UICollection|UITable|UIScrollView|ODC|APM|FGM|GMS|GMU|FIRA)|@property'
```

- **Beware**: there may be references to third-party classes from external frameworks; look for class names which are likely to correspond to first-party code. Then check if the corresponding reversed code (e.g. using `Ghidra`) is readable/understandable.

Cross-compile a dynamic library from MacOS for iOS:  

```shell
clang -arch arm64 -miphoneos-version-min=15.0 -isysroot "$(xcrun --sdk iphoneos --show-sdk-path)" -dynamiclib License.c -o license.dylib
```

Extract Google API Keys:
```shell
grep -RaEoh "AIzaSy[A-Za-z0-9_/\-]{33}" | sort | uniq
```

## Objective-C Analysis

**Step 1: Review Header Files**

A typical Objective-C header file looks like this:

```objective-c
###ifndef MYZipWriter_h
###define MYZipWriter_h
@import Foundation;

###include "MYWriter-Protocol.h"
###include "MYZip.h"

@class NSMutableData, NSObject, NSString;

@interface MYZipWriter : NSObject <MYWriter> {
    /* instance variables */
    id <MYWriter> _writer;
    MYZip *_zipper;
    NSMutableData *_zippedBuf;
    struct { void *bytes; unsigned long long length; } _zipped;
}

@property (readonly) unsigned long long hash;
@property (readonly) Class superclass;
@property (readonly, copy) NSString *description;
@property (readonly, copy) NSString *debugDescription;

/* instance methods */
- (id)initWithWriter:(id)writer compressing:(_Bool)compressing;
- (_Bool)writeSlice:(struct { void *x0; unsigned long long x1; })slice;
- (_Bool)writeData:(id)data;
- (_Bool)writeContentsOfStream:(id)stream;

@end

###endif /* MYZipWriter_h */
```

Key Elements:

- **Class Inheritance**: The class declaration (**@interface**) shows the class and the superclass it inherits from. For example, **MYZipWriter : NSObject** indicates that **MYZipWriter** is a custom class inheriting from **NSObject**, and it conforms to the **MYWriter** protocol.
- **Properties**: The class’s properties include typical read-only properties inherited from **NSObject**, such as **hash**, **superclass**, **description**, and **debugDescription**, indicating that **MYZipWriter** inherits common object properties.
- **Variables**: The class has several instance variables declared in the interface block. These include:
	-  **\_writer**: an object conforming to the **MYWriter** protocol, likely used to handle writing operations.
	-   **\_zipper**: an instance of **MYZip**, probably responsible for managing zip-related functionality.
	-   **\_zippedBuf**: an **NSMutableData** object, likely used as a buffer to store compressed data.
	-  **\_zipped**: a structure containing raw byte data (**void \*bytes**) and its length, which is likely used to handle low-level zip data manipulation.
- **Methods**: Look for methods the class exposes. These are defined with **-** or **+** (instance and class methods respectively). Examples include **- (id)initWithWriter:(id)writer compressing:(\_Bool)compressing**, an initializer likely used to configure the writer and compression settings, and data-writing methods such as **- (\_Bool)writeSlice:** and - **(\_Bool)writeData:**, which suggest functionality for writing data slices and other content.

Determine Potential Attack Surfaces:

- Look for methods that handle **network requests**, **data serialization**, **encryption**, or **user input**. These are often crucial for security testing.
- Look for properties like **NSString**, **NSDictionary**, **NSArray**, or **NSData** that store sensitive data, such as passwords or API tokens.

**Step 2: Analyze the Methods**

Once you have identified the methods in the header files, think about what they do:

- **Networking Methods**: Methods like **- (void)fetchDataFromURL:(NSURL *)url** suggest that the app communicates with external servers. Look into these methods for potential issues such as insecure HTTP requests or improper handling of responses.
- **Authentication and User Data**: Methods like **- (void)loginWithUsername:(NSString *)username password:(NSString *)password** or properties like **userToken** may indicate where authentication logic happens. These areas are important for identifying vulnerabilities such as weak password handling or insecure storage of sensitive information.

## Swift Analysis

**Step 1: Review Swift Class Names and Methods**

 Below a snippet with a typical Swift class structure from the **swift_dump** file:
 
```swift
class DVIA_v2.ApplicationPatchingDetailsViewController: UIViewController {
  /* fields */
    var usernameTextField: UITextField?
    var passwordTextField: UITextField?
  /* methods */
    func ApplicationPatchingDetailsViewController.usernameTextField.getter
    func ApplicationPatchingDetailsViewController.usernameTextField.setter
    func ApplicationPatchingDetailsViewController.usernameTextField.modify
    func ApplicationPatchingDetailsViewController.passwordTextField.getter
    func ApplicationPatchingDetailsViewController.passwordTextField.setter
    func ApplicationPatchingDetailsViewController.passwordTextField.modify
    func ApplicationPatchingDetailsViewController.loginButtonTapped(_:)
    func ApplicationPatchingDetailsViewController.jailbreakTestTapped(_:)
    func ApplicationPatchingDetailsViewController.showAlertTapped(_:)
    func ApplicationPatchingDetailsViewController.killApplicationTapped(_:)
    func ApplicationPatchingDetailsViewController.textFieldShouldReturn(_:)
}
```

Key Elements:

- **Class Names**: Look for class names to identify the app’s architecture. Names like **UserManager**, **NetworkClient**, or **EncryptionHandler** give a clear indication of the app’s key components.
- **Field Names**: The class contains fields such as **usernameTextField** and **passwordTextField**, which are likely used for user input related to login credentials. These **UITextField?** types suggest the view controller manages a login or authentication interface, as indicated by the presence of these input fields.
- **Method Names**: Look at the method names for functionality. Methods like **func loginButtonTapped(\_:)** indicate user authentication logic, while **func sendRequestOverUrl(\_:)** may indicate a network request.

**Step 2: Analyze Swift Method Names**

Look for important method names and infer their role:  
  
- **Network-related Methods**: Methods like **func fetchData(\_:)** or **func sendRequest(\_:)** are indicators that the app interacts with external services. You can review these methods to understand how data is transmitted or received.  
- **Cryptography Methods**: Look for names like **func encryptData(\_:)** or **func decryptData(\_:)**. This gives you insight into how the app manages encryption, which is essential when analyzing apps that handle sensitive information.  
- **Error Handling**: Methods like **func showError(\_:)** or **func handleError(\_:)** may reveal how the app responds to errors. Poor error handling can sometimes reveal sensitive information to an attacker.
## Nuclei

Run `nuclei` templates on the application's plist:

```shell
echo <plist path> | nuclei -t /<path-to-template-folder> -file
```

## Forensics

https://www.mobilehackinglab.com/blog/tool-review-exploring-ileapp-for-ios-forensics