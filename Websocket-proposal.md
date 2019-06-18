# FHIRCast Websockets Specification
## Summary
This document proposes an addition to the [current FHIRCast specification](http://fhircast.org/specification/May2019Ballot/) which will allow FHIRCast client applications (subscribers) to receive event notifications via a websocket connection, as opposed to a REST web service callback.

The proposed specification will adhere to the current FHIRCast specification in all cases, unless otherwise specified. All communication from client to server will conform to WebSub and FHIRCast REST API specifications. Only Hub notifications to the client will be over Websockets.

The client can be any application that will authenticate, subscribe to a topic, send context changes, and receive context changes via Websockets using the "FHIRCast Hub" as described in this proposal.

## WebSocket JSON Format
The hub will send notifications to websocket clients in raw json format, conforming to FHIR specifications. Because the communication is done over "WSS" as opposed to HTTPS, there is no HTTP headers built in to the messages. For this reason, the json object will provide sub-objects of "header" and "body"
as defined by:
1) Headers: will contain any valid HTTP headers
2) Body: will contain the standard FHIRcast json payload, including any FHIR resources
3) All websocket clients MUST respond with an acknowledgement response. The Header will contain a status and status code. A body section is provided here, but there is not response data currently needed.

_Example JSON message for notification event_
```
{
   "body":{
      "timestamp":"yyyy-mm-ddThh:mm:ss.sss",
      "id":"kj8h86kgdudewiaq3fds",
      "event":{
         "hub.topic":"7jaa86kgdudewiaq0wtu",
         "hub.event":"open-imaging-study",
         "context":<array of FHIR Resources>
      }
   }
}
```
_Websocket acknowledgement_
```
{
   "headers":{
      "status":"ACCEPTED",
      "statusCode":"202"
   }
}
```

## Subscribe as WebSocket
The FHIRCast WebSocket client will subscribe using the standard Subscribe REST method. It will:
1) Obtain a topic as part of the authentication process
2) Subscribe to the Hub using the standard REST method. It will specify `"hub.channel.type" : "websocket"`. NOTE: hub.channel.endpoint is not specified since there is no callback with Websockets.
3) The Hub will return the websocket endpoint to be used by the client.
4) The client will connect to the endpoint provided in the previous step.
5) The hub will send the verification intent (see FHIRCast specification for details) over the websocket
6) The client will reply with an acknowledgement (see previous section example) indicating success or failure of the intent verification.

## Unsubscribe as WebSocket

The FHIRCast WebSocket client will subscribe using the standard Subscribe REST method (See section above - Subscribe), but will specify `"hub.mode":"unsubscribe"`. The client must also pass the websocket endpoint URL in `hub.channel.endpoint`. This endpoint was returned to the client by the hub in the Subscribe method.

***

# Example Message Flows
## Authentication
Client authenticates and receives the following data from the authentication server. **Authentication details are to be documented in subsequent HL7 /FHIRCast documentation. //TODO **

* topic : 7jaa86kgdudewiaq0wtu
* access token : i8hweunweunweofiwweoijewiwe
* base Hub URL (also called cast-hub) : https://hub.example.com

## Subscription Sequence
1. Client subscribes via rest
```
POST https://hub.example.com Host: hub.example.com
Authorization: Bearer i8hweunweunweofiwweoijewiwe
Content-Type: application/x-www-form-urlencoded

hub.mode=subscribe&hub.topic=https://hub.example.com/7jaa86kgdudewiaq0wtu&hub.secret=shhh-this-is-a-secret
 &hub.events=patient-open-chart,patient-close-chart&hub.channel.type=websocket
```
2. Hub responds with websocket connection URL:
```
202 Accepted

wss://hub.example.com/ee30d3b9-1558-464f-a299-cbad6f8135de

```
3. Client attempts to connect using the URL received above

4. Hub sends the verification intent back over the socket
```
{
   "body":{
      "timestamp":"2018-01-08T01:40:05.14",
      "id":"wYXDScfKFQyHFEHa",
      "subscription":{
         "hub.mode":"subscribe",
         "hub.topic":"https://hub.example.com/7jaa86kgdudewiaq0wtu",
         "hub.events":"patient-open-chart,patient-close-chart&hub.channel.type=websocket",
         "hub.secret":"shhh-this-is-a-secret"
      }
   }
}
```

5. The Client sends the acknowledgement JSON (success)
```
{
   "headers":{
      "status":"Success",
      "statusCode":"200"
   }
  "body":{
      "hub.challenge":"meu3we944ix80ox"
   }
}
```

## Websocket Notification Event
1. Hub sends notification event to client over established websocket
```
{
   "body":{
      "timestamp":"2019-02-08T10:40:05.14",
      "id":"ZzdStHqxFQyHFKuY",
      "event":{
         "hub.topic":" hub.example.com/7jaa86kgdudewiaq0wtu",
         "hub.event":"open-imaging-study",
         "context":[
            {
               "key":"patient",
               "resource":{
                  "resourceType":"Patient",
                  "id":"ewUbXT9RWEbSj5wPEdgRaBw3",
                  "identifier":[
                     {
                        "system":"urn:MRN",
                        "value":"2667"
                     }
                  ]
               }
            },
            {
               "key":"study",
               "resource":{
                  "resourceType":"ImagingStudy",
                  "id":"8i7tbu6fby5ftfbku6fniuf",
                  "uid":"urn:oid:2.16.124.113543.6003.1154777499.30246.19789.3503430045",
                  "identifier":[
                     {
                        "system":"urn:accession",
                        "value":"185444"
                     }
                  ],
                  "patient":{
                     "reference":"Patient/ewUbXT9RWEbSj5wPEdgRaBw3"
                  }
               }
            }
         ]
      }
   }
}
```
2. The Client sends the acknowledgement JSON (success)
```
{
   "headers":{
      "status":"ACCEPTED",
      "statusCode":"202"
   }
}
```
## Client unsubscribes via rest
```
POST https://hub.example.com Host: hub.example.com
Authorization: Bearer i8hweunweunweofiwweoijewiwe
Content-Type: application/x-www-form-urlencoded

hub.mode=unsubscribe&hub.topic=https://hub.example.com/7jaa86kgdudewiaq0wtu&hub.secret=shhh-this-is-a-secret
 &hub.events=patient-open-chart,patient-close-chart&hub.channel.type=websocket
 &hub.channel.endpoint=wss%3A%2F%2Fhub.example.com%2F7jaa86kgdudewiaq0wtu_1A3DF21C14514DC58B593F824D3A7ED7
```