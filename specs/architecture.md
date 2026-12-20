---
title: "Encove: Architecture and Threat Model for End-to-End Encrypted Storage and Synchronization"
abbrev: "Encove Architecture"
category: info
docname: draft-ochtman-encove-architecture-latest
submissiontype: IETF
number:
date:
v: 3
keyword:
 - end-to-end encryption
 - synchronization
 - storage
 - MLS
 - federation
author:
 -
    fullname: Dirkjan Ochtman
    organization: XavaMedia
    email: dirkjan@ochtman.nl

normative:
  RFC9420:

informative:
  RFC3552:
  RFC6973:
  RFC7250:
  RFC8620:
  RFC9000:
  RFC9170:
  RFC9180:
  RFC9460:
  RFC9750:
  I-D.ietf-mls-pq-ciphersuites:
  I-D.ietf-mimi-arch:
  I-D.ietf-keytrans-architecture:
  I-D.ietf-mls-virtual-clients:
  I-D.robert-mls-slim:
  I-D.ietf-mls-partial:
  ENCOVE-PROTOCOL:
    title: "The Encove Protocol"
    author:
      - fullname: Dirkjan Ochtman
    date: 2026
    refcontent: Work in Progress
  CHUNKING:
    title: "Chunking Attacks on File Backup Services using Content-Defined Chunking"
    author:
      - fullname: Boris Alexeev
      - fullname: Colin Percival
      - fullname: Yan X Zhang
    date: 2025
    refcontent: Cryptology ePrint Archive, Paper 2025/532
    target: https://eprint.iacr.org/2025/532
  GIT:
    title: "Git Internals: Git Objects"
    author:
      - fullname: Scott Chacon
      - fullname: Ben Straub
    date: 2014
    refcontent: Pro Git, 2nd edition
    target: https://git-scm.com/book/en/v2/Git-Internals-Git-Objects
  KEYCOMMIT:
    title: "How to Abuse and Fix Authenticated Encryption Without Key Commitment"
    author:
      - fullname: Ange Albertini
      - fullname: Thai Duong
      - fullname: Shay Gueron
      - fullname: Stefan Kölbl
      - fullname: Atul Luykx
      - fullname: Sophie Schmieg
    date: 2022
    refcontent: 31st USENIX Security Symposium
  KEYHIVE:
    title: "Keyhive Lab Notebook"
    author:
      - org: Ink & Switch
    date: 2025
    target: https://www.inkandswitch.com/keyhive/notebook/
  MLE:
    title: "Message-Locked Encryption and Secure Deduplication"
    author:
      - fullname: Mihir Bellare
      - fullname: Sriram Keelveedhi
      - fullname: Thomas Ristenpart
    date: 2013
    refcontent: EUROCRYPT 2013
  PQ-MLS:
    title: "Post-quantum MLS"
    author:
      - fullname: Konrad Kohbrok
      - fullname: Raphael Robert
    date: 2026-12-10
    refcontent: Phoenix R&D
    target: https://blog.phoenixrd.com/post-quantum-mls/
  SIGNAL-GROUPS:
    title: "The Signal Private Group System and Anonymous Credentials Supporting Efficient Verifiable Encryption"
    author:
      - fullname: Melissa Chase
      - fullname: Trevor Perrin
      - fullname: Greg Zaverucha
    date: 2020
    seriesinfo:
      DOI: 10.1145/3372297.3417887
    refcontent: ACM Conference on Computer and Communications Security (CCS)
  SPQR:
    title: "Signal Protocol and Post-Quantum Ratchets"
    author:
      - org: Signal Messenger
    date: 2025-10
    target: https://signal.org/blog/spqr/
  SUNDR:
    title: "Secure Untrusted Data Repository (SUNDR)"
    author:
      - fullname: Jinyuan Li
      - fullname: Maxwell Krohn
      - fullname: David Mazières
      - fullname: Dennis Shasha
    date: 2004
    refcontent: 6th USENIX Symposium on Operating Systems Design and Implementation (OSDI)

--- abstract

Encove is a set of protocols for storing and synchronizing end-to-end
encrypted data across a person's devices, and between people and
organizations. Data is organized in collections, each shared by a
group of up to about a thousand people and stored as a git-like graph
of encrypted, content-addressed revisions. Always-online gateways
store, order, and relay this ciphertext on behalf of their users, and
federate with each other, without access to the keys needed to read
it. Group key agreement uses Messaging Layer Security (MLS), in which
each account appears as a single virtual client operated by its
devices.

This document describes the Encove architecture, the roles of its
components, the security goals it aims to achieve, and the threat
model under which those goals are evaluated. The wire protocol is
specified separately.

--- middle

# Introduction {#intro}

Most personal and organizational data, such as mail, contacts,
calendars, files, photos, and shared documents, is synchronized through
services that hold it in plaintext. Those services can read, analyze,
and disclose the data, and a breach of the service exposes it. Some
products offer end-to-end encrypted synchronization, but each uses its
own protocol, so users cannot choose a provider independently of their
client software or move between providers.

For messaging, the IETF has standardized end-to-end encrypted group key
agreement in MLS {{RFC9420}} and is working on interoperability between
messaging providers {{I-D.ietf-mimi-arch}}. Storage and synchronization
have no comparable standard. Synchronized data differs from messages
in three ways that shape the design:

* It is long-lived. A message is usually read soon after it is sent; a
  contact record or a file must stay readable for years, including by
  devices that did not exist when it was written.

* It is mutable and edited concurrently. Several devices change the
  same records, often while offline, and their changes must converge.

* It is large. A mailbox or photo library can hold millions of items
  and many gigabytes, so transfers must be incremental and should
  avoid duplication.

Encove keeps such data in collections. Each collection is one MLS
group and stores its data as a graph of encrypted revisions, much like
a git repository, and each device chooses which of its user's
collections to synchronize. Always-online gateways store and relay the
ciphertext on behalf of their users, federate with each other, and
bridge to existing protocols.

This document describes the architecture ({{overview}}), the
cryptographic design at a high level ({{crypto}}), the security goals
({{security-goals}}), the threat model ({{threat-model}}), and the
metadata that remains visible to gateways ({{metadata}}). The Encove
protocol {{ENCOVE-PROTOCOL}} specifies the wire format. Separate
documents specify record schemas for applications such as mail.

## Goals {#goals}

The architecture aims for the following:

Blind gateways:
: Gateways never have access to content, including names, subjects,
  and titles. They see only ciphertext and the metadata that storage
  and synchronization inherently require ({{metadata}}).

Verifiable from any source:
: Data is authenticated end-to-end, so any gateway, cache, or peer
  device can serve it without being trusted for integrity.

One mechanism for every sharing shape:
: The same mechanism serves one person's devices, a household, a
  team, and an organization.

Federation:
: Users of different gateways share data without any gateway gaining
  access to it.

Efficient synchronization:
: The cost of bringing a device up to date grows with the amount of
  change, not with the size of the store, and a new device can start
  from the current state without fetching its history.

Selective synchronization:
: Each device stores only the collections its user chooses for it.

Post-quantum confidentiality:
: All key agreement resists "harvest now, decrypt later" attacks from
  the first version, with a defined path to post-quantum
  authentication.

Provider independence:
: Users can move their account and data to another gateway.

## Non-Goals {#non-goals}

The following are out of scope:

* Hiding communication patterns, such as who shares data with whom and
  when, from the user's own gateway or from an adversary that observes
  the whole network. Metadata-private techniques such as mix networks
  or private information retrieval are not used.

* Replacing existing protocols on the wire. Interoperability with them
  happens through bridges at the edges ({{bridges}}).

* Server-side processing of content, such as search, filtering, or
  merging. This happens on devices or, for data arriving through a
  bridge, before encryption.

* Protecting a device that is currently compromised, or whose user is
  coerced into unlocking it, beyond the post-compromise security that
  MLS provides.

* Resisting side-channel attacks on implementations.


# Conventions and Definitions {#definitions}

{::boilerplate bcp14-tagged}

This document uses the MLS terms client, group, epoch, group context,
Proposal, Commit, external Commit, Welcome, GroupInfo, KeyPackage,
PublicMessage, and PrivateMessage as defined in {{RFC9420}}, and the
terms virtual client, emulator client, and emulation group as defined
in {{I-D.ietf-mls-virtual-clients}}. In this document, devices are the
emulator clients, each account's virtual client represents it in
collections, and the account collection is its emulation group.

Account:
: A user's identity at a gateway, addressed as `local@domain`
  ({{identity}}).

Device:
: One installation of client software, holding private keys that
  never leave it.

Gateway:
: A server that stores ciphertext and relays messages for the devices
  of its accounts, and communicates with other gateways on their
  behalf ({{federation}}).

Cove:
: A set of collections under common administration ({{hierarchy}}). A
  cove typically belongs to a household, a team, or an organization; a
  person on their own has a cove of one.

Collection:
: The unit of access, encryption, and history: one MLS group, the list
  of accounts that can access it, and a graph of revisions
  ({{access}}, {{data-model}}).

Account collection:
: A collection shared only among the devices of one account, hosted by
  the account's gateway outside any cove ({{virtual-clients}}).

Virtual client:
: The single MLS client that represents an account in every collection
  the account belongs to ({{virtual-clients}}).

Home gateway:
: The gateway that hosts a cove ({{federation}}).

Follower gateway:
: Any other gateway serving an account that is a member of the cove.

Object:
: An immutable encrypted byte string, identified by the hash of its
  ciphertext: a blob, a tree, or a revision ({{objects}}).

Blob:
: An object holding record content, or one chunk of it.

Tree:
: An object that maps names to other objects.

Revision:
: An authenticated object that records a complete state of a collection as a
  root tree, and names the revisions it was derived from as its
  parents. Revisions play the role of commits in git; this document
  avoids that term because Commit has a different meaning in MLS.

Head:
: A revision that is not a parent of any other revision.

Record:
: An application-level item, such as a mail message, a contact, or a
  file, stored in trees and blobs.

Schema:
: A specification of record types and their merge rules for one
  application.

Inbox:
: A per-account queue for items sealed to the account by senders that
  share no collection with it, and for data arriving through a bridge
  ({{inbox}}).

Bridge:
: A gateway component that translates between Encove and an existing
  protocol ({{bridges}}).


# Architecture Overview {#overview}

## Entities {#entities}

{{fig-entities}} shows the main entities. Each device connects to
exactly one gateway: the one serving its account. Gateways connect to
each other on behalf of their devices. Devices can also connect to
each other directly ({{direct}}).

~~~
+-----------+  +-----------+              +-----------+
| Device A1 |  | Device A2 |              | Device B1 |
+-----+-----+  +-----+-----+              +-----+-----+
      |              |                          |
      +------+-------+                          |
             |                                  |
     +-------+-------+                  +-------+-------+
     |   Gateway A   +------------------+   Gateway B   |
     |  example.org  |                  |  example.net  |
     +-------+-------+                  +---------------+
             |
          Bridge
             |
    existing protocol
~~~
{: #fig-entities title="Devices, Gateways, and a Bridge"}

In the terms of the MLS architecture {{RFC9750}}, gateways jointly
provide the Delivery Service: they store and distribute KeyPackages,
GroupInfo, and handshake messages, and they order Commits. They also
provide a storage service, which the MLS architecture leaves to the
application. The Authentication Service consists of account identity
keys, which certify each account's devices and its virtual client,
with bindings made verifiable through key transparency ({{identity}}).

## Coves and Collections {#hierarchy}

Encove data is organized in three levels ({{tab-levels}}): coves
contain collections, and collections contain records.

| Level | Unit of | Scale |
|---|---|---|
| Cove | Administration, hosting, quotas | One person to an organization; any number of collections |
| Collection | Access, encryption, history | One account to about a thousand |
| Record | Application data | One item, such as a message or a file |
{: #tab-levels title="Levels of Organization"}

Each cove is hosted by one home gateway. Its administrators admit
accounts as members, including accounts on other gateways, and decide
who may create collections. Cove membership determines who can be
given access to collections, which collections an account can join
without an invitation ({{access}}), and who uses the cove's resources.

The cove's membership list, including its administrators, its policy,
its home gateway, and the version of its data structures
({{agility}}), is signed by a cove administrator at each change,
starting from the account that created the cove. Each version names
the one it replaces, so devices can verify the list and treat an
earlier version as a rollback, as they do for revisions
({{security-goals}}). The first version includes a random value
chosen by the creator, and the cove is identified by the hash of that
version. The identifier is therefore unique even for coves created
with the same members, binds the cove to its creator, and does not
depend on where the cove is hosted ({{migration}}).

The list orders the cove's administrators by when they were appointed,
starting with the creator, and an administrator can remove or demote
only those appointed after it. When two versions replace the same
version, devices and gateways follow the one signed by the
administrator appointed earlier, and discard the other with every
version built on it. If one administrator signed both, they follow the
one with the lower hash and warn the user that the administrator's key
may be compromised.

Each collection's group context carries the hash of a version of the
list ({{groups}}). A Commit names the newest version its sender knows,
and never an earlier one than the Commit before it. A device or
gateway that has not seen the list before thereby learns a recent
version from the collections it joins, and rejects a list that does
not contain that version.

A collection belongs to exactly one cove. Its access list names the
member accounts that can read it and those that can write to it, all
of which must be members of the cove. {{rationale-hierarchy}} explains
why access and encryption are per collection rather than per cove.

Collections are unlisted by default: an account learns of one when it
is given access, by invitation or out of band. A collection's
administrators can instead list it in the cove's directory, which the
home gateway keeps in plaintext and every member of the cove can
browse. An entry gives the collection's name, a description, and
whether any member of the cove may join it or must ask an
administrator ({{access}}). Each entry is signed by the administrator
who listed the collection, so gateways can withhold entries but not
forge them.

Each account can access some of the collections in each cove it
belongs to, and each of its devices chooses which of those to
synchronize. The account's list of accessible collections, its private
keys, and its devices' choices are kept in its account collection,
which all its devices synchronize. {{fig-hierarchy}} shows an example.

~~~
+--------------------------------------------------------+
| Cove "household", home gateway example.org             |
|                                                        |
|  +----------------+  +----------------+  +-----------+ |
|  | Photos         |  | Alice's mail   |  | Groceries | |
|  | alice, bob     |  | alice          |  | alice,    | |
|  |                |  |                |  | bob, dana | |
|  +----------------+  +----------------+  +-----------+ |
+--------------------------------------------------------+

Account alice@example.org
  laptop synchronizes:  Photos, Alice's mail, Groceries
  phone synchronizes:   Alice's mail, Groceries
  both synchronize:     the account collection
~~~
{: #fig-hierarchy title="A Cove With Three Collections, and One Account's Devices"}

## Access and Selective Synchronization {#access}

A collection's access list assigns each member account one of three
roles:

Reader:
: Can read the collection.

Writer:
: Can also write revisions.

Administrator:
: Can also change the access list.

An access list can also open a collection to the whole cove, as a
reader or as a writer. Any member of the cove can then join without an
invitation, adding itself to the access list with an external Commit
({{groups}}).

A cove's policy can require every collection in the cove to include a
designated organizational account, as a reader or as an
administrator. This serves organizations that must retain data, or
keep access to collections when their members leave. The organizational
account is an ordinary member, so every member of a collection can see
that it has access. A collection that predates the requirement adds
the account in its next Commit that changes the access list.

A collection has at most on the order of a thousand member accounts,
the size of the largest group chats in current messengers.

Two kinds of collection serve larger audiences, with few writers and
many readers:

Public collections:
: For content meant for anyone, such as a public feed. The access list
  and the MLS group name only the collection's writers and
  administrators, and its revisions, trees, and blobs are stored
  unencrypted. Revisions are signed rather than authenticated with a
  writer key ({{signatures}}), so that readers can verify who wrote
  them and detect tampering. Readers are not members of the MLS group,
  so administrators also sign each version of the access list, which
  names the version it replaces and the time until which readers may
  rely on it, and each revision names the version under which it was
  signed. A reader accepts revisions only from writers on a version
  that is still current, and treats an earlier version than one it has
  seen as a rollback. Anyone can fetch a public collection, and
  gateways can cache and relay it freely.

Large collections:
: For a closed audience larger than a group that shares data directly,
  such as an announcement channel for a whole organization. Readers
  join the MLS group as partial members {{I-D.ietf-mls-partial}}, which
  neither download nor validate the full group state and cannot send
  Commits; writers and administrators are full members. Removing a
  reader takes effect at the next epoch, as in any other collection.
  Each reader's cost still grows with the number of Commits.

The access list and the MLS group therefore name the same accounts
({{groups}}). When an account is added to a collection, its virtual
client receives a Welcome, and the account records the collection in
its account collection. Each of its devices then chooses whether to
synchronize the collection. A device processes handshake messages and
fetches revisions only for the collections it synchronizes
({{virtual-clients}}), so a new device can start with a few
collections and add others later.

## Revisions {#data-model}

Each collection stores its data as a graph of revisions, like a git
repository {{GIT}} ({{fig-revisions}}). A revision records a complete
state of the collection as a tree of objects, and names its parent
revisions. Trees map names to other objects; blobs hold record
content. Every object, revisions included, is encrypted and named by
the hash of its ciphertext, and each tree or revision carries the keys
of the objects it references ({{objects}}).

~~~
Revision graph (arrows point to parents):

  R1 <--- R2 <--- R4 <---+
  ^                      +--- R6   head; merges R4 and R5
  +------ R3 <--- R5 <---+

State recorded by revision R6 (arrows point to children):

  R6 ---> root tree ---+---> tree ---+---> blob
                       |             +---> blob
                       +---> tree -------> blob
~~~
{: #fig-revisions title="A Revision Graph and the State One Revision Records"}

This structure has several consequences:

* Revisions share structure. A change rewrites only the trees on the
  path from the changed records to the root, and every unchanged object
  is shared with earlier revisions.

* A new device fetches the state recorded by the current heads, not
  the history that led to it. Earlier revisions can be fetched later,
  or not at all.

* Synchronization works by comparing heads. From the references in
  object headers ({{objects}}), a gateway works out which objects a
  device is missing and sends them in one exchange, as a git server
  does. A device can leave out large blobs and fetch them when needed.

* By default, writes never conflict at the gateway. A gateway accepts
  any revision from a writer whose referenced objects it holds, so
  concurrent writes produce several heads. A device that sees several
  heads merges them in its next revision, which names all of them as
  parents. Merges follow the rules of each schema, typically
  conflict-free replicated data types, and do not depend on the order
  in which changes arrived.

* A schema whose data does not merge well can instead require linear
  history. The home gateway then accepts a revision only if its parent
  is the current head, as a git server does, and a writer that loses a
  race fetches the new head and writes again. Devices treat two
  revisions with the same parent as a fork ({{malicious-gateway}}).
  Each collection's update mode, concurrent or linear, follows from
  its schema and is recorded with its access list ({{groups}}).

* History is tamper-evident. The hash of a revision covers its parents
  and its root tree, and the hash of a tree covers the objects it
  references, so authenticating a revision ({{signatures}})
  authenticates both the state it records and all history before it.

* Large data is split into chunks at content-defined boundaries, so an
  edit to a large file transfers only the chunks that changed.

* Gateways reclaim storage without reading it. A collection's
  retention policy, recorded with its access list ({{groups}}), sets
  how long revisions are kept. Gateways drop the content of older
  revisions but keep their headers, so that devices can still check
  that a state descends from the heads they remember. They keep the
  state that the remaining revisions record, and reclaim objects that
  none of them reaches.

Trees are structured so that their shape depends only on the records
they contain and a secret of the collection ({{objects}}), not on the
order of the changes that produced them. Two
devices that reach the same state therefore produce the same trees,
which keeps merges cheap and deduplication effective.

Records are encoded deterministically for the same reason: a record
always produces the same bytes. Schemas reuse existing standard data
models where they exist, such as those of JMAP {{RFC8620}}. The
concrete encodings are left to the protocol and schema documents, and
a collection moves to a new encoding or schema version as a whole
({{agility}}).

{{rationale-revisions}} explains why Encove uses a revision graph, and
why gateways accept concurrent heads by default and leave linear
history to the schema.

## Layers {#layers}

The protocol is organized in five layers ({{fig-layers}}). Gateways
terminate the transport and session layers, sequence group messages,
and store data; schemas exist only on devices.

~~~
+--------------------------------------------+
| Schemas: mail, contacts, calendar, files   |  devices only
+--------------------------------------------+
| Store: revisions, trees, blobs, inbox      |  stored and
+--------------------------------------------+  ordered by
| Group: MLS handshake messages              |  gateways
+--------------------------------------------+
| Session: device authentication             |  terminated
+--------------------------------------------+  at each hop
| Transport: QUIC                            |
+--------------------------------------------+
~~~
{: #fig-layers title="Protocol Layers"}

The transport is QUIC {{RFC9000}}, using a hybrid post-quantum key
exchange. Gateways authenticate with WebPKI certificates for their
domain. Devices authenticate to their own gateway with their device
keys, bound to the transport connection.

## Versioning and Agility {#agility}

Each layer moves to new versions of its formats and algorithms
independently, so that a cove can adopt them without a flag day:

Connections:
: Devices and gateways, and gateways among themselves, negotiate the
  protocol version and algorithms of each connection when they
  establish it.

Cove-wide data:
: The cove's signed membership list names the version of the cove's
  own data structures: the list itself, the cove's policy, and its
  directory entries ({{hierarchy}}). Cove administrators move the cove
  to a new version by signing a version of the list that names it.

Collections:
: Each collection's group context names its version: its MLS cipher
  suite, the formats and algorithms of its objects, and the version of
  its schema ({{groups}}). Administrators move a collection to a new
  version with a Commit, reinitializing its MLS group when the cipher
  suite changes. Objects carry the identifiers of the formats and
  algorithms that produced them, so revisions written under earlier
  versions remain readable.

A device writes cove-wide data or a collection only in a version it
supports, so a device that has not been updated cannot discard data
in a newer format; it can still read objects written in versions it
supports. Extension points are exercised from the first release with
reserved values, to avoid the ossification described in {{RFC9170}}.

## Gateways and Federation {#federation}

A gateway stores data for the collections its devices synchronize,
relays handshake messages and revisions, serves objects, and holds
inbox items until a device claims them. Mobile platforms stop idle
connections, so a gateway can send a wake-up through a platform push
service; the wake-up carries no cove, collection, or account
information.

Every cove has exactly one home gateway, which hosts all of the cove's
collections. For each collection, the home gateway accepts the first
valid Commit for each epoch and rejects others, and holds the
authoritative copy of the collection's objects. This follows the hub
model of the MIMI architecture {{I-D.ietf-mimi-arch}}, in which one
hub server controls each room and follower servers interact only with
the hub. The alternative to a single authority that orders Commits is
a consensus protocol between gateways; one home gateway is simpler and
keeps a cove's collections together, at the cost that it can block
membership changes ({{malicious-gateway}}).

Devices never talk to remote gateways. For a collection in a cove
hosted elsewhere, the device's gateway follows the home gateway on the
device's behalf: it subscribes to new heads, caches objects, and
relays the device's revisions and handshake messages. Remote gateways
therefore see the user's gateway, never the user's devices.

{{fig-federation}} shows a collection shared between two accounts on
different gateways.

~~~
+-----------+  +-----------+    +-----------+  +-----------+
| Alice's   |  | Alice's   |    | Bob's     |  | Bob's     |
| laptop    |  | phone     |    | laptop    |  | phone     |
+-----+-----+  +-----+-----+    +-----+-----+  +-----+-----+
      |              |                |              |
      +------+-------+                +------+-------+
             |                               |
     +-------+---------+           +---------+-------+
     | Alice's gateway |  follows  |  Bob's gateway  |
     | home of cove    +-----------+  follower       |
     +-----------------+           +-----------------+
~~~
{: #fig-federation title="A Collection Shared Across Two Gateways"}

Gateways for a domain are discovered through DNS service binding
(SVCB) records {{RFC9460}}. Gateway-to-gateway sessions use the same
protocol as device-to-gateway sessions, with WebPKI certificates on
both sides.

## Moving a Cove {#migration}

A cove moves to a new home gateway when a cove administrator signs a
version of its membership list that names the new home ({{hierarchy}}).
Gateways of members follow the new home as soon as they see that
version, and devices verify it like any other version of the list, so
the old home can neither block a move nor fake one. If administrators
disagree about a move, the one appointed earlier prevails
({{hierarchy}}).

When the old home cooperates, the new home copies the cove's objects,
fetching any it does not yet hold from the old home on demand. Each
collection is handed over at an epoch boundary: the old home stops
accepting Commits for the collection, the new home accepts the Commit
for the next epoch, and the old home forwards anything that reaches it
late. Revisions keep flowing throughout, and Commits pause only for the
handover, so members need not coordinate downtime.

When the old home does not cooperate, for example because it has
failed or refuses Commits, administrators move the cove without it.
The new home rebuilds the cove's data from what devices and gateways
of members still hold; data that only the old home held is lost, so
clients can warn about collections that no device synchronizes in
full. Until every member's gateway has seen the move, the old home may
still accept Commits, forking a collection's epochs. Devices that
followed the old home rejoin the collection on the new home with an
external Commit ({{groups}}).

## Direct Device Connections {#direct}

Two devices that synchronize the same collection can connect directly,
on a local network or across network address translators using address
candidates exchanged through their gateways. Both ends authenticate
with raw public keys {{RFC7250}} and serve each other only data from
collections they share. Devices of the same account use their device
keys; devices of different accounts use their accounts' virtual client
keys, so that neither learns which of the other's devices it is
talking to.

Because revisions are authenticated end to end and objects are
content-addressed, data
received from a peer is as trustworthy as data received from a
gateway. Direct connections reduce latency and gateway bandwidth; the
order of Commits still comes from the home gateway.

## Inbox and Sealed Delivery {#inbox}

Some data reaches an account from outside any collection it shares
with the sender: invitations to collections, data from users who share
no collection with the account, and data arriving through a bridge.
Such items are sealed with HPKE {{RFC9180}} to the account's ingest key
and placed in the account's inbox. The ingest key is signed by the
account's identity key ({{identity}}), so a gateway cannot substitute
it.

The private ingest key is kept in the account collection, so any of
the account's devices can open the inbox. A device that opens an item
files it into the appropriate collection and acknowledges it, after
which the gateway deletes it. The ingest key is replaced whenever a
device is removed from the account, and at regular intervals. Devices
delete an earlier private ingest key from the account collection once
the items sealed to it have been filed, so that a device compromised
later opens fewer of the items a gateway may have kept.

## Bridges {#bridges}

A bridge connects Encove to an existing protocol, so that Encove users
can exchange data with users of that protocol. This document does not
specify any particular bridge.

Data that arrives through a bridge is plaintext to the receiving
gateway. The gateway performs any processing that requires plaintext,
such as authenticating the sender or filtering unwanted content, seals
the result to the recipient account's ingest key, places it in the
inbox, and discards the plaintext. It authenticates the sealed item
with a key that the account's devices share with it for this purpose,
so that devices can tell an item their gateway accepted through a
bridge from one that another sender sealed to resemble it. Ingress is
the last point at which any server can process the content.

Data sent to a recipient outside Encove leaves through a bridge in
plaintext. Between Encove users, the sending device seals data itself,
so no gateway sees it in plaintext.

For bridged data, Encove therefore protects stored data but not data
in transit through the gateway, and users trust their gateway to
discard plaintext after ingress ({{trust-assumptions}}).


# Cryptographic Design {#crypto}

This section gives an overview of the cryptographic design. The Encove
protocol {{ENCOVE-PROTOCOL}} specifies it in detail.

## Identity and Authentication {#identity}

Each account has an identity key, which signs the account's device
list and certifies its virtual client's signature key. Each device has
its own signature key, which its MLS credential in the account
collection binds to the account; in other collections, the account
appears only as its virtual client. Private identity, device, and
virtual client keys are held only by the account's devices, never by a
gateway.

The private identity key is kept in the account collection, where
every device of the account can use it. It is therefore replaced
whenever a device is removed from the account: the remaining devices
create a new identity key in the account collection's new epoch, which
the removed device cannot read, and sign it with the key it replaces.
An account's identity is thus a chain of keys, and a party that knows
one of them follows the chain to the current one. A removed device
still holds the earlier private key and can sign a successor of its
own, but only as a second successor to a key whose successor is
already published. Transparency logs accept one successor for each
key, and anyone who has seen the real successor rejects another.

A device that wants to add another account to a collection fetches
that account's identity key and a KeyPackage for its virtual client
through its own gateway. Either gateway on that path could substitute
keys. Key transparency {{I-D.ietf-keytrans-architecture}} makes such
substitution detectable.

Each gateway operates a transparency log for the identity keys and
device lists of its accounts, or delegates its operation, so that
hosted providers can share one log. A log names its witnesses:
parties independent of its operator, each of which co-signs a tree
head only if it is consistent with the tree heads it signed before.
Clients and gateways can refuse a log whose witnesses they do not
consider independent. By default, devices:

* accept a tree head only with the co-signatures of the log's
  witnesses, whether the log is their own gateway's or another's;

* verify an inclusion proof for every identity key and device list
  they fetch;

* monitor the log for changes to their own account's identity key and
  device list;

* check that each tree head they see is consistent with the ones they
  saw before; and

* exchange the tree heads they have seen with other members of the
  collections they share, inside the encrypted collection data.

The last check lets accounts that share a collection detect a gateway
that shows them different views of its log. It does not cover the
first time an account is added: if a gateway substitutes a key then,
the adding account shares the collection with the impostor, not with
the account it meant to add, and their views are never compared.
Witnesses cover that case, because a gateway can show two views only
if a witness signs both. Out-of-band comparison of key fingerprints
remains available as a backstop.

## Group Key Agreement {#groups}

Each collection is one MLS group, with one leaf per member account:
its virtual client ({{virtual-clients}}). An administrator adds an
account with a Commit and a Welcome, using a KeyPackage that the
account's devices publish through its gateway. An account whose
devices no longer hold the group's state rejoins with an external
Commit, using a GroupInfo that members publish through the home
gateway, and removes its earlier leaf in the same Commit. A member of
the cove joins a collection open to the cove the same way, adding
itself to the access list. Members and gateways accept a Commit only
if every leaf belongs to an account on the access list, and every
account on the access list is a member of the cove and the list meets
the cove's policy ({{hierarchy}}, {{access}}).

An entry in an access list, like an entry in a cove's membership list,
names an account by its address together with its identity key at the
time the entry was made. Members and gateways accept a leaf for that
account, including one added by an external Commit, only if its
credential is certified by that identity key or by a later key in the
account's chain ({{identity}}). A gateway that presents another key
for a member's address is therefore refused, not merely detected, and
so is a provider that gives the address to someone else. Key
transparency protects what remains: the first time an account is
added.

When an account is removed from the cove, the next Commit in each of
its collections removes it from the access list, whoever sends that
Commit. The cove's membership list authorizes the removal, so the
sender need not be an administrator.

Removing an account from the access list removes its leaf and moves
the group to a new epoch with fresh secrets. Devices joining or
leaving an account do not change the membership of its collections
({{virtual-clients}}).

The access list, together with the collection's update mode and
retention policy ({{data-model}}), history policy ({{history}}), and
version ({{agility}}), is carried in an
extension of the MLS group context, so all members agree on them, and
changing them is a Commit like any other. Members and gateways accept such a Commit only from an
administrator. The group context also carries the hash of a version of
the cove's membership list ({{hierarchy}}), which any Commit can
advance.

Commits are sent as PublicMessage, so gateways can validate them,
choose the first valid Commit of each epoch, and enforce access to
stored objects. This exposes each collection's access list to the
gateways involved, but not which devices act for each account
({{metadata}}). {{rationale-public}} explains this choice.

Encove uses MLS for key agreement and membership only. Collection data
is not sent as MLS application messages, which would tie its
readability to the epoch in which it was sent, while synchronized data
must remain readable by future devices. It is stored as objects,
encrypted under longer-lived keys derived from MLS ({{history}}).

## Virtual Clients {#virtual-clients}

Each account appears in collections as one virtual client
{{I-D.ietf-mls-virtual-clients}}, which its devices operate jointly.
The account collection's MLS group is the emulation group: devices
derive the virtual client's secrets from it, so any device of the
account can act as the virtual client. Other members, and gateways
other than the account's own, see one leaf per account; they cannot
tell which device acted, or how many devices the account has.

The virtual clients draft expects every emulator client to process
every group. Encove instead lets a device process the handshake
messages of only the collections it synchronizes, so that a phone does
not track every collection its user can access. The account's devices
share the work instead:

* Devices that track a collection periodically write a snapshot of the
  virtual client's state for it, including the storage keys of each
  epoch, to the account collection.

* A device that starts synchronizing a collection loads the latest
  snapshot and replays the Commits since then, which the home gateway
  retains for a limited period. Only if the snapshot is older than
  that does the device rejoin the collection with an external Commit
  ({{groups}}).

* Clients ensure that at least one device of the account, typically
  one that is often online, tracks every collection, and warn the user
  if none does. Otherwise, under history from joining ({{history}}),
  the account could lose access to records written while no device
  tracked the collection.

Adding a device to an account is a Commit in the account collection
only. Removing one takes more work: the remaining devices remove it
from the account collection, update the virtual client's leaf in every
collection the account belongs to (rejoining those whose state no
remaining device holds), and replace the account's identity key
({{identity}}) and the KeyPackages the account has published. Until
those updates are complete, the removed device can still read new data
in the collections not yet updated.

The account's gateway hosts the account collection, so it validates
changes to an account's devices against its signed device list, just
as home gateways validate changes to a collection's membership against
its access list.

## Account Recovery {#recovery}

An account recovers from losing its devices through recovery devices:
entries in its signed device list whose keys are normally kept offline.
Whenever the account collection moves to a new epoch, the device that
sends the Commit seals the new storage key to each recovery device
with HPKE {{RFC9180}}, and the account's gateway keeps the result.

Recovering means bringing a recovery device online. It opens the
latest sealed storage key and, because account collections use full
history ({{history}}), can then read the whole account collection,
which holds the account's identity key and the keys and state of all
its collections. Because it is on the device list, it then rejoins the
account collection with an external Commit, so the account keeps its
identity and its data.

The key of a recovery device is therefore a long-term decryption key
for the whole account: with the sealed storage keys, which the gateway
holds, it opens everything the account can read, including data
written after the recovery device was enrolled.

A recovery device can take several forms:

Recovery code:
: A key derived from a high-entropy code that the user stores
  offline, for example on paper or in a password manager. Clients
  should offer one when an account is created.

Social recovery:
: A key split among contacts of the user, a threshold of whom must
  cooperate to reconstruct it.

Organizational recovery:
: A key held by a cove's organizational account ({{access}}). A cove's
  policy can require it of every member account, and the cove's
  administrators then admit, and keep, only accounts whose device list
  includes it.

Clients present every recovery device to the user explicitly: who
holds it, and that it can act as the account. A recovery device is
enrolled only with the user's confirmation on an existing device, and
a cove that requires organizational recovery says so before the user
joins it. Organizational recovery lets the organization act as the
account wherever the account is a member, including in other coves, so
clients advise the user to join such a cove with an account used for
it alone. Since device lists are in the transparency log ({{identity}}),
a recovery device added without the user's knowledge is detected like
any other new device.

## Large MLS Objects {#slim}

Post-quantum cipher suites make MLS key material large: in a group of
a thousand members, a key update grows from about 1.5&nbsp;kB with
traditional algorithms to about 31.6&nbsp;kB with post-quantum
confidentiality and authentication {{PQ-MLS}}. Collections therefore
use SlimMLS {{I-D.robert-mls-slim}}, which replaces public keys,
credentials, HPKE ciphertexts, and many signatures in MLS structures
with typed hash references, and saves one signature in Commits that do
not change the sender's signature key.

Encove's gateways are well placed to resolve these references. They
already track each collection's ratchet tree, because Commits are sent
as PublicMessage, and they already store content-addressed objects. A
gateway stores the large MLS objects of each collection alongside its
other objects, and sends each device only what it lacks: the HPKE
ciphertext addressed to it in a Commit, and the public keys it needs
in order to encrypt. A device that joins needs only the public keys it
is likely to encrypt to; references to the others are enough to
confirm agreement on the group's state. Devices check every object
against its reference before using it.

For a device catching up on one key update from every member of a
thousand-member group, SlimMLS reduces the download from about
31.6&nbsp;MB to about 5.1&nbsp;MB {{PQ-MLS}}.

## Storage Keys and History {#history}

In each epoch, devices derive a storage key from the MLS exporter. A
revision is encrypted under the storage key of the epoch in which it
was written, and its cleartext header names that epoch. Trees and
blobs are encrypted under their own keys, which their parent objects
carry ({{objects}}). Decrypting the newest revision therefore gives
access to the current state of the collection, subject to the history
policy.

A history policy set per collection decides what new members can read:

Full history:
: When the collection moves to a new epoch, the next revision carries
  the previous epoch's storage key, wrapped under the new one, so the
  current storage key unlocks every earlier revision. New members can
  read the current state and all retained revisions. This suits a
  shared archive or mailbox.

History from joining:
: Storage keys of earlier epochs are not passed on, and the keys for
  records are wrapped under the storage key of the epoch in which they
  were written, so a new member can read only records written after it
  joined. It still reads the trees of the current state, and so learns
  how many earlier records there are and the names under which they
  are stored. A record that changes after the member joined is written
  under the current storage key, along with any earlier state that its
  merge rules keep. This suits chat.

Each schema names a default history policy; where it does not, the
default is history from joining, which exposes less to a member added
in error or through a compromised administrator. Administrators can
choose either policy when they create a collection, and change it
later; the policy is recorded with the access list ({{groups}}).
Switching to full history makes earlier records readable to new
members only as far as the administrator making the switch can read
them, since it works by wrapping the earlier storage keys that
administrator holds under the current one. Switching to history from
joining affects only members added after the switch.

Stored data has no forward secrecy against current members:
compromising a current member's keys exposes all history that member
can access. This is inherent to synchronized storage, where every new
device must be able to read old data. MLS still provides
post-compromise security for data written after a compromised device
is removed or updates its keys.

## Object Keys and Deduplication {#objects}

Every tree and blob is encrypted under its own key, which the tree or
revision that references it carries. Changing membership therefore
never requires re-encrypting objects: a new member reaches every
object key through the revisions it can decrypt.

Object keys are derived from a per-collection deduplication secret and
the hash of the plaintext, a keyed form of message-locked encryption
{{MLE}}. Identical content within one collection produces the same
object and is stored once; identical content in different collections
produces unrelated objects. The deduplication secret is replaced when
a member is removed, so a removed member cannot recognize content added
later. Under history from joining ({{history}}), it is also replaced
when a member is added, so that a new member cannot use it to test
guesses about records written before it joined.

Each object key encrypts exactly one plaintext. The authenticated
encryption algorithm used for objects MUST be key-committing
{{KEYCOMMIT}}, so that a malicious member cannot construct one
ciphertext that decrypts to different content under different keys.

Objects are padded to a small set of sizes before encryption, so that
their sizes reveal only a few bits of information about their content.

Chunk boundaries and the shape of trees ({{data-model}}) are computed
with a secret of the collection. Otherwise the sizes of a file's
chunks would let a gateway recognize known content, and the shape of a
tree would let it test guesses of record names. The functions that use
the secret MUST NOT let it be recovered from the sizes and shapes that
gateways observe {{CHUNKING}}.

Each object has a cleartext header with its type and the hashes of the
objects it references. Gateways use these headers to work out what to
send and what to reclaim. They reveal the shape of the graph, but no
names or keys ({{metadata}}, {{rationale-revisions}}).

## Authenticity of Revisions {#signatures}

Revisions are authenticated with a symmetric key that only writers
hold, not with signatures. Each collection has a writer secret, known
to the virtual clients of its writers and administrators. In each
epoch, the writer key is derived from the writer secret and the MLS
exporter, so it changes with every epoch and is unknown to readers. A
revision names the account that wrote it and carries a message
authentication code under the writer key of the epoch it names.
Devices accept a revision only if this code is valid.

An administrator replaces the writer secret in every Commit that
removes a writer from the collection or takes away its writer role,
and sends the new one to each remaining writer encrypted to that
writer's leaf in the same Commit; new writers receive the current
writer secret the same way. A writer replaces it likewise in the
Commit that updates its leaf after one of its devices was removed
({{virtual-clients}}). Accounts that leave the collection, and devices
removed from an account, cannot derive later exporter secrets, so they
lose the writer key through MLS; replacing the writer secret as well
keeps them from passing it to a reader, who knows the exporter.

An account that joins or rejoins as a writer with an external Commit
({{groups}}) cannot receive the writer secret in that Commit. The
first writer or administrator to process it sends the secret,
encrypted to the new leaf, in a Commit of its own. Until then the
account can read but not write.

Gateways cannot check these codes. Instead, once per epoch, a writer's
virtual client signs a write authorization that names the collection,
the epoch, and the account's gateway. That gateway presents it to the
home gateway with the revisions the account writes in that epoch. The
home gateway accepts the authorization from no other gateway, and
checks it against the access list before storing revisions. This
keeps non-writers from consuming storage, but devices do not rely on
it: a reader cannot write, even with the help of a malicious gateway.

Members therefore know that a revision was written by a writer of the
collection, and which account it names, but writers can attribute a
revision to another writer, and a revision proves nothing to anyone
outside the collection ({{rationale-deniability}}). The risk that
writers impersonate each other grows with their number. Schemas that
need attribution among many writers, or non-repudiation, can
additionally require a signature on each revision, as public
collections do ({{access}}).

A write authorization does show anyone who holds it that the account
was writing to the collection in that epoch, though not what it wrote.

## Closing Epochs {#epochs}

The keys of an epoch stay with everyone who held them, including
accounts and devices that have since been removed. Two rules keep
those keys from being used once the epoch has ended:

* Every Commit names the heads that its sender has seen. A device
  accepts a revision that names an earlier epoch only if it is one of
  the heads named by the Commit that ended that epoch, or an ancestor
  of one. It rejects any other revision for that epoch, even though
  the revision's authentication code is valid.

* A device writes revisions only in the newest epoch it knows. Before
  it uploads revisions that it wrote while offline, it processes the
  Commits it missed and writes those revisions again in the current
  epoch. The home gateway accepts revisions only for the current
  epoch.

A removed member, or a device removed from an account, therefore
cannot add revisions to a collection by naming an epoch whose keys it
still holds. A Commit whose sender had not seen every head costs a
second write, by the author of each revision it missed or by another
writer that had already received it, but loses no data.

A gateway can still keep a writer in an earlier epoch, whose storage
key a removed member holds, by withholding Commits from it. This lasts
until the writer learns of a Commit from the gateway or from another
device ({{direct}}).

## Post-Quantum Security {#pq}

Encove protects both confidentiality and authentication against a
future quantum computer from the start:

* The transport uses a hybrid post-quantum key exchange.

* Collections use MLS cipher suites with a hybrid post-quantum key
  encapsulation mechanism and post-quantum signatures
  {{I-D.ietf-mls-pq-ciphersuites}}.

* Sealed delivery uses HPKE with a hybrid post-quantum KEM.

* Every signature, in MLS and outside it, uses a post-quantum
  signature algorithm.

* Symmetric keys and hashes are 256 bits.

Post-quantum keys and signatures are large, so Encove keeps them off
the common path. Virtual clients and SlimMLS keep MLS groups and
messages small ({{virtual-clients}}, {{slim}}), and revisions, the
most frequent objects, are authenticated with symmetric keys, so a
writer signs once per epoch rather than once per revision
({{signatures}}). Signatures remain on objects that change rarely:
device lists, cove membership lists, directory entries, and log tree
heads.


# Security Goals {#security-goals}

Encove aims to provide the following properties. {{threat-model}}
describes the adversaries against which they are evaluated.

Confidentiality:
: Record content, including names, subjects, titles, and the structure
  of records, is readable only by member devices of the collection,
  subject to its history policy ({{history}}).

Integrity and authenticity:
: Every revision is verifiably written by an account with the writer
  role, and any modification of a revision or of an object it
  references is detected, regardless of which party served it.
  Attribution to a particular writer relies on writers not
  impersonating each other ({{signatures}}).

Deniability:
: A revision does not prove to anyone outside its collection which
  account wrote it.

Access control:
: Only accounts on a collection's access list can be members of its
  MLS group, only revisions from writers are accepted, and only
  administrators can change the access list. Member devices enforce
  these rules themselves, so they hold against a malicious gateway.

Membership agreement:
: All members agree on the access list and the membership of a
  collection in each epoch, as provided by MLS. Members can verify
  that each leaf belongs to the account it claims, and each account's
  devices agree on which devices operate its virtual client.

Post-compromise security:
: After a compromised device is removed from its account, and the
  account has updated its leaf in a collection, the attacker cannot
  read data written to that collection afterwards or write data as
  the account. The same holds after a device that is no longer
  compromised updates its keys in the account collection and the
  account's leaf in that collection.

Fork and rollback detection:
: Each device remembers the heads it has seen. A gateway cannot show a
  device an earlier state without detection, because the heads the
  device remembers must be ancestors of any state it is shown. A
  gateway can withhold revisions from some devices, but once one of
  those devices receives a revision that descends from a withheld one,
  the gateway must supply the withheld revision or be detected.
  Devices that exchange revisions, directly or through another
  gateway, therefore detect a fork. This is fork consistency in the
  sense of {{SUNDR}}. Devices include the heads they remember in the
  snapshots they write to the account collection
  ({{virtual-clients}}), so that a device new to a collection starts
  from what the account's other devices have seen.

Bounded metadata:
: Gateways learn only the metadata listed in {{metadata}}.

Encove does not aim to provide forward secrecy for stored data against
current members ({{history}}), or availability against a gateway that
refuses service ({{malicious-gateway}}).


# Threat Model {#threat-model}

This section describes the adversaries against which the security
goals are evaluated. Threats that Encove does not address are listed
in {{non-goals}}.

## Adversaries {#adversaries}

Network attacker:
: Controls the network between all parties, but cannot break the
  cryptographic algorithms.

Honest-but-curious gateway:
: Follows the protocol but records everything it sees.

Malicious gateway:
: Deviates from the protocol arbitrarily. This includes the user's own
  gateway, the home gateway of a cove, and any follower gateway, as
  well as an attacker who has compromised one of them or obtained a
  certificate for its domain.

Cove administrator:
: Admits accounts to a cove and sets its policy, without necessarily
  being a member of its collections.

Malicious member:
: An account on a collection's access list, in any role ({{access}}),
  or one of its devices.

Removed member:
: A former member of a collection, which keeps all keys and data it
  obtained while it was a member, and may collude with a gateway.

Compromised device:
: An attacker who has obtained the state of a member device,
  temporarily or persistently, and with it the ability to operate the
  account's virtual client ({{virtual-clients}}).

External sender:
: Anyone who can send items to an account's inbox, through sealed
  delivery or through a bridge.

Future quantum adversary:
: Records traffic and stored ciphertext today, in order to break
  traditional public-key cryptography once a cryptographically
  relevant quantum computer exists.

{{tab-threats}} lists what each adversary can and cannot do;
{{malicious-gateway}} gives the details for gateways.

| Adversary | Can | Cannot |
|---|---|---|
| Network attacker | Observe who communicates, when, and how much; drop, delay, replay, and inject packets | Read or modify any protocol data |
| Honest-but-curious gateway | Learn metadata ({{metadata}}) | Learn content |
| Malicious gateway | Deny service; delete data; withhold revisions; block Commits; substitute keys | Read or forge data; grant access; roll back or fork undetected; hide key substitution |
| Cove administrator | Admit accounts, including its own; set cove policy, including a required organizational account or organizational recovery that it controls ({{access}}, {{recovery}}); join collections open to the cove | Gain access to a collection unseen: the organizational account appears on access lists, and organizational recovery on each member's device list |
| Malicious member | Read what the history policy allows; write revisions as a writer, attributing them to any writer; grant access as an administrator | Write revisions as a reader; erase history within the retention period; give members different plaintexts for one object |
| Removed member | Keep data it already had | Read data written after removal; recognize new deduplicated content |
| Compromised device | Act as its account in every collection while compromised | Read data written after its removal and the account's leaf updates |
| External sender | Fill the inbox; send unwanted or malicious content | Read anything in the account |
| Future quantum adversary | Nothing beyond a classical adversary, if the post-quantum algorithms hold | Decrypt recorded traffic or stored data; impersonate devices |
{: #tab-threats title="Adversary Capabilities"}

## Malicious Gateways {#malicious-gateway}

A malicious gateway can:

* deny service, delay or drop messages, withhold the MLS objects a
  device needs to process a message, or delete stored data;

* withhold revisions from some devices, showing different devices
  different states of a collection;

* decide which of several concurrent Commits takes effect, or refuse
  all of them, including a Commit that removes a compromised account
  or updates an account's leaf after one of its devices was removed;

* in a collection with linear history, decide which of several
  concurrent revisions is accepted, or reject all of them;

* substitute identity keys or device lists when other accounts look
  them up; and

* observe the metadata in {{metadata}}.

A malicious gateway cannot:

* read revisions, trees, blobs, or inbox items, or derive any key that
  protects them;

* create, modify, or reorder revisions or other objects without
  detection;

* add an account to an access list or a leaf to an MLS group, since
  that requires a Commit from an administrator, or an external Commit
  from an account on the list or, for a collection open to the cove,
  from a member of the cove;

* add a device to an account's signed device list, or an account to
  a cove's signed membership list;

* show a device an earlier state than one it has seen without
  detection; or

* hide a fork from devices that exchange revisions with each other.

Key substitution is detected through key transparency ({{identity}}).
Withholding, forks, and rollbacks are detected as described under fork
and rollback detection in {{security-goals}}. A gateway that refuses
Commits blocks membership changes; devices detect this when their
Commit is not accepted, and the remedy is to move the cove to another
home gateway ({{migration}}).

## Trust Assumptions {#trust-assumptions}

The security goals rely on the following assumptions:

* The client software on member devices is not malicious. Encove
  cannot protect data from the software that decrypts it.

* For data arriving through a bridge, the receiving gateway discards
  the plaintext after sealing it. Users cannot verify this.

* The cryptographic algorithms in use are secure, and the hybrid
  constructions remain secure if either of their components is.

* Users or their devices verify the identity key of an account when
  they first add it, either through key transparency or out of band.


# Metadata Visible to Gateways {#metadata}

{{tab-metadata}} lists what gateways can observe.

| Data | Visible to gateways | Reason |
|---|---|---|
| Record content, files, message bodies | No, except in public collections | Encrypted under keys only devices hold |
| Names of unlisted collections and of records; subjects; titles | No | Inside encrypted trees |
| Members of each cove | Home gateway and gateways of members | Needed to enforce cove policy and to follow moves |
| Names and descriptions of listed collections | Home gateway and gateways of members | Cove directory |
| Access list of each collection, with roles | Home gateway and gateways of members | Needed to enforce access and validate Commits |
| Accounts that follow a public collection | Gateways involved in fetching it | They fetch it on those accounts' behalf |
| An account's devices, and which collections each synchronizes | The account's own gateway | It serves those devices; others see one virtual client per account |
| Account that wrote each revision | Yes | Needed to enforce write access |
| Shape of the revision graph and of trees | Yes | Needed for synchronization and reclamation |
| Number, timing, type, and padded size of objects | Yes | Inherent to storing and synchronizing data |
| Repeated content within one collection | Yes | Deduplication; no linkage across collections |
| Data arriving through a bridge | Briefly, at ingress | The bridged protocol delivers plaintext |
| Device IP addresses | Own gateway only | Remote gateways see only the user's gateway |
{: #tab-metadata title="Metadata Visible to Gateways"}

Platform push services additionally learn when a gateway wakes a
device, but not why.


# Operational Considerations {#operational}

Cove hosting:
: A household or a small team can share a cove on a hosted gateway; an
  organization can run its own gateway for its cove.

Abuse handling:
: Gateways cannot inspect content after ingress. Abuse controls rely
  on quotas, rate limits, sender authentication at bridge ingress, and
  account-level reputation.

Storage accounting:
: Quotas are measured in padded sizes, and include the large MLS
  objects that gateways store for each collection ({{slim}}).

Virtual client KeyPackages:
: An account's gateway stores KeyPackages for the account's virtual
  client, and deletes outstanding ones when a device is removed from
  the account.

Backups and restores:
: Backups contain only ciphertext. Restoring a backup can roll a
  collection back to an earlier state, which devices detect as a
  rollback. Devices then send the gateway the revisions and objects it
  no longer holds, using the same exchange as for new revisions.

Account migration:
: An account can move to another gateway by publishing new discovery
  records and transferring its ciphertext.

Self-hosting:
: Running a gateway requires a domain, a WebPKI certificate for it,
  and DNS records for discovery, comparable to running a web server,
  and a transparency log with witnesses, whose operation can be
  delegated ({{identity}}).


# Security Considerations {#security-considerations}

This entire document is about security; {{security-goals}} and
{{threat-model}} describe the goals and the threat model, in the
spirit of {{RFC3552}}. This section collects residual risks.

Stored data has no forward secrecy against current members
({{history}}); history from joining and retention limits reduce the
amount of data that a single compromised device exposes.

A writer can replace a collection's state with arbitrary content.
Earlier revisions remain available for the retention period, so
clients can show what changed and restore an earlier state.

An organizational account required by a cove's policy ({{access}})
can read every collection in the cove, so its compromise exposes all
of them; where the cove also requires organizational recovery
({{recovery}}), it can act as any member account. Organizations should
operate it on few, hardened devices.

Partial members of a large collection ({{access}}) authenticate only
part of its group state, and depend on full members to keep them up to
date {{I-D.ietf-mls-partial}}.

Each recovery device can act as the account ({{recovery}}), so an
account is only as safe as the weakest of its recovery devices. Since
the gateway holds the sealed storage keys, only the entropy of a
recovery code protects the account from its gateway. An
account that loses all its devices and has no recovery device loses
its identity key and all data that only it could read.

A gateway can prevent post-compromise recovery for a collection by
refusing the Commit that would provide it ({{malicious-gateway}}).
Clients SHOULD warn users when such a Commit is not accepted within a
reasonable time.

An account's devices trust each other fully: a compromised device can
act as the account in each of its collections until it has been
removed and the account's leaf there updated ({{virtual-clients}}).

Forward secrecy for a collection is bounded by the slowest device that
synchronizes it. Devices that skip a collection's handshake messages
hold none of its epoch secrets beyond the snapshots in the account
collection ({{virtual-clients}}), so they do not hold back its forward
secrecy.

With SlimMLS, MLS structures bind large objects through hash
references, so the binding is only as strong as the hash function's
collision resistance. A gateway that withholds the objects a device
needs has the same effect as dropping the message, which a malicious
gateway can do anyway.

Deduplication reveals to gateways when the same content is stored
twice within one collection. Collections where this matters can
disable deduplication at the cost of storage.

A removed member that colludes with a gateway can tell which of the
objects it knew are still referenced, and therefore which records
changed after its removal, but not how they changed. It also still
knows the secret that shapes chunks and trees ({{objects}}).

Content written by other members, and content arriving through
bridges, is untrusted input to the parsers on every device.


# Privacy Considerations

Following {{RFC6973}}, the main privacy risks are surveillance and
correlation through the metadata in {{tab-metadata}}. Across many
coves, cove membership and access lists reveal part of a user's social
graph to the gateways involved, and the shape of a collection's
revision graph reveals something about its size and activity
({{rationale-revisions}}).

Two exposures are to parties other than gateways:

* Direct device connections reveal device IP addresses to the peer
  device. Implementations should let users restrict direct connections,
  for example to their own devices.

* Depending on its design, a key transparency log may reveal which
  accounts exist.

Encove reduces exposure by encrypting all names inside trees, padding
object sizes, sending push wake-ups without identifiers, and keeping
devices out of contact with remote gateways.


# IANA Considerations

This document has no IANA actions.


--- back

# Design Rationale {#rationale}

## Coves and Collections {#rationale-hierarchy}

Access and encryption are per collection, not per cove, because the
cost of MLS operations and the exposure from a compromised member both
grow with the size of a group. Most data is shared among a few people:
a household's photos, a project team's files, a group chat. Keeping
each MLS group to the people who share one collection bounds those
costs, while a cove can still grow to an organization with many
collections. Removing someone from one collection does not rekey the
others.

Coves belong to groups of people, such as a household or a team,
rather than to individual accounts. Shared collections then belong to
the group rather than to the member who created them, so they survive
any one member leaving, and the group has one place for
administration, hosting, and quotas. With a cove per account instead,
a team's shared collections would live in one member's cove and depend
on that member's account. A person who shares nothing has a cove of
one, so the simplest case costs nothing extra.

The cove directory ({{hierarchy}}) lets members of a larger cove find
collections they may join, such as an organization's channels or
shared folders. It is kept in plaintext rather than in a collection
because it must reach every member of the cove, which can be more
accounts than a collection holds. The cost is that listed names and
descriptions are visible to gateways, so listing is opt-in and most
collections stay unlisted. Opening a collection to the whole cove has
a related cost: the collection is exposed to every member of the cove,
including members admitted later, so it suits data that is not
sensitive within the cove. Cove membership is signed by cove
administrators so that a home gateway cannot admit an account of its
own and join such collections ({{malicious-gateway}}).

## Virtual Clients {#rationale-virtual-clients}

With one leaf per device, a collection's MLS group grows with the
number of devices of all its members, and every device added to or
removed from an account is a Commit in each of its collections, which
other members see. With one virtual client per account, a group is as
large as its access list, device changes stay within the account
collection, and other members see only that the account updated its
leaf. With post-quantum key material, smaller groups also make joining
and catching up much cheaper.

The costs are that an account's devices trust each other fully, that
removing a device requires an update in every collection, and that
Encove departs from the virtual clients draft by letting devices skip
collections they do not synchronize. Without that departure, a phone
would process handshake messages for every collection its user can
access, including large archives it never stores.

## Membership Visible to Gateways {#rationale-public}

RFC 9420 recommends sending handshake messages as PrivateMessage unless
the Delivery Service needs to examine them. Encove's gateways do, for
the checks described in {{groups}} and {{virtual-clients}}, and MLS
sends external Commits as PublicMessage in any case. Encove therefore
sends Commits as PublicMessage, with credentials that name accounts.

Hiding membership from gateways would also hide less than it appears
to, because a gateway learns the memberships of the accounts it serves
from their traffic. Three alternatives were considered. Sending
Commits as PrivateMessage would give up those checks.
Per-collection pseudonyms would keep checks on signatures and roles,
but gateways could no longer check that access lists name only cove
members, or that a leaf belongs to the account it claims. The
Signal Private Group System {{SIGNAL-GROUPS}}, in which the server
stores encrypted membership entries and members prove in zero
knowledge that they match one, would also require PrivateMessage
Commits, and its anonymous credentials are not post-quantum.

## Revision Graph {#rationale-revisions}

Encove stores each collection as a graph of snapshots, as git does,
rather than as one append-only log of changes per device. Snapshots let
a new device start from the current state without replaying or
compacting history. Comparing heads tells two parties what differs.
The hash graph provides integrity, history, and merging through one
mechanism.

Concurrent heads are the default because, with up to a thousand
writers, serialized updates would make writers retry under contention,
which is costly on mobile networks, and no one could write while the
home gateway is unreachable. The price is that devices merge, and merge
revisions add to the history.

Linear history ({{data-model}}) is for data that does not merge well,
such as a binary file edited on two devices, or a value that must be
read and updated atomically. Only the schema knows whether its data is
of that kind, so the schema makes the choice, and the store layer is
otherwise unaffected. Schemas that allow concurrent heads handle
conflicts their merge rules cannot resolve within the data, typically
by keeping every concurrent value and letting the user choose.

The main cost of the graph is metadata. Gateways see its shape in order
to synchronize and reclaim objects ({{metadata}}): how many objects
each tree holds and how deep it is, which objects each revision
changes, and which revisions merge concurrent heads. Combined with
timing, this can indicate, for example, roughly how many records a
collection holds and how active its writers are, but not what the
records contain or what they are called.

Encove accepts this cost deliberately. Without cleartext references,
a gateway could not tell which objects a device is missing, so devices
would traverse the graph themselves, with a round trip for each level
of a tree instead of one exchange, which on mobile networks makes
synchronizing a large collection noticeably slower. Gateways also could
not tell which objects remain reachable, so reclaiming storage would
need leases that devices renew, and data would linger until every lease
expired, including leases held by devices that have gone offline.
Padding object sizes and encrypting all names inside trees limit what
the shape reveals.

## Deniable Revisions {#rationale-deniability}

Signing every revision would give non-repudiation: anyone holding a
revision could prove which account wrote it. That is useful for some
records, but harmful when a mailbox or chat leaks, and post-quantum
signatures would add several kilobytes to every write, many of which
are smaller than that. Authenticating revisions with a key that only
writers hold keeps readers from writing and keeps revisions small and
deniable. Its cost is that writers can impersonate each other within a
collection. A symmetric key cannot provide both deniability and
attribution among writers; Encove chooses deniability, and lets schemas
that need non-repudiation require signatures.


# Relationship to Other Work {#related}

MLS and MIMI:
: Encove uses MLS {{RFC9420}} with two extensions that keep
  post-quantum groups small, virtual clients
  {{I-D.ietf-mls-virtual-clients}} and SlimMLS {{I-D.robert-mls-slim}},
  uses partial MLS {{I-D.ietf-mls-partial}} for large collections,
  and borrows the hub model of MIMI {{I-D.ietf-mimi-arch}} for
  ordering. It adds a storage layer and keys that outlive epochs.

Git:
: Encove's data model follows git's object model {{GIT}}: blobs, trees,
  and commits (here, revisions), named by their hashes. Unlike in git,
  every object is encrypted, references between objects carry
  decryption keys, and servers see only the list of references in each
  object's cleartext header.

JMAP:
: JMAP {{RFC8620}} defines data models for mail, contacts, and
  calendars that Encove schemas may reuse. JMAP itself assumes a server
  with access to plaintext.

Keyhive and Beelay:
: Ink & Switch's Keyhive project {{KEYHIVE}} provides access control
  and synchronization for end-to-end encrypted local-first documents,
  and is the closest prior work. Encove differs in using MLS and in
  relying on federated always-online gateways.

Signal:
: Signal introduced post-quantum key agreement in phases, first for
  session setup and later for the ratchet {{SPQR}}, while keeping
  authentication traditional. Encove adopts post-quantum
  authentication from the start ({{pq}}), and shares Signal's
  preference for deniability ({{rationale-deniability}}).


# Open Issues {#open-issues}

Dependencies and analysis:
: Encove depends on three MLS extensions that are still drafts. If one
  of them does not mature, collections can fall back as follows
  ({{agility}}):

  * Virtual clients {{I-D.ietf-mls-virtual-clients}}, a working group
    draft: without it, collections have one leaf per device, so groups
    grow with the number of devices, other members see each account's
    devices change, and post-quantum costs grow accordingly.

  * SlimMLS {{I-D.robert-mls-slim}}, an individual draft that has not
    been formally analyzed: without it, MLS messages are larger.

  * Partial MLS {{I-D.ietf-mls-partial}}, a working group draft that
    needs revision: without it, large collections are limited to the
    size of other collections; public collections are unaffected.

  How partial members combine with virtual clients and SlimMLS has not
  been analyzed. Neither have the following mechanisms specific to
  Encove: writer keys derived from a writer secret and the MLS
  exporter ({{signatures}}); the closing of epochs by naming heads in
  Commits ({{epochs}}); the chain of identity keys ({{identity}}); the
  handover of a virtual client's state through snapshots
  ({{virtual-clients}}); storage keys sealed to recovery devices
  ({{recovery}}); the cove's signed membership list, including the
  precedence of administrators and moves that fork epochs
  ({{hierarchy}}, {{migration}}); and the exchange of transparency log
  tree heads within collections ({{identity}}).


# Acknowledgments
{:numbered="false"}

TODO acknowledge.
