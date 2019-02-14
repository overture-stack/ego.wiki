Specification for the expected behaviour of Ego's Auth mechanisms. 

# Concepts
- [OAuth2.0](https://tools.ietf.org/html/rfc6749)
- [Basic Authentication](https://en.wikipedia.org/wiki/Basic_access_authentication)

# Authenticating and obtaining Authorization with Ego
Depending on whether or not the subject trying to authenticate is a user or a client application there are different flows to follow. 

## Users and OAuth 2.0 Authorization Code flow. 
This flow assumes that a user, through the use of a **User Agent** (browser) 

Diagram from the OAuth2.0 RFC:
```
     +----------+
     | Resource |
     |   Owner  |
     |          |
     +----------+
          ^
          |
         (B)
     +----|-----+          Client Identifier      +---------------+
     |         -+----(A)-- & Redirection URI ---->|               |
     |  User-   |                                 | Authorization |
     |  Agent  -+----(B)-- User authenticates --->|     Server    |
     |          |                                 |               |
     |         -+----(C)-- Authorization Code ---<|               |
     +-|----|---+                                 +---------------+
       |    |                                         ^      v
      (A)  (C)                                        |      |
       |    |                                         |      |
       ^    v                                         |      |
     +---------+                                      |      |
     |         |>---(D)-- Authorization Code ---------'      |
     |  Client |          & Redirection URI                  |
     |         |                                             |
     |         |<---(E)----- Access Token -------------------'
     +---------+       (w/ Optional Refresh Token)
```

Ego supports this flow as the primary method for authenticating and providing authorization for users. 

### Support for multiple clients (for example JS Web Applications)
In order for ego to support having multiple client front ends use the authorization code flow, ego needs to have a mechanism for knowing what the final redirect URI should be.

Example of what should happen:
```
User A logs in from portal.superscience.gov using ego.superego.ca gets redirected back to portal.superscience.gov/someredirectionpath
User B logs in from analytics.bigbrains.on.ca using ego.superego.ca gets redirected back to analytics.bigbrains.on.ca/anotherredirectionpath
``` 

Sequence diagram for how this will work in ego:
![](https://user-images.githubusercontent.com/5819985/51861657-c5ff5180-230a-11e9-85f4-ac4100417a08.png)

**Question:** How does ego resolve the correct client redirect when coming back to the `oauth/cb?authorizationcode=` endpoint from the identity provider. 

**Answer:** Ego creates a session to manage the authentication until it resolves back with the authorization code. On completion, the session cookie is used to look up the correct redirect to the corresponding client_id used in the original request. 