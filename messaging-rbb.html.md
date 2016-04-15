## Smart messaging
The SmartMessaging API provides easy access to messaging capabilities of Swisscom.

The following features are available right now:

- Send a textmessage **<br/>
  [POST /messaging/v1/sms](./smart-messaging.html#post_sms)<br/>
  [Contact us](./onboarding.html) if you want to customize the SMS sender and/or set the sender specifically for each API call.
- SMS Token validation approve a give mobile phone number **<br/>
  [POST /messaging/v1/tokenvalidation](./smart-messaging.html#post_tokenvalidation)<br/>
  [GET /messaging/v1/tokenvalidation/{msisdn}/{token}](./smart-messaging.html#get_tokenvalidation)
- Added value SMS (Short ID): Get access to the public database with SMS Short IDs, as required by Comcom.<br>
  [GET /messaging/v1/shortname/shortids/{shortId}](./messaging-v1-short-name.html#get_shortid)<br/>
  [GET /messaging/v1/shortname/providers/{providerName}](./messaging-v1-short-name.html#get_provider)

 
We are constantly working on new features. Stay tuned! 

### Specifications
The following tutorials provide a detailed description of these APIs.

- [Smart SMS Description](./smart-messaging.html)
- [Added value SMS](./messaging-v1-short-name.html)


---

** Please note: this service is only available for Swiss customers