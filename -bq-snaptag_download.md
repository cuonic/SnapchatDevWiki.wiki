# Endpoint

/bq/snaptag_download

# Description

Provides a given user's (identified via User ID) Snaptag in a given image format

# Request

* `user_id`: User ID of the user who's Snaptag we want
* `type`: `SVG` / `PNG`
* `timestamp`
* `req_token`
* `username`

# Response

* `imageData`
* `qrPath`