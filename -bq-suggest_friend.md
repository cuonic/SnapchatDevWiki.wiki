# Endpoint

/bq/suggest_friend

# Description

Returns a list of people Snapchat™ think you should be friends with.

# Request

### List suggested friends

* `action`: `list`
* `timestamp`
* `req_token`
* `username`

### Mark suggested friends as seen

* `action`: `update`
* `seen`: `true`
* `seen_suggested_friend_list`: List of suggested friend usernames that you have seen
* `timestamp`
* `req_token`
* `username`

# Response

### List suggested friends

* `suggested_friend_results`: List of Snapchat™ usernames

### Mark suggested friends as seen

* `logged`: `true`
* `message`: `Suggest friends of user [USERNAME] is now marked as seen.`