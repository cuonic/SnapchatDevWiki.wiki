# Endpoint

/bq/ip_routing_error

# Description

Used to report IP routing errors to the server.

# Request

* `error_message`: (Example: `{"network_error":"javax.net.ssl.SSLHandshakeException: java.security.cert.CertPathValidatorException: Trust anchor for certification path not found."}`)
* `timestamp`
* `req_token`
* `username`

# Response

None