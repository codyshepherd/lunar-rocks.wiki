## Client
- Client collects login information prior to sending `112: Client Connect`, sends them as payload to message (see Messages section below).

## Server
- Server accepts messages other than `112: Client Connect` only after first validating an HMAC-signed JWT Timeout Token.
  - Failed validation results in message being ignored [possibly alerting some other part of backend]
- Server goroutine (per connection) maintains timeout state and periodically checks for timeout. 

## Messages
- Payload for message `112: Client Connect` is now a `Credentials` object.
    Credentials {
        username: string
        hash: bytes
    }
  - In the anonymous login case, hash will be empty.
  - `hash` is a password hashed by Client using argon2 [argon2 key hashing parameters here; likely >= 256 bytes]
 
## Login Types
- Anonymous
  - No saved state between logins
- Authenticated
  - Held Tracks saved/locked between logins
  - Can own sessions

## Timeout
- Timeout is handled in goroutines (one per connection); goroutine checks for timeout once every five seconds.
- Elapsed timeout results in different actions depending on login type:
  - Anonymous: user kicked and state cleared
  - Authenticated: user state saved, user authentication invalidated, user kicked