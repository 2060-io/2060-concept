# User registration

In 2060, users are registered in Agencies, which provide a number of services to help them communicate with other peers and services, and perform some actions such as sharing data and recovering their account.

Such registration will be usually subject to the verification of their identity, which will launch an Identity Verification process.

The citizen should be able to query the authorized accounts and revoke access to any of them. There could be also the case where an account could regain authorization: such case would invoke a new Identity Verification process.

The following use cases related to registration are covered:

- New user enrollment
- New access for existing user: user has an active devices (e.g. identity migration)
- New access for existing user: user does not have any active device (e.g. device lost or stolen)

## New user enrollment

When an user wants to use the service for the first time, the following high-level steps are required:

1) Create identity's unique Link Secret (main key), used in a blinded way for credentials issued to it
2) Create a new account on an user-chosen Agency

Each of these steps have some things to accomplish. For instance, in order to register on an Agency, users will need to prove their identity. In order to do so, they will need to get a Verifiable Credential from a Verification Service trusted by the Agency.

```plantuml
@startuml
title New user enrollment
actor "End-user" as Enduser
participant "Mobile Agent" as MA
participant "Agency" as Agency
participant "Verification Service" as VS
box 2060 Backend
participant "Core Gateway" as CG
participant "Blockchain Core" as BC
end box

Enduser -> MA: New
MA -> MA: Create Link Secret
MA -> CG: Query available Verification Services
MA <-- CG: VS list
Enduser <- MA: Show verification \nservices
Enduser -> MA: Select a VS
MA -> CG: Query selected \nVS DIDDoc
CG -> BC: Query selected \nVS DIDDoc
CG <-- BC: VS DIDDoc
MA <-- CG: VS DIDDoc
note over MA, VS
Identity Verification Flow
(VS issues a Verifiable Credential)
end note
MA -> CG: Query agencies
MA <-- CG: Agency list
Enduser <- MA: Show agencies
Enduser -> MA: Select agency    
MA -> CG: Query selected \n agency DIDDoc
CG -> BC: Query
CG <-- BC: Agency DIDDoc
MA <-- CG: Agency DIDDoc
note over MA, Agency
Register Flow: new user account
end note
Enduser <- MA: Success notification
@enduml
```

As it can be seen in the diagram, this use case makes use of [Identity Verification](../flows/identity-verification.md) and [Register new user](../flows/register-new-user.md) flows.

## New access for existing user (using active device)

This case occurs when an existing user wants to use a new device to control their identity, provided that there is at least another one active on the platform and physically accesible.

This flow only involves both devices. The active device will generate an invitation to connect (through a QR code or NFC), and the new one will accept it. Once the DIDComm channel is established, Verifiable Credentials and keys (such as the Link Secret) are exchanged, the active agent adds the new one to authorized devices in agency's user account, and the new agent is ready to go.

```plantuml
@startuml
title New access for existing user (using an active device)
actor "End-user" as Enduser
participant "Active Device \nMobile Agent" as ActiveDevice
participant "New Device \nMobile Agent" as NewDevice

Enduser -> ActiveDevice: Authorize new device
Enduser <- ActiveDevice: Show QR code
Enduser -> NewDevice: Add
NewDevice -> NewDevice: Create agent keys
Enduser -> NewDevice: Scan QR code
note over ActiveDevice, NewDevice
Device Migration Flow
end note
ActiveDevice -> Agency: Authorize new device
ActiveDevice <-- Agency: Result
ActiveDevice -> NewDevice: Result
Enduser <- NewDevice: Confirmation message
@enduml
```

## New access for existing user (device lost or stolen)

In case that users lost all the devices containing the access accounts for their identities, they must rely on the Agency of their choice to recover access.

> **NOTE**:
>This means that they should know at least which Agency they used and which identity verification method they used to sign-up their identity there.
>
> A mechanism could be provided to help any user find the agency where they have registered to. However, in order to limit access to that information, there should be an intermediary (e.g. a particular notary or Verification Service) todo such queries. Otherwise, anyone could know wheter a person is registered on the platform and know which agency has chosen

```plantuml
@startuml
title New access for existing user (device lost or stolen)
actor "End-user" as Enduser
participant "Mobile Agent" as MA
participant "Agency" as Agency
participant "Verification Service" as VS
box 2060 Backend
participant "Core Gateway" as CG
participant "Blockchain Core" as BC
end box

Enduser -> MA: Use existing (device lost)
MA -> CG: Query agencies
MA <-- CG: Agency list
Enduser <- MA: Show agencies
Enduser -> MA: Select agency
MA -> CG: Query selected \n agency DIDDoc
CG -> BC: Query
CG <-- BC: Agency DIDDoc
MA <-- CG: Agency DIDDoc
note over MA, Agency
Recover Flow
end note
Enduser <- MA: Success Message
@enduml
```

## Key revocation

Device revocation is a process that can be launched from any active device.

Mobile Agent will show a list of all registerd devices and it will be possible to revoke one or more of them in a single transaction.

Revoked devices keys will be marked as such, but not actually deleted from Identity registry, because it could be needed in some cases  (e.g. to verify an old document signed by the user on a previous device).

```plantuml
@startuml
title Device revocation
actor "End-user" as Enduser
participant "Active device" as ActiveDevice
participant "Revoked device" as RevokedDevice
participant "Agency" as Agency

Enduser -> ActiveDevice: Revoke device
note over ActiveDevice, Agency
Revoke Device Flow
end note
ActiveDevice <- Agency: Event: Device revoked
RevokedDevice <- Agency: Event: Device revoked
Enduser <- ActiveDevice: Confirmation message

@enduml
```

Revoked device will be notified in order to let the Mobile Agent update its status. It will no longer be able to interact with other users using the previous identity, as active connections' keys will be rotated.

> **NOTE**:
>It is yet to be known how to efficiently do this procedure, because a single user can have thousands of connections and that would require to be updated. Probably, a sort of connection timeout could be defined that would require users to present a recently issued credential to keep the connection alive. However, special care must be taken in order to not reveal more personal information than the one required (as some peer-to-peer connections will not require any identity verification at all).