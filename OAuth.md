## Read
* [OAuth2 simplified](https://aaronparecki.com/oauth-2-simplified/)
* [Build a Node API with OAuth](https://developer.okta.com/blog/2018/08/21/build-secure-rest-api-with-node)

## OAuth 2 provides several "grant types" for different use cases. The grant types defined are:

* Authorization Code for apps running on a web server, browser-based and mobile apps
* Password for logging in with a username and password (only for first-party apps)
* Client credentials for application access without a user present
* Implicit was previously recommended for clients without a secret, but has been superseded by using the Authorization Code grant with PKCE.

## Web Server Apps
Web server apps are the most common type of application you encounter when dealing with OAuth servers. Web apps are written in a server-side language and run on a server where the source code of the application is not available to the public. This means the application is able to use its client secret when communicating with the authorization server, which can help avoid many attack vectors.

## Single-Page Apps
Single-page apps (or browser-based apps) run entirely in the browser after loading the source code from a web page. Since the entire source code is available to the browser, they cannot maintain the confidentiality of a client secret, so the secret is not used in this case. The flow is based on the authorization code flow above, but with the addition of a dynamically generated secret used on each request. This is known as the PKCE extension.

## Mobile Apps
Like browser-based apps, mobile apps also cannot maintain the confidentiality of a client secret. Because of this, mobile apps also use the PKCE flow which does not require a client secret. There are some additional concerns that mobile apps should keep in mind to ensure the security of the OAuth flow.


## Skim
* [OAuth wiki](https://en.wikipedia.org/wiki/OAuth)

## Bookmark
* [google OAuth2 docs](https://developers.google.com/identity/protocols/OAuth2)
* [google openid docs](https://developers.google.com/identity/protocols/OpenIDConnect)
* [google OAuth server side](https://developers.google.com/identity/protocols/OAuth2WebServer)
