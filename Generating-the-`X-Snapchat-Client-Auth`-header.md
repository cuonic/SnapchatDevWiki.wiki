# Description

The `X-Snapchat-Client-Auth` header is used on login as a security measure that somehow proves that the request originated from a genuine Android device, it's a sort of request signature.

# Required parameters

* `username`
* `password`
* `timestamp`

# How the app signs the request

It those three parameters and puts them into a string array... TO BE CONTINUED