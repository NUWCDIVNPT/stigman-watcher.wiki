# Requirements and Configuration

## System Requirements

- Node.js 20+ (if running from source or via npm)
- [STIG Manager API](https://github.com/nuwcdivnpt/stig-manager) instance
- STIGMan User profile with a "Manage" grant to the target Collections
- The Collection ID that Watcher will post to (Found in STIG Manager UI)
- An OIDC Provider (e.g., Keycloak) supporting Client Credentials flow which issues tokens scoped for the STIG Manager API.
- Credentials for the OIDC Provider configured for the STIG Manager API (Client ID and either Client Secret or Client Certificate)
- Directory containing CKL/B or XCCDF files to import

For HTTPS behind a proxy, set the Node.js environment variable `NODE_EXTRA_CA_CERTS` to your CA certificate path.

## A Directory to "Watch"
STIGMan Watcher is designed to monitor a directory containing .ckl or XCCDF STIG Evaluation files. This folder can be a local directory or on a file share, but ensure it will have consistent access to it, and that you only populate it with results that you want imported! Check the [[Options|Options]] page for options to control how  folders are discovered, processed, or ignored.

## STIG Manager Configuration

### Finding Your Collection ID

When configuring Watcher, you must specify the Collection ID that Watcher will post to. The Collection ID can be found in:
- The Manage Collection workspace
- The Collections list in Application Management

[[/images/collection-manage-id.png|Collection ID in Manage Collection]]
[[/images/app-manager-collections-id.png|Collection ID in Collections List]]

- Watcher will import Reviews in accordance with the Collections Import Settings.  These settings are discussed in the [STIG Manager Documentation.](https://stig-manager.readthedocs.io/en/latest/user-guide/user-guide.html#collection-settings-tab) 

> **_NOTE:_** An instance of STIGMan Watcher is configured to import into to ONE Collection. If you are managing more than one Collection in STIGMan, it is likely you will need at least one instance of STIGMan Watcher for each Collection. 
>- While a given instance of STIGMan Watcher only writes to one Collection, they can share the same User in the STIGMan API. The Client ID used for Watcher and configured in the Authentication Provider will be displayed as the "User" in the STIGMan Reference UI. Each Collection must be configured with a Grant of Manage or above for the Watcher User. 

### User Grants

The Watcher client must have a "Manage" or "Owner" grant for the target Collection. This can be configured:

1. **Pre-create the user:** Create a user in STIG Manager with the same name as your OIDC client ID, then assign Collection grants
2. **Auto-create on first connection:** Let Watcher connect, which creates the user, then assign grants

[[/images/stigman-watcher-user.png|Watcher User with Collection Grants]]



## Configure Authentication
Authentication is done via OAuth2 Client Credentials flow using a service acccount. This will vary based on your OIDC provider. Watcher supports:
  - Signed JWT Authentication (Recommended)
  - Client ID and Secret Authentication 


### OIDC Configuration Example

#### Create an OIDC Client
Note: The exact steps may vary based on your OIDC provider and version. Check your providers documentation for guidance on configuring clients, credentials, and service accounts.

1. Create a new client in your realm (Client Id should match `WATCHER_CLIENT_ID`)
2. Turn on **Client Authentication** (ie. Set **Access Type** to `Confidential`)
3. Enable **Service Accounts Roles** (ie. 'Client Credentials Grant')

#### Option 1: Signed JWT
- When setting Credentials, select "Signed JWT" (with RS256 signature)
- Upload or generate keys (see JWT Setup section below)
- Use with `WATCHER_CLIENT_KEY` pointing to private key file and `WATCHER_CLIENT_KEY_PASSPHRASE` if key is encrypted

[For help configuring Keycloak to use Signed JWTs, please see this popular video on YouTube.](https://youtu.be/blv_nuONnTw)

#### Option 2: Client Secret
- When setting Credentials, select "Client Id and Secret" (or similar)
- Copy the generated secret or set your own
- Set `WATCHER_CLIENT_SECRET` environment variable to the secret value or use `--prompt` to enter at runtime

### Required Scopes
The OIDC provider must issue tokens with scopes for the STIG Manager API. The required scopes for Watcher functions are:
```
stig-manager:collection
stig-manager:stig:read
stig-manager:user:read
```

# Signed JWT Authentication Setup Guide (Optional)

Note: Many OIDC providers will generate keying material for you. If your provider does this for you, make sure you save the private key and passphrase (if any) for use with Watcher.

This section is only needed if you are manually creating your own keys for import into the OIDC Provider.

### Generate Keys
```bash
# Generate private key
openssl genpkey -algorithm RSA -out private_key.pem -pkeyopt rsa_keygen_bits:2048

# Generate public key
openssl rsa -pubout -in private_key.pem -out public_key.pem

# Create certificate
openssl req -new -x509 -key private_key.pem -out cert.pem -days 365

# Create PKCS12 for Keycloak import
openssl pkcs12 -export -out keystore.p12 -inkey private_key.pem -in cert.pem -name mykey
```
### Import into OIDC Provider

1. Go to Client → Keys → Import
2. Select PKCS12 format
3. Upload keystore.p12
4. Enter password used during creation

### Configure Watcher
```bash
WATCHER_CLIENT_KEY=/path/to/private_key.pem
# If key is encrypted:
WATCHER_CLIENT_KEY_PASSPHRASE=your-passphrase
```
