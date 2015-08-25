# Endpoint

/loq/two_fa_recovery_code

# Description

Used to obtain an backup code for two factor authentication to bypass SMS authentication if ever that is not possible.

# Request

* `timestamp`
* `req_token`
* `username`

# Response

* `success`: `true`
* `message`: This is your backup code