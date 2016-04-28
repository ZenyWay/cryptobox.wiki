# Cryptobox			
## version 1.0.0
Copyright 2016 Stephane M. Catala			

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the [License](http://www.apache.org/licenses/LICENSE-2.0) for the specific language governing permissions and
Limitations under the License.	
			
## introduction			
### what is a cryptobox?		
a cryptobox is a zero-knowledge, offline-first, replicating, distributed document storage.
cryptobox runs in user-agents such as browsers, desktop, mobile or node apps..
"cryptobox allows to transparently store, retrieve, synchronize and share documents
between cryptobox user-agents in all confidentiality at the sole discretion of its user."	
			
cryptobox is a zero-knowledge open-source solution.
it is transparently specified to ensure that only the user can access the documents stored in a cryptobox.
confidentiality relies on systematic on-the-fly offline encryption of documents,
before any form of storage, replication, or sharing, anywhere off- or online.
to ensure zero-knowledge, cryptobox builds on an efficient, multi-layer encryption key scheme,
locked by both a single, simple but securely hashed password that is never stored anywhere nor transmitted online,
and a secret key unique to each authorized user-agent kept offline at all times.
this scheme ensures that only a user with access to both an authorized user-agent and to the main password
can decrypt the documents stored in the cryptobox.
it also provides the required flexibility for simple handling of access-control and document sharing.	
			
cryptobox is offline-first: documents are always available, whether user-agents are off- or online.
replication (synchronization) between user-agents runs transparently when online.
			
### content		
this document currently specifies the cryptobox administration server endpoints and corresponding cryptobox interaction.	
it provides a brief overview of the cryptobox architecture,
a review of the threat model assumptions and of the key elements of the cryptobox architecture,
and explains how these help mitigate identified threats.
it also details the procedures for registering new accounts and new user agents.
documentation of the cryptobox API is currently missing and will be added in a future version of this document.	

## architecture overview			
a cryptobox system is composed of cryptobox user-agents, a cryptobox administration server, and a CouchDB instance (or cluster)
* documents are stored offline in an in-app PouchDB instance running in the cryptobox user-agent (front-end storage)		
* the in-app PouchDB instances replicate and synchronize themselves over a backend CouchDB instance (or cluster)
* an administration server provides a thin REST API for database administration tasks on the CouchDB instance.
the cryptobox user-agents access this API for registration and management of databases.

the system is specified to ensure that user-agents have exclusive control over it.
		
| layer | user-agent data | user-agent control | network link | server |
|-------|-----------------|--------------------|--------------|--------|
| cryptobox API | reactive API | user account and user account registration and access control; management of encryption and storage layers | ↔ | thin REST API |
| encryption | openpgp | openpgp keyring | (n/a) | nodejs |
| storage & sync | PouchDB | replication | ↔ | CouchDB (*) |

(*): note that the CouchDB instance could also run on another server, or even be a cluster spread over a number of other servers
			
## threat model assumptions
### networks, email and unauthenticated user-agents are not trusted
### the administration server may be compromised
the administration server should not be trusted with access to unencrypted user data,
or unencrypted private keys enabling such access.
this greatly limits the value of hacking into the server since gains are limited to worthless, encrypted data.

nonetheless, the service owner should make best efforts to protect the server,
if not simply to mitigate DoS attacks (e.g. intruders can still interrupt the service, lock out users, etc.):
high security levels together with extremely limited gains greatly mitigate threats of intrusion.
the distributed nature of a couchDB application with data replication on multiple devices
intrinsically greatly limits gains, and thus mitigates threats, from ransomware or DoS attacks of the server.

### the client code, including any security updates, is reliably delivered over a secure TLS connection to the user-agent on the user's device
responsibility is shared between the service owner,
3rd parties such as app stores, certificate authorities, nameserver operators,
and the end user

this is arguably the weakest link in the entire system requiring particularly meticulous attention to security.
it includes the entire chain, from the development tools of source code contributors,
to the service and servers delivering the client code, to the end user.
* common secure open source development processes such as those
employed in the linux kernel development, can help mitigate threats from and to the development chain.
* trusted app and browser-extension stores provide mitigation of threats to the client code delivery.
* the user must not prevent delivery-chain related security updates from being reliably delivered to the user-agent

### the user's device and user-agents on that device are not compromised		
responsibility for the security of an end user's device and user-agents on that device is shared
between the end-user and 3rd parties involved in manufacturing and delivering the device hardware
and software running on the device.

the user should access cryptoboxes exclusively from trusted devices
running an up-to-date OS 'known to be secure' and follow best practices to keep the device secure.
additionally, users should be aware of risks from social engineering attacks which attempt to fool the user
into unknowingly enabling access to sensitive or security-relevant data.

no system can protect access to personal data from a compromised user device
>if a skilled attacker hacks into your device, he can steal your digital identity: credentials, personal data, etc.

in any case, it is highly recommended if possible to add Two-Factor Authentication (TFA) such as OTP
to online accounts depending on the security of cryptobox-based client applications.

## necessary but insufficient prerequisites supporting the threat model assumptions
### mitigation against common TLS threats: user-agent settings, certificate chain, nameserver, zero-day
only TLS connections 'known to be secure' should be accepted by servers.	
server-side TLS should build on nameservers 'known to be secure'
and an established certificate authority with a strong reputation.

to help mitigate against a compromised TLS connection to the administration server,
messages can be additionally encrypted and signed with openpgp,
where most critical for security.
to this effect, a signed server certificate is delivered to the user-agent:
* the private key of the server certificate should remain secret to the administration server.
* the server certificate should be renewed on a regular basis.
* the certificate signing key should be managed independently from the administration server
and its public counterpart should be embedded in the client code,
i.e. delivered from the trusted client code delivery chain.

### the couchDB database and its administration service should run on a dedicated secure server		

### the client code should be delivered from a trusted, separate, dedicated secure server		
e.g. from trusted app or browser extension stores	
[Service Workers](http://www.html5rocks.com/en/tutorials/service-worker/introduction)
might also provide a reliable means of delivering client code to user agents
on a first-time-trust basis, similar to the browser app store trust model.

in any case, users should be warned about the risk of running software downloaded from a server,
in particular when the software is downloaded with every access to the server.
			
## cryptobox architecture			
### openpgp	
>don't invent your own crypto, rely on established frameworks maintained by experts

leverage the dedication of the open-source community to openpgp.	
leverage the versatility of openpgp, going beyond the browser and webcrypto,
to support a wide variety of applications.

### multi-layered encryption key scheme		
in addition to double encryption of sensitive communication with the server (TLS and additional server certificate)
personal and sensitive data are additionally encrypted by specific keys,
of which the server cannot access the secret component.

#### zero-knowledge	
the implemented multi-layered key scheme ensures that only users with access to both
* an authorized user agent running on a device owned by the user
* and the secret passphrase

can successfully decrypt the sensitive key material required to access encrypted personal data.

in other words, as long as the threat model assumptions hold,
only the owner of the encrypted personal data can decrypt and access that data.
in particular, the administration server can not by any means decrypt the encrypted personal data,
regardless of its implementation and of the software it runs,
nor can any attacker gaining access to that server,
as long as the threat model assumptions hold.

#### master password (MP) and secret passphrase (SP)	
the user must never store nor share the master password (MP) with any other party,
in any form whatsoever, and must securely preserve it offline at all times.
the master password (MP) must remain the user's best kept secret.

a secret passphrase (SP) is securely hashed (PBKDF2) from the user's master password (MP).
all private keys are systematically securely encrypted offline
by authorized user agents with the same secret passphrase (SP)
hashed from the master password (MP).

both the master password (MP) and the secret passphrase (SP) are never stored
or shared online or offline, in any form whatsover.

access to sensitive key material is hence strictly limited to its unique owner,
the only user who knows the master password (MP).

#### user agent key pairs	
each authorized user agent (UA) owns a unique UA key pair (UAK).
* the public UA keys (PUAK) of authorized user agents are stored
in a dedicated UA key document in the 'agent' database of its user.
* the private UA key (SUAK) of a UA key pair (UAK) is never shared online in any form whatsoever,
and is securely stored in the owning UA's private keyring, encrypted with the secret passphrase.

UA key pairs are generated by their owning user agent when first registering.

UA key pairs can be renewed anytime by their owning user agent.
the agent renewing a key pair must delete the existing UA key document from the 'agent' database
and create a new UA key document in that database for the new key.

#### shared DB key pair	
all personal data is systematically securely encrypted offline by authorized user agents
with the private DB key (SDBK) of a shared DB key pair (DBKP).
* the public DB key (PDBK) is stored in the user's account document in the '_user' database.
* the private DB key (SDBK) is securely stored in the private keyring of each authorized user agent (UA),
securely encrypted with the secret passphrase (SP).
the private DB key (SDBK) is additionally encrypted offline
with each public UA key (PUAK) of authorized user agents
exclusively by a user agent with an encrypted copy of the private DB key (SDBK) in its keyring,
and is stored thus twice encrypted in the user's account document in the '_user' database.

the shared DB key pair (DBK) is generated at account creation
by the user agent from which the account is created.

the shared DB key pair (DBK) can be renewed at any time by any of the authorized user agents.
the user agent renewing the shared DB key pair must re-encrypt all personal data accordingly.
it must also update all 'agent' documents to share the new key with all other user agents.
renewing the shared DB key pair is useful when unregistering a user agent,
or on a regular basis (e.g. once a year) for additional security through perfect forward secrecy (PFS).

### user-agent-controlled authorization process		
authorized agents are managed in the 'agent' database	

#### DB key authentication	
in addition to its central role as encryption key for all personal data,
the private DB key (SDBK) also plays a central role as signature key
to authenticate documents in the '_user' and 'agent' databases.
only user-agents with a copy of the private DB key (SDBK) can authenticate changes
to the 'agent' database and their own user account document in the '_user' database.
neither the administration server, regardless of its implementation and of the software it runs,
nor an attacker gaining access to the server
can modify entries in the 'agent' database or user account documents without invalidating these,
as long as they do not have a copy of the private DB key (SDBK)
and the secret passphrase (SP) required to decrypt that key,
in other words, as long as the threat model assumptions hold.

thanks to the distributed nature of couchDB architectures and replication,
replay attacks are detected and overwritten during replication by user agents.

#### exclusive user-agent control	
the user agent registering a new account is the first to update and authenticate
its user account document with the private DB key (SDBK).
user agents subsequently registering for access to the account initially do not have access
to the private DB key (SDBK).
only after being authorized by a registered user agent do the newly registered user agents
receive a copy of the the private DB key (SDBK), encrypted with their public UA key (PUAK).

the authorization process is hence exclusively controlled by authorized user-agents.
the administration server merely acts as a facilitating communication channel for this process.
furthermore, since the secret passphrase (SP) is required to decrypt the private DB key (SDBK),
user-agents can only be authorized from user-agents in which the user has entered the main password (MP),
providing an additional layer of security in the authorization process.

in particular, user-agents cannot be authorized by the server,
nor by an attacker gaining access to that server,
because as long as the threat model assumptions hold,
neither the private DB key (SDBK) nor the secret passphrase (SP) are available to them.

### secure sharing between users		
the current specification supports a future extension for securely sharing personal data between users.
revoking shared access is also supported.

### thin zero-knowledge administration server api at /api/cryptobox/:version		
the server api is a thin access control layer reduced to a minimal subset of the couchDB functionality
requiring admin rights.
the server's role is intentionally limited to minimal administration of a couchDB instance,
providing a secure api for reliably setting up and deleting user accounts and databases,
and for supporting the registration of new user-agents with an existing account.

interaction with administration endpoints from a user-agent is infrequent
and does not justify setting up and managing sessions:
each security-relevant request to an administration endpoint must be authenticated.
this helps minimize the attack surface of administration endpoints.
the server implementation should accordingly properly mitigate cross-site attacks.
its minimal API facilitates implementation of such protection (CORS/XSS).

in essence, administration endpoints wrap accesses to the '_user' and 'agent' databases,
and indexed documents in these database:

| endpoint | database or document |
|---|---|
| /api/cryptobox/:version | '_user' database |
| /api/cryptobox/:version/:uuid | user document in the '_user' database indexed by uuid |
| /api/cryptobox/:version/:uuid/agent | 'agent' database of the uuid user |
| /api/cryptobox/:version/:uuid/agent/:fingerprint | document with '_id' = :fingerprint in the 'agent' database of the uuid user |

exposed access to the '_user' and 'agent' databases and its documents
through the api is limited to the bare minimum required for
registering new user agents and creating new databases and is securely controlled by the server.

zero-knowledge api: the server only ever manages encrypted personal data that it cannot decrypt.
* the encryption key scheme described in this document imposes the zero-knowledge constraint.
* personal data, including encryption keys, is always encrypted by user agents
before being transmitted over the api to the server

### PouchDB
[PouchDB](https://pouchdb.com), the javascript database that syncs.

### CouchDB settings (incomplete)		
CouchDB should be configured to hash passwords of user accounts with PBKDF2, 16 iterations.
user database passwords should be secure random strings
to keep the required PBKDF2 iteration count and hence the processing load on the server to a minimum.

| config parameter | value |
|---|---|
| httpd.require_valid_user | true |
| user_db_public | false |
| CORS.headers array | should contain “authorization” |
| TBD | TBD |