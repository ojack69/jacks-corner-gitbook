# Server-Side Request Forgery (SSRF)

Check the `Referer` header; if used for analytics purposes can be abused to achieve a blind SSRF.

## Network Mapping

There are three established ranges for private IP addresses.

| IP address range | Number of addresses |
| ---------------- | ------------------- |
| 10.0.0.0/8       | 16,777,216          |
| 172.16.0.0/12    | 1,048,576           |
| 192.168.0.0/16   | 65,536              |

When dealing with an SSRF running in a private network (such as a **Docker** network) where the IP address is unknown, rather than scanning an entire subnet, could be useful to target **gateways** in order to discover to which subnet the target host belongs.

- Network designs **commonly** use a /16 or /24 subnet mask with the gateway running on the IP where the forth octet is ".1" (for example: 192.168.1.1/24 or 172.16.0.1/16). 

## SNI SSRF

SNI SSRF is the vulnerability that occurs when an SNI proxy uses the SNI field value without validation to specify the back-end server. This then allows an attacker to send traffic to an arbitrary back-end server which they were not intended to access via the SNI proxy, and typically receive the back-end server’s response.

Reference:

- [Exploiting SNI SSRF to access the AWS IDMSv2 service](https://appcheck-ng.com/exploiting-sni-ssrf-to-access-the-aws-idmsv2-service/)

## Bypasses

Here's a list of some bypasses for **black-list based filters**:

- Alternatives to `127.0.0.1`: `2130706433`, `017700000001`, `127.1`
- Register a domain name that resolves to `127.0.0.1` or use `spoofed.burpcollaborator.net`
- **URL Encoding** or **Case variations**
- Use an attacker-controlled URL to redirect the application to the target URL. Try using different status code and protocols.
- Abuse an Open Redirect


Here's a list of some bypasses for **black-list based filters**:

```
https://expected-host:fakepassword@evil-host

https://evil-host#expected-host

https://expected-host.evil-host

URL Encoder or Double URL Encode filtered strings

Abuse an Open Redirect
```