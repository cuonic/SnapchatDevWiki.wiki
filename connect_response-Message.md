# Contents

### On Success

* `type`: `connect_response`
* `id`: Random UUID
* `success`: `true`

### On Error

* `type`: `connect_response`
* `id`: Random UUID
* `success`: `false`
* `failure_reason`: `wrong_server`
* `alternative_server`:
    * `hostname`: Alternative server IP
    * `port`: Alternative server port