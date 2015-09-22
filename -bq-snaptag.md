# Endpoint

/bq/snaptag

# Description

Used to find out the user behind a Snaptag, and add them to your friends.

# Request

* `snaptag`: Friend's snaptag hash (Example: `800e50079cbb948cec1cae7336751567`)
* `timestamp`
* `req_token`
* `username`

# Response

* `action`: `add_friend`
* `fallback_message`
* `friend_action_status`: `snapcode_now_friends`
* `logged`: `true`
* `message`
* `object`
    * `can_see_custom_stories`
    * `direction`
    * `display`: Friend's display name
    * `friendmoji_string`
    * `ignored_link`
    * `name`: Friend's username
    * `needs_love`: Whether Snapchat™ thinks your friend needs love or not
    * `type`