## Accounts

### Sign up
When a user signs up, they provide a username, email, and password. The password must be at least 16 characters long. (We may consider shorter passwords and a password strength meter in the future.)

### Sign in
When a user logs in, they provide their email and password. The server authenticates them and provides them with a JWT token to be used in subsequent requests until they log out or the token expires. If the token expires or is invalidated, the user must sign in again. 

An option to sign in with OAuth may be added at some point.

## Page Views

## Profile

Each user will have a profile page where they can change their password and update their account with information such as a bio, interests, and an avatar. In addition, users should be able to manage their saved sessions and tracks in this page. This may also be a place where users can submit feedback on Lunar Rocks.

When another user visits a user's profile page, they will be presented with any information that has been made public. This public view should be a showcase for the music a user has made.

## Home

When a user is logged in, they will see a summary of recent sessions they worked on and a stream of public sessions with recent activity. Session listings will include the session name, creator, number of active users, a description of the session, and date of creation (or some subset of these).
