# Endpoint

/loq/and/get_password_strength

# Description

Used to get the strength of a new password

# Request

* `new_password`
* `timestamp`
* `req_token`
* `username`

# Response

### Success

* `could_save`: `true`
* `password_strength`: `MEDIUM`

### Error

* `could_save`: `false`
* `message`: (Example: `Your password is the same as one of your previous ones. Please choose a different password.`)
* `password_strength`: `TOO_WEAK`