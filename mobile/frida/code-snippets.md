# Code Snippets

Convert native string pointer to UTF string:

```javascript
onEnter: function (args) {
	console.log(args[0].readUtf8String());
},
```

Read from and transform to byte array:

```javascript
function fromByteArray(arr){
    let result = "";
    for(let i=0; i < arr.length; i++){
        result += String.fromCharCode(arr[i]);
    }
    return result
}


function toByteArray(str){
    let result = [];
    for(let i=0; i < str.length; i++){
        result.push(str.charCodeAt(i));
    }
    return result
}
```

Attach to native functions:

```javascript
Interceptor.attach(Module.findExportByName("<native lib>", "<function>"), {
    onEnter: function (args) {        
	    // Set a custom property
	    this.custom = "yes";
		// args[0] is a expected to be a pointer to a string
		console.log(Memory.readUtf8String(args[0]));
    },
    onLeave: function (retval) {
	    if(this.custom == "yes"){
		    retval.replace(0) // Replace return value
	    }
    }
});
```

Replace native function implementation:

```javascript
const strstrPtr = Module.getExportByName('libc.so', 'strstr');
const strstr = new NativeFunction(strstrPtr, 'pointer', ['pointer', 'pointer']);
Interceptor.replace(strstrPtr, new NativeCallback((haystack, needle) => {
	const haystackStr = Memory.readUtf8String(haystack);
	const needleStr = Memory.readUtf8String(needle);
	
	console.log(haystackStr);
	console.log(needleStr);
	
	const res = strstr(haystack, needle);
	return new NativePointer(res);

}, 'pointer', ['pointer', 'pointer']));
```

Attach to all exported functions of a module:

```javascript
const lib = "libfoo.so";
Module.enumerateExportsSync(lib).map((x) => {
	if (x.type == "function") {
		console.log("[!] Attaching to: " + x.name);
		Interceptor.attach(Module.findExportByName(lib, x.name), {
			onEnter: function (args) {
				console.log("Entering " + x.name);
			},
			onLeave: function (retval) {
				console.log("Leaving " + x.name);
			}
		});
	}
});
```

Attach to module internal function (not exported):

```javascript
const offset = 0x00000fa0; // from radare2 or Ghidra (for Ghidra see this: https://stackoverflow.com/questions/68332781/frida-hook-native-non-exported-functions)
const baseAddress = Module.getBaseAddress(<module name>);
Interceptor.attach(baseAddress.add(offset), {
	onEnter: function (args) {
		console.log("Entered internal function");
		this.buff = args[0];
		
	},
	onLeave: function (retval) {
		console.log("Hex dump the result ");
		console.log(hexdump(retval, {
			offset: 0, 
				length: 24, 
				header: false,
				ansi: false
		}));
		// OR use saved buffer pointer in the onEnter hook if retval is something different
		const buff = Memory.readByteArray(this.buff,numBytes);
		console.log(hexdump(buff, {
			offset: 0, 
				length: 24, 
				header: false,
				ansi: false
		}));
	}
});
```

Scan memory for pattern:

```javascript
const flagLib = Process.getModuleByName("libflag.so");
const res = Memory.scanSync(flagLib.base, flagLib.size, "4d 48 4c 7b"); // Search for MHL{
if (res.length > 0) {
	res.forEach(element => {
		try{
			console.log(Memory.readUtf8String(element.address));    
		}catch(e){
			console.log("[x] Cannot read memory at " + element.address + "as string")
		}
		
	});
}
```

It's possible to use "?" as placeholder.

Dump `char *arr[]` (array of char pointers):

```javascript
const readString = Memory.readUtf8String;
function dumpCharPointerArray(arrayPtr){
    var values = [];
    var idx = 0;
    while (true) {
        // readPointer at arrayPtr + idx * pointerSize
        var rawPtr = arrayPtr.add(idx * Process.pointerSize);
        var valuePtr = Memory.readPointer(rawPtr);
        if (valuePtr.isNull()) break;
        var s = readString(valuePtr);
        values.push(s);
        idx++;
    }
    return values
}
```

Hook `posix_spawn` (based on [frida-launchd-spawn.js](https://gist.github.com/trufae/06cd2a4a5e2b1b4ad1a30e5b72d4d2c5)):

```javascript
Interceptor.attach(Module.findExportByName('/usr/lib/system/libsystem_kernel.dylib', 'posix_spawn'), {
    onEnter: function (args) {

    // Dump argv if present
    try {
        const argv_ptr = args[4];
        if (!argv_ptr.isNull()) {
            const argv = dumpCharPointerArray(argv_ptr)
            if (argv.length > 0) {
                // pretty print
                console.log('posix_spawn argv (' + argv.length + '):');
                for (var i = 0; i < argv.length; i++) {
                    console.log('  [' + i + '] ' + argv[i]);
                }
            }
        }
    } catch (e) {
        // safe fallback if reading memory fails
        console.log('error reading argv: ' + e);
    }
  },
  onLeave: function (ret) {
  }
});
```

## Android

Override Kotlin `companion`:

```javascript
const Companion = Java.use('<class>$Companion');
Companion.<metodName>.implementation = function (args) {
	// do something
}
```

Invoke class instance method - [ref](https://alyagomaa.github.io/blog/Using-Frida-to-call-unused-android-methods/): 

```javascript
Java.perform(function (){
	Java.choose("<target class>" , { 
		onMatch: function(instance){
			// This function will be called for every instance found by frida
			console.log("Instance: " + instance );
			...
		},
		onComplete: function(){
		  //will be called when the method is completed.
		} 
	});
})
```

## iOS

Attach to method implementation:

```javascript
const func = ObjC.classes[<class>][<method signature>];
Interceptor.attach(func.implementation,{
    onEnter: function(args){
	    // do something
    },
    onLeave: function (retval) {
        // do something
    }
});
```

Attach to an Objective-C class' instance method:

```javascript
if (ObjC.available) {
    var targetClass = ObjC.classes['<target class>'];

    Interceptor.attach(targetClass["<method signature>"].implementation, {
        onLeave: function (retval) {
			// Do something
        }
    });
}
```

Invoke class instance method - iOS:

```javascript
ObjC.choose(ObjC.classes['<class>.<instance method>'],{
    onMatch: (instance) => {
        console.log("[!]Flag is: " + instance['- flag']().text())
    }, 
    onComplete: () => {
        // Do nothing
    }
})
```

For iOS, function arguments start from index 2 and can be processed as follows:

```javascript
onEnter: function(args){
    console.log("[>] Arguments: " + new ObjC.Object(args[2]));;
},
```

Initialize a `NSString` object:

```javascript
var nsstring = ObjC.classes.NSString.stringWithString_("jackfromfrida");
```

`UIKit` code must be ran on the main thread in order to properly work. The following snippet allows to queue function on the main thread queue:

```javascript
ObjC.schedule(ObjC.mainQueue, function () {
    // <-- All UIKit code goes here
});
```

Close keyboard (globally):

```javascript
function closeKeyboard(){
    ObjC.schedule(ObjC.mainQueue, function () {
       const app = ObjC.classes.UIApplication.sharedApplication();
       var sel = ObjC.selector("resignFirstResponder");
       // sendAction:to:from:forEvent:
       app.sendAction_to_from_forEvent_(sel, null, null, null);       
    })
}
```

Close keyboard (globally) invoking `- endEditing:YES`:

```javascript
function closeKeyboard(f=null){
    let controllers = Object.keys(ObjC.classes);
    if(f != null){
        controllers = controllers.filter(x=>x.includes(f));
    }
    controllers.forEach((c, _) => {
        // Get the active instance for that controller, whether it exists
        ObjC.choose(ObjC.classes[c],{
        	onMatch: (instance) => {
                // use '- endEditing:' for closing the keyboard on the active controller's view
                ObjC.schedule(ObjC.mainQueue, function () {
        			instance.view()['- endEditing:']();
        		})
        	}, 
        	onComplete: () => {
        		// Do nothing
        	}
        })
    })
}
```

Close keyboard in specific view invoking `- endEditing:YES`:

```javascript
const controller = ObjC.classes['<controller class name>']

ObjC.choose(controller,{
	onMatch: (instance) => {
		ObjC.schedule(ObjC.mainQueue, function () {
			instance.view()['- endEditing:']()
		})
	}, 
	onComplete: () => {
		// Do nothing
	}
})
```

