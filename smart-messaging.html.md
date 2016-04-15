---
title: SmartMessaging API
owner: API
---

<strong><%= modified_date %></strong>

## <a id='overview'>Overview</a> 

The SmartMessaging API provides different resources around the topic of mobile messaging.

### SMS

Resource to send an SMS. It is also possible to receive a status notification.

### Token Validation

Simple resource to validate a phone number by token. To validate a number, a well specified SMS message with an included textual token will be sent to your customer's mobile. Now the customer is able to forward this token to your service (HTML from, Mail, Callcenter). After a quick validation by this resource, you can be sure that phone number belongs to your customer.

## <a id='API'>API Resources</a> 

### <a name="post_sms" id='/messaging/v1/sms'>/messaging/v1/sms</a> 

#### POST

Send an SMS

##### Request

###### Headers

* client_id (Id to authenticate client)
* Content-Type (application/json)
* Accept (application/json)

###### Body (application/json)

```JSON
{
  "from": "Swisscom",
  "to": "+4171234567",
  "text": "Greetings from Swisscom!"
  "callbackUrl": "http://notification.com/service"
}
```

```JSON
{
  "$schema": "http://json-schema.org/draft-04/schema",
  "type": "object",
  "required": [
    "to", "text"
  ],
  "properties": {
    "from": {
      "description": "Sender name or number. Valid MSISDN number or alpha numeric text with max. 11 Characters",
      "type": "string"
    },
    "to": {
      "description": "Recipient number. A valid number starts with 0, 00 or + and must contain 7 to 15 digits. Local numbers (prefix 0) are handled with international code +41 by default.",
      "type": "string"
    },
    "text": {
      "description": "Appears as text in SMS.",
      "type": "string"
    },
    "callbackUrl": {
      "description": "A valid callback URL (HTTP) for delivery notification. The notification call will be send (PUT method with the header.location which contains messageID) for each SMS status change",
      "type": "string"
    }
  }
}
```

##### Success Responses

###### 201 Response

```JSON
no content
```

##### Error Responses

[400](./error-response-codes#400), [401](./error-response-codes#401), [403](./error-response-codes#403), [404](./error-response-codes#404), [405](./error-response-codes#405), [406](./error-response-codes#406), [429](./error-response-codes#429), [500](./error-response-codes#500), [503](./error-response-codes#503)

### <a id='/messaging/v1/sms/{messageId}'></a> /messaging/v1/sms/{messageId}

#### GET

Get Status information for an SMS

##### Request

###### Headers

* client_id (Id to authenticate client)
* Accept (application/json)

###### URI Parameters

* messageId (MessageId of the SMS. You will receive this on notification request.)

##### Success Responses

###### 200 Response (application/json)

```JSON
{
  "messageId": "0001",
  "status": "201",
  "description": "Delivered with delivery confirmation"
}
```

```JSON
{
  "$schema": "http://json-schema.org/draft-04/schema",
  "type": "object",
  "required": [
    "messageId",
    "status"
  ],
  "properties": {
    "messageId": {
      "type": "string"
    },
    "status": {
      "type": "string"
    },
    "description": {
      "type": "string"
    }
  }
}
```

##### Error Responses

[401](./error-response-codes#401), [403](./error-response-codes#403), [404](./error-response-codes#404), [405](./error-response-codes#405), [500](./error-response-codes#500), [503](./error-response-codes#503)

### <a name="post_tokenvalidation" id='/messaging/v1/tokenvalidation'></a> /messaging/v1/tokenvalidation

#### POST

This call will start the SMS Token validation process by sending a validation token to an MSISDN. The validation token is a random string of characters that is sent to the user's mobile phone. After making this call, your application can then verify the user recieved the validation token by calling *Validate SMS Token*.

##### Request

###### Headers

* client_id (Id to authenticate client)
* Content-Type (application/json)
* Accept (application/json)

###### Body (application/json)

```JSON
{
  "to": "+41791544781",
  "text": "Verification code: %TOKEN% \r\n Expires in 60 seconds.",
  "tokenType": "SHORT_ALPHANUMERIC",
  "expireTime": 60,
  "tokenLength": 6
}
```

```JSON
{
  "$schema": "http://json-schema.org/draft-04/schema",
  "type": "object" ,
  "required": [
    "to"
  ],
  "properties": {
    "to": {
      "description": "Mobile number which should be verified. A valid number starts with 0, 00 or + and must contain 7 to 15 digits. Local numbers (prefix 0) are handled with international code +41 by default. ",
      "type": "string"
    },
    "text": {
      "description": "Appears as text in SMS. %TOKEN% is the placeholder for the generated token.",
      "type": "string"
    },
    "tokenType": {
      "description": "Describes what kind of token should be generated.",
      "enum": [
        "SHORT_NUMERIC",
        "SHORT_ALPHANUMERIC",
        "SHORT_SMALL_AND_CAPITAL",
        "LONG_CRYPTIC"
      ]
    },
    "expireTime": {
      "description": "Expire time of the token in seconds.",
      "type": "integer",
      "minimum": 0,
      "maximum": 86400
    },
    "tokenLength": {
      "description": "The size of the token. It is mandatory for all SHORT_* tokenTypes.",
      "type": "integer",
      "minimum": 1,
      "maximum": 12
    }
  }
}
```

##### Success Responses

###### 201 Response

```JSON
no content
```

##### Error Responses

[400](./error-response-codes#400), [401](./error-response-codes#401), [403](./error-response-codes#403), [404](./error-response-codes#404), [405](./error-response-codes#405), [406](./error-response-codes#406), [429](./error-response-codes#429), [500](./error-response-codes#500), [503](./error-response-codes#503)

### <a name='get_tokenvalidation' id='/messaging/v1/tokenvalidation/{msisdn}/{token}'></a> /messaging/v1/tokenvalidation/{msisdn}/{token}

#### GET

Validate the token sent to the MSISDN number by the *Send SMS Token* call. This call is made after the *Send SMS Token* call to validate the token sent to the end user via SMS.

##### Request

###### Headers

* client_id (Id to authenticate client)
* Accept (application/json)

###### URI Parameters

* msisdn (The token depending phone number. A valid number starts with 0, 00 or + and must contain 7 to 15 digits. Local numbers (prefix 0) are handled with international code +41 by default.)
* token (Token to verify.)

##### Success Responses

###### 200 Response

```JSON
{
  "validation": "SUCCESS"
}
```

```JSON
{
  "$schema": "http://json-schema.org/draft-04/schema",
  "type": "object" ,
  "required": [
    "validation"
  ],
  "properties": {
    "validation": {
      "description": "Whether token validation was successful",
      "enum": [
        "SUCCESS",
        "FAILED"
      ]
    }
  }
}
```

##### Error Responses

[400](./error-response-codes#400), [401](./error-response-codes#401), [403](./error-response-codes#403), [404](./error-response-codes#404), [405](./error-response-codes#405), [406](./error-response-codes#406),  [500](./error-response-codes#500), [503](./error-response-codes#503)


## <a id='examples'></a> Examples

### About cUrl
You can quickly make calls to the Swisscom APIs using [cURL](https://curl.haxx.se) in the command line. If you have not already installed cURL, use the [cURL Download Wizard](https://curl.haxx.se/dlwiz/?type=bin) to get the correct binary.

### About client id
The SmartSms API requires client Id authentication only. [See our tutorial for details](./clientid-overview.html) and in particular the description of [where to find the client id in Swisscom application cloud's developer console](./clientid-where-to-find.html) 

### Sending SMS

This first call shows how to send a SMS without optional parameter:

<pre class="terminal">
curl -ik -H "Content-Type: application/json" -H "client_id:%YOUR_CLIENT_ID%" -X POST "https://api.swisscom.com/messaging/v1/sms" -d "{\"to\": \"+417xxxxxxxx\", \"text\": \"hello world\"}"
</pre>

By default your registered mobile number is used as sender number. To display a different sender number you can set the "from" parameter. Notice: you need special permissions to use this parameter. Please contact our support team, to book this feature.

If you need updates about the SMS state (e.g. SMS was received). You can set the `callBackUrl` parameter.  You will receive a HTTP PUT request on this URL, on any SMS state change.

<pre class="terminal">
curl -ik -H "Content-Type: application/json" -H "client_id:%YOUR_CLIENT_ID%" -X POST "https://api.swisscom.com/messaging/v1/sms" -d "{\"to\": \"+417xxxxxxxx\", \"from\": \"Swisscom\", \"text\": \"hello world\", \"callbackUrl\": \"http://mydomain.net/notification\"}"
</pre>
 
### Token Validation

If you want to verify the mobile number of a customer, you can simple send a SMS token with this request:

<pre class="terminal">
curl -ik -H "Content-Type: application/json" -H "client_id:%YOUR_CLIENT_ID%" -X POST " https://api.swisscom.com/messaging/v1/sms/tokenvalidation" -d "{\"to\":\"+417xxxxxxxx\",\"text\":\"Take this token: %TOKEN%\", \"tokenType\":\"SHORT_NUMERIC\",\"expireTime\":120,\"tokenLength\":6}"
</pre>

The customer receives the token on his mobile. After he types the token into your web form, you can do a verification with the following request:

<pre class="terminal">
curl -ik -H "Accept: application/json" -H "client_id:%YOUR_CLIENT_ID%" -X GET " https://api.swisscom.com/messaging/v1/sms/tokenvalidation/00417xxxxxxxx/%RECEIVED_TOKEN_GOES_HERE%"
</pre>
