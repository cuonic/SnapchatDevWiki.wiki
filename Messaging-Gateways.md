# Messaging gateway servers

* 107.178.214.192:443
* 23.251.159.85:443
* 23.251.154.126:443

# Accepted encryption algorithms

* ECDHE-RSA-AES256-SHA
* ECDHE-RSA-AES128-SHA
* AES128-SHA



# Connect Message

## Request

* `type`: `connect`
* `id`: Random UUID (Example: `3f04b13d-c636-4ec5-b26b-1e59d24db4fb`)
* `username`: Snapchat username
* `platform`: `android`
* `version`: `19`
* `app_version`: Snapchat App version (Example: `9.14.1.0`)
* `auth`
    * `mac`
    * `payload`

## Response

### Success

* `type`: `connect_response`
* `id`: Random UUID
* `success`: `true`

### Error

* `type`: `connect_response`
* `id`: Random UUID
* `success`: `false`
* `failure_reason`: `wrong_server`
* `alternative_server`:
    * `hostname`: Alternative server IP
    * `port`: Alternative server port
