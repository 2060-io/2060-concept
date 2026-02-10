# Third-party app authentication

Due to the facilities of 2060 to verify user identities, one of the main features in the early stages to be highlighted is a way to allow a third-party to delegate user authentication to 2060 service.

#### TP App registration and set-up

As other actors in 2060 ecosystem, on their backends, TP Apps will be running their own Aries-compatible agents, which are the ones that will be used to set and update their settings, such as name, verification keys and redirection endpoints.

TP Apps and their settings are stored in the blockchain and checked every time they are used.

#### General third-party authentication flow

TP Authentication in 2060 is a flow that can be launched in different ways, but always involves the following steps:

1. Connection between Third-party and End-users agent is established (calling flow dependant)
2. 2060 App verifies TP App validity and asks user to grant permission to TP App. Such permission includes sharing custom personal information
3. User agrees and authentication is performed (if needed). 2060 App will generate a Verifiable Presentation with all requested claims.
4. 2060 App will call TP App’s Redirect URL by sending such presentation

```plantuml
@startuml
title Third-party authentication (general flow)
actor "End-user" as Enduser
participant "Third-Party" as TP
participant "Mobile Agent" as MobileClient

box 2060 Backend \n(Client Gateway ommited for simplicity)
participant "TPApp Contract" as TPC
end box

note over MobileClient, TP
Connection between
agents is established
end note


MobileClient -> TPC: Query TP App details
MobileClient <-- TPC: TPApp DIDDoc
MobileClient -> MobileClient: Verify TP App parameters (API Key \n redirect URL, scope)
Enduser <- MobileClient: Ask user for authorization \nto disclose personal info
Enduser --> MobileClient: Grant access
...
note over MobileClient
User Authentication flow
end note
...
TP <- MobileClient: Call redirect URL with Verifiable Presentation
note over MobileClient, TP
Connection is closed
end note

@enduml
```

#### Sign-in service for third-party apps

This feature allows any registered TP to use 2060 app for delegated sign-in. TP app could be any native or web app running on the device where 2060 app is installed.

TP app launches 2060 app, which ask user for approval and executes the authentication (if required). Once signed in with requested security level, TP app’s redirect URL is called by an 2060 app, providing the required user information.

```plantuml
@startuml
component "TP Service" as TPApp
component "Client Gateway" as ClientGateway
component "Core" as Core
component "2060 App" as 2060App

TPApp -> 2060App: TP App launch info
2060App -> ClientGateway
ClientGateway <-> Core: Tx /\n Event
ClientGateway -> 2060App
TPApp <- 2060App: Redirect URL
@enduml
```

Steps to perform a sign-in for a third party app running on user’s device:

1. **TP App** (web application or native app) launches 2060 App using Android/iOS custom URI scheme
2. **2060 App** asks user to grant permission to TP App
3. **User** agrees and authentication is performed (if needed). A Verifiable Presentation is generated and sent by 2060 App when calling TP App’s Redirect URL
4. **TP App** checks Verifiable Presentation by querying the blockchain for Identity details and (if needed) each claimed data attestation's Verification Service

```plantuml
@startuml
title Sign-in service for third-party apps (running in user's device)

box "End-user device"
participant "Third-Party App" as TPApp
participant "Mobile Agent" as MobileClient
end box
box "2060 back-end" #LightBlue
participant "Client Gateway" as ClientGateway
participant "TP App Gateway" as TPAppGateway
participant "Identity Contract" as IC
end box

TPApp -> MobileClient: Launch Request Authorization
...
note over MobileClient
Third-party authentication (general flow)
end note
...
TPApp -> TPAppGateway: Query Identity
TPAppGateway -> IC: Tx: Query Identity
TPAppGateway <-- IC: Identity's DID Document
TPApp <-- TPAppGateway: Identity's DID Document
TPApp -> TPApp: Check Verifiable Presentation
note left
Third-party app can be
entirely running at
user's device (e.g.
Mobile App) or have
a backend to receive
Identity and verify
it
end note
@enduml
```

> **NOTE: Anonymous registration on TP Apps**
>
> If the third-party app does not require a link to a real-world entity, it is perfectly possible to use this flow for anonymous log-in. In such case, a new identity can be created. That identity will be registered on an agency, where some verifiable claims will be required (e.g. an e-mail address or a phone number).
>
> 2060 Mobile Agent will store all identities and then allow to use one or another depending on user choice.
>

#### Authentication for third-party services

This feature allows any registered TP service to use 2060 to authenticate an user, provided it can launch 2060 app by calling an Android/iOS custom URI scheme. Such call can be done, for instance, by:

- A QR Code scanned by the user
- A smart banner (NFC tag)
- A push notification (through Agency's Cloud Agent)

It is similar to the sign-in previously described, and actually it can be part of another sign-in service (e.g. 2-Factor Authentication). However, this use case differs from the previous one by the fact that the third-party application will not be running at user's device. a resulting flow is as follows:

```plantuml
@startuml
title Third-Party App authentication (running in a device different from user's)

box "Third-party premises" #LightGreen
participant "Third-Party App" as TPApp
end box
box "End-user device"
participant "Mobile Agent" as MA
end box 
box "2060 back-end" #LightBlue
participant "TP App Gateway" as TG
participant "Identity Contract" as IC
end box

TPApp -> MA: Launch app Registered \nURI with parameters
...
note over MA
Third-party authentication (general flow)
end note
...
TPApp -> TG: Query Identity
TG -> IC: Query Identity
TG <-- IC: Identity's DID Document
TPApp <-- TG: Identity's DID Document
TPApp -> TPApp: Check Verifiable Presentation
@enduml
```