# Host Header Attacks

Useful resources: [Password Reset Poisoning](https://www.skeletonscribe.net/2013/05/practical-http-host-header-attacks.html)

The `X-Forwarded-Host` (XFH) header is a standard header for identifying the original host requested by the client generally used when the original requested service is behind reverse proxies (load balancers, CDNs). 
It could be enabled by default and exploitable to perform Host Header injections.

Following some other headers with similar purposes as `X-Forwarded-Host`:

- `X-Host`
- `X-Forwarded-Server`
- `X-HTTP-Host-Override`
- `Forwarded`

Web servers allow a port to be specified in the Host header, but ignore it for the purpose of deciding which virtual host to pass the request to; it's possible to inject an evil host with the following payload:

```
POST /targeturl HTTP/1.1
Host: legitmhostname:@evilhostname
```

Sometimes it's possible to bypass IP-based restrictions using the `X-Forwarded-For` or `X-Real-IP` headers.

Another possible approach is to try adding duplicate Host headers, useful when different system are involved and their host header handling is different:

```
GET /targeturl HTTP/1.1
Host: vulnerable-website.com # <--- Correctly routes the request
Host: bad-stuff-here # <--- used by the second system
```

A variant to this attack is to indent an host header since it could be ignored by the first system since it's not `^Host: .*$` but processed by the second one.

Custom proxies sometimes fail to validate the request line properly, which can allow you to supply unusual, malformed input with unfortunate results and route the request to an upstream URL.

Example:

```
GET @private-intranet/example HTTP/1.1
```

- The resulting upstream URL will be http://backend-server@private-intranet/example

Poorly implemented HTTP servers sometimes work on the dangerous assumption that certain properties, such as the Host header, are identical for all HTTP/1.1 requests sent over the same connection.

- send an innocent-looking initial request followed by a malicious one down the **same connection**.
## Misc

Leak `nginx` internal server name by providing a request with HTTP/1.0 and no `Host`header.

- This is possible when an HTTP response reflects the request's headers.
- [Blank host header trick](https://medium.com/the-volatile-triad/hacking-the-blank-host-header-trick-e280efbaf274)