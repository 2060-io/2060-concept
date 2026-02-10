# 2060 - Proof of Concept Architecture

- [2060 - Proof of Concept Architecture](#2060---proof-of-concept-architecture)
  - [High-level system overview](#high-level-system-overview)
  - [System modules](#system-modules)
    - [Mobile Agent](#mobile-agent)
    - [Cloud Agent](#cloud-agent)
    - [Third-party app](#third-party-app)
    - [Verification Service](#verification-service)
    - [Data Store](#data-store)
    - [System backend](#system-backend)


## High-level system overview

Basically, all modules in the PoC will respect the high-level [architecture](Architecture.md) intended for production. The difference with our goal for a production-ready system will be mainly the available features and underlying technologies/frameworks used in each of them.

Initially, considering the maturity of Indy-based solutions, we will use it for ledger.


## System modules

This section describes some details about different modules involved in 2060 ecosystem and the interaction between them.

```plantuml
@startuml

component "TP App" as TP 
component "Mobile Agent" as MA 
component "Cloud Agent" as CA
component "Verification Service" as VS
component "Data Store" as DS
component "Core Gateway" as CG
   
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

### Mobile Agent

Mobile Agent is an app built in React Native that is mainly in charge of the user interface. It embeds Mobile Agent SDK.

Mobile Agent SDK exposes a JavaScript API that allows the app to perform all actions related to managing 2060 system features. To speed-up development process, it is based on [Aries Framework JavaScript (AFJ)](https://github.com/hyperledger/aries-framework-javascript) and inspired in some existing SDKs (in active development) such as:

* [ARNIMA SDK](https://github.com/ayanworks/ARNIMA), based on Indy SDK and maintained by Ayanworks
* [Aries Mobile Agent React Native](https://github.com/animo/aries-mobile-agent-react-native) based on Aries Framework JavaScript and maintained by ANIMO

The SDK consists of a controller for the Framework that will specify React Native compatible storage and communication interface, and an API providing objects to manage Aries and 2060 flows, and events to notify the GUI about state changes.

Some additional work to be done on the controller will be the special handling of 2060-specific protocols such as chat messages. Some of them will be passed to the framework and eventually proposed as Aries RFCs.

The SDK is also responsible for providing an interface to create, manage and verify Verifiable Credentials and Verifiable Presentations. For that purpose, some existing JavaScript libraries can be used:

* Digital Bazaar's [VC-JS](https://github.com/digitalbazaar/vc-js)
* [DIDKit](https://github.com/spruceid/didkit)
* [Veramo](https://github.com/uport-project/veramo)

```plantuml
@startuml
package "Mobile App" {
    component "User interface \n(React Native)" as GUI
    interface "\n\nMobile SDK API" as API
    frame "Mobile Agent SDK" as SDK {
        component "Agent Controller" as Controller
        component "Aries Framework Javascript" as FW
    }
}

GUI -> API
API -> Controller
Controller -> FW
@enduml
```

### Cloud Agent

In a similar approach as for Mobile Agent, Agency's Cloud Agent is composed by three main components:

* Agent controller web application
* Cloud Agent SDK
* Aries framework

```plantuml
@startuml
package "Cloud Agent" {
    component "Agent controller \n(Webapp)" as GUI
    interface "\n\nMobile SDK API" as API
    frame "Cloud Agent SDK" as SDK {
        component "Agent Controller" as Controller
        component "Aries Framework Javascript" as FW
    }
}

GUI -> API
API -> Controller
Controller -> FW
@enduml
```

As in other cases, Aries framework handles everything related with an Aries Agent wallet, including Agency's own wallet and therefore publishing endpoints for inbound DIDComm messages (and sending outbound messages as well). Every time wallet state is changed (e.g. incoming messages, invitation, etc.) framework emits different events catched up by the controller embedded in the Cloud Agent SDK.

Cloud Agent SDK is initially a JavaScript package for node.js environments that exports objects with methods and event emitters to abstract all 2060-specific flows.

Finally, the webapp itself will be responsible for most of the Agency's business logic, especially those related to user management. It will need to:

- Manage user registration and authentication protocols
- Provide a proper persistent storage for user accounts
- Send notifications through Core Gateway's Notification API when a forward message is received and user is offline (i.e. the corresponding websocket connection on ACA-Py is dropped)

In order to easily handle SDK and other libraries, webapp will be developed in Node.js. A containerized version with REST API interface is expected to be developed for better integration with other backends.

### Third-party app

In the PoC, Third-party app will be simply a web application with a browser interface that allows users to sign-in. It will issue access tokens that will grant access to a success landing page.

The proposed architecture is similar to the one of other modules (app -> SDK -> Agent). However, there is an intermediary step that allows to completely isolate TP App backend from Aries/SSI infrastructure. TP App only needs to implement the **TP App Agent API**, a REST-based API that will be easily accessed through a small wrapper library, which will be initially written in JavaScript but could be available in any language (and probably auto-generated with different OpenAPI parsers).

As in other cases, **TP App agent** is composed by a controller and AFJ as a framework. The controller manages TP App registration and authentication and also implements methods to issue and verify credentials, while AFJ handles everything related to DIDComm and Aries protocols.

```plantuml
@startuml
package "TP App backend" {
    component "TP App" as WA
    component "TP App Agent \nAPI Wrapper" as Wrapper
}
package "TP App Agent" {
    component "Agent Controller \n (Webapp)" as WA2
    package "TP App Agent SDK" {
    component "Agent controller" as AC
    component "Aries Framework Javascript" as Framework
    }
}


WA -> Wrapper
Wrapper -> WA2: TP App \nAgent API
WA2 -> AC
AC -> Framework
@enduml
```

TP App Agent is expected to be hosted by 2060. The advantage of this architecture is that allows to extremely simplify TP App integration, and also allow 2060 to track TP App usage and perform billing accordingly (e.g. pay per credential issuing, pay per sign-in, etc.). However, from SSI perspective, special care must be taken in order to care about users privacy, as 2060 will be in charge of TP App's identity wallet and have access to pairwise DIDs keys.

This architecture does not prevent to offer a 'self-hosted' solution where the TP App Agent runs a single-tenant instance of TP App Agent and is completely managed by the third-party, optimizing privacy.

By the way, the scheme shown at this section applies not only to regular third-party applications but also to any organization that is willing to access to SSI and issue/verify credentials (such as an university or enterprise).

### Verification Service

Much in the same way as the TP App, the Verification Service in the PoC will be a simple webapp that will receive events from an VS App Agent instance and then submit credentials through a REST-based API.

```plantuml
@startuml
package "Verification Service backend" {
    component "Web App" as WA
    component "VS Agent \nAPI Wrapper" as Wrapper
}
package "VS App Agent" {
    component "Agent Controller \n (Webapp)" as WA2
    package "VS Agent SDK" {
    component "Agent controller" as AC
    component "Aries Framework Javascript" as Framework
    }
}

WA -> Wrapper
Wrapper -> WA2: VS \nAgent API
WA2 -> AC
AC -> Framework
@enduml
```

As it can be seen, even if conceptually different, Verification Services and TP Apps does not differ in terms of architecture, so probably the same modules can be used for both, with a few modifications and instantiated separately.

### Data Store

TBD

### System backend

For early stages of PoC, 2060 will completely rely on an Indy network to store and resolve public DIDs, credential schemas and revocation registries. Therefore, a test network based on VON Network will be used.

In order to access network nodes and to provide a trusted directory of agencies, verification services and TP Apps, a minimal Core Gateway will be implemented, written in JavaScript and using Express framework.

This Core Gateway will be also responsible for bootstrapping (i.e. registering) public entities in the ledger, so it will also embed an Aries Agent through AFJ.

```plantuml
@startuml
package "Core Gateway" as CG {
    component "Admin webapp" as Admin
    component "Aries Framework Javascript" as FW
    }

package "Indy Network" as Network {
    component "Indy Node 1" as I1
    component "Indy Node 2" as I2
    component "Indy Node 3" as I3
    component "Indy Node 4" as I4
}

I1 <--> I2
I1 <--> I3
I1 <--> I4
I2 <--> I3
I2 <--> I4
I3 <--> I4
Admin -> FW
FW -> Network
@enduml
```

Once we incorporate payments flows, Hyperledger Fabric-based smart contracts will be developed and interfaced to accept DIDs as authentication mechanism.