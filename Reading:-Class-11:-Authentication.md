1. Authentication
  * n the context of an HTTP transaction, basic access authentication is a method for an HTTP user agent to provide a user name and password when making a request.
    * a request contains a header field of the form Authorization: Basic <credentials>
  * HTTP Basic authentication (BA) implementation is the simplest technique for enforcing access controls to web resources because it does not require cookies, session identifiers, or login pages
    * rather, HTTP Basic authentication uses standard fields in the HTTP header, removing the need for handshakes.
  * Security
    * he BA mechanism provides no confidentiality protection
    * Authentication is typically used in conjunction with HTTPS to provide confidentiality.
      * Because the BA field has to be sent in the header of each HTTP request
    * the web browser needs to cache credentials for a reasonable period of time to avoid constantly prompting the user for their username and password
    * HTTP does not provide a method for a web server to instruct the client to "log out" the user.
      * there are a number of methods to clear cached credentials in certain web browsers.
  * Protocol
    * Server Side
      * When the server wants the user agent to authenticate itself towards the server, the server must respond appropriately to unauthenticated requests.
      * To unauthenticated requests, the server should return a response whose header contains a HTTP 401
    * Client Side
      * When the user agent wants to send authentication credentials to the server, it may use the Authorization field.
      * The Authorization field is constructed as follows:[6]
        a. The username and password are combined with a single colon (:). This means that the username itself cannot contain a colon.
        b. The resulting string is encoded into an octet sequence. The character set to use for this encoding is by default unspecified, as long as it is compatible with US-ASCII, but the server may suggest use of UTF-8 by sending the charset parameter.[7]
        d. The resulting string is encoded using a variant of Base64.
        e. The authorization method and a space (e.g. "Basic ") is then prepended to the encoded string.
    * URL encoding
      *  client may avoid a login prompt when accessing a basic access authentication by prepending username:password@ to the hostname in the URL
2. JSON Web Tokens
  * JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object.
    * This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.
  * Signed tokens can verify the integrity of the claims contained within it, while encrypted tokens hide those claims from other parties
    * When tokens are signed using public/private key pairs, the signature also certifies that only the party holding the private key is the one that signed it.
  * When should you use JSON Web Tokens?
    * **Authorization:** This is the most common scenario for using JWT. Once the user is logged in, each subsequent request will include the JWT, allowing the user to access routes, services, and resources that are permitted with that token.
      *  Single Sign On is a feature that widely uses JWT nowadays, because of its small overhead and its ability to be easily used across different domains.
    * **Information Exchange:** JSON Web Tokens are a good way of securely transmitting information between parties. Because JWTs can be signed—for example, using public/private key pairs—you can be sure the senders are who they say they are.
      * When the signature is calculated using the header and the payload, you can also verify that the content hasn't been tampered with.
  * What is the JSON Web Token structure?
    * Header
    * Payload
    * Signature
  * Header
    * The header typically consists of two parts: the type of the token, which is JWT, and the signing algorithm being used, such as HMAC SHA256 or RSA.
  * Payload
    * The second part of the token is the payload, which contains the claims. Claims are statements about an entity (typically, the user) and additional data. There are three types of claims: registered, public, and private claims.
      * **Registered claims:** These are a set of predefined claims which are not mandatory but recommended, to provide a set of useful, interoperable claims. Some of them are: iss (issuer), exp (expiration time), sub (subject), aud (audience).
      * **Public claims:** These can be defined at will by those using JWTs. But to avoid collisions they should be defined in the IANA JSON Web Token Registry or be defined as a URI that contains a collision resistant namespace.
      * **Private claims:** These are the custom claims created to share information between parties that agree on using them and are neither registered or public claims.
  * Signature
    * To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.
    * The signature is used to verify the message wasn't changed along the way, and, in the case of tokens signed with a private key, it can also verify that the sender of the JWT is who it says it is.