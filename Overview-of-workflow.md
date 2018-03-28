# FHIRcast workflow overview

An app synchronizes with a user's session by finding it, subscribing to it, receiving notification of changes and then finally unsubscribing from it. For simplicity, the below describes an app synchronizing with an EHR, but any user-facing application can synchronize with FHIRcast.

## Session Discovery: App finds session
Before subscribing to a user's session, an app must know the session's unique session identifier. An app discovers this session identifier in one of two ways:
1. Apps that launch from the EHR
   * If the app is launched from the EHR, the session identifier is simply presented to it as one of the [SMART launch context parameters](http://www.hl7.org/fhir/smart-app-launch/scopes-and-launch-context/#launch-context-arrives-with-your-access_token) as a uri. 

<!---
1. Standalone SMART apps authorized by the user
   * Standalone apps that launch outside the EHR do not have any user session context at the outset. These apps may explicitly request session context by using a scope of _launch/usersession_. 
   * If no session for the authorizing user exists, a session uri is still returned. The app can initiate an EHR session by PUT'ing session information to the session uri.
--->

1. Backend services 
   * To enable local or pre-existing authentication mechanisms in use by apps that are authorized out-of-band or more creative scenarios of a user subscribing to another user's session, FHIRcast specifies a simple json discovery mechanism for finding a session uri.

<!---
   * todo - We could make the scope concept work, if there was a mechanism for the app to specify the user when requesting the scope. (App must define the user whose session it wants to subscribe to.)
--->

## Subscribe: App subscribes to session
Once the app has a session uri for the desired user, it subscribes to that session by POST'ing to the session uri with the following parameters


## Notify: Server notifies subscribed app of change to session

## Unsubscribe: App unsubscribes from session