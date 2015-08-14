# Endpoint

/bq/download_friends_profile_data

# Description

Used to download the profile images of friends.

# Request

* `added_friends`: List of friend usernames
* `size`: `THUMBNAIL`
* `timestamp`
* `req_token`
* `username`

# Response

### When friend has a profile image

Image data

### When friend has no profile image

None