# Contents

* `type`: `message_release`
* `id`
* `release_type`: `DISPLAY` / `RELEASE` / `DELETE`
* `known_chat_sequence_numbers`: Key / Value map with username as key and current `chat_sequence_number` for that user
* `known_received_snaps_ts`: Key / Value map with username as key and latest received snap's timestamp as value
* `timestamp`
* `header`:
    * `from`
    * `to`
    * `conv_id`
    * `conn_seq_num`