## Read

-   Read [Basic Auth](https://en.wikipedia.org/wiki/Basic_access_authentication)
-   Read [Intro to JWT](https://jwt.io/introduction/)
-   Read [OWASP Auth CheatSheet](https://www.owasp.org/index.php/Authentication_Cheat_Sheet)


**HTTP Basic authentication (BA)** implementation is the simplest technique for enforcing access controls to web resources because it does not require cookies, session identifiers, or login pages; rather, HTTP Basic authentication uses standard fields in the HTTP header.


#### What is JSON Web Token?
JSON Web Token (JWT) is an open standard that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

#### When should you use JSON Web Tokens?
Here are some scenarios where JSON Web Tokens are useful:

* Authorization
* Information Exchange

#### What is the JSON Web Token structure?
In its compact form, JSON Web Tokens consist of three parts separated by dots (.), which are:

* Header
* Payload
* Signature
Therefore, a JWT typically looks like the following.

`xxxxx.yyyyy.zzzzz`


## Bookmark

-   [bcrypt docs](https://www.npmjs.com/package/bcrypt)
-   [jsonwebtoken docs](https://www.npmjs.com/package/jsonwebtoken)
