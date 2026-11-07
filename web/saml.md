# SAML

Following content is mostly from book **"Attacking and Exploiting Modern Web Applications - S.Onofri | D.Onofri"**.

XML-based standard for managing *federated authentication and authorization*. Typically used to implement web SSO.

A user requesting a resource to a **Service Provider (SP)** is redirected to an **Identity Provider (IdP)** to perform an authentication. If the authentication is successful, the IdP provides a message, called **assertion**, containing user's information.
## SAML Workflow

![SAML-workflow](../images/books/attacking-and-exploiting-modern-web-applications/SAML-workflow.png)

1. **Resource Access Request**:  the user requests a resource to the SP
2. **SAML Request Generation**: If the user is not logged, the SP generates a SAML request (an XML) containing:
	- The redirect ULR where to send the client after authentication i.e. the **Assertion Consumer Service** (ACS).
3. **SAML Request Transmission**: The XML is base64 encoded and sent to the IdP (via user's browser) in the **SAMLRequest** parameter.
4. **SAML Request Verification & Authentication**: The IdP parses the requests and makes the user perform a login.
5. **SAML Response Generation**: If the login is successful, a SAML Response is generated which will contain:
	- Request status
	- The assertion containing user's information
	- The assertion's subject
	- Any conditions and attributes
	The response is *XML signed*. The response could also contain information about user's groups and privileges.
6. **SAML Response Transmission**: The XML is base64 encoded and sent to the ACS of the SP (via user's browser) as the **SAMLResponse** parameter in a POST request.
7. **SAML Response Verification**: The SP parses the response and verifies it.
8. **Resource Access Grant**: If the response is verified, the SP grants access to the resource requested.

## SAML Attacks
Since the SAML requests and response are sent by the user's browser, its possible to tamper them. 
Since the ACS trusts the SAML Response because the presence of the signature, the first goal is to have control on it in order to forge verified SAML messages.

This is done by looking for **misconfigurations** or **wrong standard implementations.** Another point of interest could be the **XML parser** or the presence of any Open Redirect vulnerability.

### Vulnerable Scenarios

The server accepts unsigned assertions and messages:

- Check if an assertion and a message get accepted also without signature.
	- **Signature Exclusion Attack**: relies on poor implementation of a server’s security logic, which checks the signature validity only if the signature is included 

The server requires a message and assertion to be signed but does not verify the certificate used to sign them:

- Check if it's possible to use self-signed certificates and forge a valid signature

The server requires valid signatures but does not check whether the XML structure conforms to the schema provided by the standard or whether there are particular elements (e.g. duplicated IDs/Signature).

- Check if it's possibile to use [XML Signature Wrapping (XSW)](https://www.ws-attacks.org/XML_Signature_Wrapping) by duplicating and modifying elements - The XML parser could be verifying the signature of the original elements meanwhile the application logic could be using the modified ones.

Other possible SAML attacks:

- **XML External Entity injection (XEE)**: exploits the lack of input validation when it's possible to inject an XML entity within a server-processed XML document. If the XML parser dereferences it, generally it's possible to retrieve files or make arbitrary request from the server.
- **Server-Side Request Forgery (SSRF) via Extensible Stylesheet Language Transformations (XSLT)**: exploits the lack of input validation when it's possible to write into XML document processed server-side and a XSLT transformation it's happening on this document. XSLT it's used to transform XML documents in other formats ([see there](https://book.hacktricks.xyz/pentesting-web/xslt-server-side-injection-extensible-stylesheet-language-transformations))
- **Authentication bypass via XML canonicalization**: canonicalization is the process of space and newlines removal. In the SAML implementations it generally happens before the signature checking; some parsers also remove also comments: it could be possible for an attacker to use XML comments in order to remove part of the strings in assertions while keeping the signature valid.

Useful resources:

- https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html
- https://www.usenix.org/system/files/conference/usenixsecurity12/sec12-final91.pdf

Useful Burp extensions:

- SAML Rider
## In-depth: On Breaking SAML: Be Whoever You Want to Be

XML Signature standard is used in order to protect integrity and authenticity of the exchanged SAML assertions, since them contain security critical claims about a subject.

However, the integrity protection can be circumvented by application of different XML Signature specific attacks like XML Signature wrapping (XSW).

There are two main reason behind the most commonly found SAML vulnerabilities:

- **Complex Signing Algorithm**: Previous digital signature data formats like PKCS#7 and OpenPGP compute a single hash of the whole document, and signatures are simply appended to the document. The XML Signature standard is much more complex. Especially, the position of the signature and the signed content is variable. Therefore, many permutations of the same XML document exist.
- **Unspecified internal interface**:  two modules - the signature verification module which performs a cryptographic operation, and the SAML processing module which processes the claims contained in the SAML assertion. Both modules can have different views on the assertion, and they typically only exchange a Boolean value about the validity of the signature.

### XML Signature
The XML Signature standard defines the syntax and processing rules for creating, representing, and verifying XML-based digital signatures. It is possible to sign a
whole XML tree or only specific elements. One XML Signature can cover several local or global resources.

- **Enveloped Signature**: a signature placed within the signed content.
- **Enveloping Signature**: a signature that surrounds the signed parts.
- **Detached Signature**: a signature that is neither inside nor a parent of the signed data.

Signature structure:

```
<Signature ID?>
	<SignedInfo>
		<CanonicalizationMethod/>
		<SignatureMethod/>
		(<Reference URI? >
			(<Transforms>)?
			<DigestMethod>
			<DigestValue>
		</Reference>)+
	</SignedInfo>
	<SignatureValue>
		(<KeyInfo>)?
		(<Object ID?>)*
</Signature>
```

- **Reference Element**: represents a signed element
	- **Digest Value**: the hash value of the resource 
	- **DigestMethod**: the used hash algorithm
	- **URI**: reference to the resource 
	- **Transforms**:  specifies the processing steps which are applied prior to digesting of the resource. 
- **SignedInfo element**: is a collection of hash values and URIs. The SignedInfo itself is protected by the signature.
	- **CanonicalizationMethod**: specifies the algorithms used for canonicalization
	- **SignatureMethod**: specifies the algorithms used for signature creation
- **SignatureValue**: contains the Base64-encoded value of the computed signature
	- **KeyInfo**: facilitates the transport of signature relevant key management
	- **Object**: optional element that may contain any data


### SAML Assertion

```
<saml:Assertion Version ID IssueInstant>
	<saml:Issuer>
	<ds:Signature>?
	<saml:Subject>?
	<saml:Conditions>?
	<saml:Advice>?
	<saml:AuthnStatement>*
	<saml:AuthzDecisionStatement>*
	<saml:AttributeStatement>*
</saml:Assertion>
```

- **IssueInstant**: specifies issuing time of the assertion
- **saml:Issuer**: specifies the SAML authority (the IdP) that is making the claim(s) in the assertion. 
- **saml:Subject** defines the principal about whom all statements within the assertion are made. 
- **saml:\*Statement**: used to specify user-defined statements relevant for the context of the SAML assertion.

The whole **saml:Assertion** element must be protected with a digital signature following the XML Signature standard.
- The **saml:Assertion** element or an ancestor element must be referenced by the Signature element, with an enveloped XML Signature. Furthermore, Id-based referencing must be used.

### XML Signature Wrapping (XSW)

XML documents containing XML Signatures are typically processed in two independent steps:
- signature validation
- function invocation (business logic). 

If both modules have different views on the data, a class of vulnerabilities named XML Signature Wrapping attacks (XSW) exists.

In these attacks the adversary modifies the message structure by injecting forged elements which do not invalidate the XML Signature.

- The goal of this alteration is to change the message in such a way that the application logic and the signature verification module use different parts of the message. so that the XML Signature is verified successfully but the application logic processes the bogus element. 

### Interesting Aspects and Considerations

- **XML Schema validation**: Some of the SAML frameworks check message conformance to the underlying XML schema. Therefore, it is necessary to use XML schema extension points for placing the wrapped content. If the extension elements are not provided in the message, they have to be explicitly included.
- **Order and position**: The order and position of signed and executed elements in the message tree can force the different processing modules to have inconsistent data views.
- **Processing of the Ids**: Several SAML frameworks explicitly check, if the Id in the handled assertion is also used in the Reference of the XML Signature. Application of this countermeasure alone does not work, as there is still the option to use more elements with equal Ids.
- **Placement of the Signature element**: The signature element can be placed in the newly created evil assertion or stay in the original assertion. Both cases must be considered.
- **Signature exclusion**: the signature validation step could be erroneously omitted when the signature is not provided in the SAML message.
- **Untrusted signatures**: It is essential to check that the signature was created with a trustworthy key, otherwise, the attacker can forge a signature with any arbitrary key and embed the corresponding certificate in the KeyInfo element.