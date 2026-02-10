# Data creation and sharing

Contents are produced and consumed using an end-to-end encryption scheme, with the help of **Data Stores** and the **Data Wallets** present in the Cloud Agents and located at users' chosen Agencies.

Two distinct data types shall be considered: regular data (e.g. photos, videos, chat logs, general documents, etc.) and verifiable data (e.g. personal data claims verified by a verification service). In this section we'll talk about general procedures of uploading and sharing regular user data, because verifiable data is embedded in Verifiable Credentials that are stored and synced in all user's Agents.

## Data vault creation

This process as such does not require any specific intervention of 2060 Backend core, as it is something purely handled by the producer (e.g. end-user, TP App),its agent (who will store data vault credentials in the Data Wallet) and the storage database (Data Store).

```plantuml
@startuml
title Data Vault Creation
actor "Producer" as Producer
participant "Agent" as Agent
participant "Data Wallet" as FSW
participant "Data Store" as DataStore
Producer -> Agent: Create data vault
Agent -> Agent: Create new DID \nfor Data Access
note left
Producer uses this
DID as the controller
for the Data Vault
end note
Agent -> Agent: Generate Data \nVault Keys
Agent -> DataStore: Create Data Vault
Agent <-- DataStore: Status
Agent -> FSW: Store DID and keys
Agent <-- FSW: Status

@enduml
```

## Document creation

```plantuml
@startuml
title Document Creation
actor "Producer" as Producer
participant "Agent" as Agent
participant "Data  Wallet" as FSW
participant "Data Store" as DataStore
Producer -> Agent: Upload document \nto Data Vault
Agent -> FSW: Retrieve DID for Data Vault
Agent <-- FSW: DID details and keys
Agent -> Agent: Create encryption keys
Agent -> Agent: Encrypt document \nand JWT encode
Agent -> DataStore: Create Data Vault Document
Agent <-- DataStore: Status
Agent -> FSW: Store DID and keys
Agent <-- FSW: Status

@enduml
```

## Data retrieval

To get data, just a simple sequence that only involves the consumer and producer Cloud Agents and the Data Store.

This flow assumes that consumer already has a Re-encryption Token for (or it is the owner of) the document he/she wants to retrieve.

```plantuml
@startuml
title Data Retrieval
participant "Consumer Agent" as CA
participant "Producer Agent" as PA
participant "Data Store" as DS
CA -> DS: Authenticate (with ZCAP)
DS -> PA: Verify ZCAP
PA --> DS: Result
CA <-- DS: Access Token
CA -> DS: Get Document (Document UID, Access Token)
CA <-- DS: Encrypted Document
CA -> CA: Check metadata
alt Decryption Key Version not cached
CA -> PA: Request new Re-Encryption token
CA <-- PA: Re-Encryption Token
end
CA -> CA: Decrypt Data

@enduml
```

## Data sharing: request and grant access

This flow is mainly used to grant a third-party access to general documents or data vaults already created.

It can be started in several ways. For instance, the producer can send by e-mail or post on a forum a deep link to a certain document or data vault, to be opened by the consumer agent. That Deep Link will include both the URL of the Data in the Data Store and owner's File System Access DID.

Access is granted by issuing an authorization capability (ZCAP) and sending it along the appropriate keys to the consumer.

```plantuml
@startuml
title Grant access (simplified)
actor "Producer" as Producer
participant "Producer Agent" as PA
participant "Blockchain Core" as Blockchain
participant "Data Store" as DS
participant "Consumer Agent" as CA
actor "Consumer" as Consumer

Producer -> Consumer: Send deep link to data (by e-mail, social network, NFC, smart banner, etc.)
Consumer -> CA: Access data
CA --> Consumer: Pending authorization
CA -> Blockchain: Query Owner's DID
Blockchain --> CA: Owner's DID Doc

note over PA, CA
Connection is established between Producer and Consumer
end note
CA -> PA: Request Authorization
PA -> Producer: Autherization Requested
Producer -> PA: Grant Access
PA -> PA: Retrieve keys
PA -> PA: Generate ZCAP
PA -> CA: Accept authorization (ZCAP, Re-Encryption Token )
note over PA, CA
Connection finished
end note
CA -> Consumer: Notification: Authorization granted
...
Consumer -> CA: Access data
note over CA,DS
Data Retrieval flow
end note
CA -> Consumer: Show data

@enduml
```

## Data sharing: revoke access

Access revocation to a particular resource is a process that only depends on the producer, who will mark selected ZCAP token as revoked.

Keys related to that data will be marked as "dirty" in order for them to be rotated by the agent as soon as the document needs to be updated. Therefore, revoked entity will not be able to decrypt any further update. All other authorized entities will need to update their Re-Encryption Tokens in order to access updated versions of the data.

```plantuml
@startuml
title Revoke access (simplified)
actor "Producer" as Producer
participant "Agent" as PA
participant "Data Wallet" as DW

Producer -> PA: Revoke access
PA -> DW: Revoke ZCAP token
DW -> DW: Rotate keys \nrelated to data

@enduml
```