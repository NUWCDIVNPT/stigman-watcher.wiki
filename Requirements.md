
## STIG Manager API
- STIGMan Watcher requires an instance of a STIG Manager API to import the result files it detects.
- The STIGMan Watcher Client must be registered as a User in that STIGMan API with the proper Collection Grants. 
  - The STIGMan Watcher Client User (stigman-watcher-test) shown here has access to 

While a given instance of STIGMan Watcher only writes to one Collection, they can share the same User in the STIGMan API. 

[[/images/stigman-watcher-user.png|The STIGMan Watcher User (Client ID) as it appears in the STIGMAN Reference UI]]
[[/images/stigman-watcher-user2.png|The STIGMan Watcher User (Client ID) as it appears in the STIGMAN Reference UI]]


## Keycloak
- Keycloak 11+ configured to issue tokens for the STIG Manager API.
- A Keycloak OpenID Connect client configured with a service account and appropriate scopes.

[Demo video](https://youtu.be/blv_nuONnTw)

