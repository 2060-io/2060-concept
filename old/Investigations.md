# docker / kubernete

https://docker.com

# Core / microservice frameworks

## Quarkus https://quarkus.io/
- Very easy to handle. Possible to make hello word app in 5 mins.
- Integrates with many frameworks: relational/no relational DBs, MQs,...
- OpenAPI integration
- OpenID connect / keycloak integration
- very fast to create API microservices
- integrates reactive programming framworks such as https://vertx.io/ and https://smallrye.io/

## OpenLiberty https://openliberty.io/

looks similar, untested yet

## Spring Boot https://spring.io/

looks similar, untested yet

# Build project web site

https://jekyllrb.com/

# Messaging / Streaming

ideal to centralize logs and/or handle communication between services 
Point-to-Point and Publish-Subscribe

## Apache Kafka https://kafka.apache.org/

Can perform transformation of data
no 100% delivery guarantee
unlimited horizontal scaling
cli

many existing clients:
https://cwiki.apache.org/confluence/display/KAFKA/Clients

## Apache ActiveMQ https://activemq.apache.org/

Cannot perform transformation of data
delivery guarantee
unlimited horizontal scaling
management console

AMQP
OpenWire
MQTT
STOMP
HornetQ
JMS

## RabbitMQ

Untested yet.

# Mobile Apps

## https://cordova.apache.org/

# P2P Secure Data sharing

## Secure Data Store specification

It is a specification written to establish a foundational layer for secure data storage (including personal data), specifically data models for storage and transport, syntax, data at rest protection, CRUD API, access control, synchronization, and at least a minimum viable HTTP-based interface compatible with W3C DIDs/VCs. Created as a joint work item of the **W3C Credentials Community Group** and the **Decentralized Identity Foundation**.

It seems to handle most of the problems we are facing in terms of using a. Most concepts defined there are still quite abstract but it makes sense to attempt to follow it because it might potentially become an standard.

https://identity.foundation/secure-data-store/

The specification seems to have been inspired on [this work](https://github.com/WebOfTrustInfo/rwot9-prague/blob/master/final-documents/encrypted-data-vaults.pdf), which has very interesting information about the state of the art in secure data storage.

### Encrypted Data Vault Implementations

- [Digital Bazaar](https://github.com/digitalbazaar/bedrock-edv-storage)
- [Transmute](https://medium.com/transmute-techtalk/encrypted-data-vaults-c794055b170e)
- [Bloom](https://github.com/hellobloom/bloom-vault)

## Peergos

[Peergos](https://github.com/Peergos/Peergos) is a peer-to-peer encrypted filesystem with secure sharing of files designed to be resistant to surveillance of data content or friendship graphs. There will also be a totally private and secure social network, where users are in control of who sees what (executed cryptographically).

This project makes use of several concepts useful to inspire our Personal Data Management scheme:

- It uses a cluster of IPFS nodes to host data, each of them with different file blocks (5 MB each)
- All information is encrypted at client side
- It makes use of concepts of Cryptree (see link below) to keep key exchange process as light as possible

A very interesting presentation can be found at [YouTube](https://www.youtube.com/watch?v=h54pShffxvI).

Peergos project is active but it is not widely used

## Papers

Some interesting papers showing how to implement secure data sharing over untrusted storage servers.

- [Plutus](http://web.eecs.umich.edu/~kevinfu/papers/FAST2003-plutus.pdf) is a cryptographic file system that groups sets of files with similar sharing attributes and associates each group with a 'lockbox-key'. Each file is encrypted using an unique file-block key that is encrypted with the lockbox-key of the file group. Therefore, we can either share the lockbox-key to share the whole tree or the file-block key to share a single file
- [SiRiUs](https://hovav.net/ucsd/dist/xxfs.pdf) is layered over existing file systems. It attaches each file with a metadata that contains the access control list. File is encrypted with an encryption key that is stored in the metadata encrypted with the public key of each authorized user
- [Cryptree](https://github.com/Peergos/Peergos/blob/master/papers/wuala-cryptree.pdf) introduces the concept of cryptographic links in order to provide an access control mechanism quite similar to the one presented in Plutus, but probably more generic and suitable for a simpler file structure. It is used by Peergos and other solutions such as Wuala (a secure cloud storage service that has been shutdown in 2015 and followed by [Tresorit](https://tresorit.com/home))

## Data Transfer Project

Data Transfer Project (DTP) is a collaboration of organizations committed to building a common framework with open-source code that can connect any two online service providers, enabling a seamless, direct, user initiated portability of data between the two platforms. https://datatransferproject.dev/

Current source code can be found at https://github.com/google/data-transfer-project

Portability is done through the development of adapters, which make use of schemas for structured data defined by [Schema.org](https://schema.org/). We can use these schemas natively in our own Data Storage mechanism, so we can create our adapter easily.

## NuCypher

It is a decentralized network for secrets management and dynamic access control, based on interesting principles of PRE (Proxy Re-Encryption). Main project is located at https://github.com/nucypher/nucypher.

The idea behind this network is to store encrypted documents in the cloud that can be later re-encrypted without the need of deciphering them. This way, one can share a document by asking the nodes to re-encrypt them with a 'reencryption key' generated by using owner's private key and destination public key.

Proxy Re-encryption technique looks promising to use as a base to 2060's data sharing capabilities. In this [paper](https://arxiv.org/pdf/1707.06140.pdf) full details are disclosed.

# Identity management

## Did Use Cases

Interesting to see all covered use cases. Read before did-core?

https://www.w3.org/TR/did-use-cases/

## Did Core

https://www.w3.org/TR/did-core/


## Did Auth

Here we can see all possible usecases of Auth and Authz with DID. Interesting infrastructure where auth challenges can involve several devices, eg user wants to access a website and responds to auth challenge in her handset.

https://github.com/WebOfTrustInfo/rwot6-santabarbara/blob/master/final-documents/did-auth.md

## Did resolver

https://medium.com/decentralized-identity/the-universal-resolver-infrastructure-395281d2b540

## Verifiable credentials
https://www.w3.org/TR/vc-data-model/

## Universal wallet
https://w3c-ccg.github.io/universal-wallet-interop-spec/

## Sidetree protocol

https://github.com/decentralized-identity/sidetree 

Used to use a common, blockchain-agnostic API to query and update DIDs. In Aries Framework Go they are using it already implemented for Hyperledger Fabric.

## TrustID

It is a digital identity management project created originally for Telefónica, which became an independent project maintained by Hyperledger Labs. It aims to manage DIDs (Decentralized IDs) in such a way that it can be used in several blockchain platforms, being Fabric the first one implemented. Introductory video in spanish can be found at https://www.youtube.com/watch?v=IPKze9M2JFM

Source code: https://github.com/hyperledger-labs/TrustID


# Crypto

## Shamir's Secret Sharing

https://en.wikipedia.org/wiki/Shamir's_Secret_Sharing


# Identity Foundation Group

This group includes tons of interesting specs that matter to us.

Together we're building a new identity ecosystem
Join us in developing the foundational components of an open, standards-based, decentralized identity ecosystem for people, organizations, apps, and devices.

https://identity.foundation/
https://medium.com/decentralized-identity

https://github.com/decentralized-identity/fuzzy-encryption/blob/master/fuzzy-encryption-construction.pdf

# Competitors and/or Interesting to be aware on

https://digitalbazaar.com/
https://www.transmute.industries/

[SecureKey](https://securekey.com/): they created [Verified.Me](https://verified.me/) and are working on an [Encrypted Data Vault implementation](https://github.com/trustbloc/edv).

[Trinsic](https://trinsic.id/) provides an SDK for mobile apps to let them use Verifiable Credentials, in an Aries-compatible fashion.

[TrustFrame]https://trustframe.com/ Dave@cryptid.tech David Huseby

https://medium.com/trinsic/4-keys-to-self-sovereign-identity-adoption-ad269b208569

