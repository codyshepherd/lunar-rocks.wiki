## Token Issuing
Validation tokens are issued to browser-based clients by the server upon successful login. Successful login can entail registered user authentication (discussed elsewhere [LINK]), or "anonymous login."

The purpose of Validation Tokens is to provide the client with a way to prove its authentication status with each message.

## Token Types
There are two types of Tokens: User and Anonymous. These correspond to the two types of users understood by the server. User tokens are long-lived and will only become invalidated under specific circumstances (see below). Anonymous tokens are short lived (24 hours), and are meant to become invalidated under a wide range of conditions.

### User Token
User Tokens are issued to clients upon successful validation of User credentials. They are stored by the client in browser-based local storage.

User Tokens are computed by digesting system time (as a nonce), client device information (MAC address), username, and password hash into an argon2 hash (digesting password hash allows recomputing of the token without having to store password in PT). 

User tokens are stored on the server side in a token database under the User's name, along with the system time at which the token was initialized, the device information (along with with a plain text description of the device), and a "Valid" boolean value. A single User may have more than one valid token at a time.

**INVALIDATION CONDITIONS**

- User logs out (RFC Message __106: Client Disconnect__).
- User times out (~6 months)
- Client sends new login request (RFC Message __112: Client Connect__) from a device mapping to a currently valid token in the server DB (this represents the case where the user clears their local storage)

### Anonymous Token

