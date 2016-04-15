## SMS added value services

### Overview

Swisscom is required by law to inform subscribers of its mobile services about providers of SMS added services. This API complements the web resources that Swisscom publishes online.

### API Resources

#### <a name='get_shortid'>GET /messaging/v1/shortname/shortids/{shortId}</a>
Get provider details for a given short ID

##### Request

###### Headers

* client_id (Id to authenticate client)
* Accept (application/json)
* shortId (Short ID for which you want to obtain provider information; part of URI)

##### Response
Example:

`https://api.swisscom.com/messaging/v1/shortname/shortids/50051`

```JSON
{
   "id":1270,
   "shortID":"50051",
   "systemtype":"sms",
   "shortidstate":"blocked",
   "hotlinephone":"0800800800",
   "hotlineemail":"swisscom@support.mondiamedia.de",
   "hotlinetime":"Mo - Fr 08:00 - 17:00h\nSa\nSo",
   "providername":"Mondia Media Group GmbH",
   "provideraddress1":"Kehrwieder 8",
   "provideraddress2":null,
   "providerzip":"20457",
   "providercity":"Hamburg",
   "descriptionDE":"Für weitere Informationen bitte nur via email swisscom@support.mondiamedia.de",
   "descriptionFR":"Pour plus des info, veuillez envoyer une email Ã  swisscom@support.mondiamedia.de",
   "descriptionIT":"Per oltre informazioni vi preghiamo di mandare una email : swisscom@support.mondiamedia.de",
   "descriptionEN":"Please send your request only by using the emailadr. swisscom@support.mondiamedia.de"
}
```

##### Error Responses

[400](./error-response-codes#400), [401](./error-response-codes#401), [403](./error-response-codes#403), [404](./error-response-codes#404), [405](./error-response-codes#405), [406](./error-response-codes#406), [429](./error-response-codes#429), [500](./error-response-codes#500), [503](./error-response-codes#503)


#### <a name='get_provider'>GET /messaging/v1/shortname/providers/{providerName}</a>
Get all short numbers of a given provider.

##### Request

###### Headers

* client_id (Id to authenticate client)
* Accept (application/json)
* providerName (Name of the service provider to search on. Use '%' as wildcard character and be sure to url-encode it (%37); part of URI)

##### Response
Example:

`https://api.swisscom.com/messaging/v1/shortname/providers/Mondia%20Media%37`


```JSON
[
   {
      "name": "Mondia Media Group GmbH",
      "address1": "Kehrwieder 8",
      "address2": null,
      "zip": "20457",
      "city": "Hamburg",
      "shortids": 
      [
         "50051"
      ]
   },
   {
      "name": "Mondia Media Group GmbH",
      "address1": null,
      "address2": null,
      "zip": "",
      "city": null,
      "shortids": 
      [
         "SG",
         "SGR01"
      ]
   }
]
```

##### Error Responses

[400](./error-response-codes#400), [401](./error-response-codes#401), [403](./error-response-codes#403), [404](./error-response-codes#404), [405](./error-response-codes#405), [406](./error-response-codes#406), [429](./error-response-codes#429), [500](./error-response-codes#500), [503](./error-response-codes#503)

 