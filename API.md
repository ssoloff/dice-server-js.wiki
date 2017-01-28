# Methods

## evaluate-expression

### Request

* Endpoint: `/api/expression/evaluate`
* Verb: `POST`
* Content type: `application/json`
* Body:
```
{
  "expression": {
    "text": <expressionText:String>
  }
}
```

### Response

On success (status code 2xx):

* Content type: `application/json`
* Body:
```
{
  "dieRollResults": <dieRollResults:Array<DieRollResult>>,
  "expression": {
    "canonicalText": <expressionCanonicalText:String>,
    "text": <expressionText:String>,
  },
  "expressionResult": {
    "text": <expressionResultText:String>,
    "value": <expressionResultValue:Number>
  },
  "randomNumberGenerator": {
    "name": <randomNumberGeneratorName:String>
  }
}
```

On failure (status codes 4xx or 5xx):

* Content type: `application/json`
* Body:
```
{
  "error": {
    "message": <errorMessage:String>
  }
}
```

## issue-ticket

(TODO)

## redeem-ticket

(TODO)

## validate-redeemed-ticket

(TODO)

# Security

Certain content in an API response may be signed by DSJS to ensure the integrity of the data.  For example, to reassure a game master that a die roll has not been modified by a player after it was evaluated by DSJS.  Users of DSJS can verify the integrity of the signed content by validating the appropriate signature using the DSJS public key.

The DSJS public key is provided below in PKCS#8 PEM-encoded format:

```
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAx9fDJmxiSzEctbimp+ML
SB0mBE42ioGsebyclDgovgkMTqcsgPqa2qq/FToxCYODU6YTN0KbJCQvV3qW2Zp6
2Y2ju0vmdEyC0TDFMAJEdri5GfO111vt3In8XB0yq9q9mPWmRziMgvqpJYnJyRH8
NIorn1VvloPX0ELSEhbeae5HTGWVpxF8NLU9Epu2NQsLKLrj3PTW6dcJ00jALsjY
6AQzaS1bfoB44FbP0vMQcQ41TETAjBZpKr7gi3qC4hSF+E/XKhjicrKtJSGECLO/
0+urhSf7ku5Htio2wT/MlPGxRR1bK2Eoyl9/20N+HQP0BeZh1G8PoS/Y8KyNulrX
EwIDAQAB
-----END PUBLIC KEY-----
```

Alternatively, it can be downloaded [here](https://raw.githubusercontent.com/ssoloff/dice-server-js/master/tools/heroku/production/public-key.pem).

To ensure the DSJS public key you possess has not been tampered with, you can calculate its fingerprint and compare it to one of the published fingerprints below (ensure you are viewing this page via HTTPS).  The following examples assume you have saved the public key in a file named _public-key.pem_.

* Using OpenSSH
    * Command: `ssh-keygen -if public-key.pem -m pkcs8 | ssh-keygen -lf -`
    * Fingerprint: `SHA256:KfbqJJFPw+AhpFQZrtaa2cnS27pzQ+VfBowzquB+BK4`
* Using OpenSSL
    * Command: `openssl rsa -pubin -in public-key.pem -outform DER | sha256sum`
    * Fingerprint: `6cff1bf490f0b84cbbd5e1c26990d933746fd4c8318adc037a5584e752032d4e`