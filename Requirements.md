
## STIG Manager API
- STIGMan Watcher requires an instance of a STIG Manager API to import the result files it detects.
- The STIGMan Watcher Client must be registered as a User in that STIGMan API with the proper Collection Grants. 
- An instance of STIGMan Watcher is configured to import to ONE Collection. If you are managing more than one Collection in STIGMan, it is likely you will need at least one instance of STIGMan Watcher for each Collection. 
  - While a given instance of STIGMan Watcher only writes to one Collection, they can share the same User in the STIGMan API. The Client ID used for Watcher and configured in Keycloak will be displayed as the "User" in the STIGMan Reference UI.

**In the example below, the Client ID "stigman-watcher-test" has Manage access to the "Collection X" and "Collection Y" collections:**

[[/images/stigman-watcher-user.png|The STIGMan Watcher User (Client ID) as it appears in the STIGMAN Reference UI]]

> **_NOTE:_**  You can pre-register the Watcher User Profile in the API before you set up Watcher, or let Watcher connect first, which will create a User Profile with no Grants (which will be pretty useless). Once the User Profile has been established in the STIGMan API, Application Managers or individual Collection Owners can grant the Watcher User access to their Collections, so that it can import results. 

## Keycloak
- Keycloak 11+ configured to issue tokens for the STIG Manager API.
- A Keycloak OpenID Connect client configured with a service account and appropriate scopes.
- Required Scopes for full functionality: 

[Demo video](https://youtu.be/blv_nuONnTw)

