# Request Smuggling

## HTTP/1.1

Most HTTP request smuggling vulnerabilities arise because the HTTP/1 specification provides two different ways to specify where a request ends: the `Content-Length` header and the `Transfer-Encoding` header.

- The `Transfer-Encoding` header is used to specify that the request body contains one or more *chunks*.
- Each chunk consists of the chunk size in bytes (expressed in hexadecimal), followed by a newline, followed by the chunk contents. The message is terminated with a chunk of size zero.

Example of chunk:

```
POST /search HTTP/1.1
Host: normal-website.com
Content-Type: application/x-www-form-urlencoded
Transfer-Encoding: chunked

b
q=smuggling
0
```

Websites that use **HTTP/2** end-to-end are inherently immune to request smuggling attacks. As the HTTP/2 specification introduces a single, robust mechanism for specifying the length of a request, there is no way for an attacker to introduce the required ambiguity.

**The attack**: If the front-end and back-end servers behave differently in relation to the (possibly obfuscated) `Transfer-Encoding` header, then they might disagree about the boundaries between successive requests, leading to request smuggling vulnerabilities.

- **CL.TE**: the front-end server uses the `Content-Length` header and the back-end server uses the `Transfer-Encoding` header. 
- **TE.CL**: the front-end server uses the `Transfer-Encoding` header and the back-end server uses the `Content-Length` header.
- **TE.TE**: the front-end and back-end servers both support the `Transfer-Encoding` header, but one of the servers can be induced not to process it by obfuscating the header in some way.

\***Note**: Smuggled request must contain a body otherwise the back-end server will see the smuggled  and the following requests as two distinct normal requests. Smuggling a request that contains a body implies that the next request on the connection will be appended to it.

**CL.TE**

- `Content-Length` value should wrap the whole request.
- The chunk in the body of arbitrary size is followed by the content to be smuggled.

Example of **CL.TE**:

```
POST / HTTP/1.1
Connection: keep-alive
Content-Type: application/x-www-form-urlencoded
Content-Length: 13
Transfer-Encoding: chunked

0

SMUGGLED
```

**TE.CL**

- The first chunk contains the whole request body and it's followed by a 0-length chunk.
- The `Content-Length` value is set to wrap the body until the first chunk size, leaving the rest of the body unprocessed (smuggled).
- The trailing sequence `\r\n\r\n` following the final `0` is needed.

Example of **TE.CL**:

```
POST / HTTP/1.1
Host: vulnerable-website.com
Content-Length: 3 // Note that 3 because of "\r\n" + "8"
Transfer-Encoding: chunked

8
SMUGGLED // There insert an HTTP request well formatted (if post, must contain content-length/transfer-encoding and content-type header)
0


```

\*Note: smuggled content-length must consider the fact that the next request will be included into the body of the smuggled request

**TE.TE**

- To uncover a TE.TE vulnerability, it is necessary to find some variation of the `Transfer-Encoding` header such that only one of the front-end or back-end servers processes it, while the other server ignores it.
- The `Content-Length` value is set to wrap the body until the first chunk size, leaving the rest of the body unprocessed (smuggled).
- The trailing sequence `\r\n\r\n` following the final `0` is needed.

Example of  `Transfer-Encoding` obfuscation:

```
Transfer-Encoding: xchunked

Transfer-Encoding : chunked

Transfer-Encoding: chunked
Transfer-Encoding: x

Transfer-Encoding:[tab]chunked

[space]Transfer-Encoding: chunked

X: X[\n]Transfer-Encoding: chunked

Transfer-Encoding
: chunked
```

## HTTP/2

HTTP/2 messages are sent over the wire as a series of separate "frames". Each frame is preceded by an explicit length field, which tells the server exactly how many bytes to read in. Therefore, the length of the request is the sum of its frame lengths. With this mechanism, there is no way for an attacker to introduce the required ambiguity as long as the website uses HTTP/2 end to end.

### HTTP/2 downgrading

As HTTP/2 is still relatively new, web servers that support it often still have to communicate with legacy back-end infrastructure that only speaks HTTP/1:

- **HTTP/2 downgrading**: Many websites have an HTTP/2-speaking front-end server, but deploy this in front of back-end infrastructure that only supports HTTP/1. This means that the front-end effectively has to translate the requests it receives into HTTP/1. When the HTTP/1-speaking back-end issues a response, the front-end server reverses this process to generate the HTTP/2 response that it returns to the client.

HTTP/2 don't have to specify their length explicitly in a header; in a downgraded HTTP/2 request to HTTP/1 a `Content-Length` header is derived from the sum of the lengths of the frames the request is composed by.

- However, it's possible to explicit the `content-length` header\* in a HTTP/2 request. By specs, it must match the sum of the lengths of the frames but it isn't always validated and the `content-legnth` **could be used as it is in the downgraded request**, making room for some smuggling attacks (**H2.CL**).
- Chunked transfer encoding is incompatible with HTTP/2 and the spec recommends that any `transfer-encoding: chunked` header you try to inject should be stripped or the request blocked entirely. If the front-end server fails to do this, and subsequently downgrades the request for an HTTP/1 back-end **that does support chunked encoding,** this can also enable request smuggling attacks (**H2.TE**).
- Since HTTP/2 messages are binary rather than text-based, the boundaries of each header are based on explicit, predetermined offsets rather than delimiter characters and therefore `\r\n` can be used as part of an header value. If the front-end server downgrades an HTTP/2 request containing these characters, these will be interpreted as delimiter, leading to an header injection via **CRLF injection**. Useful when previous techniques are being blocked by the front-end server.
	- Take a look to [HTTP/2 exclusive vectors](https://portswigger.net/web-security/request-smuggling/advanced/http2-exclusive-vectors) for other injectable vectors!
- **Response queue poisoning** is a form of request smuggling attack that causes a front-end server to start mapping responses from the back-end to the wrong requests.
- **HTTP/2 Request splitting** is a form of request smuggling attack similar to the **response queue poisoning** where a complete HTTP request is smuggled but, this time, it is smuggled in an HTTP/2 header instead of the body.
- **HTTP Request Tunneling** is a form of request smuggling attack that is useful when the server doesn't use the same connection for the attacker and the victim. The attack consists into sending a single request that will elicit two responses from the back-end, where the second response is nested into the first response so that the front-end server only sees one request and one response.

\*Note: HTTP/2 requests's headers are always lowercase

### H2.CL

- Set `content-length` to 0.
- In the body, pass the whole request to smuggle with a `Content-Length` a little greater than the effective request body size so that the next request is not processed.

Example:

```
GET / HTTP/2
content-type: application/x-www-form-urlencoded
content-length: 0

SMUGGLED
```

### H2.TE

- Set the header `transfer-encoding: chunked`.
- In the body pass an empty chunk followed by the request to smuggle

Example:

```
GET / HTTP/2
content-type: application/x-www-form-urlencoded
transfer-encoding: chunked

0

SMUGGLED
```

### Request Smuggling via CRLF Injection

- Inject the `Content-Length` header or the `Transfer-Encoding` header in another request header by using `\r\n` chars.
### Response queue poisoning

\*Note: This attack is possible both via classic HTTP/1 request smuggling and by exploiting HTTP/2 downgrading.

Criteria:

- The TCP connection between the front-end server and back-end server **is reused for multiple request/response cycles**.
- The attacker is able to successfully **smuggle a complete, standalone request** that receives its own distinct response from the back-end server.
 - The attack does not result in either server closing the TCP connection. Servers generally close incoming connections when they receive an invalid request because they can't determine where the request is supposed to end. When performing request smuggling, this typically happens with the "leftovers" of last request to be appended to the smuggled request body that are not included by the smuggled `Content-Length`; **the remaining part of this request don't form a valid request and therefore causes a connection close**.

The key is to smuggle a complete request instead of just a prefix like in the classic smuggling attacks. Once the response queue is poisoned, the attacker can just send an arbitrary request to capture another user's response since the response queue is misaligned due the smuggled complete request.

Example:

```
POST / HTTP/1.1\r\n
Host: vulnerable-website.com\r\n
Content-Type: x-www-form-urlencoded\r\n
Content-Length: 61\r\n
Transfer-Encoding: chunked\r\n
\r\n
0\r\n
\r\n
GET /anything HTTP/1.1\r\n // Complete request
Host: vulnerable-website.com\r\n
\r\n
GET / HTTP/1.1\r\n // Next request not being broken
Host: vulnerable-website.com\r\n
\r\n
```

### HTTP/2 request splitting

When performing a request splitting attack, it's important to take in account the **front-end rewriting**:

- The front-end server, during the downgrade, may be appending the `Host` header to the downgraded request last header; because of the request splitting, the downgraded request (the first slice) might not have any host header and, eventually, the smuggled request (the second slice) might result in two `Host`headers.
	-  Position the injected `Host` header so that it ends up in the first request once the split occurs

### HTTP request tunnelling

Request tunnelling is possible with both HTTP/1 and HTTP/2 but is considerably more difficult to detect in HTTP/1-only environments. 

- Due to the way persistent (keep-alive) connections work in HTTP/1, even if two responses are received, this doesn't necessarily confirm that the request was successfully smuggled

Leak internal headers:

- Inject into an arbitrary HTTP/2 header a `Content-Length` header via CRLF injection followed by a `\r\n\r\n` and an incomplete body form field such as `exfiltrate=`
	- During downgrade, the front-end server will append internal headers to this field
- Tune the `Content-Length` value

A **blind request tunnelling** is when the front-end server only returns the number of bytes specified in the `Content-Length` of the main response so that the tunnelled request's response is never returned to the attacker.

It's possible to abuse `HEAD` requests, if supported to force the front-end to over-read the main response, making a blind tunnel not blind.

- Responses to `HEAD` requests often contain a `content-length` header even though they don't have a body of their own. Some front-end servers fail to account for this and attempt to read in the number of bytes specified in the header regardless.

Request tunnelling using `HEAD` method:

- Inject into an arbitrary HTTP/2 header a complete HTTP request via CRLF injection
- Tune the `Content-Length` value

### Client-side Desync Attacks

A **client-side desync (CSD)** is an attack that makes the victim's web browser desynchronize its own connection to the vulnerable website.

#### CL.0

CL.0 is a type of **desync attack**. If the back-end server can be persuaded to assume that each request finishes at the end of the headers (as if the request has `Content-Length: 0`), but the front-end still uses the `Content-Length` header to determine where the request ends, it's possible to exploit this discrepancy for HTTP request smuggling.

- To probe for CL.0 vulnerabilities, first send a request containing another partial request in its body, then send a normal follow-up request. You can then check to see whether the response to the follow-up request was affected by the smuggled prefix.

The backend-server behaviour of not reading a request body is typical for endpoints that aren't expecting `POST` requests, such as static files or server-level redirects.

 For these attacks to work:
 
 - **The target web server must not support HTTP/2.** Client-side desyncs rely on HTTP/1.1 connection reuse, and browsers generally favor HTTP/2 where available.
	 - or the victim will access the site via a forward proxy that only supports HTTP/1.1. 
 - Some of the endpoints on the target web server responds to `POST` requests without reading in the body.
 - The web server allows the browser to reuse the same connection for additional requests.

**Key concept**: the web server responds to a `POST` request without reading its body (eventually containing a smuggled request/prefix), leaving it on the server's TCP/TLS socket after it responds to the initial request, desyncing the connection with the browser when next requests arrive.

Attack stages:

1. The victim visits a web page on an arbitrary domain containing malicious JavaScript.
2. The JavaScript causes the victim's browser to issue a request to the vulnerable website. This contains an attacker-controlled request prefix in its body, much like a normal request smuggling attack.
3. The malicious prefix is left on the server's TCP/TLS socket after it responds to the initial request, desyncing the connection with the browser.
4. The JavaScript then triggers a follow-up request **down the poisoned connection** (if using a different connection, the attack will fail). This is appended to the malicious prefix, eliciting a harmful response from the server.

**Note**: As these attacks don't rely on parsing discrepancies between two servers, this means that even single-server websites may be vulnerable.

To check if the web server is ignoring a `POST` body:

- Send a request in which the specified `Content-Length` is longer than the actual body. If the server responds immediately, it's a potential CSD vector.

Most likely candidates are endpoints that aren't expecting `POST` requests, such as static files or server-level redirects. Alternatively, the same behaviour can be found by triggering a server error.

Javascript exploit code:

```javascript
fetch('https://<target>', {
        method: 'POST',
        body: '<gadget request to smuggle>',
        mode: 'cors', // needed to prevent 302 redirect following
        credentials: 'include',
    }).catch(() => {
        fetch('<request to capture>', {
        mode: 'no-cors',
        credentials: 'include'
    })
})
```

### Pause-based desync attacks

Pause-based desync vulnerabilities can occur when a server times out a request but leaves the connection open for reuse.

- Servers are commonly configured with a read timeout. If they don't receive any more data for a certain amount of time, they treat the request as complete and issue a response, regardless of how many bytes they were told to expect.

#### Server-side pause-based desync

Conditions:

- The front-end server must immediately forward each byte of the request to the back-end rather than waiting until it has received the full request.
- The front-end server must not (or can be encouraged not to) time out requests before the back-end server.
- The back-end server must leave the connection open for reuse following a read timeout.

Flow:

1. The front-end forwards the headers to the back-end, then continues to wait for the remaining bytes promised by the `Content-Length` header.
2. After a while, the back-end times out and sends a response, even though it has only consumed part of the request. At this point, the front-end may or may not read in this response and forward it to us.
3. We finally send the body, which contains a basic request smuggling prefix in this case.
4. The front-end server treats this as a continuation of the initial request and forwards this to the back-end down the same connection.
5. The back-end server has already responded to the initial request, so assumes that these bytes are the start of another request.

Check [this](https://portswigger.net/web-security/request-smuggling/browser/pause-based-desync)for burp usage for testing pause-based desyncs:

```python
def queueRequests(target, wordlists):
    engine = RequestEngine(endpoint=target.endpoint,
                           concurrentConnections=1, # allow only one connection
                           requestsPerConnection=500,
                           pipeline=False
                           )

    engine.queue(target.req, pauseMarker=['\r\n\r\n'], pauseTime=61000) # pause for 61 seconds after sending bytes until specified marker
    engine.queue(target.req) # Any followup request

def handleResponse(req, interesting):
    table.add(req)
```

## Bypasses

Try adding a `\r` or a ` ` before the headers `content-length` or `transfer-encoding` to trigger possible disambiguity between frontend and backend server.