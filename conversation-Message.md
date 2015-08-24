# Contents

* `type`
* `id`
* `header`:
    * `auth`:
        * `mac`
        * `payload`
    * `conn_seq_num`: No idea
    * `conv_id`: Conversation ID (Format: `[RECIPIENT_USERNAME]~[YOUR_USERNAME]`
    * `from`: Who the conversation message is *from*
    * `to`: Array of usernames who the conversation message is *for*
* `retried`: `true` or `false`