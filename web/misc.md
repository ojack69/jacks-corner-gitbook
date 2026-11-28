# Miscellaneous

## API Testing

Interesting endpoints: 

```
/api
/swagger/index.html
/openapi.json
/api/swagger/v1
/api/swagger
/openapi/ui/
```

When fuzzing API endpoint via **SSRF** or **Server-Side Parameter Pollution**, it's worth trying to append a `%23` (URL-Encoded #) to break the URL parsing when the server is appending some stuff AFTER the injected payload:

```
https://vulnerablesite/path_before/{{injection_point}}/{{?query_params or path slices appendend by the server}}
```

## Bruteforcing

Brute-force HTTP POST form with Hydra:

```
hydra -c 1 -l admin -P /usr/share/wordlists/rockyou.txt 192.168.56.118 http-form-post '/admin/:username=^USER^&password=^PASS^:Login'
```

Interesting not common endpoints:

```
/_vti_pvt/service.pwd # https://stackoverflow.com/questions/1163820/what-are-vti-cnf-vti-pvt-vti-script-and-vti-txt-folders
/__better_errors # https://github.com/BetterErrors/better_errors?tab=readme-ov-file#better-errors - Debug console can allow RCE
home/000~ROOT~000 # https://github.com/stefanpejcic/wordpress-malware/blob/9b74dec23ed0e8041f9c49de1fcd568f5342796e/23.10.2020/sy.php - Symlink attack already carried out by other attackers
```
## Broken Access Control

Here's a list of worth-to-try restriction bypasses:

- Some application frameworks support various non-standard HTTP headers that can be used to override the URL in the original request, such as `X-Original-URL` and `X-Rewrite-URL`. If a website uses rigorous front-end controls to restrict access based on the URL, but the application allows the URL to be overridden via a request header, then it might be possible to bypass access controls like `DENY: POST, /admin/deleteUser, managers`.
- The Spring framework have enabled the `useSuffixPatternMatch` option. This allows paths with an arbitrary file extension to be mapped to an equivalent endpoint with no file extension. In other words, a request to `/admin/deleteUser.anything` would still match the `/admin/deleteUser` pattern. Prior to Spring 5.3, this option is enabled by default.
- Append a trailing `/`: `/admin/deleteUser` to `/admin/deleteUser/`.
- Uppercase the URL path: `/admin/deleteUser` to `/ADMIN/DELETEUSER`.
- Try different HTTP verbs.
- `Referer` header tampering if the application has Referer-based access controls.


## Information Gathering

Enumerate server technology by 404 page; see [this](https://0xdf.gitlab.io/cheatsheets/404#)

## WAF Filters Bypasses

Bypass WAF filters using XOR operations: [XORPass](https://github.com/devploit/XORpass?tab=readme-ov-file).

Take a look at [Obfuscating attacks using encodings](https://portswigger.net/web-security/essential-skills/obfuscating-attacks-using-encodings).

Bypass path-based WAF restriction appending non-printable and extended-ASCII characters that will be ignored by the server:

```
\x09 # Spring
\xA0 # Express
\x1C-1F # Flask
```

## Generic Bypasses

Use XORing to bypass filters; following a useful script:

```python
from string import printable, ascii_letters
import sys
import re

def shellquote(s):
    return "'" + s.replace("\","\\").replace("\"","\\"").replace("'", "\'") + "'"

input_string = sys.argv[1] if len(sys.argv) > 1 else print("No input provided") or exit(1)
banned = sys.argv[2] if len(sys.argv) > 2 else ""
separator = sys.argv[3] if len(sys.argv) > 3 else "+"

charset = printable[:-6]
banned = re.compile(banned)
alphabet = {}

for letter in ascii_letters:
    if not banned.match(letter):
        alphabet[letter] = letter
        continue
    for i in charset:
        if banned.match(i):
            continue
        for j in charset:
            if banned.match(j):
                continue
            tmp = ord(i) ^ ord(j)
            if(chr(tmp) == letter):
                alphabet[letter] = (i, j)
                break
        if letter in alphabet.keys():
            break

output_string = []
for c in input_string:
    if c in alphabet.keys() and type(alphabet[c]) is tuple:
        (s1, s2) = alphabet[c]
        output_string.append(f"({shellquote(s1)} ^ {shellquote(s2)})")
    else:
        output_string.append(f"({shellquote(c)})")

print(separator.join(output_string))
```

## Automatic Testing

Generic `nuclei` scan command:

```shell
nuclei -c <number of concurrent templates> -rl <rate limit/concurrent request> -H 'Cookie:  <cookie>' -u <target> -o nuclei-result.txt -sresp
```

- `-c` : set the max number of concurrent templates to run.
- `-rl`: set the max number of concurrent HTTP requests.
- `-sresp`: save all requests and responses in the output file (`-o`)


Verb Tampering with `feroxbuster`:

```shell
feroxbuster -u <target> -m GET,POST -w /usr/share/dirb/wordlists/small.txt -
-burp-replay --replay-codes 200,201,301,302,400,401

# Silent and without recursion, useful to pipe output to other users
feroxbuster --silent -n -u <target> -m GET,POST -w /usr/share/dirb/wordlists/small.txt --burp-replay --replay-codes 200,201,301,302,400,401
```

**Note**:

- `--burp-replay`: sets replay proxy to localhost:8080 and allows insecure HTTPS
- `--replay-codes`: replays specified status codes to specified replay proxy