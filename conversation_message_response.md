# Contents

### Success

* `type`: `conversation_message_response`
* `id`
* `success`: `true`
* `ack_id`: The `id` of the message that succeeded
* `conv_id`

### Error

* `type`: `conversation_message_response`
* `id`
* `success`: `false`
* `ack_id`: The `id` of the message that failed
* `conv_id`
* `failure_reason`: `needs_authentication`
