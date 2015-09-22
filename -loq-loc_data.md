# Endpoint

/loq/loc_data

# Description

Used to keep Snapchat™ up to date with your current position for providing geofilters and accurate weather information.

# Request

* `lat`: Latitude
* `long`: Longitude
* `loc_accuracy_in_meters`: Accuracy of location information in meters
* `checksums_dict`: `{}`
* `timestamp`
* `req_token`
* `username`

# Response

* `location`
    * `filters`
    * `lens_filters`
    * `our_story_auths`
    * `pre_cache_geofilters`
    * `weather`
        * `celsius`: Latest temperature in degrees celsius
        * `fahrenheit`: Latest temperature in degrees fahrenheit
        * `latitude`: Your current latitude
        * `longitude`: Your current longitude
        * `timestamp`: Timestamp of latest temperature data
* `server_info`
    * `response_checksum`
    * `response_compare_result`
    * `response_compare_results_dict`
    * `server_latency`
    