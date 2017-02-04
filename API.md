# Services

## evaluate-expression

### Request

Property | Value
:------- | :----
Endpoint | `/api/expression/evaluate`
Method | `POST`
Content type | `application/json`
Body | [`EvaluateExpressionRequest`](#evaluateexpressionrequest)

### Response (success)

Property | Value
:------- | :----
Content type | `application/json`
Body | [`EvaluateExpressionResponse`](#evaluateexpressionresponse)

### Response (failure)

Property | Value
:------- | :----
Content type | `application/json`
Body | [`ErrorResponse`](#errorresponse)

## issue-ticket

### Request

Property | Value
:------- | :----
Endpoint | `/api/ticket/issue`
Method | `POST`
Content type | `application/json`
Body | [`IssueTicketRequest`](#issueticketrequest)

### Response (success)

Property | Value
:------- | :----
Content type | `application/json`
Body | [`IssueTicketResponse`](#issueticketresponse)

### Response (failure)

Property | Value
:------- | :----
Content type | `application/json`
Body | [`ErrorResponse`](#errorresponse)

## redeem-ticket

### Request

Property | Value
:------- | :----
Endpoint | `/api/ticket/redeem`
Method | `POST`
Content type | `application/json`
Body | [`RedeemTicketRequest`](#redeemticketrequest)

### Response (success)

Property | Value
:------- | :----
Content type | `application/json`
Body | [`RedeemTicketResponse`](#redeemticketresponse)

### Response (failure)

Property | Value
:------- | :----
Content type | `application/json`
Body | [`ErrorResponse`](#errorresponse)

## validate-redeemed-ticket

### Request

Property | Value
:------- | :----
Endpoint | `/api/ticket/validate-redeemed`
Method | `POST`
Content type | `application/json`
Body | [`ValidateRedeemedTicketRequest`](#validateredeemedticketrequest)

### Response (success)

Property | Value
:------- | :----
Content type | `application/json`
Body | [`ValidateRedeemedTicketResponse`](#validateredeemedticketresponse)

### Response (failure)

Property | Value
:------- | :----
Content type | `application/json`
Body | [`ErrorResponse`](#errorresponse)

# Types

## DieRollResult

A die roll result.

```
{
  "sides": <sides:Number!>,
  "value": <value:Number!>
}
```

Property | Description
:------- | :----------
sides | The count of sides the die possesses.
value | The value of the die roll.

## ErrorResponse

A response to a service request in which an error occurred.

```
{
  "error": {
    "message": <errorMessage:String!>
  }
}
```

Property | Description
:------- | :----------
errorMessage | A message describing the error, which is suitable for display to the end user.

## EvaluateExpressionRequest

A request sent to the `evaluate-expression` service.

```
{
  "expression": {
    "text": <expressionText:String!>
  }
}
```

Property | Description
:------- | :----------
expressionText | The expression to be evaluated.

## EvaluateExpressionResponse

A response received from the `evaluate-expression` service.

```
{
  "dieRollResults": <dieRollResults:DieRollResult[]!>,
  "expression": {
    "canonicalText": <expressionCanonicalText:String!>,
    "text": <expressionText:String!>,
  },
  "expressionResult": {
    "text": <expressionResultText:String!>,
    "value": <expressionResultValue:Number!>
  },
  "randomNumberGenerator": <randomNumberGenerator:RandomNumberGenerator!>
}
```

Property | Description
:------- | :----------
dieRollResults | An array of [`DieRollResult`](#dierollresult)s. There will be one `DieRollResult` for each die rolled in the expression.
expressionCanonicalText | The canonical text of the expression specified in the request. The canonical text is created by the server by parsing the expression and then re-formatting it.
expressionText | The expression text as specified in the request.
expressionResultText | The expression result text. This text contains the results of all intermediate subexpressions, e.g. die rolls.
expressionResultValue | The numerical value of evaluating the expression.
randomNumberGenerator | A [`RandomNumberGenerator`](#randomnumbergenerator) object that describes the RNG that was used to generate any random values during expression evaluation (e.g. when rolling dice).

## IssueTicketRequest

A request sent to the `issue-ticket` service.

```
{
  "description": <description:String!>,
  "evaluateExpressionRequestBody": <evaluateExpressionRequestBody:EvaluateExpressionRequest!>
}
```

Property | Description
:------- | :----------
description | Describes the purpose of the ticket (e.g. John's attack roll).
evaluateExpressionRequestBody | An [`EvaluateExpressionRequest`](#evaluateexpressionrequest) object that describes the expression to evaluate when the ticket is redeemed.

## IssueTicketResponse

A response received from the `issue-ticket` service.

```
{
  "ticket": {
    "content": {
      "description": <description:String!>,
      "evaluateExpressionRequestBody": <evaluateExpressionRequestBody:EvaluateExpressionRequest!>,
      "id": <id:String!>,
      "redeemUrl": <redeemUrl:String!>
    },
    "signature": <signature:Signature!>
  }
}
```

Property | Description
:------- | :----------
description | The ticket description specified in the request.
evaluateExpressionRequestBody | The [`EvaluateExpressionRequest`](#evaluateexpressionrequest) object specified in the request.
id | The ticket identifier.
redeemUrl | The URL at which the ticket must be redeemed.
signature | A [`Signature`](#signature) that can be used to confirm the validity of the ticket.

## RandomNumberGenerator

A description of a random number generator.

```
{
  "name": <name:String!>
}
```

Property | Description
:------- | :----------
name | The random number generator name. The only supported value in production is `uniform`, which indicates a uniform pseudo-random number generator. Thus, this object will actually be an instance of [`UniformRandomNumberGenerator`](#uniformrandomnumbergenerator).

## RedeemTicketRequest

A request sent to the `redeem-ticket` service. This object is identical to the [`IssueTicketResponse`](#issueticketresponse) object. The response body received from the `issue-ticket` service is intended to be sent unmodified as the request body to the `redeem-ticket` service.

## RedeemTicketResponse

A response received from the `redeem-ticket` service.

```
{
  "redeemedTicket": {
    "content": {
      "description": <description:String!>,
      "evaluateExpressionResponseBody": <evaluateExpressionResponseBody:EvaluateExpressionResponse!>,
      "id": <id:String!>,
      "validateUrl": <redeemUrl:String!>
    },
    "signature": <signature:Signature!>
  }
}
```

Property | Description
:------- | :----------
description | The ticket description specified by the requester.
evaluateExpressionResponseBody | The [`EvaluateExpressionResponse`](#evaluateexpressionresponse) object that contains the result of evaluating the expression specified in the ticket.
id | The ticket identifier.
validateUrl | The URL at which the redeemed ticket must be validated.
signature | A [`Signature`](#signature) that can be used to confirm the validity of the redeemed ticket.

## Signature

A detached JSON web signature that can be used to validate sibling content. See the [security](https://github.com/ssoloff/dice-server-js/blob/develop/src/server/util/security.js) module for details on the structure of a detached JSON web signature, including how to validate the signature.

## UniformRandomNumberGenerator

A description of a uniform random number generator.

```
{
  "name": "uniform",
  "options": <options:UniformRandomNumberGeneratorOptions=>
}
```

Property | Description
:------- | :----------
name | This property will always have the value `uniform`.
options | A [`UniformRandomNumberGeneratorOptions`](#uniformrandomnumbergeneratoroptions) object that specifies how to configure the RNG. If not specified, a default set of options are used.

## UniformRandomNumberGeneratorOptions

A set of options used to configure a uniform random number generator.

```
{
  "seed": <seed:Number=|Number[]=>
}
```

Property | Description
:------- | :----------
seed | The seed used to initialize the RNG. Can be either a number or an array of numbers. If not specified, a default seed is used.

## ValidateRedeemedTicketRequest

A request sent to the `validate-redeemed-ticket` service. This object is identical to the [`RedeemTicketResponse`](#redeemticketresponse) object. The response body received from the `redeem-ticket` service is intended to be sent unmodified as the request body to the `validate-redeemed-ticket` service.

## ValidateRedeemedTicketResponse

A response received from the `validate-redeemed-ticket` service.

```
{
}
```

# Security

Certain content in an API response may be signed by DSJS to ensure the integrity of the data.  For example, to reassure a game master that a die roll has not been modified by a player after it was evaluated by DSJS.  Users of DSJS can verify the integrity of the signed content by validating the appropriate signature using the DSJS public key.

The DSJS public keys are provided below in PKCS#8 PEM-encoded format.  To ensure the DSJS public key you possess has not been tampered with, you can calculate its fingerprint and compare it to one of the published fingerprints below (ensure you are viewing this page via HTTPS).

## Public keys

Production | &nbsp; | &nbsp;
:--- | --- | ---
Public key | <pre>-----BEGIN PUBLIC KEY-----&#10;MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAx9fDJmxiSzEctbimp+ML&#10;SB0mBE42ioGsebyclDgovgkMTqcsgPqa2qq/FToxCYODU6YTN0KbJCQvV3qW2Zp6&#10;2Y2ju0vmdEyC0TDFMAJEdri5GfO111vt3In8XB0yq9q9mPWmRziMgvqpJYnJyRH8&#10;NIorn1VvloPX0ELSEhbeae5HTGWVpxF8NLU9Epu2NQsLKLrj3PTW6dcJ00jALsjY&#10;6AQzaS1bfoB44FbP0vMQcQ41TETAjBZpKr7gi3qC4hSF+E/XKhjicrKtJSGECLO/&#10;0+urhSf7ku5Htio2wT/MlPGxRR1bK2Eoyl9/20N+HQP0BeZh1G8PoS/Y8KyNulrX&#10;EwIDAQAB&#10;-----END PUBLIC KEY-----</pre> | [Download](https://raw.githubusercontent.com/ssoloff/dice-server-js/master/tools/heroku/production/public-key.pem)
Fingerprint (OpenSSH) | `SHA256:KfbqJJFPw+AhpFQZrtaa2cnS27pzQ+VfBowzquB+BK4` | &nbsp;
Fingerprint (OpenSSL) | `6cff1bf490f0b84cbbd5e1c26990d933746fd4c8318adc037a5584e752032d4e` | &nbsp;

Staging | &nbsp; | &nbsp;
:--- | --- | ---
Public key | <pre>-----BEGIN PUBLIC KEY-----&#10;MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA1mGErgb4Vyp6e2263m7g&#10;IhbDUjlqrpv+sM24SAVrkPb1uw66F4qfWzQfmZTnd0mvaet5KZTT9BWYXnNhJTDQ&#10;don/KFrcUqA6bO2bOJdiMPZ62c+CB8EgLMI5gaSnU4FT9C6onsGndIq5dp7+pZMJ&#10;PPx6jQN3w6+WlFxNovDc6G+pje+hIFlgDtwt386uZO75Acg/fQB4qiGFFZ51Z+ip&#10;4+tVkCxD8DKVW2c5ny3wta+GvReMfqH8Imn7x+psUKeYc3736D/fpXd9JN98Y+F9&#10;wxZmhANFu5bQqbdxldIviN833mC8f/qXuID1vbTAcX+t6hcXeR2UYEjHz6TMK8vx&#10;zQIDAQAB&#10;-----END PUBLIC KEY-----</pre> | [Download](https://raw.githubusercontent.com/ssoloff/dice-server-js/develop/tools/heroku/staging/public-key.pem)
Fingerprint (OpenSSH) | `SHA256:fXOnLHdpLSTThpnPD+RABj7rdKQAbpt87l4iucAkfos` | &nbsp;
Fingerprint (OpenSSL) | `6e580163ae9d7b39667358dda152c9e6fc91dd2ae922d8221c13f46ae6cea407` | &nbsp;

## Calculating public key fingerprints

Instructions for calculating the public key fingerprint are given below (the examples assume you have saved the public key in a file named _public-key.pem_).

Tool | Command
:--- | :---
OpenSSH | `ssh-keygen -if public-key.pem -m pkcs8 | ssh-keygen -lf -`
OpenSSL | `openssl rsa -pubin -in public-key.pem -outform DER | sha256sum`