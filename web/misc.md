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