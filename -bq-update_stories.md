# Endpoint

/bq/update_stories

# Description

Used to inform Snapchat that the user has viewed / screenshotted a story item.

# Request

* `friend_stories`: List containing the following array
    * `id`: Story id (Format: `[USERNAME]~[TIMESTAMP]`)
    * `screenshot_count`: Number of screenshots taken of this story item
    * `timestamp`: Time at which the story item was opened
* `timestamp`
* `req_token`
* `username`

# Response

None