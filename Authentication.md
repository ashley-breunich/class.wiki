Basic access authentication is a method for an HTTP user agent (IE: a web browser) to provide a username and password when making a request. 

* It's the simplest technique for enforcing access controls to web resources - does not require cookies, session identifiers or login pages. Instead, it uses standard fields in the HTTP header, removing the need for handshakes. 
* Basic authentication provides no confidentiality protection for the transmitted credentials. They are merely encoded wit Base64 in transit BUT not encrypted or hashed in any way. 

## What is JSON Web Token
JSON Web Token (JWT) is an open standard that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. It can be trusted/verified because it is digitally signed (either by a secret or a public/private key).

JSON Web Tokens are useful for authorization (this is the most common scenario for using JWT) or Information Exchange. **Single Sign On** is a feature that widely uses JWT nowadays, because of its small overhead and its ability to be easily used across different domains.

#### JSON Web Token Structure
Contains three parts separated by dots: Header.Payload.Signature

A JWT typically looks like this: 
```
xxxxx.yyyyy.zzzzz
```

**Header:** Typically consists of two parts - the type of the token, which is JWT, and the hashing algorithm being used, such as HMAC SHA256 or RSA.

**Payload:** Contains the claims. Claims are statements about an entity (typically, the user) and additional data. There are three types of claims: registered, public, and private claims.

**Signature:** To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that. The signature is used to verify the message wasn't changed along the way, and, in the case of tokens signed with a private key, it can also verify that the sender of the JWT is who it says it is.
```
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret)
```
**Use [this link](https://jwt.io/) to DEBUG your token.**

#### Benefits of JSON Web Tokens Compared to Simple Web Tokens and Security Assertion Markup Language Tokens
* JWT is more compact than SAML - It's a good choice to be passed in HTML and HTTP environments.
* JWT and SAML tokens can use a public/private key pair in the form of a X.509 certificate for signing.
* JSON parsers are common in most programming languages because they map directly to objects. Conversely, XML doesn't have a natural document-to-object mapping. This makes it easier to work with JWT than SAML assertions.
* JWT is used at Internet scale. This highlights the ease of client-side processing of the JSON Web token on multiple platforms, especially mobile.