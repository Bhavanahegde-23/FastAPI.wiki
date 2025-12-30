# JWT (JSON Web Token)

JWT (JSON Web Token) is a compact, URL-safe way of securely transmitting information between parties as a JSON object. It is commonly used for **authentication** and **authorization** in modern web applications.

---

## Structure of JWT

A JWT consists of **three parts**, separated by dots (`.`):

```
xxxxx.yyyyy.zzzzz
```

1. **Header**
2. **Payload**
3. **Signature**

---

## 1. Header

The **header** typically consists of two parts:

* `alg` – The algorithm used for signing the token (e.g., HS256, RS256)
* `typ` – The type of token, usually `JWT`

### Example Header

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

The header is **encoded using Base64URL encoding** to create the **first part** of the JWT.

---

## 2. Payload

The **payload** contains the data and is made up of **claims**. Claims are statements about an entity (typically the user) and additional metadata.

### Types of Claims

1. **Registered Claims**
   Predefined claims recommended by the JWT specification:

   * `iss` (issuer)
   * `sub` (subject)
   * `aud` (audience)
   * `exp` (expiration time)
   * `iat` (issued at)

2. **Public Claims**
   Custom claims that can be shared publicly. These should be registered to avoid naming conflicts.

3. **Private Claims**
   Custom claims created for sharing information between specific parties.

### Example Payload

```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true
}
```

The payload is **Base64URL encoded** to create the **second part** of the JWT.

> ⚠️ Note: The payload is **not encrypted**, only encoded. Sensitive data should not be stored directly in the payload.

---

## 3. Signature

The **signature** is used to verify that the token was not altered and that it was created by a trusted source.

### How the Signature is Created

1. Take the **encoded header**
2. Take the **encoded payload**
3. Concatenate them with a dot (`.`)
4. Hash the result using the algorithm specified in the header and a **secret key**

### Example (HS256)

```
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret
)
```

The resulting hash is **Base64URL encoded** to form the **third part** of the JWT.

---

## Secret Key

* The **secret** can be any strong string or key
* It is **stored securely on the server**
* The **client never has access** to the secret
* Used only to sign and verify the JWT

---

## Example JWT

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

---

## Key Points Summary

* JWT has **three parts**: Header, Payload, Signature
* Header and Payload are **Base64URL encoded**
* Signature ensures **integrity and authenticity**
* JWTs are **stateless** and commonly used in APIs

---

## Common Use Cases

* User authentication
* API authorization
* Secure data exchange between services

---

## References

* RFC 7519 – JSON Web Token (JWT)
* [https://jwt.io/](https://jwt.io)
