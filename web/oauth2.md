# OAuth2

Useful resource: [https://portswigger.net/web-security/oauth](https://portswigger.net/web-security/oauth)

Interesting endpoints:

```
/.well-known/oauth-authorization-server
/.well-known/openid-configuration
```

These will often return a JSON configuration file containing key information, such as details of additional features that may be supported

When auditing an OAuth flow, you should try experimenting with the `redirect_uri` parameter to understand how it is being validated:

- Check if the domains are validated by checking only the starting value of the provided string: Es: `redirect_uri.startsWith("<valid domain>")`
- By appending extra-values to the default `redirect_uri` you might be able to exploit discrepancies between the parsing of the URI by the different components of the OAuth service. Es: `https://default-host.com &@foo.evil-user.net#@bar.evil-user.net/`
- Server-side parameter pollution: `https://oauth-authorization-server.com/?client_id=123&redirect_uri=client-app.com/callback&redirect_uri=evil-user.net`
- Some servers also give special treatment to `localhost`: try something like `localhost.evil-user.net`
- Try change `response_mode` from `query` to `fragment`; can sometimes completely alter the parsing of the `redirect_uri`, opening to new possibilities

## Scope Upgrade

When dealing with the authorization code flow, try tampering the `scope` parameter by adding some other scopes (such as `profile`) :

- If the server does not validate this against the scope from the initial authorization request, it will sometimes generate an access token using the new scope

For the implicit flow, since the access token is sent via the browser, an attacker could simply steal an access token and send a normal browser-based request to the OAuth service's `/userinfo` endpoint, manually adding a new `scope` parameter in the process.

- The OAuth service should validate this `scope` value against the one that was used when generating the token, but this isn't always the case

## OpenID Connect

OpenID Connect extends the OAuth protocol to provide a dedicated identity and authentication layer that sits on top of the basic OAuth implementation.
OpenID Connect services use an identical set of scopes for all the providers (instead of different scopes for different providers as in OAuth). In order to use OpenID Connect, the client application must specify the scope `openid` in the authorization request.

Following the list of the other scopes to specify after `openid`:

- `profile`
- `email`
- `address`
- `phone`

OpenID adds another `response_type`: the `id_token`, that contains a JSON web token (JWT) signed with a JSON web signature (JWS).

You may also be able to access the configuration file from the standard endpoint `/.well-known/openid-configuration`.

If the application allows **dynamic client registration**, check if it is *unprotected* (does not require authentication):

- Generally, an OpenID provider should require the client application to authenticate itself.
- Allowing dynamic client registration without any authentication enables an attacker to register their own malicious client application, potentially leading to vulnerabilities like SSRF if URLs provided in the registration request are accessed by the OpenID provider.

Example of OpenId Connect client registration:

```
POST /openid/register HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: oauth-authorization-server.com
Authorization: Bearer ab12cd34ef56gh89

{
    "application_type": "web",
    "redirect_uris": [
        "https://client-app.com/callback",
        "https://client-app.com/callback2"
        ],
    "client_name": "My Application",
    "logo_uri": "https://client-app.com/logo.png",
    "token_endpoint_auth_method": "client_secret_basic",
    "jwks_uri": "https://client-app.com/my_public_keys.jwks",
    "userinfo_encrypted_response_alg": "RSA1_5",
    "userinfo_encrypted_response_enc": "A128CBC-HS256",
    …
}
```

Some OpenID providers give you the option to pass these in as a JSON web token (JWT) instead. If this feature is supported, you can send a single `request_uri` parameter pointing to a JSON web token that contains the rest of the OAuth parameters and their values.

- Some servers may effectively validate the query string in the authorization request, but may fail to adequately apply the same validation to parameters in a JWT, including the `redirect_uri`.