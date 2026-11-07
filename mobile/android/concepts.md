# Concepts
## Architecture

![android-framework](../../images/mobile/cheatsheet/android-framework.png)


**Kernel**: it's a Linux Kernel. It's the most privileged as well as the hardest to reach. Some of the classic Linux kernel exploits are still applicable.
It uses as well SELinux.

It's responsible of the basic systems services:

-  Memory Management
- Process Management
- Network Stack
- Devices Drivers

**Hardware Abstraction Layer (HAL)**: handles the communication between Native libraries and the hardware by mean of software hooks (or interfaces).

Each HAL module is separated from the other by the perspective of security:

![android-hardware abstraction layer-security boundaries](../../images/mobile/cheatsheet/android-hardware%20abstraction%20layer-security%20boundaries.png)

**Native Libraries & Android Runtime**: Many core Android system components and services, such as ART and HAL, are built from native code that requires native libraries written in C and C++. The Android platform provides Java framework APIs to expose the functionality of some of these native libraries to apps. 

 For devices running Android version 5.0 (API level 21) or higher, each app runs in its own process and with its own instance of the Android Runtime (ART), running multiple virtual machine, implementing some optimizations like:

- Ahead-of-time (AOT) & Just-in-time (JIT) compilation: improve application performances and reduces memory usage.
- Optimized garbage collection (GC)

Prior to Android version 5.0 (API level 21), Dalvik was the Android runtime. If your app runs well on ART, then it can work on Dalvik as well, but the reverse might not be true. 

The Java code is first compiled to Java bytecode (.class) by the Java compiler and then compiled to Dalvik bytecode (.dex) by the Dalvik compiler.

**Java API Framework**: provides high-level APIs for developers enabling them to create and manage the user interface, handle user input, and access device features.

## Android Security

### System Security

Reference: [https://source.android.com/docs/security](https://source.android.com/docs/security)

**Device encryption**

* File-based (Android 7+) - [Reference](https://source.android.com/docs/security/features/encryption/file-based): Allows different file to be encrypted with different independent keys.
* Full-disk (Android 5+) - [Reference](https://source.android.com/docs/security/features/encryption/full-disk): uses a single key protected with the user device password, to encrypt a whole userdata partition.
* Metadata Encryption (Android 9+) - [Reference](https://source.android.com/docs/security/features/encryption/metadata)

**Tusted Execution Environment (TEE)** - [Reference](https://source.android.com/docs/security/features/trusty): it's a secure isolated area in running on the same processor as the Android OS, designed to safely provide and protect sensitive code and data processed in the execution environment.

- **Hardware**: Keystore to store for example cryptographic keys and biometrics
- **Software**: Trusted applications and API’s


![android-trusted-vs-risk-execution-environment](../../images/mobile/cheatsheet/android-trusted-vs-risk-execution-environment.png)

**REE** stands for **Risk Execution Environment**.

**Verified boot**: strives to ensure all executed code comes from a trusted source.

### Network Security
 
TLS is used by default and, since Android 9, DNS over TLS is supported.
Android allows separate network security config per app.

Certificate pinning is used to prevent encrpyted traffic sniffing by defining an harcoded set of trusted Certification Authorities. 

### Software Isolation

Permissions are declared per app in their manifest file.

Android uses Security-Enhanced Linux (SELinux) to enforce mandatory access control (MAC) over all processes, even processes running with root/superuser privileges (Linux capabilities). [Reference](https://source.android.com/docs/security/features/selinux)
With SELinux, Android can better protect and confine system services, control access to application data and system logs, reduce the effects of malicious software, and protect users from potential flaws in code on mobile devices, isolating apps in sandboxes.

SELinux operates on the principle of default denial: Anything not explicitly allowed is denied. SELinux can operate in two global modes:

- _Permissive_ mode, in which permission denials are logged but not enforced.
- _Enforcing_ mode, in which permissions denials are both logged **and** enforced.

### Anti-Exploitation

Android has different protections against (kernel) exploits / buffer overflows:

* **ASLR**: Address Space Layout Randomization, since Android 4.1
* **KASLR**: enables address space randomization for the Linux kernel image by randomizing where the kernel code is placed at boot time. Since Android 8
* **DEP**: Data Execution Prevention (DEP)
* **SECCOMP** filter, to secure syscalls

## Components
### Activity

An activity is the entry point for user interaction. It represents a single screen with a user interface.
### Service

A Service is an application component that can perform long-running operations in the background. It does not provide a user interface. Once started, a service might continue running for some time, even after the user switches to another application. 

It's different from a thread!

Note: A service runs in the main thread of its hosting process; the service does **not** create its own thread and does **not** run in a separate process unless you specify otherwise.

These are the three different types of services:

- **Foreground**: A foreground service performs some operation that is noticeable to the user, displaying a notification.
- **Background**: A foreground service performs some operation that is noticeable to the user.
- **Bound**:  A bound service offers a client-server interface that allows components to interact with the service, send requests, receive results, and even do so across processes with interprocess communication (IPC). It runs only as long as another component is bound to it. The bounding is done by calling `bindService()`.

### Broadcasts

Broadcasts implement the publish-subscribe pattern, allowing apps to send or receive broadcast messages from the system or other apps. These broadcasts are sent when an event of interest occurs.

The system optimizes the delivery of broadcasts in order to maintain optimal system health.

Apps can register to receive specific broadcasts. When a broadcast is sent, the system automatically routes broadcasts to apps that have subscribed to receive that particular type of broadcast.

Each broadcast is delivered as an **Intent**.

### Content Provider

Content providers can help an application manage access to data stored by itself or stored by other apps and provide a way to share data with other apps. They encapsulate the data and provide mechanisms for defining data security. Content providers are the standard interface that connects data in one process with code running in another process.

The encapsulated data is made accessible by an URI.
## Inter-Process Communication (IPC)

Android IPC provides a secure way to tranfer data between apps / sandboxes by mean of:

* Middleware using Binder framework
* Intents
### Intent
An Intent is a messaging object you can use to request an action from another app component.
Activities, services, and broadcast receivers are activated by intents.

There are two types of intents:

- **Explicit**: specify which component of which application will satisfy the intent, by specifying a full ComponentName
- **Implicit**: do not name a specific component, but instead declare a general action to perform, which allows a component from another app to handle it.


When you use an implicit intent, the Android system finds the appropriate component to start by comparing the contents of the intent to the **intent filters** declared in the manifest file of other apps on the device.
### Binder
https://medium.com/@ashu.knock/binders-in-android-part-1-e875daeb762f

Processes in Android have separate address spaces and a process cannot directly access another process’s memory (process isolation).
If a process wants to offer some useful service(s) to other processes, it needs to provide some mechanism that allows other processes to discover and interact with those services. That mechanism is referred to as _IPC_.

Binder is an IPC mechanism developed for Android that abstracts the low-level details of IPC from the developer, allowing applications to easily talk to both the System Server and others’ remote service components.

The Binder kernel driver manages part of the address space of each process, allowing inter-process comunication.