## Client
- Client collects login information prior to sending `112: Client Connect`.

## Server

## Messages
- Payload for message `112: Client Connect` is now a `Credentials` object.
    Credentials {
        username: string
        hash: string
    }
  - In the anonymous login case, hash will be empty.