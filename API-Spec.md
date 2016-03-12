## Endpoints

```
POST /user/send-auth-email
{
  "email": "jason.gray@gmail.com"
}
```

* generate OAuth 2 Bearer token (`SecureRandom.getStrongInstance()`... 16 bytes/32 hexadecimal characters)
* store bearer token in DB, with expiration set to 2 weeks from now
* send to user's email address using SendGrid (pulls a URI template from `AUTH_LINK_URL_TEMPLATE` environment variable and expands it with generated bearer token. The resulting URL is placed in the authentication email)
  * Example of the ENV: `export AUTH_LINK_URL_TEMPLATE=http://lifeline.com/{?bt}`

## Database Schema

```
CREATE TABLE user (
    id int PK,
    UUID user_id NOT NULL,
    email TEXT NOT NULL,
    roles TEXT # comma delimited values
);

CREATE TABLE user_detail (
   ... 
);

CREATE bearer_token (
    id int PK,
    user_id FK,
    token CHAR(16)
    expire_at DATETIME
);

CREATE INDEX ix_bearer_token_token_user_id ON bearer_token (token, user_id);
```
