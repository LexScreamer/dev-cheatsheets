# JWT anatomy and HS256 vs RS256

## Structure

A JWT is three Base64URL parts joined by dots:

```
eyJhbGciOiJIUzI1NiJ9 . eyJzdWIiOiIxMjM0NSJ9 . SflKxwRJSmeK
      header                  payload          signature
```

- **Header** — `{"alg":"HS256","typ":"JWT"}`
- **Payload** — claims: `{"sub":"12345","exp":1735689600,"role":"user"}`. **Base64 is encoding, not encryption** — anyone holding the token can read it. Never put secrets in the payload.
- **Signature** — proves the token was issued by someone holding the key, and that the content wasn't modified.

## HS256 vs RS256

| | HS256 | RS256 |
|---|---|---|
| Type | Symmetric (HMAC + shared secret) | Asymmetric (RSA, private/public key pair) |
| Who can verify | **Anyone with the secret** — usually the same service that issues | **Anyone with the public key** — the secret never leaves the issuer |
| Key size | 256-bit secret string | 2048+ bit RSA pair |
| Speed | Fast | Slower |
| Typical use | One service, or a tightly coupled cluster | Public APIs, third parties, microservices verifying each other |

Rule of thumb: if any other service or person needs to *verify* tokens, use RS256. With HS256, every verifier can also *issue* tokens.

## Common mistakes

- **`alg: none`** — some old libraries accept a token with no signature at all. Always pin the allowed algorithm on the verifying side.
- **Algorithm confusion**: an attacker re-signs an RS256 token as HS256, using the *public* RSA key as the HMAC secret. Verifiers must ignore the token's `alg` header and check against the configured algorithm.
- **Secrets in the payload** — readable by the browser, proxies, logs, anyone with the token.
- **No expiry check**: validate `exp` (and `nbf` / `iat` if present) server-side. Client-side expiry checks are UX, not security.
- **Long-lived tokens**: keep access tokens short (5–15 minutes) and use refresh tokens for longevity.
