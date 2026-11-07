# JWT Attacks

- Check if the application accepts tokens with invalid signature.
- Check if the application accepts tokens with no signature by setting the `alg` header parameter to `none`.
- Try bruteforcing the JWT secret signing key.
- Header parameter injections:
	-  via the `jwk` header parameter.
	-  via the `jku` header parameter.
	-  via the `kid` header parameter; it could be vulnerable to path-traversal or SQLi. If vulnerable to path traversal, try using `/dev/null` as key in order to sign the JWT with an empty string.
	- via `cty` header parameter to change the content type to `text/xml` or `application/x-java-serialized-object`, which can potentially enable new vectors for XXE and deserialization attacks. 
- Try algorithm confusion attacks.

## Algorithm Confusion Attacks

Algorithm confusion attacks (also known as key confusion attacks) occur when an attacker is able to force the server to verify the signature of a JSON web token (JWT) using a different algorithm than is intended by the website's developers. If this case isn't handled properly, this may enable attackers to forge valid JWTs containing arbitrary values without needing to know the server's secret signing key. 

Generally developers assume that the application will exclusively handle JWTs signed using an asymmetric algorithm like RS256. Due to this flawed assumption, they may always pass a fixed public key to the method that verifies a JWT.

- If the server receives a token signed using a symmetric algorithm like HS256, the library that implements the validation method might treat the public key as an HMAC secret. 
- This means that an attacker could sign the token using HS256 and the public key, and the server will use the same public key to verify the signature. 


\***Note**: The public key used to sign the token must be absolutely identical to the public key stored on the server. This includes using the same format (such as X.509 PEM) and preserving any non-printing characters like newlines. 

- It may be needed to experiment with different formatting in order for this attack to work.

JWK Sets like this are sometimes exposed publicly via a standard endpoint, such as `/.well-known/jwks.json`. JWK Sets may contain public keys if asymmetric algorithms are used to sign an application's JWTs.

If public key is not publicly exposed, it's possible to derive it by using the `jwt_forgery.py` from the [rsa2sign](https://github.com/silentsignal/rsa_sign2n) repository. Alternatively, the following uses the previously mentioned script to derive some possible keys and generate each of them to sign a JWT token:

```shell
docker run --rm -it portswigger/sig2n <token1> <token2> 
```

For each possible key, the scripts outputs:

- A Base64-encoded PEM key in both X.509 and PKCS1 format.
- A forged JWT signed using each of these keys.