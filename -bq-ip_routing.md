# Endpoint

/bq/ip_routing

# Description

Currently useless, but could be used at any point by Snapchat™ to redirect users requests to other servers (geographically closer, non overloaded servers...) such as `app.snapchat.com`

# Request

* `currentUrlEntities`: ``
* `userId`: Same as `username`
* `timestamp`
* `req_token`
* `username`

# Response

* `url_server_json`: `{\"https://feelinsonice-hrd.appspot.com\":\"https://feelinsonice-hrd.appspot.com\"}`