# 2060.io - Architecture

- [2060.io - Architecture](#2060io---architecture)
  - [High-level system overview](#high-level-system-overview)
  - [Actors](#actors)
  - [System modules](#system-modules)
    - [Mobile Agent](#mobile-agent)
    - [Agency](#agency)
      - [Mobile Agent registration and authentication](#mobile-agent-registration-and-authentication)
      - [Cloud agent](#cloud-agent)
      - [Encrypted Wallet](#encrypted-wallet)
    - [Web3 app](#web3-app)
    - [Verification Service](#verification-service)
    - [Data Store](#data-store)
    - [System backend](#system-backend)


## High-level system overview

A simplified block diagram for the system is shown below:

```plantuml
@startuml
[Mobile Agent] as MobileClient
[Audit Web Client] as AuditWebClient
[Admin Web Client] as AdminWebClient
rectangle "Agency" {
    [Cloud Agent] as CloudAgent
    [Wallet Backup] as EncryptedWallet
    [Wallet Recovery] as RecoveryEndpoint
    [Video/Audio call signaling] as Signaling
}

rectangle "System Backend" {
    [Core Gateway] as CoreGateway
    [Verifiable Data Registry] as Core
}

actor "Notary" as VerificationAgent
actor "End-user" as Enduser
actor "Moderator" as Moderator
actor "Auditor" as Auditor
actor "System Administrator" as Sysadmin

rectangle "Verification \nService" as VerificationService {
[Verification Service SDK] as VerificationServiceSDK
[Verification Service Backend] as VerificationServiceBackend
}

rectangle "Data Store" as DataStore {
    [Data Store SDK] as DataProviderSDK
    [Data Store Backend] as DataProvider
}

rectangle "Web3 App" as TPApp {
    [TPAppBackend] as "Web3 App Backend"
    [TPAppSDK] as "Web3 App SDK"
}



TPAppBackend --> TPAppSDK
TPAppSDK --> CoreGateway
CoreGateway --> Core
MobileClient --> CloudAgent
MobileClient --> EncryptedWallet
MobileClient --> RecoveryEndpoint
MobileClient --> Signaling
MobileClient --> CoreGateway
CloudAgent --> CoreGateway
Enduser -down-> MobileClient

VerificationAgent -> MobileClient
Moderator -left-> MobileClient
AuditWebClient -> Auditor
AuditWebClient -up-> CoreGateway
Sysadmin -down-> AdminWebClient
AdminWebClient -down-> CoreGateway
CoreGateway -right-> DataProviderSDK
DataProviderSDK -> DataProvider
CoreGateway -down-> VerificationServiceSDK
VerificationServiceSDK -> VerificationServiceBackend
@enduml
```

2060 system is built as a highly decentralized network composed of independent actors, which have in common the Verifiable Data Registry to let them discover each other and be hable to start peer-to-peer flows (e.g. video call, credential exchange, file transfer).

## Actors

**End-users** are individuals that access the service for either performing transactions with other users or merchants, or authenticating/giving their personal details to a third-party app. They do that by using their mobile devices, through the **Mobile Agent**.

**Notaries** are registered users that may attest facts, manually verifying the identity of users by meeting them personally or performing a video call (among other possible methods). They are intended to help Verification Services and TP Apps when there is a particular need of identity verification.

**Moderators** are also special users that appear in the scene when there are reports of users misbehaviour: they have the ability of blocking user accounts on supported TP Apps until conflicts are solved.  Both notaries and moderators are end-users as well, so they do also connect by using the Mobile Agent.

**System administrators** are the ones that can manage VDR nodes, modify network rules by upgrading Smart Contracts and other system parameters.

**Auditors** are users that can access different aspects of the whole system in order to ensure transparency, as not every aspect will be widely open to the public. Their scope will depend on the implementation (e.g. national government laws).
s
## System modules

This section describes some details about different modules involved in 2060 ecosystem and the interaction between them.

### Mobile Agent

The Mobile Agent is an app running on end-users' mobile devices that acts as their main interface with the entire 2060 ecosystem, including the system back-end (to create and sign transactions) and other users and third-party entities.

This app acts as an Hyperledger Aries _Edge Agent_, storing locally credentials and key material used in peer-to-peer DIDComm communications with other agents.

```plantuml
@startuml

actor User
component "2060 backend" as Backend
component "Third-parties" as TP
component "Agency" as Agency
interface "Notification interface \n (OS dependant)" as NI
interface "DIDComm" as DIDComm
interface "Client API" as CAPI

package "Mobile Agent" {
    component "Permanent \nStorage" as PS
    component "Notification handling" as NH
    component "User interface" as GUI

    frame "Mobile Agent SDK" as SDK {
        component "Wallet Management" as WM
        component "Key Management" as KM
        component "Agent SDK Core" as AF
        component "Wallet Synchronization" as Sync
    }
}
User --> GUI
Agency -> NI
NI -> NH
PS --> SDK
GUI --> SDK
NH --> SDK
AF --> KM
AF --> WM
AF --> CAPI
AF -> DIDComm
DIDComm -> TP
DIDComm -> Agency
AF -> Sync
Sync --> Agency
CAPI --> Backend

@enduml
```

Through the user interface, end-users can launch different operations, which are handled by app's embedded Mobile Agent SDK.

The Mobile Agent SDK makes use of Hyperledger Aries Framework to bring all Identity wallet management and DIDComm communication, customized according to 2060 backend features (e.g. ledger implemented in Hyperledger Fabric). It also implements Client API and establishes sessions with the.

The app can be launched different ways:

1. Directly by the user (typical way)
2. By an external app or web browser
3. By the system backend through a notification (routed by user's cloud agent)

In the latter cases, app front-end must pass the messages to Mobile Agent SDK, who will take care of them.

### Agency

Users rely on **Agency nodes** in order to delegate them some actions by the creation of a **Cloud Agent**, which can receive messages while offline (that will be informed through push notifications) and manage access to user's personal data.

There are several services provided by agencies and their Cloud Agent implementations:

- User registration and authentication. Mobile Agent sign-in
- Inbound and outbound message routing, establishing and maintaining a web-socket based connection with user's Mobile Agent
- Stable endpoints for inbound connections, and route messages to the corresponding user connection (or send a notification to wake it up)
- Trigger instant push notification to users devices through Core Gateway notification interface
- WebRTC signaling of audio and video calls
- Management of Data Wallet (for third-party authorizations)
- Encrypted wallet synchronization and back-up
- Wallet recovery (custody of recovery keys)

Agency nodes do not need to support all of these capabilities, so they can just provide some of them and/or combine them with other services. It would be technically possible for users to choose particular agencies for some purposes (e.g. one for encrypted wallet back-up, another for wallet recovery and a different one for routing and data wallet management).

#### Mobile Agent registration and authentication

In order to provide their services, agencies need to authenticate and register the agents that are willing to interact with them.

For that purpose, agencies offer administrative endpoints that allow to establish DIDComm connections the registration protocol will be mounted on.

This registration protocol involves the presentation of credentials issued by agency's trusted Verification Services, in order to identify the owner and provide access to new or existing services. It's up to each agency to choose the verification methods it will accept and also to store user accounts to keep track of DIDComm connections related to them.

#### Cloud agent

Cloud agents are a group of services intended to manage several aspects of users wallets, running processes that otherwise would overcharge mobile agents. 2060 ecosystem is built in such a way that it is possible for a third-party to create their own Cloud Agent service, as long as they implement 2060 specific protocols (mostly running over DIDComm) and DID resolution. However, an open-sourced reference 2060 Cloud Agent is going to be published.

```plantuml
@startuml
title Cloud Agent components and interfaces overview

interface "Notification Interface" as NI
interface "Notification API" as NAPI
interface "Messaging protocol (over DIDComm)" as DIDComm
interface "Data Access API" as DAPI
interface "Data Wallet protocol (over DIDComm)" as DWAPI
interface "Backup interface" as BI
interface "Sync protocol (over DIDComm)" as SAPI
package "Cloud Agent" as CA {
    component "Device Management" as DM
    component "Mediator Interface" as MI
    component "Wallet Synchronization" as Sync
    component "Data Wallet" as DW
}
BI -- Sync
MI -- DIDComm
DM -- NI
MI -> DM
Sync <--> SAPI
NAPI -- MI
DW -- DWAPI
DAPI -- DW

@enduml
```

Main service offered by cloud agents is message routing, through its **Mediator Interface**. This component publishes routing endpoints for the user and handles inbound messages received from third-parties (either through DIDComm connections or fired via backend's Notification API). If user is online (i.e. mobile agent is connected through a web-socket-based DIDComm connection), messages are delivered instantly; otherwise, it is queued and the mobile agent is notified by a Push notification through OS-dependant notification interface (e.g. Google's FCN and Apple's APN) in order to retrieve incoming messages.

Another module handled by Cloud Agent is the **Data Wallet**, which keeps track of data vaults and documents created by users. This is important for data sharing, in order to create authorization tokens in an unattended manner. Data Wallet module will handle requests from Data Stores to check the validity of the tokens (in a Certificate Authority fashion) and from data consumers to generate re-encryption tokens to let them decrypt the requested data.

Finally, Cloud Agent is also responsible for handling **wallet synchronization** and interfacing with the wallet backup service. Synchronization is currently limited to make mobile and cloud agent be up-to-date, but in a future can synchronize different devices or agents the users register for either general or specific purposes.

#### Encrypted Wallet

In order to let the users recover their wallets if their devices are lost or stolen, agencies can implement a backup mechanism in order to securely store all (or selected) wallet data.

Backuped data will be encrypted by a user-generated recovery key-pair whose private key will only be retrievable upon user identity verification (on an agency's **Wallet Recovery** service). On the other hand, public key will be available to any authorized entity to add data to the backup. A typical use-case of this is Cloud Agent's synchronization module.

For maximum security, the agency in charge of storing encrypted wallet must be different from the one providing the key recovery service (and therefore having access to the backup key).

### Web3 app

**Web3 Apps** are B2C or B2B services provided by third parties that will be developed around the 2060 ecosystem. They are registered on the system through an API provided by the **Core Gateway**. Their details and settings are saved on the Verifiable Data Registry, in order to make them publicly available and verifiable.

TP Apps interact with other modules, such as users' Cloud and Mobile Agents, Verification Services and Data Stores by using an Aries-based agent that will handle DIDComm connections and issue or verify Verifiable Presentations and their credentials and claims.

A **TP App SDK** will allow them to easily integrate with 2060 ecosystem. Such SDK is expected to have bindings for several languages and protocols in order to adapt to a maximum number of existing apps' backends.

```plantuml
@startuml

interface DIDComm
interface "Client API" as CAPI

component "2060 Backend" as BC
component "Verification Service" as VS
component "Data Store" as DS
component "User Cloud Agent" as CA

rectangle "Web3 App" as TPApp {
    component "Web3 App Backend" as Backend
    package "Web3 App SDK" as SDK {
        component "Language Binding" as LB
        component "SDK Core" as Core
    }
}

Backend -> LB
LB -> Core
Core -> CAPI
Core <--> DIDComm
DIDComm --> DS
DIDComm --> VS
DIDComm --> CA

CAPI -> BC

@enduml
```

### Verification Service

**Verification Services** are entities who give attestations about identities. They could be a government automatic face/fingerprint matching system or any third-party identity verification service who wants to integrate within the 2060 ecosystem.

As in the case of Web3 Apps, Verification Services need to conform with an API defined by the **Core Gateway** to be able to register on the platform and be publicly accessed.

Verification Services will need to provide an endpoint reachable by different agents that are willing to issue or verify credentials generated by them, generating a DIDComm connection between both parties. For that purpose, an Aries-based agent capable of creating and handling Verifiable Credentials is needed. Such agent must also support all Aries protocols related to credential issuance and exchange.

In order to make it easier for any existing verification service to integrate with this ecosystem, a **Verification Services SDK** will be provided. This SDK will allow to handle all incoming connections and issue credentials.

### Data Store

**Data Stores** act as independent storage services for any relevant mass data used in the ecosystem. For instance, photo albums or documents shared with other users, or application data generated by Web3 apps on user's behalf.

As other modules, they make use of **Core Gateway** to register on the system. Users can automatically use a pool of Data Store nodes to save their data, but it might be also possible to choose any Data Store they trust for either their reliability or security or geographic location, despite the fact that all data is encrypted with a key not known by the Data Store.

Data Store API is designed to be compliant with [Encrypted Data Vault HTTP API](https://identity.foundation/confidential-storage), adding some extension points regarding authorization mechanism based on [ZCAP-LD](https://w3c-ccg.github.io/zcap-ld/).

In order to bring support for both EDV API and APIs used by 2060 backend, a Data Store SDK will be developed and embedded in a reference Data Store implementation, for letting third-parties to easily understand the workflow so they can adapt it to their storage backends.

### System backend

All actors do interact in a peer-to-peer fashion, without intermediaries. However, there is the need of a common registry where entities can be found and connections can be bootstrapped. Such registry is a *Verifiable Data Registry*

All external modules communicate with **Core Gateway** through an API to perform requests and get notifications.

**Verifiable Data Registry** (VDR) holds a trusted ledger with common rules and public entity information such as their identifiers and keys, credential and schema definition. It also includes general flows defined by Smart Contracts. Such Smart Contracts also control entity registration within the system, allowing both querying and updating them. It runs on multiple nodes distributed in different physical sites. VDR is reachable by third party entities through gateways that provide the system backend API.

As shown on the overview, VDR uses **Core Gateway** as its unique interface to the external world. This module provides common APIs to submit transactions and subscribe to events generated by VDR nodes, without the need of knowing internal details about it (e.g. nodes location or protocol). More information about it in [Core Gateway](2060-core-gateway:/README.md).

Core Gateway also provides the **Notification API** in order to let agencies send notifications to users Mobile Agents, using the underlying messaging mechanism provided by their OS (e.g. Apple Push Notification and Firebase Cloud Messaging).