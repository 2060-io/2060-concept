2060.io
Business Model

# 1. Terminology

See “2060.io - Concept” for concept terminology.

**Core Contributor**: An Individual or an Organization that will help the 2060 Core beeing up and running.

**Third Party**: An Individual or an Organization that will use the 2060 Core in order to provide Products and Services to 2060 Users.

**2060 t0ken (Namecode: 26T)**: an ERC-20 like token that might be used in 2060 Core, in order to enable p2p cash flow.


# 2. Needed computing resources for 2060

In order for 2060 to work, computing resources will be required.

## 2.1 2060 main

We can identify at least the following "nodes", as show in the drawn diagram below:

- 2060 CORE NODES: Nodes than will run the 2060 ledger.
- AGENCY NODES: Nodes that will provide the Agency service.
- WEBRTC NODES: Nodes that will provide the WebRTC service

![image info](./nodes.png)


Requirements:

- we want our network to grow fast and to be free for the end user;

- system should be constructed in order to allow TP contribution to services, such as running a node and adding it to a pool of existing nodes. This is valid for 2060 CORE, AGENCY, and WEBRTC nodes.

- as running a node has a cost, TP that would like to contribute by running 2060 CORE, AGENCY, and WEBRTC nodes should be rewarded some 26T, altough it might be complicated to implement a secure mining-like system for running nodes.

## 2.2 2060 participants

Connected network include all services that will rely on 2060 main network and that can Issue VCs, consume VPs, or doing both.

- Verification Services
- Simple VC Issuers
- Verifiable Databases
- ...

### 2.2.1 Verification Services and simple VC Issuers

They issue identity VCs (End User, Companies...)

Issuer nodes might want to charge an End User or a Third Party for issuing a verifiable credential.
Some issuer will want to issue VC for free.

Examples for issuing a paid VC involving 2 parties:
- issuer might sell a VC to an End User for accessing a Library, with a specific expiration date.
- company registry of a given country could sell a company registration VC

Example for issuing a paid VC involving 3 parties:
- a bank will require authenticate an end-user and will pay a fee to a Verification Service (VS) so the VS will verify an End User and issue a VC to the bank? 

Obviously, user experience would be better if payment could be p2p, such as with a stable coin.

### 2.2.2 Verifiable Databases

Services like Verifiable Database could be built and sold to TPs.

Examples:
- a service where users share some anonymous data so this data can be sold for advertising, End Users can be contacted based on what they are interested in, and receive money for getting contacted.
- Anonymous digital survey with data segmentation such as demografic, or any other data massively shared by End Users. End Users could receive money for participating to a survey.
- Generate verifiable data of users that 


# 3. Our Roles 

At 2060.io, will focus on:

- developing 2060 Core software, including the 2060 Client (Mobile Agent), Mobile SDK, Agency software...;
- defining network governance rules;
- contribute to governance;
- contribute like other TPs, such as by running nodes of 2060 main, or offering services as 2060 participants


