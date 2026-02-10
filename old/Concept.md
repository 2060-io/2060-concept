2060.io
Concept
2020-06-09


# 1. Terminology

2060 concept uses the following terminology. This terminology applies to all subsequent 2060 documents.

**Country**: a political state or nation or its territory.

**Citizen**: a resident of a Country.

**Citizenship**: the position or status of being a citizen of a particular country.

**Citizenship Law**: the law in each Country and in each jurisdiction within each Country which defines the rights and obligations of Citizenship within the jurisdiction and the manner in which Citizenship is acquired as well as how Citizenship may be lost.

**Government**: System or group of people governing a Country.

**Identity (ID)**: Represent a physical or moral entity, such as a human person or a company. An ID is attached to a Citizenship.

**Digital Asset (DA)**: Any digital information, such as a file, money… which owner is necessarily an Identity.

**Identity Data**: All Digital Assets of a given Identity.

**Identity Verification**: the action of verifying and certifying a physical or moral entity is the represented Identity. 

**Identity Verification Flow**: verification flow used for Identity Validation.

**User**: Represent a physical or moral entity that has an Identity registered in 2060, can pass the Identity Verification, and is granted control over his/her/its DAs. An End User may have several Identities, but is limited to one Identity for a given Citizenship (like in real life, where someone may have several nationalities and thus several identities).

**Third Party**: A third party company.

**Third Party App**: An application developed by a Third Party that will provide B2B or B2C services to Identities.

**2060 Ecosystem Entities**: Third Party Entities that will provide essential services of the 2060 ecosystem, such as Verification Entities or Data Providers. 

**Verification Entity**: Verification Entities are Entities who will provide Identity Verification to 2060 ecosystem.

**Data Providers**: hosting Entity that will provide storage service to 2060 ecosystem. 

**Auth**: Authentication

**Authz**: Authorization

**Community**: A group of Identity that share common ideas, passions, habits...

# 2. Concept

## 2.1 Identity and Citizenship

At the moment countries and governments are monopolizing the concept of Citizenship.
2060 ecosystem will extend it and will allow:
- The mapping of existing Government-delivered identities of existing Countries: Citizens of a given Country will be able to map, in 2060 ecosystem, the identity that has been delivered by their citizenship country, so they will obtain a corresponding Identity in 2060;
- Define and create new virtual Country(ies) and their Citizenship Law, and issue Identities linked to these new Country(ies). Probably only one virtual Country will be created.

## 2.2 Data Control

Nowadays, digital business models are generally based on user data (DAs) control and monetization. Any service is a pretext to collect data and monetize it. Giving all the power to few giant companies is problematic and leads to huge issues in case of a security breach. Furthermore, data is so valuable that even if law prohibits salvage data sharing, experience already showed us that it is not possible to control it. In other words, User cannot control its data. In a society each time more “digital”, this is not acceptable as it leads to power centralization and abuse.

At the same time, data can be controlled, misused and abused by Governments.

2060 will break the paradigm and provide a full ecosystem that will allow third party companies deploying B2C and B2B services, while offering Users a total control of their DAs. 

With this concept, a certified 2060 Third Party App from the highest Classification will provide a service to Users with the warranty that third party itself will not have access to end user DAs. 

This concept is perfectly aligned with modern tendencies of data decentralization. Blockchain services already proved a lot of decentralization concepts, the most common is p2p cash, but in most cases, it is still complicated to use for a common end user, which is reducing global acceptance. 
For example, the actual limitation of the wallet concept of p2p cash: if I’ve lost my wallet, I’ve lost my money; is not acceptable for a real world usage.

2060 concept will make decentralization of any business possible, with no constraints (transparent experience) for the User, and ease of integration for the TPs.

Like modern hosting services, 2060 will offer, at least:
Authentication and authorization services;
Data storage;
etc...

2060 will allow creating a new digital model, closer to the original idea of the Internet, where value will not be in the data control anymore, but in the offered service.

Of course there are a lot of potential issues that we need to address, such as social content moderation/arbitration, Government’s access to User’s DAs... that will be detailed later on.

# 3. Identity

In a 2060 digital world, Identity Data is attached to an Identity.
Who can control Identity Data linked to an Identity is the physical or moral entity that will pass Identity Verification Challenges and prove he/she/it is the Identity underlying entity.

If I can prove I am who I pretend to be, I can control my Identity Data, or any App that wants to use part of my Identity Data. If I lose access to my Identity Data (for example, I lose the terminal that I was using to control it), I can always recover it, if I can prove my Identity. If someone wants to access part of my Identity Data, I always have to authorize it.

## 3.1 Identity Databases

As ID is linked to a Citizenship, for a given Country, there must have a database of Identities, controlled by the Government.

## 3.2 Verification Entities

Verification Entities are entities who give attestations about Identities. They could be a Government automatic face/fingerprint matching system, or any third-party identity verification service who wants to integrate within the 2060 ecosystem.

## 3.3 Verification Agents

Identity Verification may trigger Identity Verification Flows that could need one or more Verification Agents. Verification Agents are Registered Users that may act as notaries, manually verifying the Identity of users by meeting them personally or performing a video call (among other possible methods). 

## 3.4 Death of the owner of an Identity

Verification Entities will run a special Identity Verification Flow in order to allow special authentication that will allow transfer of DAs to other Identities (TBDefined)

# 4. Data

In 2060, all DAs are produced, modified and fully controlled by Users.

<TBD> : how data is structured? Because, Authorization request could be linked to a category of DAs, not necessary a DA itself.

<TBD> what happens with for ex a P2P conversation? Who is the owner? I think we need to create 2 copies of the DAs, one for each P2P actor. Same would apply for group P2P.

## 4.1 Data Providers

To store data, Users will choose a Data Provider for their Identity. Users might be able to choose any Data Provider they trust for either its reliability, security, or datacenter physical location. All data stored at Data Provider is encrypted with a key not known by the Data Provider: only the owner of a given DAs can control it.

Data Providers act as independent storage services for all the DAs produced by Users. Typical data includes:
Identity DAs, such as (name, sex, birthdate, etc.) and documents used to proof identity;
User produced DAs, by using TP Apps that store DAs to Data Providers. Example of Apps: social networks, financial services, etc...
 
## 4.2 Digital Asset control

Identity has full control over its Digital Assets. If a TP App would like to access a DA, it will either:
need to request permission to User that is controlling the corresponding Identity, in this case User would have to Authorize by using Mobile Client;
Have previously received DA id, access token, ciphering key to access the information.

## 4.3 Content Moderation/Arbitration

### 4.3.1 Offending Content

As DAs are ciphered and only the owning Identity can control them, there is no central Entity (super user) that can access all DAs and arbitrarily decide if, for example, a content is offending or not allowed by the Citizenship Law.

For that reason, shared DAs will be given an option of “Offending Content” with adequate taxonomy in order to identify why content looks inappropriate.

### 4.3.2 Moderators

Moderators are special Users that appear in the scene when there are reports of users misbehaviour. When an Offending Content is reported, corresponding DA is flagged as Offending and cannot be deleted by owner Identity. Moderator will request User controlling the linked Identity the sharing of the Offending DA(s).

If User doesn't not want to share the Offending DAs to Moderators, Moderators have the ability of blocking Identity until conflict is solved. In case of contravening Citizenship Law, User could be reported to Identity linked Government by Moderators, and could have its Identity temporarily or permanently blocked upon Government decision, meaning that he/she/it could lose temporarily or permanently all the linked Digital Assets.

As a single Identity will be used for many Services, it would be very risky for a User to behave badly. No one wants to lose everything.

# 5. 2060 Mobile Client

Mobile Client is the point-of-entry for controlling Identities.
With Mobile Client, Users will:
Register and manage Identities;
Authenticate themselves;
Authorize TP Apps to access/produce DAs;
Perform and sign transactions;
At any time, consult/revoke authorizations.


# 6. Third Party Apps

Third Party Apps will easily integrate with 2060 ecosystem services. By using 2060 authentication/authorization and Data Providers, Third Party just need to focus on building the App logic.

Third Party can decide to integrate only part of the 2060 ecosystem, for example it can decide to use only authentication/authorization.

## 6.1 App Classification

When an App is submitted to 2060, 2060 team will evaluate/audit App so App might be allowed to go to production. We can imagine several app classification based on integration Context:

| Context | Classification |
| ------ | ------ |
| App will access existing data of User, produce and save its own data to 2060 Data Provider and no data will be sent to external datacenter | 2060 secure TP App |
| App will access existing data of User, produce and save its own data to 2060 Data Provider, but a copy of DAs could be sent to an external datacenter | user is owner of data |
| TP will only use Authentication and access to basic data (readonly). Means TP will store User’s data at his datacenter, will produce and store more User data  at his datacenter and will no use Data Providers | tp controlled data |

App classification will be clearly communicated to User when he authenticates himself to the App.


## 6.2 App Integration

### 6.2.1 Authentication and Authorization

OpenID protocol will be used by 2060 and provided to TP for integration. For authorizing an App, classification of the App will be clearly shown to the User. 

### 6.2.2 Content

Data Provider API will be provided to App vendors.

# 7. Advertising?

We could even offer an API to plug advertising services


# 8. Signalling

Decentralized API to notify apps for new content?
P2P communication

# 9. Gaïa Democracy

A virtual Country called “Gaïa” (TBD: could be renamed) will be created upon project launch.
Citizenship, Citizenship Law and Democracy Rules, and Government will be defined for Gaïa. 
Each User will have the possibility to create his/her/its own Gaïa Identity.
Gaïa will include its own digital currency.

## 9.1 Country

Name: Gaïa
<TBD>

## 9.2 Citizenship

Earth Citizen
<TBD>

## 9.3 Citizenship Law

Democracy.
<TBD>

## 9.4 Government

Smart contract based
<TBD>


