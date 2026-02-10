# 2060.io - Project and interfaces map

- [2060.io - Project and interfaces map](#2060io---project-and-interfaces-map)
  - [Project relationship](#project-relationship)
    - [By interactions](#by-interactions)
    - [By dependencies](#by-dependencies)
  - [APIs overview](#apis-overview)
    - [Backend APIs](#backend-apis)
      - [Identity API](#identity-api)
      - [Transaction API](#transaction-api)
      - [Core API](#core-api)
    - [Agent SDK Core API](#agent-sdk-core-api)
    - [Mobile SDK API](#mobile-sdk-api)
    - [Cloud Agent SDK API](#cloud-agent-sdk-api)
    - [Verification Service SDK API](#verification-service-sdk-api)
    - [TP App SDK API](#tp-app-sdk-api)
    - [Data Store SDK API](#data-store-sdk-api)
    - [Data Access API](#data-access-api)

 
This document attempts to create a map showing the relationship between different software projects that compose 2060 ecosystem.

The following table summarizes the projects involved in 2060, sorted by main module according to [Architecture](Architecture.md) document:

| High Level Module | Project Name | Description | Interfaces |
| ----------------- | ---- | ----------- | ---------- |
| System Backend | 2060-core-bc | Blockchain Core. Smart Contracts, scripts and configuration documentation. API definition as well | Blockchain Core API |
| | 2060-core-gateway | Core Gateway. Code and documentation (API definition, submodules, internal architecture) | Blockchain Core API, Identity API, Transaction API, Event API |
Transversal | 2060-agent-sdk | Abstraction of Identity API for different modules requiring DIDComm/Identity agents | SDK Core API, Identity API |
Agency | 2060-cloud-agent | Cloud Agent reference implementation. Uses 2060-agent-sdk/cloud | Cloud Agent SDK API |
Mobile Agent | 2060-mobile-agent | Main 2060 Mobile App (UI and business logic). Uses 2060-agent-sdk/mobile | Mobile SDK API
Third-party App | 2060-tp-app | TP App Example. Uses 2060-agent-sdk/tp-app | TP App SDK API
Verification Service | 2060-vs | Verification Service reference implementation. Uses 2060-agent-sdk/vs | VS SDK API
Data Store | 2060-ds | Data Store reference implementation. Uses 2060-agent-sdk/ds | DS SDK API

## Project relationship

### By interactions

The following diagram shows which of these projects are high-level modules  which need to interact each other. It aims to be useful to create a Continuous Integration pipeline.

Note: exposed port numbers are only shown as a reference for a single default instance

```plantuml
@startuml


object "2060-tp-app" as TP {
  instances = multiple
  ports = 3000
}

object "2060-mobile-agent" as MA {
  ports = none
  instances = multiple
}

object "2060-cloud-agent" as CA {
  ports = 6000
  instances = multiple
}

object "2060-ds" as DS {
    ports = 7000
    instances = multiple
}

object "2060-vs" as VS {
    ports = 5000
    instances = multiple
}

object "2060-core-gateway" as CG {
    instances = single
    ports = 4000, 9001-9007
}
   
MA <--> TP
MA <--> CA
MA <--> VS
MA <--> CG
MA <--> DS
TP <--> CA
TP <--> CG
TP <--> VS
TP <--> DS
DS <--> CG
DS <--> VS
VS --> CG 
CA -> CG
@enduml
```


### By dependencies

Projects conforming the different high-level modules and make use of other base projects, whose relationship is shown below:

```plantuml
@startuml
component [2060-core-bc] as Blockchain
component [2060-core-gateway] as Gateway
component [2060-agent-sdk] as SDKCore
component [2060-cloud-agent] as CloudAgent
component [2060-mobile-agent] as MobileAgent
component [2060-tp-app] as TPApp
component [2060-vs] as VerificationService
component [2060-ds] as DataStore

MobileAgent ..> SDKCore: 2060-agent-sdk/mobile
CloudAgent ..> SDKCore: 2060-agent-sdk/cloud
VerificationService ..> SDKCore: 2060-agent-sdk/vs
DataStore ..> SDKCore: 2060-agent-sdk/ds
TPApp ..> SDKCore: 2060-agent-sdk/tp-app
@enduml
```

## APIs overview

As shown above, several APIs are defined to interface each system module. Here is a brief summary of them (links to more detailed specifications are provided), ordered by the module that exposes them.

### Backend APIs

#### Identity API

Most actors will connect with the Core Gateway through **Identity API**, which is used to query and update any public entity representation within the system. This API is used in many flows, especially for verification of any Verifiable Presentation or document signature. As it is meant to be interoperable within the decentralized world, it will be based on DIF's [Sidetree protocol](https://identity.foundation/sidetree/spec/), exposing mainly the [Sidetree REST API](https://identity.foundation/sidetree/api/).

For 2060 Proof of Concept, this API will be handled directly by Hyperledger Indy blockchain using its particular SDK and the help of Hyperledger Aries framework.

#### Transaction API

Some actors need to perform more advanced transactions on the blockchain core, by calling smart contracts. For this purpose, Core Gateway exposes **Transaction API**, a protocol based on web sockets to execute _chaincode_.

Blockchain Core can emit events. Such events are usually related to a particular 2060 identity, so the entity associated to them must somehow receive a notification about their occurrence. For that purpose, a **Event API** is defined. This API is also used to deliver offline messages for recently-closed connections handled by Core Transaction API.

Note that this API will be defined and implemented after the Proof of Concept stage.

#### Core API

Core API is a set of callable methods and events emitted by Smart Contracts defined in the Blockchain Core. Exposed methods allow to manage identities, schema and fungible assets, among other things that are stored in the distributed ledger, which acts as a VDR: Verifiable Data Registry.

It is built over a blockchain-dependant protocol supported by a SDK. 

In a future version of 2060 it is expected to use HyperLedger Fabric as distributed ledger, so Fabric SDK will be used to allow Core Gateway  to send transactions and subscribe to events.

### Agent SDK Core API

Agent SDK Core is a piece used by many components that hides all complexities related to Aries framework and APIs related to backend and third-parties (Verification Services, Data Stores, etc.).

Features provided by this API:

- Agent creation
- Identities
  - Creation
  - Query
  - Update
- Create connection
- Send chat messages
- Create and join audio/video call
- Credentials
  - Send presentation
  - Request credential
  - Submit and verify proofs
- Events
  - Incoming messages
  - Incoming calls

It actually consists of [Aries Framework JavaScript](https://github.com/hyperledger/aries-framework-javascript) with some extensions and customizations to fit 2060 needs.

Agent SDK Core must be suitable for both mobile and server environments, so its API is available for both. There are bindings for both major mobile platforms (Android and iOS) through React Native and Node.js (for server environment).

### Mobile SDK API

Mobile SDK exposes an API that allows mobile app's UI to send and receive messages to other parties, and to execute transactions and receive events from backend, among other things. In addition, it also manages different objects such as wallets, policies and credentials.

API is written as an object compatible with React Native environment, in order to make it accesible by an app developed in such framework.

Some features provided by this API, which abstract lower-level details:

- Agencies
  - List
  - Sign-in
  - Register
- Verification services
  - List
  - Select and connect to
  - Ask for credential (providing proof documents)
- Data stores
  - List
  - Create data store
  - List documents in data store
  - Submit document
  - Download document
  - Share document or data store
- New agent creation
- Connections
  - List
  - Add (providing invitation string and policy)
  - Share
  - Remove
  - Create invitation (providing policy)
- Policy
  - List (gives label, details and code to render )
  - Edit
  - Create and Disable
- Credentials
  - List own credentials (issued to user)
  - List credentials received from connection
  - Read details of identities associated to credentials
  - Request credential (to connection)
  - Present existing credential
- Access tokens
  - List tokens
  - Get token details
  - Revoke token
- Messaging
  - Send chat message
  - Receive queued messages
  - Message history
- Event notification
  - Incoming messages
  - Incoming video/audio calls
  - Incoming credentials (requests or issuing)
  - Incoming connections (invitation)
  - Access Token generated
  - Data sharing request
  - Data shared
- Calls
  - Accept/Refuse call
  - Create call

### Cloud Agent SDK API

Agencies would normally manage several services that involve use of agents to communicate with their users and third-parties contacting them. Those services need to use some SSI/Aries specific features such as DIDComm messaging and Aries protocols support (e.g. for credential verification).

Agency SDK helps them to build their services by letting them integrate different use cases

- User registration and authentication (for sign-in and recovery process), verifying credentials according to their supported verification methods
- Manage DIDComm sessions with their users' Mobile Agents
- Store Data Wallets
- Support wallet synchronization and backing up
- Handle inbound/outbound DIDComm messages for routing
- Register Agency on platform and update their details
- Arbitrate and perform signalling video/audio calls using WebRTC

This SDK will be available in JavaScript to work in Node.js environments, but a 'containerizable' web application wih a REST+WebHooks or WebSockets API will be developed around it so it can be easily integrated with any backend.

### Verification Service SDK API

The goal is to be able to integrate any existing verification service backend to 2060 ecosystem. In order to do that, VS SDK exposes an API that allows the following features:

- Register Verification Service on platform
- Update VS identity details
- Identity Verification flow
  - Handle request credential command
  - Request proof data
  - Issue credential
  - Allow defining custom protocol (e.g. launch URI)
- Event notification
  - Incoming connection (invitation from other party to initiate an identity verification flow)

This SDK will be available in JavaScript to work in Node.js environments, but a 'containerizable' web application wih a REST+WebHooks or WebSockets API will be developed around it so it can be easily integrated with any backend.

### TP App SDK API

TP App SDK is designed to work with TP App's backend, making it a fully working Aries agent that can both issue and verify credentials, query identities and exchange messages.

Its API, also expected to be REST-based based at a first step, hides out all implementation details and brings the following features:

- Register TP App on platform
- Update TP App identity details
- Create authentication flows
  - Generate invitation codes (to be scanned by user)
  - Receive and verify credentials from user
  - Generate access token
- Manage issued access tokens
  - Verify
  - Revoke
- User Data
  - Request read/write access to encrypted data vault or particular document
- Event notification
  - User login attempt (accept invitation code)
  - Token revoked
  - Data access granted/rejected

This SDK will be available in JavaScript to work in Node.js environments, but a 'containerizable' web application wih a REST+WebHooks or WebSockets API will be developed around it so it can be easily integrated with any backend.

### Data Store SDK API

Data Store SDK aim is to easily manage everything related to registration on 2060 platform and requests authorization. This way, every Data Store will expose the same API to other parties (**Data Access API**).

Any backend using it will provide the actual storage method and do all stuff related to backup, redundancy, etc.

Features covered:

- Register Data Store on platform
- Update Data Store identity details
- Event handling
  - Data Store creation/delete
  - Document creation/update/delete
  - Document requested
  - Query documents by filter

### Data Access API

This API is the one used by data consumers and producers to generate/retrieve any data present in a Data Store. It is based on [Encrypted Data Vault HTTP API](https://identity.foundation/confidential-storage/#http-api) defined in W3C Confidential Storage specification, adding methods related to authorization capabilities (ZCAP-LD), which are used to effectively authorize data download/upload.