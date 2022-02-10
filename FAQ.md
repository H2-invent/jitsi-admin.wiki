1. First try if the database schema is correct `doc:sche:up`
2. `cache:clear`

### The Add new room button opens a modal, but the room is not saved correctly, and the background grid is only half the size.
__solution:__ Check the .env.local and check the swiftmailer part. the Transport has to be set, and the encryption must be valid. The Error is logged in the logfile, so check this file.

### TOO_MANY_REDIRECTS Error
1. Make sure the db schema is up to date
2. check if the ENv-Variable: `strict_allow_user_creation ` is set to 1

