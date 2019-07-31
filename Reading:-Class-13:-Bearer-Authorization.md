1. JSON Web Tokens
  * ## What is a JSON Web Token?
    * Its an open standard that defines a compact and self-contained way for securely transmitting information between parties as a JSON object.
    * This information . can be . verified and trusted because it is digitally signed.
    * JWT can be signed using a secret or a public/private key pair using **RSA** or **ECDSA**
    * JWT can be encrypted to provide secrecy between parties
      * encrypted tokens hide claims from other parties
    * single tokens can verify the integrity of the claims contained with in it
    * When tokens are signed using a public/private key pairs, the signature also certifies that only the party holding the private key is the one that signed it.
  * ## When should you use JSON Web Tokens?
    * **Authorization**
      * Once the user is logged in, each subsequent request will include the JWT, allowing the user to access routes, services, and resources that are permitted with that token. 
      * Single Sign On is a feature that widely uses JWT nowadays, because of its small overhead and its ability to be easily used across different domains.
    * **Information Exchange**
      * JWTs can be signed—for example, using public/private key pairs—you can be sure the senders are who they say they are.
      * The signature is calculated using the header and the payload, you can also verify that the content hasn't been tampered with.
  * ## What is the JSON Web Token structure?
    * In its compact form, JSON Web Tokens consist of three parts separated by dots (.):
      * Header
      * Payload
      * Signature
    * JWT usually looks like this:
      * `xxxxx.yyyyy.zzzzz`
    * **Header**
      * The header typically consists of two parts: the type of the token, which is JWT, and the signing algorithm being used, such as HMAC SHA256 or RSA.
        * {
             "alg": "HS256",
             "typ": "JWT"
          }
      * Then, this JSON is Base64Url encoded to form the first part of the JWT.
    * Payload
      * Contains the claim
      *  Claims are statements about an entity (typically, the user) and additional data
      * There are three types of claims
        * **Registered claims:** These are a set of predefined claims which are not mandatory but recommended, to provide a set of useful, claims. 
        * Some of them are: iss (issuer), exp (expiration time), sub (subject), aud (audience), and others.
        * 
