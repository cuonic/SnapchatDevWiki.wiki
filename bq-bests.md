# Endpoint

/bq/bests

# Description

Used to get friend's scores.

# Request

* `friend_usernames`: List of friend usernames
* `friend_user_ids`: List of friend user IDs
* `timestamp`
* `req_token`
* `username`

# Response

Array of arrays with friend username as key and an array as value

* `[FRIEND_USERNAME]`:
    * `best_friends`: `[]` (Snapchat™ does not provide best friend lists any more)
    * `score`: Friend's score