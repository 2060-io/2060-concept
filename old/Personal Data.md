# 2060.io - Personal Data Management


> **NOTE**
> This document is outdated. It must be split in different documents once Data Stores are specified in a further stage of 2060 PoC

- [2060.io - Personal Data Management](#2060io---personal-data-management)
  - [Main actors](#main-actors)
    - [Data Providers](#data-providers)
      - [Standards](#standards)
      - [API and operation](#api-and-operation)
      - [Migration](#migration)
    - [Key Stores](#key-stores)
  - [File system structure](#file-system-structure)
    - [Directories](#directories)
    - [Files](#files)
  - [Procedures for data management](#procedures-for-data-management)
    - [Data container creation](#data-container-creation)
  - [Data access policy](#data-access-policy)
  - [Procedures for data sharing](#procedures-for-data-sharing)
    - [Share single document](#share-single-document)
    - [Share album/directory](#share-albumdirectory)
    - [Revoke access to file or directory](#revoke-access-to-file-or-directory)

GDPR regulations imply that plain personal data can’t be stored in a blockchain, because the ‘right to be forgotten’ needs a database where data can be effectively deleted (by definition, a blockchain is an append-only database).

Therefore, personal data must stored in a 'traditional' database that will interact with the **Data Gateway**, a module located at 2060 backend that will be the nexus between the blockchain and the actual database that stores user information.

Blockchain core will be used to create references to such data and handle permissions for data access, creating access tokens to be presented to the entities that hold the actual data.

## Main actors

In order to hold user data in an efficient yet secure way, responsibility is shared by different actors, meaning that a security breach in any of them will not be meaningful for an attacker. Also, this approach provides a way to data owner to choose where exactly to store their personal data and who to trust to secure it.

Apart from modules embedded in 2060 backend, personal data relies on **Data Providers** and **Key Stores**.
 
### Data Providers

This concept that isolates 2060 blockchain core from actual data allows to define a model with more than a single source of data (owned by different companies). Users could choose where to store their personal data (e.g. a company they trust).

All data in Data Providers is actually encrypted on client side, meaning that a Data Provider knows nothing from user data more than the amount of files and directories and the file size (which might be meaningful for business reasons).

#### Standards

Data Providers implement concepts and API from [Secure Data Store](), acting as Encrypted Data Vaults.

#### API and operation

Data Providers shall implement an API needed to manage data, including:

- Create user home
- Create files and directories
- Update files and directories
- Remove files and directories
- Retrieve file list of a given directory

Data Providers shall rely on Access Tokens issued by Blockchain Core, to be validated using the Data Gateway.

#### Migration

Data migration from a Data Provider to another shall be transparent to users, meaning that it could be a transfer completely unattended from their point of view. There is no need to reencrypt any files, so it is just a matter of transferring data blocks from a source to a destination.

Once finished, source Data Provider must delete data. Any issued access token will be invalidated and must be refreshed. Newly generated tokens will include a link to the new Data Provider.

### Key Stores

Key Stores secure the encryption keys used for ciphering of the data stored in Data Providers. All Key Stores shall rely on Access Tokens issued by Blockchain Core, to be validated by using Data Gateway.

Keys are stored simply as key-values, without further processing by the Key Store itself. This means that Key Store API is extremely simply, limited to just create and retrieve keys by ID.

## File system structure

As in regular file systems, data is organized in and identified by directories and files.

Every directory has an owner, which is an existant identity on the Blockchain Core. Ownership of a given directory or file can be changed anytime.

Files do also have owners, but actually depend on the directory they belong. They can be moved to another directory anytime, in order to change ownership.

```plantuml
@startmindmap
* Root
** User 1
*** Directory 1
**** File 1
**** File 2
**** File 3
*** Directory 2
**** File 4
*** File 5
*** File 6
** User 2
*** Directory 3
**** File 7
@endmindmap
```

### Directories

Each directory in the tree has a keyset that includes the one used to secure each file's own data encryption keys. Such keyset is not stored in the Data Provider itself but in a Key Store. Therefore, every time a directory is created, a directory keyset must be created as well.

Keyset includes:

- Data key: used to encrypt its metadata (name, creation date and any other useful information about the directory, such a description and location in case of photo albums)
- Backlink key: used to get information about parent directories (if the directory is shared, to know the tree it belongs from original user)
- Subdirectory keys: used to access subdirectories (and their files and subtrees)
- Files key: used to access files located in the directory

Everyone in possession of a directory keyset is able to access its whole subtree.

### Files

Files are stored basically in three components:

- File Data Encryption key: unique for each file, it allows to read actual file data and metadata. It is secured by parent directory files key;
- Metadata: includes information about the file such as:
  - File name
  - Modification date
  - Signature by owner (or an authorized user who modified it)
- Data: raw file data

As in the case of directories, every time a file is created, an encryption key is created as well.

## Procedures for data management

EDV creation:
1) User creates new DID and root keyset
2) Uploads keyset to key store (associated to newly created DID)
3) Creates new EDV at data provider using newly created DID
4) Registers and backups pub-priv DID keys
5) Index?? How to know all DIDs associated to my account

### Data container creation

```plantuml
@startuml
title Data sharing request and authorization
actor "User 1" as User1
participant "Client Gateway" as CG
participant "Blockchain Core" as Core
participant "Data Provider" as DP
participant "Key Store" as KS
actor "User 2" as User2

User1 -> CG: Request read access to \n/User2/Dir1/File1
CG -> Core: Send TX
CG <- Core: Event: Start Authz flow \n(User 1, /User2/Dir1/File1)
CG --> User2: Notification: Authz User 1 \n(/User2/Dir1/File1)
DP <- User2: Retrieve Key (/User2/Dir1/File1)
DP --> User2: Key
User2 -> User2: Decrypt Key
KS <- User2: Upload Key
KS --> User2: K_ID
CG <- User2: Do Authorize (K_ID)
CG -> Core: Send TX
Core -> Core: Generate Access Tokens
CG <- Core: Event: Authorization Granted \n(Access Tokens)
User1 <-- CG: Notification: Access Tokens
...
User1 -> DP: Query Data (Data Access Token)
DP -> Core: Verify Token
User1 <- DP: Encrypted Data
User1 -> KS: Query Key (Key Access Token)
KS -> Core: Verify Token
User1 <- KS: Key
User1 -> User1: Process Data \n(Encrypted Data, Key)
@enduml
```


## Data access policy

Access permissions are exclusively managed by tokens issued by the blockchain core. Both Data Providers and Key Stores shall verify the tokens before accepting requests to a given file or key.

Access tokens contain the following information:

- Claims: data the access token gives access to (directories, files, keys, etc). It could be a list of elements in order to grant access to several files with a single token
- Authorized identity. It could be a list of identities
- Permission rights: read/write
- Issuing date and Validity period: giving the access token an expiration date
- Data owner's signature


## Procedures for data sharing


### Share single document

When an user or TP App wants to access a single file from another user, it needs to execute an Authz flow for read/write access specifying the entire file path. Then, user's Mobile Client will attempt to get requested path by reading each file metadata in user's home directory. This process may be cached and/or batched in order to speed it up.

Once user authorizes access, Mobile Client does the following:

1. Retrieve file/directory key. If specified path is not found, it creates the corresponding directory or file, generating an encryption key and securing it with parent directory file/subdir key
2. It uploads key to the selected Key Store. Key can be 'split' previously with a secret sharing algorithm so it can be uploaded in two different places: 2060 backend and user's chosen Key Store
3. It sends "Authorize" transaction to Blockchain Core, giving recently uploaded key ID/s and authorization request ID

Then, Blockchain Core will complete authorization request and issue the corresponding Access Tokens to be presented to Key Store and Data Provider. An event is sent, catched by Client Gateway and forwarded to TP App endpoint or sent to calling user's registered devices as a Push notification.

Such Access Tokens do have an expiration date, but can be renewed by interacting with the Blockchain Core without the other party interaction, as long as it didn't revoke authorization.

```plantuml
@startuml
title Data sharing request and authorization
actor "User 1" as User1
participant "Client Gateway" as CG
participant "Blockchain Core" as Core
participant "Data Provider" as DP
participant "Key Store" as KS
actor "User 2" as User2

User1 -> CG: Request read access to \n/User2/Dir1/File1
CG -> Core: Send TX
CG <- Core: Event: Start Authz flow \n(User 1, /User2/Dir1/File1)
CG --> User2: Notification: Authz User 1 \n(/User2/Dir1/File1)
DP <- User2: Retrieve Key (/User2/Dir1/File1)
DP --> User2: Key
User2 -> User2: Decrypt Key
KS <- User2: Upload Key
KS --> User2: K_ID
CG <- User2: Do Authorize (K_ID)
CG -> Core: Send TX
Core -> Core: Generate Access Tokens
CG <- Core: Event: Authorization Granted \n(Access Tokens)
User1 <-- CG: Notification: Access Tokens
...
User1 -> DP: Query Data (Data Access Token)
DP -> Core: Verify Token
User1 <- DP: Encrypted Data
User1 -> KS: Query Key (Key Access Token)
KS -> Core: Verify Token
User1 <- KS: Key
User1 -> User1: Process Data \n(Encrypted Data, Key)
@enduml
```

It is not needed for a third-party to explicitely request access to a file or directory. Instead, any file or directory can be shared proactively by the owner of it.

```plantuml
@startuml
title Data sharing started by owner
actor "User 1" as User1
participant "Client Gateway" as CG
participant "Blockchain Core" as Core
participant "Data Provider" as DP
participant "Key Store" as KS
actor "User 2" as User2

DP <- User2: Retrieve Key (/User2/Dir1/File1)
DP --> User2: Key
User2 -> User2: Decrypt Key
KS <- User2: Upload Key
KS --> User2: K_ID
CG <- User2: Do Authorize (User1, /User2/Dir1/File1, K_ID)
CG -> Core: Send TX
Core -> Core: Generate Access Tokens
CG <- Core: Event: Authorization Granted \n(Access Tokens)
User1 <-- CG: Notification: Access Tokens
...
User1 -> DP: Query Data (Data Access Token)
DP -> Core: Verify Token
User1 <- DP: Encrypted Data
User1 -> KS: Query Key (Key Access Token)
KS -> Core: Verify Token
User1 <- KS: Key
User1 -> User1: Process Data \n(Encrypted Data, Key)
@enduml
```

### Share album/directory

In terms of data authorization flow, album or directory sharing does not differ from a single file. However, it will give access to any file within the shared directory, so main differences will reside on data accessing flow.

First of all, Mobile Client or TP App will retrieve from Key Store shared directory keyset in order to be able to decrypt all data stored on the subtree. Once it gets it, queries the Data Provider to get a list of entries on this directory: it can retrieve only file data key and file metadata or the whole file contents and then decrypt them on client side.

```plantuml
@startuml
title Read files within a shared directory
actor "User 1" as User1
participant "Client Gateway" as CG
participant "Blockchain Core" as Core
participant "Data Provider" as DP
participant "Key Store" as KS

User1 -> KS: Query Directory Keyset (Key Access Token)
KS -> Core: Verify Token
User1 <- KS: Directory Keyset
User1 -> DP: Query Directory Entries (Data Access Token)
DP -> Core: Verify Token
User1 <- DP: List of encrypted metadata of each file
User1 -> User1: Process Data \n(Encrypted Data, Key)
@enduml
```

### Revoke access to file or directory

Every user can query the Blockchain Core to see the list of file authorizations that have been granted and currently active. They can revoke access any time they want, meaning that:

1. Blockchain Core will not refresh access tokens for such authorization anymore. Therefore, neither Data Providers nor Key Stores will give access to the calling entity
2. A notification will be sent to TPApp or authorized user Mobile Client in order to immediately delete the file from shared files list
3. As a special measure for sensitive data, File Data encryption key will be changed on the next file update ("lazy revocation"). In case of a directory, the same approach will apply to every file and subdirectory involved
4. All the active authorizations corresponding to sensitive data will be updated in order to be link to the new encryption key in the Key Store.

Ideally, all data would be treated as 'sensitive data'. But it is yet to be defined if this approach is feasible for massive data sharing, so it is kept as optional.