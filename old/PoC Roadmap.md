
# 2060 - Proof of Concept Roadmap

For the PoC we are planning a set of milestones where intermediate deliverables will be built in order to start beta testing some features of the ecosystem.

Our aim is to get the PoC divided in three steps, which are described below.

- [2060 - Proof of Concept Roadmap](#2060---proof-of-concept-roadmap)
  - [Iteration 1: Minimal SSI interaction](#iteration-1-minimal-ssi-interaction)
    - [Summary](#summary)
    - [Modules involved](#modules-involved)
    - [Supported features](#supported-features)
      - [Passcode/OS Auth protection setup](#passcodeos-auth-protection-setup)
      - [Verification with Colombian ID card](#verification-with-colombian-id-card)
      - [Agency set-up](#agency-set-up)
      - [Connection list](#connection-list)
      - [Add connection from QR code](#add-connection-from-qr-code)
      - [Get scanned](#get-scanned)
      - [Chat - basic messaging](#chat---basic-messaging)
      - [Settings - main account details](#settings---main-account-details)
  - [Iteration 2 - Full Mobile UI and TP App interaction](#iteration-2---full-mobile-ui-and-tp-app-interaction)
    - [Summary](#summary-1)
    - [Modules involved](#modules-involved-1)
    - [Supported features](#supported-features-1)
      - [Verification method and service selection](#verification-method-and-service-selection)
      - [Agency selection](#agency-selection)
      - [Contact details (regular user)](#contact-details-regular-user)
      - [Chat - Create topic](#chat---create-topic)
      - [Chat - Verifiable presentation](#chat---verifiable-presentation)
      - [Chat - Verifiable credentials](#chat---verifiable-credentials)
      - [Sign-in to TP App - Within device](#sign-in-to-tp-app---within-device)
      - [Sign-in to TP App - In another device](#sign-in-to-tp-app---in-another-device)
      - [Settings - access tokens](#settings---access-tokens)
      - [Settings - verifiable credentials](#settings---verifiable-credentials)
      - [Settings - notifications](#settings---notifications)
  - [Iteration 3: Fully working PoC](#iteration-3-fully-working-poc)
    - [Summary](#summary-2)
    - [Modules involved](#modules-involved-2)
    - [Supported features](#supported-features-2)
      - [Wallet backup Data Store selection](#wallet-backup-data-store-selection)
      - [Backup Data Store set-up](#backup-data-store-set-up)
      - [Contact Details (organizations and departments)](#contact-details-organizations-and-departments)
      - [Chat bots](#chat-bots)
      - [Settings - Communication policies](#settings---communication-policies)
  - [Iteration 4: near future](#iteration-4-near-future)
    - [Summary](#summary-3)
    - [Modules involved](#modules-involved-3)
    - [Supported features](#supported-features-3)
      - [Recovery key save options](#recovery-key-save-options)
      - [Chat - photos](#chat---photos)
      - [Chat - voice messages](#chat---voice-messages)
      - [Chat - audio and video calls](#chat---audio-and-video-calls)
      - [Connection - Introduce](#connection---introduce)

## Iteration 1: Minimal SSI interaction

### Summary

A minimal set of features that will allow to do basic interaction between Mobile Agents through an agency, establishing the basis of the P2P architecture and registration flow, including basic Verifiable Credential issuing/presentation.

### Modules involved

This step will imply mostly work on:

- Mobile Agent (app and SDK)
- Cloud Agent (and SDK)
- Verification Service (and SDK)
- Core Agent SDK

### Supported features

#### Passcode/OS Auth protection setup

- Ask users to create a passcode and save it in mobile app's persistent storage
- Ask users if they want to use OS Auth to protect app access. If accepts, 2060 code is not used for login
- At welcome screen, show 2060 passcode prompt or OS Auth depending on user selection

#### Verification with Colombian ID card

- Prompt users to upload both front-side and back-side photos, which can be get from gallery or camera
- Process pictures in order to get card orientation and PDF417 code reading
- Show confirmation form allowing user to correct any field (ID number, names, sex, birthday, etc.)
- Do credential request, exchanging proof data and issued credentials

#### Agency set-up

- Mobile Agent signs on agency by presenting a credential proving identity
- Cloud Agent sets up an access to the users, linked to their identity. Initial routing keys are provided

#### Connection list

- Display a list of stored connections, filtered by policy

#### Add connection from QR code

- Scan QR code from camera or gallery
- Select a policy
- Perform connection protocol and DID Exchange to get a permanent contact

#### Get scanned

- Generate a QR code with an invitation using the routing keys related to the policy selected
- Allow sharing it through WhatsApp, Twitter, Facebook, e-mail or copy to clipboard

#### Chat - basic messaging

- Select a contact from and simply send a text message
- Receive text messages and display them
- Store message history locally

#### Settings - main account details

- Display and set a photo to share with contacts
- See selected agency
- Set OS Auth and passcode


## Iteration 2 - Full Mobile UI and TP App interaction

### Summary

Implement most of the user interface (in the Mobile Agent) in order to analyze its ergonomy. Add the basic flow for third-party app sign-in using Verifiable Credentials.

### Modules involved

This step will imply mostly work on:

- Mobile Agent (app and SDK)
- Verification Service (and SDK)
- TP App (and SDK)
- Core Agent SDK
- Core Gateway
- Blockchain Core

### Supported features

#### Verification method and service selection

- Show a list of available nationalities/document types and, upon selection, a list of verification services (if more than one)
- Once users select their preferred verification service, perform DID Exchange and make them establish a connection

#### Agency selection

- Show a list of available agencies
- Once users select their preferred agency, perform DID Exchange and make them establish a connection

#### Contact details (regular user)

- Show summary of each contact including:
  - Picture
  - Display name and organization, if public DID provided
  - Connection info. Available channels (chat, video, audio)
  - Links to media, access tokens and credentials
  - Policy (allow to modify it)

#### Chat - Create topic

- Allow creation of a new topic with a particular contact

#### Chat - Verifiable presentation

- Allow users and entities to request personal details upon connection
- Prompt for authorization by user and then perform the verifiable presentation

#### Chat - Verifiable credentials

- Allow entities to issue and send verifiable credentials
- End-users may request them by sending a specific text message
- Received credentials must be stored on user wallet and usable to further presentations

#### Sign-in to TP App - Within device

- TP App creates an invitation on their own Agent associated to the instance the user is
- 2060 app is launched by a deep link. DID Exchange is performed and chat window with a Verifiable Presentation request is displayed
- User can accept or refuse it and app is closed, going back to caller app
- TP App backend receives credentials by their agent and then notifies their mobile app the success

#### Sign-in to TP App - In another device

- TP App creates an invitation on their own Agent associated to the browser session the user is
- User scans QR code and 2060 app is launched. DID Exchange is performed and chat window with a Verifiable Presentation request is displayed
- User can accept or refuse it and app is closed
- TP App backend receives credentials by their agent and then browser logs-in

#### Settings - access tokens

- Display a list of all access tokens ordered by entity
- Allow to revoke any of them

#### Settings - verifiable credentials

- Display a list of all verifiable credentials ordered by entity

#### Settings - notifications

- Set-up app notification settings (sounds, vibrate, etc.)


## Iteration 3: Fully working PoC

### Summary

Have all features needed for the first fully-working PoC of 2060 ecosystem, that will bring feedback from potential users and associates.

### Modules involved

This step will imply mostly work on:

- Mobile Agent (app and SDK)
- Data Store (and SDK)
- Verification Service (and SDK)
- TP App (and SDK)
- Core Agent SDK
- Cloud Agent (and SDK)

### Supported features

#### Wallet backup Data Store selection

- Show a list of available Data Stores for synchronize and backing up wallets

#### Backup Data Store set-up

- Mobile Agent sets up a Data Store to do backup. This implies set up a DID connection with th DS and save encryption (a.k.a. recovery) key

#### Contact Details (organizations and departments)

- Show summary of each contact including:
  - Picture
  - Display name and organization, if public DID provided
  - Connection info. Available channels (chat, video, audio)
  - Links to media, access tokens and credentials
  - Policy (allow to modify it)

#### Chat bots

TP Apps and verification services can use bots to automate their credential and access token issuance. Implement a reference bot for typical use case

#### Settings - Communication policies

- List all policies
- Allow creation of a new one, specifying parameters
  - Name
  - Inbound auto accept, manual confirm, refuse
  - Default data presentation
  - Invitation lifetime
- Topics configuration
- Audio call allowance
- Video call allowance
- Introduction allowance

## Iteration 4: near future

### Summary

Add all pending features that will allow to do a full P2P experience with 2060 application, including advanced recovery mechanism.

### Modules involved

This step will imply mostly work on:

- Mobile Agent (app and SDK)
- Data Store (and SDK)
- Core Agent SDK
- Cloud Agent (and SDK)
- Core Gateway

### Supported features

#### Recovery key save options

- Users may choose how to save recovery key. Some options are:
  - Delegate it to agency. In this case, additional protection shall be set in Data Store in order to require identity verification to access the data (otherwise, agency would be fully in control of the information). This could be a problem as we don't want to link the data with persons
  - Share with an entity of choice. Maybe the same considerations as before could apply
  - Shamir secret sharing with some contacts. This only will be applicable for users with established connections, so not usable for initial set-up. Maybe a reminder or suggestions could be given in the app once a month or so.
  - Simply copy to clipboard and save it wherever they want

#### Chat - photos

- Select photos from gallery or take from camera and send
- Display received photos and store

#### Chat - voice messages

- Record from microphone and send
- Receive messages and play them

#### Chat - audio and video calls

Establish audio/video calls. Caller cloud agent is responsible for signaling

#### Connection - Introduce

- If connection policy allows so, support introduce protocol in order to get two known contacts to establish a connection
