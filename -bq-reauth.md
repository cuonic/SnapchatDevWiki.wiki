# Endpoint

/bq/reauth

# Description

Used to re-authenticate the user before executing a sensitive operation, such as changing the account password. It's a bit like `sudo`.

# Request

* `password`
* `timestamp`
* `req_token`
* `username`

# Response

### Success

* `logged`: `true`
* `message`: `Authentication successful!`

### Error

* `logged`: `false`
* `message`: `Password incorrect. Sorry!`