# Definition

A JSON-based development standard (RFC 7519) implemented for passing claims between network application environments. The token is designed to be compact and secure, especially suitable for single sign-on (SSO) scenarios of distributed sites. The statement of JWT is generally used to pass the authenticated user identity information between the identity provider and the service provider, so as to obtain resources from the resource server, and can also add some additional statement information necessary for other business logic. The token is also Can be used directly for authentication or encrypted.

Under what circumstances is it more appropriate to use JWT?

* Authorization: This is the most common usage scenario, solving the single sign-on problem. Because JWT is easy to use, has low overhead, and the server does not need to record user status information (stateless), it is widely used.
* Information Exchange: JWTs are a great way to securely transfer information between services. Because JWTs can be signed, for example, using a public/private key pair - you can be sure the requester is legitimate. In addition, since the signature is calculated using the header and payload, it is also possible to verify that the content has not been tampered with.

# Principle and Process

## Problems with Cross-Domain Authentication

Internet services are inseparable from user authentication. The general process is as follows:

1. The user sends the user name and password to the server.
2. After the server is authenticated, save relevant data in the current session, such as user role, login time, etc.
3. The server returns a session_id to the user and writes it into the user's Cookie.
4. Every subsequent request by the user will pass the session_id back to the server through the cookie.
5. The server receives the session_id, finds the data saved in the previous period, and thus knows the identity of the user.

The problem with this model is that the scalability is not good. Of course, there is no problem with a single machine. If it is a server cluster or a cross-domain service-oriented architecture, session data sharing is required, and each server can read the session.

For example, Website A and Website B are affiliated services of the same company. Now it is required that as long as the user logs in on one of the websites, he will automatically log in when he visits another website. How can this be achieved?

One solution is session data persistence, written to a database or another persistence layer. After receiving the request, various services request data from the persistence layer. The advantage of this scheme is that the structure is clear, and the disadvantage is that the amount of engineering is relatively large. In addition, if the persistence layer hangs up, it will be a single point of failure.

Another solution is that the server does not save session data at all, and all data is saved on the client, and each request is sent back to the server. JWT is a representative of this kind of scheme.

## Principle

Its principle is that after the server is authenticated, a JSON object is generated and sent back to the user, as shown below.

```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true,
  "iat": 1681551434,
  "exp": 1681555034
}
```

When the user communicates with the server, this JSON object must be sent back. The server completely relies on this object to identify the user. In order to prevent users from tampering with data, the server will add a signature when generating this object.

The server does not save any session data, that is to say, the server becomes stateless, which makes it easier to expand.

what differences are there?

1. Session storage occupies server resources on the server side, while JWT is stored on the client side
2. The session is stored in the cookie, and there is a risk of forging cross-site request forgery attacks
3. The session only exists on one server, so the next request must request this server, which is not conducive to distributed applications
4. The JWT stored on the client side is more scalable than the session stored on the server side

## Authentication Process

![Authentication Process](https://user-images.githubusercontent.com/29953421/232205478-ba8b785d-ce51-480b-803b-ce142d7f3c63.png)

1. The browser initiates a request to log in, carrying the user name and password.
2. The server verifies the identity, and according to the algorithm, packs the user identifier to generate a token.
3. The server returns JWT information to the browser, and JWT does not contain sensitive information.
4. The browser initiates a request to obtain user information, and sends the token just obtained to the server.
5. The server finds that there is a token in the data, and verifies the authenticity.
6. The server returns the user profile of the user.

## Advantages and Disadvantages

1. JWT is not encrypted by default, but it can be encrypted. After the original token is generated, it can be encrypted again with the modified token.
2. When JWT is not encrypted, some private data cannot be transmitted through JWT.
3. JWT can be used not only for authentication, but also for information exchange. Making good use of JWT helps reduce the number of server requests to the database.
4. The biggest disadvantage of JWT is that the server does not save the session state, so it is impossible to cancel the token or change the permission of the token during use. In other words, once the JWT is issued, it will remain valid within the validity period.
5. JWT itself contains authentication information, so once the information is leaked, anyone can obtain all the permissions of the token. In order to reduce misappropriation, the validity period of JWT should not be set too long. For some important operations, users should authenticate each time they use it.
6. In order to reduce misappropriation and theft, JWT does not recommend using HTTP protocol to transmit code, but uses encrypted HTTPS protocol for transmission.

# Data Structure

## Message Composition

A token is divided into 3 parts.

The object is a very long string, and the characters are divided into three substrings by the "." delimiter. Note that the JWT object is a long string, and there is no line break between each string. The general format is: xxxxx.yyyyy.zzzzz.

```
yJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6ysw5c_
```

![Data Structure](https://user-images.githubusercontent.com/29953421/232205826-b36db3e1-0335-4eb3-ba7b-be71a3645a41.png)

### Header

The JWT header carries two pieces of information:

# Claim type, here is JWT.
# The algorithm for declaring encryption usually uses HMAC SHA256 directly.


The algorithm used for verification and signature in JWT can be selected from the following:

| JWS   | Algorithm Name | Description                        |
|-------|----------------|------------------------------------|
| HS256 | HMAC256        | HMAC with SHA-256                  |
| HS384 | HMAC384        | HMAC with SHA-384                  |
| HS512 | HMAC512        | HMAC with SHA-512                  |
| RS256 | RSA256         | RSASSA-PKCS1-v1_5 with SHA-256     |
| RS384 | RSA384         | RSASSA-PKCS1-v1_5 with SHA-384     |
| RS512 | RSA512         | RSASSA-PKCS1-v1_5 with SHA-512     |
| ES256 | ECDSA256       | ECDSA with curve P-256 and SHA-256 |
| ES384 | ECDSA384       | ECDSA with curve P-384 and SHA-384 |
| ES512 | ECDSA512       | ECDSA with curve P-521 and SHA-512 |

### Payload

The Payload part is also a JSON object, which is used to store the actual data that needs to be passed. JWT specifies 7 official fields for selection.

* iss: Issuer.
* exp: Expiration time.
* sub: Subject.
* aud: Audience.
* nbf: Effective time.
* iat: Issue time.
* jti: JWT ID.

In addition to the above default fields, we can also customize private fields, as in the following example:

```json
{
   "sub":"1234567890",
   "name":"John Doe",
   "admin":true
}
```

`Note that JWT is unencrypted by default and can be read by anyone, so don't put secret information in this section. This JSON object is also converted into a string using the Base64URL algorithm.`


### Signature

It is the signature of the first two parts to prevent data tampering.

First, you need to specify a key (secret). This key is known only to the server and cannot be disclosed to the user. Then, use the signature algorithm specified in the Header (the default is HMAC SHA256), and generate a signature according to the following formula.

```
HMACSHA256( base64UrlEncode(header) + "." + base64UrlEncode(payload), secret)
```

After calculating the signature, combine the three parts of Header, Payload and Signature into a string, and separate each part with a "dot" (.) to form the entire JWT object TOKEN, which can be returned to the user.

The object is a very long string, and the characters are divided into three substrings by the "." delimiter. Note that the JWT object is a long string, and there is no line break between each string. The general format is: xxxxx.yyyyy.zzzzz.

#### Base64URL Algorithm

As mentioned earlier, the algorithm for serialization of Header and Payload is Base64URL. This algorithm is basically similar to the Base64 algorithm, but there are some minor differences.

JWT is used as a token, which may be placed in the URL in some occasions. Base64 has three characters +, / and =, which have special meanings in the URL, so they must be replaced: = is omitted, + is replaced by -, / is replaced by _. This is the Base64URL algorithm.

### Usage

The client receives the JWT returned by the server and stores it in Cookie or localStorage.

From then on, the client will bring JWT when interacting with the server. If it is stored in a cookie, it can be sent automatically, but it will not cross domains, so it is generally put into the Header Authorization field of the HTTP request.

```
Authorization: Bearer <token>
```

It can also be placed in the data body of a POST request when crossing domains.

# The difference between JWT, JWS, and JWE

To put it simply, both JWS and JWE are a type of JWT, but JWS is verified by signature, and JWE is encrypted data.

JWT is a JSON object signed by JWS (JSON Web Signature) or encrypted by JWE (JSON Web Encryption), and JWT is also the name of this data transmission security verification framework. In other words, JWT verification is divided into two types: JWS signature and JWE encryption, and the JSON object encrypted by JWS signature or JWE is called JWT. JWS is to verify the signature of JWT token, and the content is only encoded but not encrypted; JWE is to encrypt the JWT token, and the content is encrypted.

```
┌─────────────────────────────┐
│             JWT             │
│                             │
│ ┌───────────┐ ┌───────────┐ │
│ │    JWS    │ │    JWE    │ │
│ │┌─────────┐│ │┌─────────┐│ │
│ ││ signed  ││ ││encrypted││ │
│ ││ payload ││ ││plaintext││ │
│ │└─────────┘│ │└─────────┘│ │
│ └───────────┘ └───────────┘ │
└─────────────────────────────┘
```