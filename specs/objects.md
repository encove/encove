---
title: "Encove: Objects and Revisions"
abbrev: "Encove Objects"
category: std
docname: draft-ochtman-encove-objects-latest
submissiontype: IETF
number:
date:
v: 3
keyword:
 - end-to-end encryption
 - synchronization
 - storage
 - content-addressed storage
author:
 -
    fullname: Dirkjan Ochtman
    organization: XavaMedia
    email: dirkjan@ochtman.nl

normative:
  RFC8446:
  RFC9420:

informative:
  ENCOVE-ARCH:
    title: "Encove: Architecture and Threat Model for End-to-End Encrypted Storage and Synchronization"
    author:
      - fullname: Dirkjan Ochtman
    date: 2026
    refcontent: Work in Progress
  ENCOVE-GROUPS:
    title: "Encove: Collection Groups"
    author:
      - fullname: Dirkjan Ochtman
    date: 2026
    refcontent: Work in Progress
  ENCOVE-SYNC:
    title: "Encove: Synchronization Protocol"
    author:
      - fullname: Dirkjan Ochtman
    date: 2026
    refcontent: Work in Progress
  FASTCDC:
    title: "FastCDC: A Fast and Efficient Content-Defined Chunking Approach for Data Deduplication"
    author:
      - fullname: Wen Xia
      - fullname: Yukun Zhou
      - fullname: Hong Jiang
      - fullname: Dan Feng
      - fullname: Yu Hua
      - fullname: Yuchong Hu
      - fullname: Yucheng Zhang
      - fullname: Qing Liu
    date: 2016
    refcontent: USENIX Annual Technical Conference
  MST:
    title: "Merkle Search Trees: Efficient State-Based CRDTs in Open Networks"
    author:
      - fullname: Alex Auvolat
      - fullname: François Taïani
    date: 2019
    refcontent: 38th Symposium on Reliable Distributed Systems (SRDS)

--- abstract

Encove stores the data of each collection as a graph of immutable,
encrypted, content-addressed objects: blobs hold content, trees map
keys to values, and revisions record a complete state of the
collection together with the revisions it was derived from. This
document specifies the format of these objects, how they are
encrypted and authenticated, how trees and large values are
structured so that equal states produce equal objects, and the rules
that devices and gateways apply to the revision graph. It is
independent of how objects are transferred and of the application
data they hold.

--- middle

# Introduction {#intro}

The Encove architecture {{ENCOVE-ARCH}} organizes data in collections.
Each collection is one MLS group {{RFC9420}} and one graph of
revisions. This document specifies the store layer of that
architecture: everything that is written once, kept for years, and
verified by whoever reads it, regardless of which gateway, cache, or
peer device supplied it.

The document covers:

* the encoding of objects, and how they are identified, encrypted, and
  padded ({{objects}});

* how values of any size are stored, and how trees are built so that
  their shape depends only on their content ({{trees}});

* revisions, and how they are encrypted and authenticated
  ({{revisions}});

* the rules for the revision graph: heads, merging, linear history,
  and the detection of forks and rollbacks ({{graph}});

* history policies and retention ({{history}}); and

* what a schema has to define in order to store an application's
  records in a collection ({{schemas}}).

Three things are specified elsewhere. The keys that this document
takes as inputs come from each collection's MLS group, as specified in
{{ENCOVE-GROUPS}}. The exchange of objects between devices and
gateways is specified in {{ENCOVE-SYNC}}. Record types and their merge
rules are specified by one schema document per application.

Nothing in this document depends on a particular schema, and an
implementation of it can be tested without a network or an MLS group,
by supplying the inputs listed in {{inputs}} directly.


# Conventions and Definitions {#definitions}

{::boilerplate bcp14-tagged}

This document uses the terms account, device, gateway, home gateway,
collection, object, blob, tree, revision, head, record, and schema as
defined in {{ENCOVE-ARCH}}, and the term epoch as defined in
{{RFC9420}}. It additionally uses the following terms:

Format:
: A 16-bit identifier that selects the version of the structures in
  this document together with an object suite ({{suites}}).

Object identifier:
: The hash of an object's complete encoding.

Reference:
: An object identifier that appears in the cleartext header of another
  object.

Map:
: An ordered set of entries, each with a unique key and a value,
  stored as one or more tree objects.

Node:
: The content of one tree object: part of a map, or part of the list
  of chunks of a large value.

Value:
: What a map stores under a key: bytes, or another map.

## Presentation Language {#notation}

Structures are defined in the TLS presentation language (Section 3 of
{{RFC8446}}), with the variable-length vector headers defined in
Section 2.1.2 of {{RFC9420}}, written `<V>`.

Every structure in this document has exactly one valid encoding.
Decoders MUST reject vector lengths that are not minimally encoded,
values outside the ranges defined here, and bytes that follow the end
of a structure.


# Overview {#overview}

A collection's data consists of objects of three types
({{fig-overview}}). A revision names its parent revisions and one
tree, the root of the collection's state. Trees store maps from keys
to values. Small values are stored inside the tree that holds their
key; larger ones are stored as blobs, and the largest as a sequence of
blobs.

~~~
           parent
 revision ------> revision ------> ...
    |
    | root
    v
  tree ---+---> tree ---+---> blob
          |             +---> blob
          +---> tree -------> tree ---+---> blob     a large value,
                                      +---> blob     stored in chunks
~~~
{: #fig-overview title="Objects and the References Between Them"}

Each object has a cleartext header that lists the objects it
references, followed by an encrypted body. Gateways read headers only:
they can tell which objects a revision reaches, without learning any
key, name, or content. The body of a tree holds, for each object it
references, the key needed to decrypt that object. Holding the key of
one revision therefore gives access to the whole state that the
revision records.

## Inputs {#inputs}

This document takes the following as inputs. {{ENCOVE-GROUPS}}
specifies how the members of a collection agree on each of them.

| Input | Changes | Used for |
|---|---|---|
| `format` | When administrators move the collection to a new version | Selecting structures and algorithms ({{suites}}) |
| `storage_key[e]` | Every epoch | Encrypting revisions ({{revision-protection}}) and sealing values ({{sealed}}) |
| `writer_key[e]` | Every epoch | Authenticating revisions ({{revision-auth}}) |
| Role of each account in epoch `e` | With the access list | Accepting revisions ({{validation}}) |
| `rotation_epoch` | When a member is removed, or added under history from joining | Replacing the deduplication secret ({{dedup}}) |
| Update mode | With the schema | Concurrent or linear history ({{graph}}) |
| History policy | When administrators change it | Sealing values ({{history}}) |
| Retention period | When administrators change it | Reclaiming storage ({{retention}}) |
{: #tab-inputs title="Inputs from the Collection's Group"}

Two further secrets are carried in the revisions themselves
({{revision-content}}), because members that join later need them and
cannot derive them from MLS:

Shape secret:
: Chosen at random when the collection is created, and never changed.
  It keys the functions that decide where trees and large values are
  split ({{maps}}, {{chunks}}).

Deduplication secret:
: Keys the derivation of object keys ({{protection}}), and is replaced
  as described in {{dedup}}.


# Object Suites {#suites}

A format identifies the version of the structures in this document
and an object suite. An object suite consists of:

* A hash function `Hash`, with output length `Nh`.

* A key derivation function, used through `Derive` as defined below,
  producing keys of length `Nk`.

* An authenticated encryption algorithm `AEAD`, with key length `Nk`.
  It MUST be key-committing: it must be infeasible to find one
  ciphertext that decrypts successfully under two different keys.

* A message authentication code `MAC`, with key length `Nk` and output
  length `Nm`.

* The parameters in {{tab-params}}.

`Derive` separates the uses of a secret by label:

~~~ tls-presentation
struct {
    opaque label<V>;
    opaque context<V>;
} DeriveInfo;

Derive(secret, label, context) =
    KDF(secret, DeriveInfo, Nk)
~~~

where `label` is the string "Encove 1 " followed by the label given
at each use, and `KDF` expands `secret` to `Nk` bytes using the
encoded `DeriveInfo`.

| Parameter | Meaning |
|---|---|
| `KEY_MAX` | Greatest length of a key in a map |
| `INLINE_MAX` | Greatest length of a value stored inside a node |
| `CHUNK_MIN`, `CHUNK_AVG`, `CHUNK_MAX` | Least, expected, and greatest length of a chunk |
| `FANOUT_BITS` | Base-2 logarithm of the expected number of items in a node |
| `PadLen(n)` | The padded length for content of `n` bytes |
{: #tab-params title="Parameters of an Object Suite"}

No structure in this document has optional parts or extension fields.
Any change to a structure, an algorithm, or a parameter is a new
format ({{versioning}}).


# Objects {#objects}

## Encoding {#encoding}

~~~ tls-presentation
enum {
    reserved(0),
    blob(1),
    tree(2),
    revision(3),
    (255)
} ObjectType;

opaque ObjectID[Nh];

struct {
    uint16 format;
    ObjectType type;
    select (Object.type) {
        case blob:     struct {};
        case tree:     ObjectID children<V>;
        case revision: RevisionHeader revision;
    };
    opaque body<V>;
    select (Object.type) {
        case blob:     struct {};
        case tree:     struct {};
        case revision: RevisionAuth auth;
    };
} Object;
~~~

The fields before `body` are the object's header. `RevisionHeader` and
`RevisionAuth` are defined in {{revisions}}.

An object's identifier is the hash of its encoding:

~~~
ObjectID = Hash(Object)
~~~

The references of an object are the identifiers in its header: none
for a blob, `children` for a tree, and the parents and root of a
revision. In a tree, `children` MUST be in increasing order, compared
as byte strings, and MUST NOT contain duplicates. The body refers to
children by their position in this list, so the order of `children`
reveals nothing about the order of the keys in the tree.

Objects are immutable. An object whose encoding does not hash to the
identifier by which it was requested MUST be discarded.

## Padding {#padding}

Before encryption, the content of an object is padded:

~~~ tls-presentation
struct {
    opaque content<V>;
    opaque zeros[PadLen(n) - n];
} Padded;
~~~

where `n` is the length of the encoded `content` field, including its
length header. `PadLen` maps every length to one of a small set of
sizes, so that the size of an object reveals only a few bits about its
content. After decryption, a device MUST check that the padding has
the length `PadLen` requires and consists of zero bytes.

## Protection of Blobs and Trees {#protection}

A blob or tree is encrypted under a key derived from its own header
and content, so that equal content produces equal objects:

~~~
object_key = Derive(dedup_secret, "object", Hash(header || content))
body       = AEAD.Seal(object_key, nonce, header, Padded)
~~~

`header` is the encoding of the object's header, and `nonce` consists
of zero bytes: each object key encrypts exactly one plaintext, because
it is derived from that plaintext.

The key of an object is not stored in the object. It is carried by
the tree or revision that references the object:

~~~ tls-presentation
struct {
    uint32 child;
    opaque key[Nk];
} Ref;
~~~

In a tree, `child` is an index into the `children` of the tree's
header. A revision has a single child, its root, and carries only the
key ({{revision-content}}).

Every entry of `children` MUST be named by at least one `Ref` in the
body, and every `Ref` MUST name an entry of `children`. A device that
decrypts a tree for which this does not hold MUST treat the tree as
invalid. A writer therefore cannot make gateways keep or send objects
that the tree does not use.

## Replacing the Deduplication Secret {#dedup}

Every revision carries the deduplication secret that the objects it
adds were encrypted under, and the epoch that secret belongs to
({{revision-content}}):

~~~
dedup_secret = Derive(storage_key[dedup_epoch], "dedup", "")
~~~

A device writing a revision uses the secret of its parent with the
greatest `dedup_epoch`, unless that epoch is lower than the
collection's `rotation_epoch`. In that case it uses the secret of the
`rotation_epoch` if it holds that epoch's storage key, and that of its
current epoch otherwise.

The `rotation_epoch` advances when a member is removed, so that a
removed member cannot recognize content added later. Under the history
policy "history from joining" it also advances when a member is added,
so that a new member cannot test guesses about content it is not
allowed to read ({{sealed}}).

Objects encrypted under an earlier secret remain valid, and are not
re-encrypted. Content that is stored again after the secret was
replaced produces a new object.

## Public Collections {#public}

In a public collection, bodies are not encrypted: the body of a blob,
tree, or revision is its content, without padding. Public collections
use formats whose object suite has `Nk` equal to zero, so that every
`key` field is empty, and their revisions are signed
({{revision-auth}}).


# Values and Trees {#trees}

## Values {#values}

A map stores a value under each key:

~~~ tls-presentation
enum {
    reserved(0),
    inline(1),
    blob(2),
    chunks(3),
    map(4),
    sealed(5),
    (255)
} ValueType;

struct {
    ValueType type;
    select (Value.type) {
        case inline: opaque data<V>;
        case blob:   Ref blob;
        case chunks: uint64 length;
                     Ref list;
        case map:    Ref root;
        case sealed: SealedValue sealed;
    };
} Value;
~~~

A value is either a byte string or a map. For a byte string, its
length decides how it is stored, so that equal byte strings are
always stored the same way:

* A byte string of at most `INLINE_MAX` bytes is stored as `inline`.

* A longer one is split into chunks ({{chunks}}). If this yields a
  single chunk, the value is stored as `blob`, referring to a blob
  whose content is the byte string.

* Otherwise the value is stored as `chunks`: `length` is the length of
  the byte string, and `list` refers to the root node of its chunk
  list.

A value of type `map` refers to the root node of another map. Schemas
use nested maps to group records, so that a group can be moved,
copied, or compared as a whole.

A value of type `sealed` wraps one of the three byte string forms, as
described in {{sealed}}.

## Nodes {#nodes}

The content of a tree object is a node:

~~~ tls-presentation
enum {
    reserved(0),
    map(1),
    list(2),
    (255)
} NodeType;

struct {
    opaque key<V>;
    Value value;
} Entry;

struct {
    opaque last_key<V>;
    Ref node;
} Branch;

struct {
    uint64 length;
    Ref target;
} Span;

struct {
    NodeType type;
    uint8 level;
    select (Node.type) {
        case map:
            select (Node.level) {
                case 0:  Entry entries<V>;
                default: Branch branches<V>;
            };
        case list:
            Span spans<V>;
    };
} Node;
~~~

Gateways cannot tell map nodes from list nodes, or the nodes of one
map from those of a map nested inside it.

## Maps {#maps}

A map is a set of entries with distinct keys. A key is a byte string
of 1 to `KEY_MAX` bytes. Keys are ordered as byte strings: the first
differing byte decides, and a key that is a prefix of another comes
first.

A map is stored as a search tree whose shape is a function of its set
of keys, in the manner of a Merkle search tree {{MST}}. Each key has a
rank:

~~~
shape_key = Derive(shape_secret, "map", "")
rank(key) = floor(LeadingZeroBits(MAC(shape_key, key)) / FANOUT_BITS)
~~~

The nodes of a map are then determined as follows:

1. The entries, in key order, are divided into level 0 nodes. A node
   ends after each entry whose key has a rank of at least 1, and after
   the last entry.

2. For each level `n` greater than 0, there is one branch for every
   node at level `n - 1`, in order. Its `last_key` is the greatest key
   in that node or below it. The branches are divided into level `n`
   nodes. A node ends after each branch whose `last_key` has a rank of
   at least `n + 1`, and after the last branch.

3. The first level that consists of a single node is the root. The map
   has no nodes above it.

A map without entries is a single level 0 node without entries.

Because the rank depends on a secret, parties outside the collection
cannot choose keys that degrade the tree. Because it depends only on
the key, changing a value never moves the boundary between nodes, and
inserting or deleting an entry changes one node per level, plus at
most one neighbor.

A device that reads a node MUST check that its keys are in order, that
they fall within the range its parent's branches imply, and that the
node ends where the rules above require. It MUST treat a map that
fails these checks as invalid. This guarantees that two members who
hold the same map hold the same objects, and that a lookup that does
not find a key proves the key is absent.

## Large Values {#chunks}

A byte string longer than `INLINE_MAX` is split into chunks at
positions chosen by a rolling hash over its content {{FASTCDC}}, keyed
with:

~~~
chunk_key = Derive(shape_secret, "chunk", "")
~~~

Every chunk is at least `CHUNK_MIN` bytes long, except the last, and
at most `CHUNK_MAX`. Inserting or removing bytes changes the chunks
around the edit and leaves the others as they were. Keying the hash
keeps chunk lengths from identifying known content across collections.
The object suite specifies the rolling hash exactly, since devices
that split the same bytes differently would store them twice.

Each chunk is a blob. The chunk list is a tree of nodes of type
`list`. At level 0, each span refers to a chunk and gives its length.
At higher levels, each span refers to a list node one level down and
gives the total length of the chunks below it, so a reader can seek to
any offset. Spans are divided into nodes as branches are in a map
({{maps}}), with the rank computed over the identifier of the object a
span refers to:

~~~
rank(span) = floor(LeadingZeroBits(MAC(chunk_key, id)) / FANOUT_BITS)
~~~


# Revisions {#revisions}

## Header {#revision-header}

~~~ tls-presentation
struct {
    uint64 epoch;
    ObjectID parents<V>;
    ObjectID root;
    opaque salt[Nh];
} RevisionHeader;
~~~

`epoch`:
: The epoch of the collection's MLS group in which the revision was
  written.

`parents`:
: The revisions this one was derived from, in increasing order and
  without duplicates. It is empty only in the first revision of a
  collection.

`root`:
: The root node of the map that holds the collection's state.

`salt`:
: A value that is different for every revision written in an epoch,
  chosen at random.

## Content {#revision-content}

~~~ tls-presentation
struct {
    uint64 epoch;
    opaque storage_key[Nk];
} EpochKey;

struct {
    opaque root_key[Nk];
    opaque author<V>;
    uint64 time;
    opaque shape_secret[Nk];
    uint64 dedup_epoch;
    opaque dedup_secret[Nk];
    EpochKey earlier_keys<V>;
    opaque annotation<V>;
} RevisionContent;
~~~

`root_key`:
: The key of the root node.

`author`:
: The account that wrote the revision, as it is named on the
  collection's access list.

`time`:
: When the revision was written, according to the writing device, in
  milliseconds since 1970-01-01T00:00:00Z. Devices display it but MUST
  NOT rely on it for ordering.

`shape_secret`:
: The collection's shape secret ({{inputs}}). The first revision of a
  collection sets it; every other revision MUST repeat the value of
  its parents.

`dedup_epoch`, `dedup_secret`:
: The deduplication secret in use, and its epoch ({{dedup}}).

`earlier_keys`:
: Storage keys of earlier epochs, as required by the history policy
  ({{history}}), in increasing order of epoch.

`annotation`:
: Data that the schema attaches to a revision, such as a description
  of the change. It is empty unless the schema defines it.

## Protection {#revision-protection}

A revision is encrypted under a key derived from the storage key of
its epoch and its salt:

~~~
revision_key = Derive(storage_key[epoch], "revision", salt)
body         = AEAD.Seal(revision_key, nonce, header, Padded)
~~~

`header` is the encoding of the object's header, `Padded` holds the
encoded `RevisionContent`, and `nonce` consists of zero bytes.

## Authentication {#revision-auth}

~~~ tls-presentation
enum {
    reserved(0),
    mac(1),
    signature(2),
    mac_and_signature(3),
    (255)
} AuthType;

struct {
    AuthType type;
    select (RevisionAuth.type) {
        case mac:
            opaque mac[Nm];
        case signature:
            opaque signature<V>;
        case mac_and_signature:
            opaque mac[Nm];
            opaque signature<V>;
    };
} RevisionAuth;
~~~

The `mac` is computed with the writer key of the revision's epoch,
over the encoding of the object up to and including `body`:

~~~
mac = MAC(writer_key[epoch], header || body)
~~~

The `signature` covers the same bytes and is made with the signature
key of the author's virtual client in the revision's epoch, using
`SignWithLabel` (Section 5.1.2 of {{RFC9420}}) with the label "Encove
Revision".

Revisions use `mac`, except that revisions of public collections use
`signature`, and revisions of collections whose schema requires
non-repudiation use `mac_and_signature`. {{ENCOVE-ARCH}} explains this
choice.

Because the identifier of a revision covers its header, and the
header names the revision's parents and root, authenticating a
revision authenticates every object it reaches.


# The Revision Graph {#graph}

## Validation {#validation}

A device MUST check the following before it accepts a revision as a
head of a collection:

1. The format is the collection's current format, or one of its
   earlier formats ({{versioning}}).

2. The epoch is not greater than the device's current epoch, and not
   lower than the epoch of any parent.

3. The body decrypts, and the padding is valid ({{padding}}).

4. The authentication is of the type the collection requires. The
   `mac`, if the device holds the writer key of the revision's epoch,
   and the `signature`, if present, are valid.

5. The author held the writer or administrator role in the revision's
   epoch.

6. If the epoch is lower than the device's current epoch, the author
   holds the writer or administrator role in the current epoch as
   well.

7. The shape secret equals that of every parent, and the
   deduplication secret follows {{dedup}}.

8. In a collection with linear history, the revision has exactly one
   parent, or none if it is the collection's first.

A device does not repeat checks 4 to 6 for the ancestors of a revision
it has accepted. They are authenticated through the identifiers that
lead to them from the accepted revision, and were vouched for by its
author.

Check 6 keeps an account that has lost the writer role from adding
revisions under the writer key of an epoch in which it still had the
role. To avoid losing work to this check, a device MUST process the
Commits it has received before it writes, and writes revisions in its
current epoch. A device that prepared revisions while offline writes
them again in its current epoch before sending them; the trees and
blobs they refer to stay as they are.

A home gateway cannot decrypt revisions or check their `mac`. It MUST
check, before storing a revision, that:

1. it supports the revision's format, and the header is well-formed;

2. it holds every object the revision references, and every object
   those objects reference;

3. the revision's epoch is the collection's current epoch;

4. the account presenting the revision is authorized to write in that
   epoch, as specified in {{ENCOVE-SYNC}}; and

5. in a collection with linear history, the revision's single parent
   is the collection's current head.

## Heads and Merging {#merging}

A head is a revision that is not a parent of any other revision the
device has accepted. In a collection with concurrent history, a device
that holds several heads and has writer access merges them, by writing
a revision that names all of them as parents.

The state of the merged revision is computed map by map, starting at
the root. Let `base` be the state of the most recent common ancestor
of two heads, and `left` and `right` the states of the heads:

* Subtrees whose root node has the same identifier in two of the
  three states are equal, and are not compared further.

* A key whose value is the same in `left` and `right`, or absent from
  both, keeps that outcome.

* A key that differs between `base` and exactly one head takes the
  outcome of that head: an entry that one head added, changed, or
  deleted is added, changed, or deleted.

* A key that both heads changed in different ways is resolved by the
  merge rule that the schema defines for the record ({{schemas}}). If
  both values are maps, the merge continues inside them.

Merge rules MUST be deterministic, and MUST give the same result
whichever head is taken as `left`, and in whichever order more than
two heads are merged. Two devices that merge the same heads then
produce the same root node, and a later merge of their two revisions
changes nothing.

A device that cannot read a value that a merge rule needs
({{sealed}}) MUST NOT merge those heads. It leaves them for a device
that can.

## Linear History {#linear}

In a collection with linear history, every revision has at most one
parent, and the home gateway accepts a revision only if its parent is
the current head ({{validation}}). A writer whose revision is refused
fetches the new head, applies its change to that state, and writes
again.

Two revisions with the same parent are evidence of a fork
({{forks}}).

## Forks and Rollbacks {#forks}

For each collection it synchronizes, a device MUST keep the
identifiers of the heads it has accepted, in storage that survives
restarts.

When a device learns of new heads, from any source, it MUST check that
every head it has kept is one of the new heads or an ancestor of one,
by following `parents` from the new heads. If one is not, the source
has shown the device an earlier or a divergent state. The device MUST
NOT replace its state with the one shown, and SHOULD report the event
to the user and to the other devices of its account.

Because this check requires the revisions between the old heads and
the new ones, gateways keep revisions for at least as long as
{{retention}} requires.


# History and Retention {#history}

## Full History {#full-history}

Under the history policy "full history", values are not sealed. A
member that can decrypt a head can read the whole state it records.

To make earlier revisions readable as well, every revision carries, in
`earlier_keys`, the storage key of each epoch that is lower than its
own and is named by one of its parents. A member that follows
`parents` from a head therefore obtains the key of every revision it
reaches.

## History from Joining {#sealed}

Under the history policy "history from joining", `earlier_keys` MUST
be empty, and every byte string value is sealed under the storage key
of the epoch in which it was written:

~~~ tls-presentation
struct {
    uint64 epoch;
    opaque salt[Nm];
    opaque ciphertext<V>;
} SealedValue;
~~~

~~~
salt_key   = Derive(storage_key[epoch], "seal salt", "")
salt       = MAC(salt_key, key || inner)
seal_key   = Derive(storage_key[epoch], "seal", salt)
ciphertext = AEAD.Seal(seal_key, nonce, key, inner)
~~~

`inner` is the encoding of a `Value` of type `inline`, `blob`, or
`chunks`, `key` is the key of the entry that holds the value, and
`nonce` consists of zero bytes. After decryption, a device MUST check
that `salt` has the value given above.

A member that joined after `epoch` does not hold its storage key. It
can see that the entry exists, and its key, but cannot read its value.
It copies the entry unchanged into the revisions it writes.

Values of type `map` are not sealed, so that every member can
navigate the collection's state. Schemas for collections that use this
policy SHOULD NOT put sensitive information in keys.

## Retention {#retention}

A collection's retention period sets how long revisions are kept
after they stop being heads. A gateway MAY delete a revision once it
has not been a head for longer than the retention period. It then
reclaims every object that no remaining revision reaches, by following
references from the remaining revisions.

A gateway MUST NOT delete a head, or an object that a head reaches.

Deleting a revision leaves its children with a parent that can no
longer be fetched. Devices MUST accept this for revisions older than
the retention period, and treat such a parent as the end of the
available history.


# Schemas {#schemas}

A schema defines how one application's records are stored in a
collection. This document places the following requirements on it. A
schema MUST define:

* its identifier and version, which the collection's group context
  names ({{ENCOVE-GROUPS}});

* the layout of the root map: which keys it holds, which of them hold
  nested maps, and how the key of each record is formed;

* for each record type, a deterministic encoding of the record as a
  byte string, so that equal records produce equal values;

* whether collections that use it have concurrent or linear history;

* for concurrent history, a merge rule for each record type that meets
  the requirements of {{merging}};

* its default history policy; and

* the content of the revision's `annotation`, if it uses one.

A schema can spread one record over several entries, for example to
keep a small part that changes often apart from a large part that does
not. Each entry is then merged, sealed, and deduplicated on its own.

Since the order of keys is the only order a map provides, schemas form
keys so that the entries an application reads together are adjacent.


# Versioning {#versioning}

The `format` of an object identifies everything a device needs in
order to parse and decrypt it. A collection's group context names its
current format ({{ENCOVE-GROUPS}}). Devices write objects only in the
current format. They continue to read objects in the collection's
earlier formats.

An object can reference objects written in an earlier format,
provided that both formats have the same `Nh` and `Nk`. A collection
that moves to a format in which either differs is written out again in
full under the new format.

Devices and gateways MUST reject objects in formats they do not
support. A gateway that does not support a collection's format cannot
host or follow the collection.


# Security Considerations {#security-considerations}

The security goals and threat model of {{ENCOVE-ARCH}} apply. This
section collects considerations specific to the object format.

Convergent encryption:
: Object keys are derived from content, so a party that holds the
  deduplication secret can test whether an object holds content it
  guesses. All parties that hold the secret are members that the
  history policy allows to read that content, provided the secret is
  replaced as {{dedup}} requires.

Nonce reuse:
: Every use of `AEAD` in this document uses a zero nonce with a key
  that is used once: object keys and seal keys are derived from the
  plaintext and its associated data, and revision keys from a random
  salt. A device that reuses a revision salt within an epoch exposes
  the two revisions involved.

Key commitment:
: Because `AEAD` is key-committing, a writer cannot produce one object
  that decrypts to different content for different members.

Canonical form:
: The checks on padding ({{padding}}), references ({{protection}}),
  and the shape of maps ({{maps}}) ensure that a state has exactly one
  representation. Without them, a writer could hide entries from
  lookups, or cause members to disagree about a state while agreeing
  on its identifier.

Malicious writers:
: A writer can replace the state of a collection with arbitrary
  content, and can construct maps with very large nodes by searching
  for keys of low rank. Devices SHOULD limit the size of the objects
  they accept.

Readers and revision authenticity:
: The `mac` on a revision is made with a key that readers do not hold,
  so a reader cannot verify it. See {{open-issues}}.

Untrusted input:
: Every object is untrusted input until its identifier, decryption,
  and structure have been checked, and record content remains
  untrusted input to the schema's decoder after that.


# IANA Considerations

This document will request registries for formats and object suites.
The details are to be determined.


--- back

# Open Issues {#open-issues}

Structure encoding:
: This draft encodes objects in the TLS presentation language with the
  vector headers of MLS, which every implementation needs for MLS
  anyway. A compact positional encoding with its own variable-length
  integers is the main alternative. Record encodings are a separate
  choice, left to schemas.

Revision authenticity for readers:
: Readers hold storage keys but not writer keys. They cannot verify a
  revision's `mac`, and they hold everything needed to encrypt a
  revision. A reader that colludes with a gateway can therefore show
  forged revisions to other readers, though not to writers. Closing
  this gap needs a mechanism that readers can verify but not produce,
  at an acceptable size.

Ancestry across the retention period:
: A device that returns after more than the retention period holds
  heads whose descendants the gateway has deleted. It cannot check
  that the current heads descend from them ({{forks}}), and it cannot
  compute a merge base other than its own last state. Gateways may
  need to keep revisions, without the trees they reach, for much
  longer than the retention period.

Several merge bases:
: After two devices merge the same heads concurrently, later merges
  can have more than one most recent common ancestor. {{merging}}
  needs a rule for this case.

Node size:
: The number of entries in a node is unbounded in principle. A hard
  limit that splits oversized nodes would bound it, at the cost of an
  insertion occasionally moving several boundaries.

Changing the history policy:
: Switching a collection from history from joining to full history
  leaves entries sealed under storage keys that later members lack.
  The switch needs to supply those keys, or rewrite the entries.

Initial object suite:
: The algorithms, the rolling hash, `PadLen`, and the values of the
  parameters in {{tab-params}} are to be determined.

References across formats:
: {{versioning}} requires rewriting a collection when the length of
  identifiers or keys changes. Identifiers that carry their own length
  would avoid that.


# Acknowledgments
{:numbered="false"}

TODO acknowledge.
