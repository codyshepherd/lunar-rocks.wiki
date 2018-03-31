## Client
- Client collects login information prior to sending `112: Client Connect`, sends them as payload to message (see Messages section below).

## Server
- Server accepts messages other than `112: Client Connect` only after first validating an HMAC-signed JWT Timeout Token.
  - Failed validation results in message being ignored [possibly alerting some other part of backend]
- Server goroutine (per connection) maintains timeout state and periodically checks for timeout (see wiki page on Tokens). 
- Server updates internal state for each valid message from a valid user account, and for each valid message from any anonymous account participating in a session owned by a registered user.
- Server periodically writes User-owned internal state to file-based storage (database).
- Server writes to file for user-owned internal state any time any one of a User's token is invalidated.

## Messages
- Two new fields for every message:
  - Token: the argon2 hash issued to the client by the server
  - Digest: HMAC of entire message (minus token) using token as key
- Payload for message `112: Client Connect` is now a `Credentials` object.
    ```
    Credentials {
       username: string
       password: string
    }
    ```
  - In the anonymous login case, password will be empty.  
 
## Login Types
- Anonymous
  - No saved state between logins
- Authenticated
  - Held Tracks saved/locked between logins
  - Can own sessions

## Timeout
- Timeout is handled in goroutines (one per connection); goroutine checks for timeout once every minute (anonymous clients), or day (registered user clients). Cutoff times resolve likewise to the same granularity (rounding down): to the day for registered users, to the minute for anonymous users.
- Elapsed timeout results in different actions depending on login type:
  - Anonymous: user kicked and state cleared
  - Authenticated: token invalidated, user kicked if no valid tokens in DB