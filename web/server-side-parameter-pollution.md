# Server-Side Parameter Pollution

Server-side parameter pollution occurs when a website embeds user input in a server-side request to an internal API without adequate encoding.

```
Request -> Front-End -> Back-End -> Internal API
```

To test for server-side parameter pollution in the query string, place query syntax characters in your input and observe how the application responds:

 - `#` (**URL-encoded**): attempt to truncate the server-side request.
 - `&` (**URL-encoded**): attempt to inject or override existing parameters in the query string.
 - `=`

Examples:

```
// # truncation
GET /userSearch?name=peter%23foo&back=/home 

// Parameter injection with &
GET /userSearch?name=peter%26foo=xyz&back=/home

// Parameter overriding with &
GET /userSearch?name=peter%26name=carlos&back=/home
```

Note: **the same technique is applicable in POST requests!