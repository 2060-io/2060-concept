# 1. Aim of the document

Providing Third Party App examples and how they will integrate with 2060, in order to check that all possible scenarii would be covered.

API we will export must allow creating any app of any kind, bringing interoperability between apps. Examples:
A big company could use a B2C platform to contact users on their regular preferred chat App. 
There could be 10 different Chat Interfaces, built by several App Vendors. Interoperability will allow Users choosing the App of their choice, but will always be able to chat with everyone.
...

This will aid defining:
DA structuration at Data Providers (taxonomy, etc…)
…
…
..
.


# 2. Use cases

## 2.1 Identity Management: the Identity Book

Users will use the Identity Book to organize Identities they know.

### 2.1.1 Add an Identity to my Identity Book

I flash a QR code of someone’s (Human, Company…) Identity. Identity will receive an Authz request and he/she/it will have to approve on Mobile Client and select what to share with the other Identity (Data Provider Id, email, phone, etc). I could have to Authorize as well so the other party would have access to my Identity.

```plantuml
@startuml
title Simplified diagram of actors involved and basic flow
actor "User 1" as User1
participant "Client Gateway" as CG
participant "Blockchain Core" as Core
participant "Data Provider" as DP
participant "Key Store" as KS
actor "User 2" as User2

User1 -> CG: Add Identity to Book (User 2)
CG -> Core: Send TX
CG <- Core: Event: Start Authz flow (User 1, User 2)
CG --> User2: Notification: Authz User 1
CG <- User2: Do Authorize
CG -> Core: Send TX
Core -> Core: Generate Access Token
CG <- Core: Event: Authorization Granted (Access Token)
User1 <-- CG: Notification: Access Token
...
User1 -> DP: Query Data (Access Token)
DP -> Core: Verify Token
User1 <- DP: Encrypted Data
User1 -> KS: Query Key (Access Token)
KS -> Core: Verify Token
User1 <- KS: Key
User1 -> User1: Process Data \n(Encrypted Data, Key)
@enduml
```

**Contactability**:

Some flags will be present and configurable per Identiy to which I've shared my contact details, and will allow fine tuning of communication channels / purpose of communication I will allow/block/charge for each Identity.

These flags would be used by other Apps that would integrate standard communication channels.


### 2.1.2 DA update

If the other party modifies its phone number, it will be updated when I browse the corresponding Identity in my Identity Book.

Synchronization of Identity will have to be done by App periodically by querying data providers of all the Identities I have in my Identity Book, and/or upon notification?

Explain how this could integrate in 2060:

Blockchain Core holds *Data Reference* objects, linked to any data stored in Data Providers. Those objects do include, among other fields, version and hash of the latest data status (in sync with the Data Provider). Therefore, the Client could periodically or upon user request query the blockchain and, if it changed, download encrypted data and key from Data Provider and Key Store respectively.

For immediate updates (e.g. 'a photo has been added to an album' or 'a new comment has been written'), it is also possible for the Client to _subscribe_ to Data Reference Update event, which is fired up by the Core every time a Data Reference object changes and it is catched by the Client Gateway. Then, it will spread among all subscriber Clients through an appropriate method (Push notification, WebSocket command, etc.).

This scheme can work fine for sensitive data such as personal information and identity proof documents. However, for general data such as photo albums, a less restrictive scheme might be used, because blockchain core throughput could easily become a bottleneck if we want to use it to reference and keep track of changes of every single piece of data used in 2060 ecosystem.

So, for massive data, Data Reference object would rather be a 'Data container' which will group a number of files, all of them stored on the same conditions (same owner, same access permissions, same encryption key). Clients would be subscribed to changes on this container and then retrieve the new or changed files.

### 2.1.3 Authz revoque

At any time, access can be revoked, in case of revocation I lose access to data from the other party. Identity should disappear from my Identity Book.

This can be done automatically by the Mobile Client, upon reception of a silent notification from Client Gateway informing that the user no longer belongs to the readers list of the Data Reference corresponding to the personal information of the other user. Client Gateway catches all events from Data Reference updates, and send notifications only to the relevant parties.

### 2.1.4 Identity Relationship

We are underlining one of the most important concepts of 2060: Identity relationships. Sharing something to someone means always starting to create an Identity Relationship.

## 2.2 Create, store and share DAs I produce

An App will offer Users a solution to backup their Handset’s photos, share photos or Albums to Identities, put and receive comments on their Photos/Albums, browse shares from other Identities.

As said before, in order to do an efficient use of Blockchain Core, these DAs will be grouped so multiple files share the same access conditions. The TP App in charge of backing up photos will need to use TP App SDK to generate/retrieve encryption keys, encrypt data and upload it to all involved actors (Blockchain Core, ). This process will be done transparently from TPApp perspective.

In order to do so, first of all TPApp will need to get authorization from users to publish data on their behalf.

### 3.2.1 Photos

Photos are DAs and will be obviously saved to his/her preferred Data Provider.
Users can individually share/revoke sharing Photos to Identities they choose (Identities the chosen in their Identity Book for example).

### 2.2.2 Album creation

Users are able to create Albums and Share/Revoke sharing of Albums to Identities of their choice.

**How will Albums be handled at the Data Provider? Does it mean DAs have a hierarchy?**

In Data Providers, DAs is be organized in directories, which may have subdirectories and files inside, exactly in the same way as a typical file system.

Each identity registered on 2060 has an entry on the root of this file system, and all its directories and files will be placed inside. It is up to each TP App to select a directory and a file structure inside it.

In order to create a directory inside a given user's main directory, a TP App should get permission from user, who technically will be creating that directory and giving the read/write key to the TP App. So, once created, both the user and the TP App will be able to access that newly created directory.

### 2.2.3 An Identity shared DAs to me

**How will client applications of a given Identity know new content has been shared by another Identity?**

This might be done by the notification mechanism used by Client Gateway, provided the Identity is subscribed to new contents.

**How could the TP App pull the new content for each known Identity? Does it have to query Data Provider of each Identity? How App would know Data Provider of a Given Identity?**

Data Provider ID is part of Identity preferences, so the TP App can easily know which Data Provider to query. Knowing the Identity and the directory of its interest, it can query directory structure and look for changes since last update.

**How could the TP App pull the new content for a NEW (previously unknown) Identity?**

The TP App must follow the Authz process for a particular Identity. Somehow, the ID must be passed by another medium (as in the QR code use case). It might be also be authorized proactively by the user, and a notification could be sent to the TP App to inform so.

### 2.2.4 DA Comments

Users will be granted the option of publishing comments for each individual Photo or Album.

**If I lose access to a Photo o Album do I lose access to my comments? Is my comment still visible to other people?**

This depends on how the TP Apps use file hierarchies. For Photo Albums, it could be managed in a way where there are three files per item: binary data (does not change over time), meta-data (description, location, tags, etc.) and comments. The album itself might have a meta-data file as well. This scheme would imply that comments are actually managed by the TP App, so it is up to it to verify permissions to post them.

Another way would be to define a directory per photo, where all users the photo is shared to might have access permissions to create and update their comments (that will be placed in single files). Album owner would have the possibility of deleting any comment, while the other users would be ables only to update or delete their own comments. This approach may become way more complicated in terms of permissions and performance when Blockchain Core is involved.


### 2.2.5 Offending Content

**When a User reports an Offending Content, how Moderator will have access to the full “Context” of the offending Content? I mean if Offending Content is a Comment of an Album, Moderator should have access to the full Album.**

If a User reports Offending Content, it will be main data owner the one who will need to grant access to the Moderator to check full context. In 2.2.4, it would need album owner to share it to moderator in order to verify the context. Probably it would be enough sharing keys for the photo, so there is no need of sharing the whole album.

## 2.3 RTC (Real Time Communication)

RTC includes P2P / Group chat, video...
In order to be able to contact someone through a media, an Identity Relationship must exist.
Exception: Authentication Flows, for which Validator is Anonymous.

Flags of the Identity Relationship must allow usage of a given channel. Example: If a human Identity has a relationship with a company Identity and User granted only chat communication to the company, the company will not be able to make audio calls to User.

Apps that will include our RTC api immediately will inherit all data and privacy protection of the End User.

RTC signalling could be hosted by several third parties (should be an unlimited scalable cluster) but a single protocol should be allowed

## 2.4. Document Storage

Owner of a DA might require a payment from another party to get granted access to the DA.

DA must not be deletable, only archived. Or deletable after n years of archive? In should depends on Citizenship Law.

### 2.4.1 Official Documents

A Document storage API provided by a TP App could be used by entities such as banks so they will store settlements of their customers directly in a structured place at Identity’ selected Data Provider. User would have access to all of his/her settlements in a single place.

Same could exist for structuring User’s medical information. 2060 provides the storage API, a TP could provide a Medical Storage API.

### 2.4.2 Public Documents

A recruitment Application could get granted access to a User’s work experience simply by using an API:

User Auth and Authz the Application. He selects what part of his work experiences he will share to the App Service. DAs become exposables in the App.

**What is the DA sharing mode in this case?**

Each work experience entry can be a separate file inside a particular directory. As in other flows, TP App will ask for authorization of files within a particular directory (the one used by the TP App). When authorizing, Users can choose either to share the whole directory or a list of particular files. The access token will include them so the TPApp can retrieve them normally.

This process will involve:

1) TPApp sends Authz request of /user/WorkExperienceDir
2) User receives the request. Client app will ask for authorization. If user accepts it partially, it retrieves all filenames from Data Provider (provided that user has access to directory)
3) User chooses the files and includes them in the authorization transaction
4) Blockchain Core generates an access token for the TPApp and an event for it to be notified
5) TPApp will use access token to retrieve K1, K2 and data from all the files (this must be done individually, but there could be a 'batch' mechanism in Core/DP/KS to improve performance)



## 2.5. IoT Integration

### 2.5.1 Home Automation

An User will create DAs representing a camera located in his house. Camera should be able to integrate a simple API in order to be remotely managed by 2060 like a normal DA. Example: A User could share camera video flow to someone else in a chat session.

### 2.5.2 Car Control

For my connected car, I can choose who will be granted remote access when needed for diagnosis. Diagnosis result will be stored in DAs linked to my car. When the diagnosis is over, I can revoke access. Next time, I can choose another company for the diagnosis, I’ll share the full history of previous diagnosis.

Car files will be under a particular directory inside owner's file structure (see 3.2). Diagnosis data can be stored in files or subdirectories and the third-party will have read access to it, with the possibility of adding new files during that time.

## 2.6 Music Streaming

An App will allow sharing publicly music. A music producer User will upload his music as DAs and share them to the App. App Moderators will validate the DAs (rights, etc..) and set state that DAs are accepted and publically accessible for listener Users of the app.

Listeners might pay a monthly subscription, and revenue could transparently be splitted across producers (stats should be accessible to any producer). 

A common protocol could be defined allowing anybody to create TP App to distribute the music, promote artists of its choice...

# 3. Financial Services

## 3.1 Wallets (bank accounts)

An Identity will be granted one or more token Wallets. Wallets will be stored in the blockchain. 

For a given Identity, it will be only possible to handle wallets of cryptos managed by 2060, either digital currencies created in 2060 or stable coins managed by 2060. 
Each Fiat will have a corresponding stable coin in 2060, for simplicity, it will use the same currency symbol symbol, so real EUR will be called EUR in 2060 as well.
Each wallet will be associated a currency, example: EUR, 26T, GAI.

## 3.2 move money from/to the real financial system
 
In order to fill in wallet with real money, o get money out of 2060, User will have to use a Government authorized Third Party Application (a license is generally needed to collect money).
- to add money: TP will store the money, emit the corresponding tokens in 2060, and User will receive the corresponding tokens.
- to withdraw money: User will send the token to TP and TP will transfer cash to User external bank account.

Note: standard banks could use the 2060 API to play this role directly.


## 3.3 payment/transfer transaction API

2060 will export a payment/transfer transaction API so it will be easy to integrate money transaction to any TP App. Minimum Payments flows:
- transaction initied by who wants to receive the funds (authz for: one time, or recurrent charging)
- transaction initied by who wants to send the funds (authz for: one time, or recurrent charging)

In case of recurrent transactions, there could be 2 options:
- it could be responsability from TP to perform the recurring transactions by using the Authz. To cancel a recurring charge, Identity will just have to cancel the corresponding Authz.
- it could be responsabiklity of User to validate the transactions. A TP App could handle that for him.

## 3.4 money lending and other financial services

In order to benefit from 2060 security and guarantee, financial institutions should offer their products by running digital contracts on 2060 blockchain.

Ideally, an independant organization should propose financial flows and these flows should be formalized into digital contracts and enabled in 2060  
These flows could require the "Escrew and guarantee" feature of 2060.

# 4. Escrew and guarantee

2060 will provide and escrew/guarantee API based on digital contracts that will be embedable into any TP App.
Use cases of the API: 
- financial services: when lending money, some DAs, wallets,... could be put as a guarantee
- p2p selling: User1 buys object to User2. User1 send money to escrew wallet, User2 sends object to User1, User1 mark the object as received, User2 receives the money.

# 5. Fraudless Voting and surveys

2060 will provide a voting/survey API based on digital contracts that will be embedable into any TP App.
API should allow anonymous (o no anonymous) voting/surveys. 

# X. Considerations

## X.A Identity

**Are Things and Pet DA or Identities?**
Do we need to allow an Identity to control another Identity? Useful for example if an Identity is a Thing or a Pet.

Things and Pet may be DA with a particular directory inside owner's file structure. If there is more than an owner, it can be shared. If owner is changed, DA directory can be either moved to new owner's file structure (getting new version and encryption keys, being old data still accesable by previous owners) or just deleted and a new one created (optionally copying some files, authorized by the previous owner, for transfer). In the Blockchain Core, Digital Asset will be updated to take into account its new owner, so that directory will be used from now on.

To be discussed

## X.B Need for Additional Digital Contracts

It is clear that blockchain nature will bring other ideas to us.

Do TP would be granted creating digital contracts?
I don't think so. Independent organizations should define the digital contracts and the APIs.

