The `req_token` is Snapchat's dynamically generated authentication cookie. It takes a token and a timestamp as inputs and outputs a mix of two SHA-256 hashes, the mix is specified by the `HASH_PATTERN` [global variable](https://github.com/cuonic/SnapchatWiki/wiki/Global-variables).

When the user is not logged in, the token used is the `STATIC_TOKEN` (See [Global variables](https://github.com/cuonic/SnapchatWiki/wiki/Global-variables)). If the user is logged in, the token used is the user's `auth_token`, which is provided by the [`/loq/login`](https://github.com/cuonic/SnapchatWiki/wiki/-loq-login) endpoint.

# PHP Implementation

    function getRequestToken($token, $timestamp)
    {
        $hash1 = hash("sha256", SECRET . $token);
        $hash2 = hash("sha256", $timestamp . SECRET);

        $return = "";

        for($i = 0; $i < strlen(HASH_PATTERN); $i++)
        {
            if(substr(HASH_PATTERN, $i, 1)) {
                $return .= $hash2[$i];
            } else {
                $return .= $hash1[$i];
            }
        }

        return $return;
    }

# Python implementation

    def request_token(token, timestamp):
        secret = "iEk21fuwZApXlz93750dmW22pw389dPwOk"
        pattern = "0001110111101110001111010101111011010001001110011000110001000110"
        first = hashlib.sha256(SECRET + token).hexdigest()
        second = hashlib.sha256(str(timestamp) + SECRET).hexdigest()
        bits = [first[i] if c == "0" else second[i] for i, c in enumerate(pattern)]
        return "".join(bits)