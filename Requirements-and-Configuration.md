# Requirements and Configuration

## System Requirements

- Node.js 20+ and npm (if running from source or npm package)
- STIG Manager API instance
- OIDC Provider (e.g., Keycloak) with Client Credentials flow support
- Directory with read access containing CKL/XCCDF files

For HTTPS behind a proxy, set the Node.js environment variable `NODE_EXTRA_CA_CERTS` to your CA certificate path.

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


### OIDC Configuration Example (Keycloak)

#### Create an OIDC Client

1. Create a new client in your realm
2. Set **Client Protocol** to `openid-connect`
3. Enable **Service Accounts**
4. Set **Access Type** to `Confidential`

#### Option 1: Signed JWT
- In Credentials tab, select "Signed JWT"
- Upload or generate keys (see JWT Setup section below)
- Use with `WATCHER_CLIENT_KEY` pointing to private key file

[For help configuring Keycloak to use Signed JWTs, please see this popular video on YouTube.](https://youtu.be/blv_nuONnTw)


#### Option 2: Client Secret
- In Credentials tab, copy the generated secret
- Use with `WATCHER_CLIENT_SECRET` environment variable

### Required Scopes

Add these scopes to the client:
```
roles
stig-manager:collection
stig-manager:stig:read
stig-manager:user:read
```

## JWT Setup (Optional)

For JWT authentication instead of client secrets:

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

### Import to Keycloak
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
