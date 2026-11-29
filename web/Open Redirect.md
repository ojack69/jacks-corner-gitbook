# Open Redirect

DOM-based open redirects sinks:

```javascript
location
location.host
location.hostname
location.href
location.pathname
location.search
location.protocol
location.assign()
location.replace()
open()
element.srcdoc
XMLHttpRequest.open()
XMLHttpRequest.send()
jQuery.ajax()
$.ajax()
```

### Bypasses

Multiple /:

```
?url=https:///google.com
```

Space before the url:

```
?url=+https://google.com
```

Escape char on the second /:

```
?url=+https:/\/google.com
```


`startWith` or `indexOf` "target.com:" 

```
target.com.attacker.com
```

Fake relative: 

```
//attacker.com
```

/\\? before the @:

```
https://attacker.com\@target.com
https://attacker.com?@target.com
```

Multiline regex: 

```
attacker.com%0d%0atarget.com
```
