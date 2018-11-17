OAuth includes two main parts, obtaining an access token, and using the access token to make requests. OAuth 1.0 works best for desktop web browsers but fails to provide a good user experience for native desktop and mobile apps or alternative devices such as game or TV consoles.

OAuth 2 supports a better user experience for native applications and supports extending the protocol to provide compatibility with future device requirements.

## Roles 
#### The Third-Party Application: "Client"
The client is the application that is attempting to get access to the user's account. It needs to get permission from the user before it can do so.

#### The API: "Resource Server"
The resource server is the API server used to access the user's information.

#### The Authorization Server
This is the server that presents the interface where the user approves or denies the request. In smaller implementations, this may be the same server as the API server, but larger scale deployments will often build this as a separate component.

#### The User: "Resource Owner"
The resource owner is the person who is giving access to some portion of their account.

## Creating an App 
* You must register a redirect URI to be used for redirecting users to for web server, browser-based, or mobile apps.
* The client ID is considered public information and is used to build login URLs, or included in Javascript source code on a page.
* The client secret must be kept confidential. 

#### Token Exchange for Web Server Apps 
```
POST https://api.authorization-server.com/token
  grant_type=authorization_code&
  code=AUTH_CODE_HERE&
  redirect_uri=REDIRECT_URI&
  client_id=CLIENT_ID&
  client_secret=CLIENT_SECRET
```

* **grant_type=authorization_code:** The grant type for this flow is authorization_code
* **code=AUTH_CODE_HERE:** This is the code you received in the query string
* **redirect_uri=REDIRECT_URI:** Must be identical to the redirect URI provided in the original link
* **client_id=CLIENT_ID:** The client ID you received when you first created the application
* **client_secret=CLIENT_SECRET:** Since this request is made from server-side code, the secret is included

#### Mobile Apps & Single-Page Apps 
Neither can maintain the confidentiality of their client secret, so the secret is not used. The flow is exactly the same as the authorization code flow with the web server app, but at the last step, the authorization code is exchanged for an access token without using the client secret.