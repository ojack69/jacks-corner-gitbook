# Debugging
## Java

Identify java origin from task manager:
 - check any given process properties in Process Explorer by right-clicking on the process name and choosing _Properties_

Compile test.java:

```
javac -source 1.8 -target 1.8 test.java
```

Package Java File:

```
jar cmvf META-INF/MANIFEST.MF test.jar test.class
```

Start Spring application with with remote debug enabled:
```
java -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=9898 -jar ~/NumberGame.jar
```

In a typical Java servlet, HTTP request handler functions are named as follows:

- _doGet_
- _doPost_
- _doPut_
- _doDelete_
- _doCopy_
- _doOptions_



## .NET

Run/Compile `dotnet` console script:

```shell
# init project
dotnet new console 

# edit Program.cs

# Build
dotnet build
# Run - will also build
dotnet run 
```

Build and run a C# script using `mono`:

```shell
# Install dependency
sudo apt install mono-devel

# Build exe
mono-csc <cs script path>

# Run Exe
mono <output exe>
```


When debugging a .NET application, due to the optimizations that are applied to the executables at runtime, breakpoint might not be considered due to line mismatching.
For compiled executables (generally builded as Release), the following directive will be found:

```c#
[assembly: Debuggable(DebuggableAttribute.DebuggingModes.IgnoreSymbolStoreSequencePoints)]
```

When this is true (optimization are enabled), using `dnSpy` edit the attribute to this:

```c#
[assembly: Debuggable(DebuggableAttribute.DebuggingModes.Default | DebuggableAttribute.DebuggingModes.DisableOptimizations | DebuggableAttribute.DebuggingModes.IgnoreSymbolStoreSequencePoints | DebuggableAttribute.DebuggingModes.EnableEditAndContinue)]
```

This will disable most of the optimizations and ease the debugging.

From `dnSpy`, attach to process `w3wp.exe`; this is the IIS worker process under which any IIS application instance runs.

## Python

Visual Studio Remote Debugging using [ptvsd](https://github.com/microsoft/ptvsd):

```shell
python -m ptvsd --host localhost --port 5678 --wait myfile.py
```

Alternatively, edit the entry point script adding the following snippet:

```python
import ptvsd
# By default, _ptvsd_ will start the debugger on port 5678.
ptvsd.enable_attach(redirect_output=True)
print("Now ready for the IDE to connect to the debugger")
ptvsd.wait_for_attach()
```


## MySQL

Enable logging to file by editing the `/etc/mysql/my.cnf`, enabling the following directives:

```ini
general_log_file = /var/log/mysql/mysql.log
general_log = 1
```


## PHP

Enable verbose error displaying by setting the following directive in the `php.ini`:

```ini
display_errors = On
```

Enable (remote) debugging:

```ini
[XDebug]  
xdebug.mode=debug  
xdebug.start_with_request=yes  
zend_extension="<path to xdebug.so>"  
xdebug.client_host=127.0.0.1  
xdebug.client_port=9000
; If debugger is to be reachable remotely
;xdebug.remote_enable=1  
;xdebug.remote_handler=dbgp  
;xdebug.remote_log="/tmp/log/xdebug.log"
```

On Visual Studio:

```json
{
    "version": "0.2.0",
    "configurations": [

        {
            "name": "Xdebug",
            "type": "php",
            "request": "launch",
            "port": 9000
        }
    ]
}
```
