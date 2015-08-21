# Endpoint

/loq/login

# Description

Used to authenticate with the API

# Request

* `application_id`: `com.snapchat.android`
* `attestation`: [Google SafetyNet attestation](https://developer.android.com/training/safetynet/index.html)
* `dsig`: SHA-256 HMAC of `[USERNAME]|[PASSWORD]|[TIMESTAMP]|[REQ_TOKEN]` with `dtoken1v` obtained with [`/loq/device_id`](https://github.com/cuonic/SnapchatWiki/wiki/-loq-device_id), cut down to 20 characters.
* `dtoken1i`: Obtained with [`/loq/device_id`](https://github.com/cuonic/SnapchatWiki/wiki/-loq-device_id)
* `height`: Screen height (Example: `1280`)
* `width`: Screen width (Example: `720`)
* `max_video_height`: (Example: `640`)
* `max_video_width`: (Example: `480`)
* `ptoken`: [Google Cloud Messaging token](https://developers.google.com/cloud-messaging/)
* `sflag`: `1` if the device is rooted, `0` if not.
* `username`: Snapchat username
* `password`: Snapchat password
* `timestamp`
* `req_token`

# Response

The response is incredibly long and will be documented when I have the courage to, which is not today

# Notes

### How to generate a `dsig` in PHP

    substr(hash_hmac('sha256', $username . "|" . $password . "|" . $timestamp . "|" . $req_token, $dtoken1v), 0, 20);
