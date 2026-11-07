# Usage

References:

- [https://frida.re/docs/javascript-api](https://frida.re/docs/javascript-api)

Useful Resources:

- [https://codeshare.frida.re/browse](https://codeshare.frida.re/browse)

List processes:

```shell
// -U - USB Device
frida-ps -U

// -a - List only applications
frida-ps -Ua


// -i - List all installed applications
frida-ps -Uai
```

Connect to process:

```shell
// Connect by name (-n)
frida -U -n "<process name>"

// Connect by package (-f)
frida -U -f com.jack.ovaasolution

objection --gadget|-g <package name> explore
```

Await for process to spawn:

```shell
frida -U -W '<package name>' 
```

Run script:

```shell
// Run script on load*
frida -U -f <package> -l <script> 

// Run script in the attached process
[frida]-> %exec <script>
```

\*Note: a script attached on load will re-run every time it's modified - REPL mode

Patch APK to inject Frida gadget, for non-rooted devices:

```shell
// Get device architecture
[adb shell] getprop ro.product.cpu.abi
[adb shell] getprop ro.product.cpu.abilist (alternative)


objection patchapk --source <apk path> -a <architecture> [--use-aapt2]

```

Root bypass:

```shell
frida --codeshare dzonerzy/fridantiroot -f <package>

[objection -g <package name> explore -s] "android root disable"
```

List hookable method in class:

```shell
objection> android hooking list class_methods <classname>
```

Watch class and class methods invocatations:

```shell
objection> android hooking watch class <package.class> [--dump-backtrace --dump-args --dump-return]

objection> android hooking watch class_method <package.class.method> [--dump-backtrace --dump-args --dump-return]
```

Search or write in memory:

```shell
objection> memory search "<pattern eg: 41 41 41 ?? 41>" (--string) (--offsets-only)
objection> memory write "<address>" "<pattern eg: 41 41 41 41>" (--string)
```
