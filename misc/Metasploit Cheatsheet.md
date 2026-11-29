
## Metasploit Framework


### MSF Console

Check the state of databases:

```
- db_status
```

Show all available modules:

```
- show all
```

Show specific type of module:

```
- show <module: for example, exploits - see show -h>
- show type:<module>
```

Search module by name:

```
- search <term>
```

Search module by attributes (combinable):

```
- search cve:<cve>
- search platform:<windows|linux>
- search type:<module>
- search name:<name>
```

Use a module:

```
- use <module name or index after search>
```

Show module options:

```
- show options OR options
```

Set option value:

```
- set <option name> <value>
- setg <option name> <value> - set globally
```

Get information about the module:

```
- info
```

Run the module:

```
- run OR exploit
```

List active sessions:

```
- sessions
```

Rename a session:

```
- sessions -n <name> <session id>
```

Kill a session:

```
- sessions -k <session id>
```

Load an installed plugin:

```
- load <plugin name>
```

Load a custom script:

```
- resource <script path>
```

Connect to an host, similarly to netcat, for example to perform banner grabbing:

```
- connect <options> <host> <port>
- see connect -h
```

List enumerated hosts:

```
- hosts
```

List enumerated services:

```
- services
```

List enumerated vulnerabilities:

```
- vulns
```

### MSF Workspaces

List workspaces:

```
- workspace
```

Add workspace:

```
- workspace -a <name>
```


Switch workspace:

```
- workspace <name>
```

Remove workspace:

```
- workspace -d <name>
```

Rename workspace:

```
- workspace -r <current name> <new name>
```

### MSF: Information Gathering & Enumeration

Manually import nmap xml scan result into MSF:

```
- db_import <xml path>
```

Perform an nmap scan from within MSF:

```
- db_nmap <nmap flags and options>
```

### MSF: WMAP

WMAP is available as an MSF plugin and can be loaded directly into MSF:

```
- load wmap
```

Available commands:

```
- wmap_modules
- wmap_nodes 
- wmap_run // launch all modules, a subset matching a regex or based on the specified *profile*
- wmap_sites // list, add and remove sites - see wmap_sites -h
- wmap_targets // list, add and remove targets (sites added from previous command) 
- wmap_vulns
```

### MSFVenom

```
- msfvenom --list  payloads // list available payloads
- msfvenom --list format // list available formats
- msfvenom --list archs // list available architectures
- msfvenom --list encoders // list available encoders
```

It's possible to specify the architecture with this option:

```
- -a <arch>
```

To use a payload:

```
- -p | --payload <payload> <PAYLOAD PARAMS in the format name=value>
```

To specify the format:

```
- -f | --format <format>
```

To specify an encoder:

```
- -e | --encoder <encoder>
```

To specify the number of iterations for the encoding:

```
- -i | --iterations <iterations>
```

Inject payloads into legitimate Windows Portable Executables

```
- -x | --template 
```

```
Preserve the binary behaviour of the specified template:
- -k | --keep
```

### Meterpreter

Get OS info:

```
- sysinfo
```

Get current user id and privileges:

```
- getuid
- getprivs
```

Get environment variable:

```
- getenv <variable>
```

Background current session:

```
- background | CTRL + z
```

Edit file:

```
- edit <file path>
```

Download file:

```
- download <file path> <local destination | default current path>
```

Upload file:

```
- upload <local file path> <remote destination | default current path>
```

Search for a file or directory:

```
- search -d <starting path> -f <file name>
```

Open a shell:

```
- shell
```

List processes:

```
- ps
```

Migrate to process:

```
- pgrep <process> // obtain the process PID, for example: explorer or lsass
- migrate <PID> // migrate meterpreter session to PID (explorer will be x64)
OR
- migrate -N <process name>
```

Run command on the target system:

```
- execute <command>
```

Upgrade simple shell to meterpreter:

```
- Background current session
- use post/multi/manage/shell_to_meterpreter

OR

- sessions -u <session id>
```

Post exploitation useful commands:

```
- getsystem - try elevate privileges
- hashdump - dump password hashes
- screenshot - take a screenshot of a desktop session
- keyscan_start | keyscan_stop | keyscan_dump - start recording, stop recording and dump keytrokes from an active user session
- screenshare - watch user's desktop in realtime
- clearev - remove event logs
```

### Post-Exploitation Modules

```
- post/windows/manage/migrate - migrate to process
- post/windows/manage/archmigrate - change current process architecture
- post/windows/gathern/win_privs - Windows Gather Privileges Enumeration
- post/windows/gather/enum_logged on_users
- post/windows/gather/checkvm - Check if running in a windows VM
- post/windows/gather/enum_applications
- post/windows/gather/enum_av_excluded - Enumerate AV exclusions
- post/windows/gather/enum_computers - Enum computers that are part of the domain
- post/windows/gather/enum_patches - Enum installed hotfixes
- post/windows/gather/enum_shares - Enum SMB shares
- post/windows/manage/enable_rdp
```

### MSF: Pivoting

Add route to another subnet:

```
- run autoroute -s <subnet>
OR
- use post/multi/manage/autoroute
```

List active routes:

```
- run autoroute -p
```

Port forwarding:

```
- portfw add -l <local port> -p <remote port> -r <remote address>
```
