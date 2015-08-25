# Endpoint

/loq/and/change_email

# Description

Used to change the account's email address.

# Request

* `email`: New email address
* `timestamp`
* `req_token`
* `username`

# Response

* `logged`: `true`
* `message`: `Check email for confirmation link`

# Notes

This endpoint requires a recent [`/bq/reauth`](https://github.com/cuonic/SnapchatWiki/wiki/-bq-reauth) request.

Shortly after calling the endpoint you will receive an email containing a the following link: `https://accounts.snapchat.com/accounts/confirm_email?n=[16 CHAR RANDOM STRING]`
