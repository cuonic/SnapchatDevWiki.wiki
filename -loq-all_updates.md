# Endpoint

/loq/all_updates

# Description

Used to provide all story and conversation info, or only the latest data that you haven't received yet.

# Request

* `checksums_dict`:
    * `conversations_checksum`
    * `stories_checksum`
* `features_map`:
    * `stories_delta_response`: `true`
    * `conversations_delta_response`: `true`
* `height`
* `width`
* `max_video_height`
* `max_video_width`
* `timestamp`
* `req_token`
* `username`

# Response
# Endpoint

/loq/all_updates

# Description

Used to provide all story and conversation info, or only the latest data that you haven't received yet.

# Request

* `checksums_dict`:
    * `conversations_checksum`
    * `stories_checksum`
* `features_map`:
    * `stories_delta_response`: `true`
    * `conversations_delta_response`: `true`
* `height`
* `width`
* `max_video_height`
* `max_video_width`
* `timestamp`
* `req_token`
* `username`

# Response

* `background_fetch_secret_key`: Base64 encoded random key
* `discover`:
    * `compatability`: `supported`
    * `get_channels`: `/discover/channel_list?region=INTERNATIONAL`
    * `resource_parameter_name`: `quality`
    * `resource_parameter_value`: `med9to16-low9to16`
    * `sharing_enabled`: `true`
    * `video_catalog`: `/discover/video_catalog_v2?region=INTERNATIONAL&cache=busted`
* `friends_response`:
    * `added_friends`: List of array
        * `direction`: `INCOMING` or `OUTGOING`
        * `display`: Friend display name
        * `expiration`: Friend expiry timestamp
        * `ignored_link`: `true` or `false`
        * `name`: Friend username
        * `ts`: When the friend was added
        * `type`: `0` or `1`
        * `user_id`: Friend user ID
    * `bests`: List of your best friend's usernames
    * `friends`:
        * `can_see_custom_stories`: `true` or `false`
        * `direction`: `INCOMING` or `OUTGOING`
        * `display`: Friend display name
        * `dont_decay_thumbnail`: `true` or `false`
        * `expiration`: Friend expiry timestamp
        * `friendmoji_string`: String containg Friendmoji characters to display next to friend in app
        * `has_custom_description`: `true` or `false`
        * `is_shared_story`: `true` or `false`
        * `name`: Friend username
        * `needs_love`: `true` or `false`
        * `shared_story_id`
        * `type`: `0` or `1`
        * `venue`: Name of venue (Example: `Los Angeles, CA`)
        * `snap_streak_count`: Number of days in a row that you have sent snaps to this friend (`-1` if none)
        * `ts`: `0`
        * `user_id`: Friend user ID
* `identity_check_response`:
    * `is_add_nearby_enabled`: `true` or `false`
    * `is_email_verified`: `true` or `false`
    * `is_high_accuracy_required_for_nearby`: `true` or `false`
    * `red_gear_duration_millis`: How long the red gear will be displayed for in app
    * `require_phone_password_confirmed`: `true` or `false`
    * `suggested_friend_fetch_threshold_hours`: Time between checking for new suggested friends in hours
* `messaging_gateway_info`:
    * `gateway_auth_token`
        * `mac`
        * `payload`
    * `gateway_server`: (Format: `[IP]:[PORT]`)
* `server_info`:
    * `response_checksum`:
        * `stories_checksum`
        * `conversations_checksum`
    * `response_compare_result`: `equal` or `not_equal`
    * `response_compare_results_dict`:
        * `stories_checksum`: `equal` or `delta` (not equal)
        * `conversations_checksum`: `equal` or `delta` (not equal)
    * `server_latency`
* `stories_response`
    * `friend_stories`
    * `friend_stories_delta`: `true` or `false`
    * `mature_content_text`:
        * `title`
        * `message`
        * `no_text`
        * `yes_text`
    * `my_group_stories`
    * `my_stories`
* `updates_response`:
    * `added_friends_timestamp`: Timestamp of last added friend
    * `allowed_to_use_cash`
    * `auth_token`
    * `birthday`: (Format: `YYYY-MM-DD`)
    * `can_view_mature_content`: `true` or `false`
    * `cash_customer_id`: Snapchat username
    * `cash_provider`: `SQUARE`
    * `client_properties`:
        * `snapcach_new_tos_accepted`: `true` or `false`
        * `snapcash_tos_v2_accepted`: `true` or `false`
        * `square_tos_accepted`: `true` or `false`
    * `contacts_resync_request`
    * `current_timestamp`
    * `device_token`: GCM Registration token
    * `email`: Email address associated with user's account
    * `enable_lenses_android`: `true` or `false`
    * `enable_save_story_to_gallery`: `true` or `false`
    * `enable_video_transcoding_android`: `true` or `false`
    * `feature_settings`
        * `front_facing_flash`: `true` or `false`
        * `pay_replay_snaps`: `true` or `false`
        * `power_save_mode`: `true` or `false`
        * `replay_snaps`: `true` or `false`
        * `smart_filters`: `true` or `false`
        * `special_text`: `true` or `false`
        * `swipe_cash_mode`: `true` or `false`
        * `travel_mode`: `true` or `false`
        * `visual_filters`: `true` or `false`
    * `friendmoji_dict`
    * `friendmoji_mutable_dict`
    * `gaussian_blur_level_android`: `0`
    * `image_caption`: `true` or `false`
    * `industries`
    * `is_cash_active`: `true` or `false`
    * `is_two_fa_enabled`: `true` or `false`
    * `last_address_book_updated_date`
    * `last_replayed_snap_timestamp`
    * `logged`: `true` or `false`
    * `mobile_verification_key`: Base64 encoded string
    * `notification_sound_setting`: `ON` or `OFF`
    * `number_of_best_friends`
    * `qr_path`
    * `raw_thumbnail_upload_enabled`: `true` or `false`
    * `received`: Number of received snaps
    * `recents`
    * `requests`
    * `require_refreshing_profile_media`: `true` or `false`
    * `score`: Number of total received and sent snaps
    * `searchable_by_phone_number`: `true` or `false`
    * `sent`: Number of sent snaps
    * `should_call_to_verify_number`: `true` or `false`
    * `should_send_text_to_verify_number`: `true` or `false`
    * `snap_p`: User's privacy setting
    * `snapchat_phone_number`
    * `story_privacy`: User's story privacy setting
    * `study_settings`
    * `targeting`:
        * `age`
        * `gender`: `male`, `female` or `unknown`
    * `temp`: `temp`
    * `tentative_mobile`
    * `user_id`: User's user ID
    * `username`
    * `verified_shared_publications`
    * `video_filters_enabled`: `true` or `false`