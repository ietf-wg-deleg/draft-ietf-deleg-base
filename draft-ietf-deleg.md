---
title: Extensible Delegation for DNS
abbrev: DELEG
category: std

docname: draft-ietf-deleg-latest
submissiontype: IETF
updates: 1034, 1035
number:
date:
consensus: true
v: 3
area: Internet
workgroup: deleg
keyword:
 - Internet-Draft
 - DNS
 - delegation
venue:
  group: deleg
  type: Working Group
  mail: dd@ietf.org
  arch: https://mailarchive.ietf.org/arch/browse/dd/
  github: ietf-wg-deleg/draft-ietf-deleg-base/
  latest: https://github.com/ietf-wg-deleg/draft-ietf-deleg-base/tree/gh-pages

ipr: trust200902

author:
-
    ins: P.Špaček
    name: Petr Špaček
    organization: ISC
    email: pspacek@isc.org
-
    ins: R.Weber
    name: Ralf Weber
    organization: Akamai Technologies
    email: rweber@akamai.com
-
    ins: D.Lawrence
    name: David C Lawrence
    organization: Salesforce
    email: tale@dd.org

--- abstract
This document specifies a new extensible method for the delegation of authority for a domain in the Domain Name System (DNS) using DELEG and DELEGPARAM resource records.

A delegation in the DNS enables efficient and distributed management of the DNS namespace.
The conventional DNS delegation is based on NS resource records which contain only hostnames of servers and no other parameters.  In classic DNS, both parent and child zones contain copies of NS delegation records, which can potentially be out of sync and confusing.
The new delegation resource records are extensible, can be secured with DNSSEC, and eliminate the problem of having two sources of truth for delegation information.

This document updates RFC 1034 and RFC 1035.

--- middle

# Introduction

In the Domain Name System (DNS), authority for each subdomain within the domain name hierarchy can be delegated to different servers, which makes them authoritative for their portion of the namespace.

Conventionally, a delegation is represented by an NS Resource Record Set (RRset), which contains the hostnames of name servers, though no other parameters.
The resolver resolves these names into usable IP addresses and uses default protocol parameters, for transport protocol and any other protocol features.
Moreover, the NS RRset exists in two places: one at the delegation point and the other at the apex of the delegated zone, which might not match the NS records at the delegation.
DNSSEC {{!RFC4035}} authenticates the authoritative NS RRset in the delegated zone but does not authenticate the delegation NS RRset.

The lack of properties of delegation NS RRsets limits DNS resolvers to unauthenticated transport on default port numbers. Note that this initial contact is not protected with DNSSEC.
These limitations are a barrier for the efficient introduction of new DNS functionality.

The DELEG and DELEGPARAM resource record (RR) types remedy this problem by providing extensible parameters to indicate authoritative name server capabilities and additional information such as other transport protocols that a resolver may use.

The DELEG RRset creates a new delegation.
It is a Delegation Type record as defined in {{!I-D.ietf-dnsop-delext}}.
It is authoritative in the delegating zone and can be signed with DNSSEC.
This makes it possible to authenticate the delegation parameters carried by DELEG, including future extensions.

The DELEG RRset can be used alongside, or instead of, an NS RRset to create a delegation.
The combination of DELEG and NS RRsets is compatible with resolvers that do not support DELEG, facilitating the incremental rollout of this new delegation method.

The DELEGPARAM RR is an auxiliary record which contains the same data as DELEG, but does not create a delegation.
Instead, it is used as the target when DELEG is optionally using indirection.
This indirection can, for example,
be used to share the same delegation information across multiple zones and simplify operational management by reducing the number of locations for the delegation information for those zones.
For example, if the customers of a DNS operator create a DELEG RR pointing to a DELEGPARAM RR managed by the DNS operator,
then the operator will be able to make delegation information changes without further customer involvement, and affect all of those customer's delegations with a single change.

Future documents can define additional delegation parameters, for example, to advertise support for encrypted transport protocols.

## Terminology

{::boilerplate bcp14-tagged}

This document makes use of the DNS terminology defined in {{!BCP219}}.

Also, this document uses the following terms as defined in {{Section 2 of !I-D.ietf-dnsop-delext}}:

* Delegation Types
* Delegation-Extension-aware

In addition, this document defines the following terms:

* Authoritative NS RRset: An NS RRset at the apex of a zone.
* Legacy delegation: A delegation that is done with an NS RRset.
* DELEG-aware: A DNS software that follows the protocol defined in this document. DELEG-aware software is inherently Delegation-Extension-aware.
* DELEG-unaware: A DNS software that does not follow the protocol defined in this document.
* Delegation NS RRset: An NS RRset that delegates authority of a subdomain to a set of authoritative servers.
* DELEG protocol: Refers to the DNS extension defined in this document.
* Non-DELEG specification: A DNS specification that predates this document or is written after this document is published but are not related to this protocol.

# Protocol Overview

This section provides a brief overview of the DELEG protocol.

The DELEG protocol is built on top of {{!I-D.ietf-dnsop-delext}}.

When a DELEG-aware resolver sends DNS queries, it sets the Delegation Extensions (DE) flag to 1 in the EDNS(0) header in queries to authoritative servers, as a signal that it is DELEG-aware.

DELEG-unaware authoritative servers intrinsically ignore this signal.

A DELEG-aware authoritative server uses that signal to determine the type of response it will send back.
If the response is a referral (i.e., a delegation), the authoritative server checks if there is a DELEG RRset for the queried zone. If so, it returns the DELEG RRset instead of any NS RRset in the response.
If the response is not a referral, the authoritative server generally doesn't change how it responds.

Records in the DELEG RRset for a zone describe how to find nameservers for that zone ({{deleg-delegparam}}).
The RDATA for DELEG RRs has `key=value` pairs ({{nameserver-info}}):

* "server-ipv4" and "server-ipv6" keys contain one or more IP addresses for the delegated name servers.
* "server-name" key contains one or more hostnames for the delegated name servers; the addresses must be resolved separately.
* "include-delegparam" key contains one or more domain names which in turn have more information about the delegation.
* "mandatory" key contains a list of other keys that must be present in the same record, and which the resolver must understand in order to use that resource record.

A DELEG-aware resolver uses the information in the DELEG RRset to form the list of best servers to ask about the delegated zone ({{slist}}).
If the DELEG RRset contains "include-delegparam", the resolver queries those hostnames for DELEGPARAM RRsets.
DELEGPARAM RRs have the same format as DELEG RRs; thus, they can have the same `key=value` pairs.

DELEG RR type is a Delegation Type, thus authoritative at the delegation point, signed and validated as authoritative data, similar to DS records.

A zone might be delegated with only DELEG RRs but no NS RRs.
Such a zone would be invisible to DELEG-unaware resolvers.

In order to protect validators from downgrade attacks, this document mandates the use of Authoritative Delegation Types (ADT) DNSKEY (DNSKEY-ADT) flag specified in {{Section 6.1 of !I-D.ietf-dnsop-delext}}.

There are many parts of the DELEG protocol that are not included in this brief overview.
For example, DELEG-aware authoritative servers have choices to make depending both on the request and the contents of the zone file.
{{examples}} provides more illustrations.

# DELEG and DELEGPARAM Resource Record Types {#deleg-delegparam}

> Note to the RFC Editor: Please replace TBD1 and TBD2 in the document with the assigned values and remove this note before final RFC publication.

The DELEG RR has an RR type that is TBD1.
It is an NS-Omitting Delegation Type, as defined in {{Section 3.1 of !I-D.ietf-dnsop-delext}}.

The DELEGPARAM record has an RR type of TBD2.
It is not a Delegation Type, and thus will not come from the ranges defined in {{Section 3 of !I-D.ietf-dnsop-delext}}.

DELEG and DELEGPARAM RRs have the same wire and presentation formats,
but their semantics are different as described the following subsections.

The record format is based on the extensible `key=value` list that was originally defined as "SvcParams" for the SVCB record type {{!RFC9460}}.
Unlike SVCB, the DELEG protocol does not have "SvcPriority" and "TargetName" fields.
The keys in the DELEG protocol are also different than those used in SVCB.
To avoid confusion between the two, the list of `key=value` parameters used by the DELEG protocol are called "DelegInfos" and are tracked using their own IANA registry for Delegation Information.

The following rules are adapted from SVCB, but with changed names:

- The whole RDATA consists of a single list called "DelegInfos".
- The DelegInfos list consists of individual DelegInfo element `key=value` pairs.
- Each DelegInfo element has a DelegInfoKey and an optional DelegInfoValue.
- Each DelegInfo element has a specified presentation format and associated wire format.
- Each DelegInfoKey has a presentation name and a registered key number.
- Each DelegInfoValue is in a format specific to its DelegInfoKey.

Implementations can reuse the same code to parse "SvcParams" and "DelegInfos" and only plug in a different list of `key=value` pairs for the SVCB/HTTPS and DELEG/DELEGPARAM RRs.

The initial set of DelegInfoKeys and associated DelegInfoValues, plus their presentation and wire formats, are defined in {{nameserver-info}}.

## Presentation Format {#sec-pres-format}

The RDATA presentation format of the DELEG and DELEGPARAM resource records consists of a single list, DelegInfos.

The "DelegInfos" presentation format is defined exactly the same as "SvcParams" in {{Section 2.1 of !RFC9460}}. The following rules are adapted from SVCB, but with changed names:

- DelegInfos is a whitespace-separated list with each DelegInfo consisting of a `DelegInfoKey=DelegInfoValue` pair or a standalone `DelegInfoKey`.
- Individual element definitions are the same as {{!RFC9460}}:
  - The DelegInfo syntax is the same as SvcParam, but it references DelegInfo elements instead of SvcParam elements.
  - The DelegInfoKey syntax is the same as SvcParamKey.
  - The syntax for unknown keys in {{Section 2.1 of !RFC9460}} applies.
  - The DelegInfoValue syntax is the same as SvcParamValue.
  - The rules from {{Appendix A of !RFC9460}} apply.
- All the requirements in {{Section 2.1 of !RFC9460}} apply.

DelegInfos MAY be zero-length; this is similar to what is allowed in SVCB records.
Note that a zero-length DelegInfos provides no information to the resolution algorithm,
and thus will be not be processed in step 1 of {{slist}}.

## RDATA Wire Format {#sec-wire-format}

The RDATA portion of the DELEG and DELEGPARAM resource record is variable length and entirely consists of a single "DelegInfos" element as depicted in {{deleginfo}}.

~~~~~~~~~~
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    /                         DelegInfos                            /
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
~~~~~~~~~~
{: #deleginfo title="DelegInfos Format"}


The format of the DelegInfo element is identical to the format of the SvcParams element defined in {{Section 2.2 of !RFC9460}},
including the requirements for strictly increasing numeric order to keys and no key duplication allowed.

All the requirements in {{Section 2.2 of !RFC9460}} apply for DelegInfos.

The DelegInfos list is a sequence of individual DelegInfo elements and MAY be empty.

The wire format of an individual DelegInfo element is the same as for a SvcParam element,
but it references DelegInfo elements instead of SvcParam elements.

The structure of a single "DelegInfo" element is shown in {{deleginfo-element}}.

~~~~~~~~~~
                    +0 (MSB)                            +1 (LSB)
        +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    0:  |                          DelegInfoKey                         |
        +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    2:  |                length of DelegInfoValue                       |
        +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    4:  /                          DelegInfoValue ...                   /
        +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
~~~~~~~~~~
{: #deleginfo-element title="DelegInfo Element Format"}

The permissible lengths depend on the DelegInfoKey value.
Some future keys may have no DelegInfoValue, which would be indicated with an explicit 0 length.

## Semantics {#sec-semantic}

The following is a brief summary of semantic differences between the DELEG and DELEGPARAM types:

- DELEG has special processing for being included in answers.
- DELEG creates a delegation for its owner name, similar to the NS RR type.
- DELEG and NS RR types can coexist at the same owner name.
- DELEG is authoritative at the delegation point, similar to the DS RR type, and unlike the NS RR type.
- DELEG is signed when using DNSSEC, similar to the DS RR type, and unlike the NS RR type.
- DELEG cannot be present at the apex of the delegated zone, similar to the DS RR type, and unlike the NS RR type.

Conversely,

- DELEGPARAM is an ordinary RR and doesn't require any special processing.
- DELEGPARAM does not create a delegation for its owner name.
- DELEGPARAM cannot exist at a delegation point.
- DELEGPARAM DNSSEC-signing and record-placement rules are the same as for any ordinary RR type.
- DELEGPARAM is used as the target of the DELEG protocol's "include-delegparam" mechanism, as described in {{slist}}.

Neither DELEG nor DELEGPARAM trigger Additional Section processing like NS does.
The significance of this difference is addressed more in {{nameserver-info}}.

## Name Server Information for Delegation {#nameserver-info}

DELEG and DELEGPARAM RRs have four keys that describe information about name servers.
The purpose of this information is to populate the SLIST (see {{slist}}) with IP addresses of the name servers for a zone.

The types of information defined in this document are:

* server-ipv4: an unordered collection of IPv4 addresses for name servers.
* server-ipv6: an unordered collection of IPv6 addresses for name servers.
* server-name: an unordered collection of hostnames of name servers; the addresses must be fetched separately.
* include-delegparam: an unordered collection of domain names that point to DELEGPARAM RRsets, which in turn have more information about the delegation.

These keys MUST have a non-empty DelegInfoValue.

The presentation values for "server-ipv4" and "server-ipv6" are comma-separated lists of one or more IP addresses of the appropriate address family in standard textual format {{!RFC5952}} {{!RFC4001}}.

The wire formats for "server-ipv4" and "server-ipv6" are a sequence of IP addresses, in network byte order, for the respective address family.

The presentation values for "server-name" and "include-delegparam" are an unordered collection of fully-qualified domain names and relative domain names, separated by commas.
Relative names in the presentation format are interpreted according to the origin rules in Section 5.1 of RFC 1035 {{!STD13}}.
Parsing the comma-separated list is specified in {{Appendix A.1 of !RFC9460}}.

The DELEG protocol allows the use of all valid domain names, as defined in RFC 1035 {{!STD13}} and {{Section 11 of !RFC2181}}.
The presentation format for names with special characters requires both double-escaping by applying rules of Section 5.1 of RFC 1035 {{!STD13}} together with the escaping rules from {{Appendix A.1 of RFC9460}}.

For example, assume a list of two relative domain names. The first domain name is "simple.example". The second domain name is under ".example" whose leftmost label is "abc" followed by a escape character (U+001B), followed by "def", followed by a comma, followed by "ghi". This list would have a presentation value of "simple.example,abc\\027def\\,ghi.example".

The wire format for "server-name" and "include-delegparam" are each a concatenated unordered collection of wire-format domain names, where the root label provides the separation between names ({{name-format}}).

~~~~~~~~~~
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-
    |name |name |name | ... |
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-
~~~~~~~~~~
{: #name-format title=""server-name" and "include-delegparam" Wire Format"}

The names in the wire format MUST NOT be compressed, per {{!RFC3597}}.

For interoperability with the resolver algorithm defined in {{slist}},
a DELEG or DELEGPARAM record that has a non-empty DelegInfos MUST have one, and only one, set of server information keys, chosen from the following:

- one "server-ipv4" key
- one "server-ipv6" key
- a pair consisting of one "server-ipv4" key and one "server-ipv6" key
- one "server-name" key
- one "include-delegparam" key

This restriction only applies to a single DELEG or DELEGPARAM record; a DELEG or DELEGPARAM RRset can have records with different server information keys.
Authoritative servers MAY refuse to load zones which have a disallowed combination of keys in a single record.

When using "server-name" or "include-delegparam" keys, the addresses for the names in the set must be fetched as if they were referenced by NS RRs.
Because of the lack of Additional Section processing, there are no "glue" records provided for these names, so they cannot be for names inside the delegated domain.

With this initial DELEG specification, servers are still expected to be reached on the default DNS port number for both UDP and TCP, 53.  While a future specification is expected to address other transports using other port numbers, its eventual semantics are not covered here.

## Metadata Keys {#mandatory}

This specification defines a key which serves as a protocol extensibility mechanism, but is not directly used for contacting DNS servers.

Any DELEG or DELEGPARAM RR can have a key named "mandatory" which is similar to the key of the same name in {{!RFC9460}}.

The presentation format for the value MUST be a comma-separated list of one or more valid DelegInfoKeys, either by their registered name or in the unknown-key format.

The wire format for the value is a sequence of DelegInfoKey numeric values in network byte order, concatenated, in strictly increasing numeric order.

The "mandatory" key is optional, but when it is present, the RR in which it appears MUST also contain all of the DelegInfoKeys referenced in its DelegInfoValue.
Resolvers MUST handle non-compliant RRs as specified in {{slist}}.

A resolver MUST NOT use an RR with a "mandatory" key in the resolution process unless all of the DelegInfoKeys referenced by the "mandatory" DelegInfoValue are supported in the resolver's implementation.
See {{slist}}.

# Signaling DELEG Support {#de-bit}

This document requires the use of the EDNS0 DE flag and its requirements from {{!I-D.ietf-dnsop-delext}}.

A resolver that is DELEG-aware MUST signal in queries that it is Delegation-Extension-aware by setting the DE flag to 1.

The DE flag set to 0 indicates that the resolver can only be served referrals with NS records and other data according to non-{{!I-D.ietf-dnsop-delext}} specifications.
Other special scenarios with DE=0 queries to DELEG-aware authorities are addressed in {{authoritative-servers}}.


# Use of DELEG Resource Records in the Protocol

The DELEG RRset MAY contain multiple records.
A DELEG RRset MAY be present with or without NS or DS RRsets at the delegation point, though without NS records then DELEG-unaware software will not be able to resolve records in the delegated zone.

DELEG RRsets MUST NOT appear at a zone's apex.
The erroneous inclusion of DELEG RRset at zone's apex will cause DNSSEC validation failures.
Servers MAY refuse to load such an invalid zone, similar to the DS RR type.

## Resolvers {#resolvers}

Resolvers use DELEG records for referrals following the rules from {{!I-D.ietf-dnsop-delext}}.

A resolver that is DELEG-aware MUST signal in queries that it supports the DELEG protocol by setting the DE flag to 1 (see {{de-bit}}).
This indicates that the resolver understands the DELEG semantics and does not need NS records to follow a referral.

A DE flag set to 0 indicates that the resolver is not DELEG-aware and, therefore, can only be served referrals with NS records and other data according to non-DELEG specifications.
Other special scenarios with DE=0 queries to DELEG-aware authorities are addressed in {{authoritative-servers}}.

### Delegation Point Types, QTYPE=DELEG

DELEG RR type is one of NS-Omitting Delegation Types with special handling defined in {{!I-D.ietf-dnsop-delext}}.

DELEG-unaware resolvers can get different types of answers for QTYPE=DELEG queries based on the configuration of the server, such as whether it is DELEG-aware and whether it also is authoritative for subdomains.
For example, a DELEG-unaware authoritative name server which has loaded DELEG records via the {{RFC3597}} unknown types mechanism would answer with them only if there were no NS records at the owner name, and answer with an NS delegation otherwise.

### Populating the SLIST from DELEG and DELEGPARAM Records {#slist}

Each individual DELEG record inside a DELEG RRset, or each individual DELEGPARAM record in a DELEGPARAM RRset, can cause the addition of zero or more entries to SLIST.

A resolver processes each individual DELEG record within a DELEG RRset, or each individual DELEGPARAM record in a DELEGPARAM RRset, using the following steps:

1.  Discard all DelegInfo elements with DelegInfoKey values that are not supported by the resolver implementation.
If no DelegInfo elements remain after this filtering, stop processing the record.
Otherwise, continue using only the supported DelegInfo elements.

1. If a DelegInfo element with the "mandatory" DelegInfoKey is present, check its DelegInfoValue.
The DelegInfoValue is a list of keys which MUST have corresponding DelegInfo elements in the record after the filtering in the previous steps.
If any of the listed DelegInfo elements is not present, stop processing this record.

1. If a record has more than one type of server information key (excluding the IPv4/IPv6 case, see {{nameserver-info}}), or if it has multiple server information keys of the same type, that record is malformed.
Stop processing this record.

1. If any DNS name referenced by server-name key or the include-delegparam key is equal to or is a subdomain of the delegated domain (i.e. the DELEG record owner), that record is malformed.
Stop processing this record.

   This check MUST be performed against the original owner name of the DELEG record even if the currently-processed record is a DELEGPARAM record that was included by the original DELEG record. The purpose of this check is to ensure deterministic behavior. Not performing this check would allow delegations to be reachable only with certain cache content and/or a specific algorithm for server selection from SLIST.

1. If "server-ipv4" and/or "server-ipv6" keys are present inside the record, copy all of the address values into SLIST.
Stop processing this record.

1. If a "server-name" key is present in the record, resolve each name in the value into IPv4 and/or IPv6 addresses.
Copy these addresses into SLIST.
Stop processing this record.

1. If an "include-delegparam" key is present in the record, resolve each name in the value using the DELEGPARAM RR type.
Recursively apply the algorithm described in this section, after checking that the maximum loop count described in {{too-much-work}} has not been reached.

1. If none of the above applies, SLIST is not modified by this particular record.

Note that the resolution algorithm in {{Section 5.3 of !I-D.ietf-dnsop-delext}} terminates even if the SLIST is empty.

A DELEG-aware resolver MAY implement lazy filling of SLIST such as deferring processing of remaining records, or even individual names or query types, if SLIST already has what the resolver considers a sufficiently large pool of addresses to contact.

The order in which to try the servers in the final SLIST is outside the scope of this document.

## Authoritative Servers {#authoritative-servers}

The DELEG RR type defines a zone cut in a similar way as the NS RR type.
{{Section 4 of !I-D.ietf-dnsop-delext}} applies.
A notable example of this is that the occlusion (usually accidentally) created by delegation NS records would also be created by DELEG records at the same name (see {{occluded-example}}).

DELEG-aware authoritative servers act differently when handling queries from DELEG-unaware clients (those with DE=0) than from DELEG-aware clients (those with DE=1).
See {{de-bit}} and {{resolvers}}.

### DELEG-aware Clients {#aware-referral}

When a client indicates that it is DELEG-aware by setting DE=1 in a query, DELEG-aware authoritative servers treat DELEG records as delegations, and the servers are authoritative.
This new zone cut has priority over a legacy delegation.

#### DELEG-aware Clients Requesting QTYPE=DELEG

An explicit query for the DELEG RR type at a delegation point behaves much like a query for the DS RR type: the server answers authoritatively from the delegating zone.
All non-DELEG specifications for the special handling of queries with QTYPE=DS apply equally to QTYPE=DELEG.

In summary, a server either provides an authoritative DELEG RRset or declares its non-existence, with relevant DNSSEC proofs when requested and available.

#### DELEG-aware Clients with NS RRs Present but No DELEG RRs {#ns-no-deleg}

According to {{!I-D.ietf-dnsop-delext}}, if the delegation does not have any NS-omitting types, the authoritative server puts the NS RRset into the authority section of the referral.
The absence of the DELEG RRset needs to be proven.

Similarly, rules for DS RRset inclusion into referrals apply as specified by the DNSSEC protocol.
In practice, the same process and records are used to prove the non-existence of both DELEG and DS RRsets.

### DELEG-unaware Clients

A general principle for DELEG-aware authoritative servers is that they respond to a DELEG-unaware client by following non-DELEG specifications.

DELEG-unaware clients do not recognize DELEG records as a delegation point and are not aware of the special handling rules for DELEG records.
They understand a DELEG RRset as an ordinary unknown RR type.

In summary, DELEG records are not returned in referral responses to DELEG-unaware clients,
and DELEG-unaware clients do not consider DELEG records authoritative at a delegation point.

An authoritative server responding to DELEG-unaware clients has to handle three distinct situations:

- No DELEG RRset is present. In this case, the authoritative server follows the non-DELEG specifications.
- An NS RRset and a DELEG RRset are both present. In this case, the authoritative server uses the NS RRset when constructing referral responses, following the non-DELEG specifications. See also {{signers}} and {{examples}}.
- A DELEG RRset is present, but an NS RRset is not.  This is addressed in the next section.

#### DELEG-unaware Clients with DELEG RRs Present but No NS RRs {#no-ns}

Authoritative servers may receive requests from DELEG-unaware clients for which the child zone is authoritative and is delegated with DELEG RRs only (that is, without any NS RRs).
Such a zone is, by definition, not resolvable for DELEG-unaware clients.
From the perspective of a DELEG-unaware client, the zone cut created by the DELEG RRs is invisible.
The authoritative server should respond in a way that makes sense to DELEG-unaware clients.

The current, primary use case for zone owners that have zones to have DELEG records but no NS records is that they want resolution of those zones only if the resolver uses future features of the DELEG protocol, such as encrypted DNS transports.

The authoritative server is RECOMMENDED to supplement its responses to DELEG-unaware resolvers with an {{!RFC8914}} Extended DNS Error (EDE) using the value "New Delegation Only" (decimal 34).

When there is no NS RRset for a delegated zone, a DELEG-aware authoritative server MUST respond to DELEG-unaware clients with an answer that accurately describes the situation to a DELEG-unaware resolver.
For a query of the delegated zone itself, the response has an RCODE of NOERROR; for a query that has more labels than the delegated zone, the response has an RCODE of NXDOMAIN; this is no different than the algorithm applicable to DELEG-unaware authoritative servers originally defined in RFC 1034 {{!STD13}} (and later updated).
NSEC and DS records are returned following the existing rules in {{!RFC4035}}.

#### DELEG-unaware Clients Requesting QTYPE=DELEG {#de0-deleg}

From the perspective of DELEG-unaware clients, the DELEG RR type does not have special semantics and should behave like an old ordinary RR type such as TXT.
Thus, queries with DE=0 and QTYPE=DELEG MUST result in a response which can be validated by a DELEG-unaware client:

- If there is an NS RRset, this will be a legacy referral. From the perspective of a DELEG-unaware client, the DELEG RR is effectively occluded by NS RRset.
  The DELEG-unaware resolver can then obtain a final answer which can be validated from the delegated zone in similar fashion as described in {{Section 3.1.4.1 of RFC4035}}.
- If there is no NS RRset but there is a DELEG RRset, this will be a normal authoritative response with the DELEG RRset, following non-DELEG specifications.
- If there is no NS RRset and no DELEG RRset, this will be a standard negative response following non-DELEG specifications.

The above rules apply to authoritative servers that are serving both a parent and a child zone when a DELEG-unaware client sends a QTYPE=DELEG query.

## DNSSEC Signers {#signers}

The DELEG RR is authoritative at the delegation point and needs to be signed as such.
Existing rules from the DNSSEC specifications apply.
These are defined in {{!I-D.ietf-dnsop-delext}}.

In summary: for DNSSEC signing, treat the DELEG RR type the same way as the DS RR type.

The DELEG RR type defines a zone cut in a similar way as the NS RR type.
This has several consequences which stem from existing non-DELEG specifications:

- All owner names below zone cut are occluded and thus not present in NSEC chains.
- All RRsets which are not permissible at the delegation point are occluded too and not represented in NSEC chain type bitmap.

See examples in {{example-root}} and {{example-occluded}}.

In order to protect validators from downgrade attacks, {{!I-D.ietf-dnsop-delext}} introduces the DNSKEY flag called DNSKEY-ADT.
To achieve downgrade resistance, DNSSEC-signed zones which contain a DELEG RRset MUST follow the rules in  {{!I-D.ietf-dnsop-delext}}.

# Operational Considerations {#operational-considerations}

When DELEG is deployed, new operational considerations will apply.
While the majority of these relate to the operation of DELEG-aware servers or resolvers, there is a more general set of operational practices which will need to apply because not all resolvers will be DELEG-aware.
This section gives an overview of some of those considerations.

## Forwarding

A Validating Stub Resolver that is DELEG-aware MUST only use security-aware resolvers that are DELEG-aware.
A DELEG-aware Validating Resolver that uses forwarders MUST only use DELEG-aware and security-aware forwarders.
Otherwise, DNSSEC-secure zones might fail to validate (see {{legacynxdomain}}) and DNSSEC-insecure zones might observe inconsistent answers.

{{!RFC9606}} specifies a DNS resource record type, RESINFO, to allow resolvers to publish information about their capabilities and policies. This can be used to inform DNS clients that DELEG is supported by the DNS resolver.

A resolver that supports {{!RFC9606}} SHOULD add the "deleg" key if it supports DELEG protocol, unless configured otherwise; otherwise, a DNS client would not know that the resolver is DELEG-aware.
A resolver that uses forwarders MAY use a RESINFO query to determine if the configured forwarders are DELEG-aware.

Note that, per the rules for the keys defined in {{Section 6.4 of !RFC6763}}, if there is no '=' in a key, then it is a boolean attribute, simply identified as being present with no value.

## NS Not Required by Protocol

A zone delegated exclusively using DELEG records is not resolvable by non-DELEG aware resolvers.
In that case the zone is not required to have an NS RRset in the apex of the delegated zone.
Software to manage zone content or check the validity of zones needs to be updated to allow zones without an NS RRset at the apex.

## NS Maybe Required in Practice

Although DELEG removes the protocol requirement for NS records, resolver support for DELEG will not be universal for a long time after this protocol is first deployed.
The deployment of DELEG-only delegation creates a new situation in which DNS servers that are authoritative for a particular set of domains provide partly or completely different answers.
Where "split DNS" or "split-horizon DNS" {{RFC9499}} differences depend on the source of the query, resolution of DELEG-only delegations will depend on whether or not the resolver is aware of and using DELEG.
Compare examples of DELEG-only delegation and respective answers for DELEG-unaware client in {{legacynxdomain}} and DELEG-aware client in {{aware-new-delegation-only}}.

For any part of the namespace that is intended to be globally reachable, operators should avoid DELEG-only delegations, as some resolvers will be unaware of DELEG.
For other parts of the namespace, operators should take care to ensure that any variability in responses introduced maps correctly to the client capabilities.

DELEG-only delegation is appropriate only where all intended users are known to use DELEG-capable resolvers.
This might be the case when a zone operator wants a zone to be reachable only over secure transport, for example.
The decision to drop NS records should be guided by operational measurements of resolver adoption of the DELEG protocol.

## NS and DELEG Combined

This document explicitly allows zones to be delegated using DELEG records without also using NS records; delegating a zone with both DELEG and NS records is also allowed.
Software that manages delegations or checks the validity of zones need to be updated to allow delegations with all combinations of (with, without) * (NS, DELEG) records.

If both NS and DELEG records are present, zone managers might want to check consistency across both RRsets, subject to local policy.
This specification treats both NS and DELEG RRsets as completely independent at the protocol layer,
but it does not prohibit a provisioning system from generating one record type from the other.

## Authoritative Deployment

Before adding a first DELEG record into a DNS zone, these steps need to be taken, in this order:

1. If zone checkers are used: ensure that the zone checkers are DELEG-aware.
1. Ensure that all authoritative servers serving (and transferring) the zone are DELEG-aware.
1. If a zone is DNSSEC-signed: ensure that the signer is DELEG-aware.
1. If a zone is DNSSEC-signed: ensure that at least one DNSKEY record has the DNSKEY-ADT flag set to 1. Failure to do so results in loss of downgrade resistance of the DELEG protocol for this zone; see {{Section 8 of !I-D.ietf-dnsop-delext}}.

### Enabling the DNSKEY-ADT Flag

According to the DNSSEC specification, changing flags of a DNSKEY record changes its Key Tag and thus requires a key rollover.
For this reason, the DNSKEY-ADT flag cannot be simply enabled on an existing key without other changes to the record.
Operators are advised to set the DNSKEY-ADT flag at the time of generating a new key, as part of a regular key rollover using established procedures.

Before DNSKEY-ADT flag can be enabled, all authoritative servers MUST support behavior described in {{authoritative-servers}}.
After that, a zone can safely have keys with the DNSKEY-ADT flag set to 1 even if the zone does not have any DELEG records.
Turning on the DNSKEY-ADT flag can be done months or even years before a first DELEG record is introduced into the zone.

Downgrade protection is effective if any DNSKEY with ADT flag set to 1 is present, even if this key does not sign any RRset.
In other words, it is sufficient to pre-publish new key, as described in stage 2 of Pre-Publish Zone Signing Key Rollover of {{Section 4.1.1.1 of !RFC6781}}.

An extremely conservative approach might be:

1. Lower DNSKEY TTL to shorten time to rollback.
1. Add a new DNSKEY with ADT flag set to 1, but do not sign any RRsets with this key.
1. Monitor deployment for issues.
1. Experiment with adding DELEG records at this point, even if the key rollover is not finished. If there is a problem, withdraw the new, otherwise unused key.
1. Finish the key rollover.
1. Restore the original DNSKEY TTL.

Such an approach requires changing only the DNSKEY RRset and resigning it.
Consequently, the time required to withdraw the new DNSKEY record is limited only by DNSKEY TTL + time to sign + time to transfer modified DNSKEY RRset.

## Interaction with Dynamic DNS Update

DELEG records can be updated like other regular zone data at the delegation point, similar to NS records, because dynamic updates work on zone data but not on queries.
A DELEG-only delegation would not need an NS record in the delegated zone, but the NS record in the delegated zone cannot be deleted because of {{Section 7.13 of !RFC2136}}.
This should cause no immediate problems because dynamic DNS updates with DELEG are most useful at the delegation point.
A DELEGPARAM record will be handled like any other record.

# Security Considerations

## Preventing Over-work Attacks {#too-much-work}

Resolvers MUST prevent situations where accidental misconfiguration of zones or malicious attacks cause them to perform too much work when resolving.
This document describes two sets of actions that, if not controlled, could lead to over-work attacks.

Long chains of include-delegparam information ({{nameserver-info}}), and those with circular chains of include-delegparam information, can be burdensome.
To prevent this, the resolver MUST limit include-delegparam chain processing when populating SLIST similarly to CNAME processing in RFC 1034 {{!STD13}};
otherwise, the resolver could exhaust some of its resources.
Note that include-delegparam chains can have CNAME/DNAME steps in them; in such a case, a CNAME step is counted the same as a DELEGPARAM step when determining when to stop following a chain.

Content of SLIST MUST be deduplicated to prevent amplification attacks similar to CVE-2026-3592 which use the resolver to attack other systems.
See {{slist}}.

## Preventing Downgrade Attacks
{{Section 8 of !I-D.ietf-dnsop-delext}} applies.

## DELEG Is Stronger Than NS

DELEG RRtype has stronger protection (by DNSSEC) than delegation NS records and glue records.
A zone that does not need to be resolvable by DELEG-unaware clients (see {{operational-considerations}}),
and is delegated only with DELEG records,
will have a smaller attack surface compared to a zone delegated with both DELEG and NS records.

The additional attack surface of legacy delegations stems from the possibility of replacing NS and glue records in referrals with arbitrary values,
which is not detectable by DNSSEC (by design in {{Section 2.2 of RFC4035}}).

For example, this allows redirecting a referral to names and/or addresses under an attacker's control.
Even for DNSSEC-secure zones, an attacker can use this ability to continuously proxy queries and responses,
observe traffic, and also monitor the network addresses involved, which might be a privacy concern for roaming clients.

The feasibility and impact of such attacks depend on the threat model, which is outside the scope of this document.

## Interaction with Existing Security Mechanisms

There exists security mechanisms inside resolvers that block queries to name servers based on their NS name or IP address.
A DELEG-aware resolver that implements such security mechanisms will need to handle "server-name", "server-ipv4", and "server-ipv6" DelegInfos in a similar way.

# IANA Considerations

## Changes to Existing Registries {#iana-existing}

All new allocations should reference this document.

IANA is requested to assign two types from the "Resource Record (RR) TYPEs" registry under the "Domain Name System (DNS) Parameters" registry group:

- TYPE: DELEG, Meaning "Extensible Delegation", from the NS-Omitting Delegation Types range defined in {{!I-D.ietf-dnsop-delext}}. The requested value is 61440.
- TYPE DELEGPARAM, Meaning "Extensible Delegation Indirection", Value TBD2 inside one of the ranges marked as "data TYPEs".

IANA is requested to assign a value from the "Extended DNS Error Codes" registry under the "Domain Name System (DNS) Parameters" registry group:

Decimal:
: 34

Purpose:
: New Delegation Only


IANA is requested to create this assignment in the "DNS Resolver Information Keys" registry under the "Domain Name System (DNS) Parameters" registry group:

Name:
: deleg

Description:
: The presence of the key indicates that the DELEG protocol is supported

## New Registry for Delegation Information

IANA is requested to create a new registry, entiteled "DELEG Delegation Information" registry, under the "Domain Name System (DNS) Parameters" registry group.
This registry defines the namespace for delegation information keys, including string representations and numeric key values.

### Procedure

A registration must include the following fields:

~~~
Number:  Wire-format numeric identifier (range 0-65535)
Name:  Unique presentation name
Meaning:  A short description
Reference:  Location of specification(s) or registration source
Change Controller:  Person or entity, with contact information if appropriate
~~~

To enable code reuse from SVCB parsers, the requirements for registered Name exactly copy requirements set by {{Section 14.3.1 of !RFC9460}}:
The characters in the registered Name field entry must be lowercase alphanumeric or "-".
The name must not start with "key" or "invalid".

The registration policy for new entries is Expert Review ({{Section 4.5 of !RFC8126}}).

### Guidelines for the Designated Experts

It is suggested that multiple designated experts be appointed for registry change requests.

Criteria that should be applied by the designated experts include determining whether the proposed registration duplicates existing entries and whether the registration description is clear and fits the purpose of this registry.

Designated experts must ensure that the reference is stable and publicly available and that it specifies how to convert the delegation information's presentation format to wire format.
The reference may be an individual Internet-Draft or a document from any other source with similar assurances of stability and availability.
An entry may specify a reference of the form "Same as (other key name)" if it uses the same presentation and wire formats as an existing key.

Registration requests are evaluated on the advice of one or more designated experts. Within the review period, the designated experts will either approve or deny the registration request, communicating this decision to IANA. Denials should include an explanation and, if applicable, suggestions as to how to make the request successful.

### Initial Contents

The "DELEG Delegation Information" registry is populated with the following initial contents:

~~~
Number:  0
Name:  mandatory
Meaning: Mandatory keys in this RR
Reference:  {{mandatory}} of this document
Change Controller:  IETF

Number:  1
Name:  server-ipv4
Meaning:  An unordered collection of IPv4 addresses of name servers
Reference:  {{nameserver-info}} of this document
Change Controller:  IETF

Number:  2
Name:  server-ipv6
Meaning:  An unordered collection of IPv6 addresses of name servers
Reference:  {{nameserver-info}} of this document
Change Controller:  IETF

Number:  3
Name:  server-name
Meaning:  An unordered collection of domain names of name servers
Reference:  {{nameserver-info}} of this document
Change Controller:  IETF

Number:  4
Name:  include-delegparam
Meaning:  An unordered collection of domain names of DELEGPARAM records
Reference:  {{nameserver-info}} of this document
Change Controller:  IETF

The registration for numbers 65280-65534 is reserved for private use.
The registration for number 65535 is reserved.
~~~

--- back

# Examples {#examples}

## Root Zone File {#example-root}
The following example shows an excerpt from a signed root zone.
It shows the delegation point for "example." and "test."

The "example." delegation has DELEG and NS records.
The "test." delegation has DELEG but no NS records.

    example.   DELEG server-ipv4=192.0.2.1 server-ipv6=2001:db8::1
    example.   DELEG server-name=ns2.example.net.,ns3.example.org.
    example.   RRSIG DELEG 13 1 300 20260101000000 (
                            20250101000000 33333 . SigExampleDELEG/ )

    example.   NS    ns1.example.
    example.   NS    ns2.example.net.
    example.   NS    ns3.example.org.

    example.   DS    44444 13 2 ABCDEF01234567...
    example.   RRSIG DS 13 1 300 20260101000000 (
                            20250101000000 33333 . SigExampleDS )

    example.   NSEC  net. NS DS RRSIG NSEC DELEG
    example.   RRSIG NSEC 13 1 300 20260101000000 (
                            20250101000000 33333 . SigExampleNSEC+/ )

    ; unsigned glue for legacy (NS) delegation
    ; it is NOT present in NSEC chain
    ns1.example. A     192.0.2.1
    ns1.example. AAAA  2001:db8::1

The "test." delegation point has a DELEG record and no NS or DS records.

> Note: This is an example of an unnecessarily complicated setup to demonstrate the capabilities of the DELEG and DELEGPARAM RR types.

    test.      DELEG server-ipv6=3fff::33
    test.      DELEG include-delegparam=Acfg.example.org.,cname.example.org.
    test.      DELEG include-delegparam=config2.example.net.
    test.      RRSIG DELEG 13 1 300 20260101000000 (
                            20250101000000 33333 . SigTestDELEG )

    test.      NSEC  . RRSIG NSEC DELEG
    test.      RRSIG NSEC 13 1 300 20260101000000 (
                            20250101000000 33333 . SigTestNSEC/ )

    ; a forgotten glue record from legacy (NS) delegation
    ; it is NOT present in NSEC chain and it is occluded
    a.test.    A     192.0.2.1

Delegations to "org" and "net" zones are omitted for brevity.

## Example.org zone file
The following example shows an excerpt from an unsigned "example.org" zone.

    Acfg.example.org.    DELEGPARAM server-ipv6=2001:db8::6666
    Acfg.example.org.    DELEGPARAM server-name=ns3.example.org.
    Acfg.example.org.    DELEGPARAM include-delegparam=subcfg.example.org.

    ; unhelpful but technically legal CNAME
    cname.example.org.   CNAME      Acfg.example.org.

    ns3.example.org.     AAAA       3fff::33

    subcfg.example.org.  DELEGPARAM server-ipv4=203.0.113.1 server-ipv6=3fff::2

## Example.net zone file
The following example shows an excerpt from an unsigned "example.net" zone.

    ns2.example.net.     A          198.51.100.1

    config2.example.net. DELEGPARAM server-name=ns2.example.org.


## Responses

The following subsections show referral examples.

### DO Bit Clear, DE Flag Clear

#### Query for "foo.example"

    ;; Header: QR RCODE=NOERROR
    ;;

    ;; Question
    foo.example.  IN MX

    ;; Answer
    ;; (empty)

    ;; Authority
    example.   NS    ns1.example.
    example.   NS    ns2.example.net.
    example.   NS    ns3.example.org.

    ;; Additional
    ns1.example. A     192.0.2.1
    ns1.example. AAAA  2001:db8::1

#### Query for "foo.test"

See {{no-ns}}.

    ;; Header: QR AA RCODE=NXDOMAIN
    ;;

    ;; Question
    foo.test.   IN MX

    ;; Answer
    ;; (empty)

    ;; Authority
    .   SOA ...

    ;; Additional
    ;; OPT with Extended DNS Error: New Delegation Only

#### Query for "a.test" {#occluded-example}

A forgotten glue record under the "test." delegation point is occluded by DELEG RRset.

    ;; Header: QR AA RCODE=NXDOMAIN
    ;;

    ;; Question
    a.test.   IN A

    ;; Answer
    ;; (empty)

    ;; Authority
    .   SOA ...

    ;; Additional
    ;; OPT with Extended DNS Error: New Delegation Only


### DO Bit Set, DE Flag Clear

#### Query for "foo.example"


    ;; Header: QR DO RCODE=NOERROR
    ;;

    ;; Question
    foo.example.   IN MX

    ;; Answer
    ;; (empty)

    ;; Authority

    example.   NS    ns1.example.
    example.   NS    ns2.example.net.
    example.   NS    ns3.example.org.
    example.   DS    44444 13 2 ABCDEF01234567...
    example.   RRSIG DS 13 1 300 20260101000000 (
                            20250101000000 33333 . SigExampleDS )
    ;; Additional
    ns1.example. A     192.0.2.1
    ns1.example. AAAA  2001:db8::1


#### Query for "foo.test" {#legacynxdomain}

See {{no-ns}}.

DELEG-unaware validators would treat this answer as DNSSEC-secure.

DELEG-aware validators would treat it as DNSSEC-bogus because the DELEG bit in NSEC type bitmap would trigger downgrade attack detection (see {{Section 6 of !I-D.ietf-dnsop-delext}}).

    ;; Header: QR DO AA RCODE=NXDOMAIN
    ;;

    ;; Question
    foo.test.      IN MX

    ;; Answer
    ;; (empty)

    ;; Authority
    .          SOA ...
    .          RRSIG SOA ...
    test.      NSEC  . RRSIG NSEC DELEG
    test.      RRSIG NSEC 13 1 300 20260101000000 (
                            20250101000000 33333 . SigTestNSEC/ )

    ;; Additional
    ;; OPT with Extended DNS Error: New Delegation Only

#### Query for "a.test" {#example-occluded}

A forgotten glue record under the "test." delegation point is occluded by DELEG RRset.
This is indicated by NSEC chain which "skips" over the owner name with A RRset.

    ;; Header: QR DO AA RCODE=NXDOMAIN
    ;;

    ;; Question
    a.test.      IN A

    ;; Answer
    ;; (empty)

    ;; Authority
    .          SOA ...
    .          RRSIG SOA ...
    test.      NSEC  . RRSIG NSEC DELEG
    test.      RRSIG NSEC 13 1 300 20260101000000 (
                            20250101000000 33333 . SigTestNSEC/ )

    ;; Additional
    ;; OPT with Extended DNS Error: New Delegation Only



### DO Bit Clear, DE Flag Set

#### Query for "foo.example"


    ;; Header: QR DE RCODE=NOERROR
    ;;

    ;; Question
    foo.example.  IN MX

    ;; Answer
    ;; (empty)

    ;; Authority
    example.   DELEG server-ipv4=192.0.2.1 server-ipv6=2001:db8::1
    example.   DELEG server-name=ns2.example.net.,ns3.example.org.

    ;; Additional
    ;; (empty)

#### Query for "foo.test"

    ;; Header: QR DE RCODE=NOERROR
    ;;

    ;; Question
    foo.test.   IN MX

    ;; Answer
    ;; (empty)

    ;; Authority
    test.      DELEG server-ipv6=3fff::33
    test.      DELEG include-delegparam=Acfg.example.org.,cname.example.org.
    test.      DELEG include-delegparam=config2.example.net.

    ;; Additional
    ;; (empty)

A follow-up example in {{delegparam-example}} explains the ultimate meaning of this response.

### DO Bit Set, DE Flag Set

#### Query for "foo.example"

    ;; Header: QR DO DE RCODE=NOERROR
    ;;

    ;; Question
    foo.example.  IN MX

    ;; Answer
    ;; (empty)

    ;; Authority
    example.   DELEG server-ipv4=192.0.2.1 server-ipv6=2001:db8::1
    example.   DELEG server-name=ns2.example.net.,ns3.example.org.
    example.   RRSIG DELEG 13 1 300 20260101000000 (
                            20250101000000 33333 . SigExampleDELEG/ )
    example.   DS    44444 13 2 ABCDEF01234567...
    example.   RRSIG DS 13 1 300 20260101000000 (
                            20250101000000 33333 . SigExampleDS )
    example.   NSEC  net. NS DS RRSIG NSEC DELEG
    example.   RRSIG NSEC 13 1 300 20260101000000 (
                            20250101000000 33333 . SigExampleNSEC+/ )

    ;; Additional
    ;; (empty)

#### Query for "foo.test" {#aware-new-delegation-only}

    ;; Header: QR DO DE RCODE=NOERROR
    ;;

    ;; Question
    foo.test.      IN MX

    ;; Answer
    ;; (empty)

    ;; Authority
    test.      DELEG server-ipv6=3fff::33
    test.      DELEG include-delegparam=Acfg.example.org.,cname.example.org.
    test.      DELEG include-delegparam=config2.example.net.
    test.      RRSIG DELEG 13 1 300 20260101000000 (
                            20250101000000 33333 . SigTestDELEG )
    test.      NSEC  . RRSIG NSEC DELEG
    test.      RRSIG NSEC 13 1 300 20260101000000 (
                            20250101000000 33333 . SigTestNSEC/ )

    ;; Additional
    ;; (empty)

A follow-up example in {{delegparam-example}} explains the ultimate meaning of this response.

## DELEGPARAM Interpretation {#delegparam-example}

In the examples above, the test. DELEG record uses indirection and points to other domain names with DELEGPARAM, A, AAAA, and CNAME RRs.
During resolution, a resolver will gradually build set of name servers to contact, as defined in {{slist}}.

To visualize the end result of this process, the full set of name servers in form of a 'virtual' DELEG RRset is represented here:

    test. DELEG server-ipv4=198.51.100.1
    test. DELEG server-ipv4=203.0.113.1
    test. DELEG server-ipv6=2001:db8::6666
    test. DELEG server-ipv6=3fff::2
    ; IPv6 address 3fff::33 was de-duplicated (input RRsets listed it twice)
    test. DELEG server-ipv6=3fff::33

Note the "cname.example.org." value in "include-delegparam=Acfg.example.org.,cname.example.org." DELEG record has no visible effect.
The included name loops via CNAME back to "Acfg.example.org." which is already included.
This would have caused duplication of all values if each SLIST was not treated as a set.

Implementations are free to use alternative representations for this data, as it is not directly exposed via DNS protocol.

## An Example of a Valid Delegation Tree

Each delegation level can have a mixture of DELEG and NS RR types, and DELEG-aware resolvers must be able to follow chains of delegations which combines both types in arbitrary ways.

    ; root zone with NS-only delegations
    . SOA ...
    test. NS ...

    ; test. zone with NS+DELEG delegations
    test. SOA ...
    sld.test. NS ...
    sld.test. DELEG ...

    ; sld.test. zone with NS-only delegation
    sld.test. SOA ...
    nssub.sld.test. NS ...

    ; nssub.sld.test. zone with DELEG-only delegation
    delegsub.nssub.sld.test. DELEG ...

## Failure Cases
Several examples of misconfigured delegations which cannot be resolved follow.

Self-references to names without any addresses:

    1p.invalid. DELEG include-delegparam=1p.invalid.,sub.params.1p.invalid.
    2n.invalid. DELEG server-name=ns1.2n.invalid.,ns2.sub.2n.invalid.

Cycles:

    c1.invalid. DELEG server-name=ns1.c2.invalid.
    c2.invalid. DELEG include-delegparam=params.c1.invalid.,c3.invalid.
    c3.invalid. CNAME c2.invalid.

Syntactically valid DELEG records without any {{nameserver-info}} keys:

    00.invalid. DELEG \# 0
    01.invalid. DELEG key65280=\032\037\041\045
    02.invalid. DELEG key65281="char-string with whitespace"

DELEG records with disallowed/ambiguous combination of {{nameserver-info}} keys:

    k1.invalid. DELEG server-name=ns1.test. include-delegparam=i2.test.
    k2.invalid. DELEG server-ipv4=192.0.2.1 server-name=ns1.test.
    k3.invalid. DELEG server-ipv6=3fff::2 include-delegparam=i2.test.

A delegation missing the value for a mandatory key:

    m1.invalid. DELEG mandatory=key65534

Records which are not even allowed in zone file (see also {{RFC9460}} appendix D.3) but might be sent in wire format:

    m2.invalid. DELEG mandatory
    ik.invalid. DELEG invalid

# Test Vectors {#testvectors}

These test vectors only contain the RDATA portion of DELEG records in
presentation format, generic format {{!RFC3597}} and wire format. The wire
format uses hexadecimal (\xNN) for each non-ascii byte. As the wireformat is
long, it is broken into several lines.

As the encoding rules for DelegInfo and SVCParam are the same, further examples
of the encoding of different types of values can be found in
{{Appendix D of !RFC9460}}.

    example.   DELEG mandatory=server-ipv4 server-ipv4=192.0.2.1,192.0.2.2
    example.   DELEG key0=\000\001 key1=\192\000\002\001\192\000\002\002

    \# 18 (
    00 00                                              ; key 0
    00 02                                              ; deleg info length 2
    00 01                                              ; deleg info value: key 1
    00 01                                              ; key 1
    00 08                                              ; deleg info length 8
    c0 00 02 01                                        ; deleg info value, IP 1
    c0 00 02 02                                        ; deleg info value, IP 2
    )

    \x00\x00                                           # key 0
    \x00\x02                                           # deleg info length 2
    \x00\x01                                           # deleg info value: key 1
    \x00\x01                                           # key 1
    \x00\x08                                           # deleg info length 8
    \xc0\x00\x02\x01                                   # deleg info value, IP 1
    \xc0\x00\x02\x02                                   # deleg info value, IP 2
{: title="A simple example of a mandatory "server-ip4" with two IP addresses"}

    example.   DELEG server-ipv6="2001:db8::1,2001:db8::53:1"

    \# 36 (
    00 02                                              ; key 2
    00 20                                              ; length 32
    20 01 0d b8 00 00 00 00 00 00 00 00 00 00 00 01    ; first address
    20 01 0d b8 00 00 00 00 00 00 00 00 00 53 00 01    ; second address
    )

    \x00\x02                                           # key 2
    \x00\x20                                           # length 32
    \x20\x01\x0d\xb8\x00\x00\x00\x00
         \x00\x00\x00\x00\x00\x00\x00\x01              # first address
    \x20\x01\x0d\xb8\x00\x00\x00\x00
         \x00\x00\x00\x00\x00\x53\x00\x01              # second address
{: title="Two Quoted "server-ipv6" Addresses"}

    example.   DELEG server-name=NS2.EXAMPLE.NET.,ns3.example.org.
    example.   DELEG server-name="NS2.EXAMPLE.NET.,ns3.example.org."

    \# 38 (
    00 03                                              ; key 3
    00 22                                              ; length 34
    03 4e 53 32 07 45 58 41 4d 50 4c 45 03 4e 45 54 00 ; first name
    03 6e 73 33 07 65 78 61 6d 70 6c 65 03 6f 72 67 00 ; second name
    )

    \x00\x03                                           # key 3
    \x00\x22                                           # length 34
    \x03NS2\x07EXAMPLE\x03NET\x00                      # first address
    \x03ns3\x07example\x03org\x00                      # second address
{: title="The "server-name" deleg info with two Addresses with Different Capitalization"}

    example.   DELEG include-delegparam=param.example.net.

    \# 23 (
    00 04                                                    ; key 4
    00 13                                                    ; length 19
    05 70 61 72 61 6d 07 65 78 61 6d 70 6c 65 03 6e 65 74 00 ; name
    )

    \x00\x04                                           # key 4
    \x00\x13                                           # length 19
    \x05param\x07example\x03net\x00                    # name
{: title="The "include-delegparam" deleg info with a Single Value"}

# Acknowledgments
{:numbered="false"}

This document is heavily based on past work done by Tim April in
{{?I-D.tapril-ns2}} and thus extends the thanks to the people helping on this which are:
John Levine, Erik Nygren, Jon Reed, Ben Kaduk, Mashooq Muhaimen, Jason Moreau, Jerrod Wiesman, Billy Tiemann, Gordon Marx and Brian Wellington.

Work on DELEG protocol has started at IETF 118 Hackathon.
Hackathon participants: Christian Elmerot, David Blacka, David Lawrence, Edward Lewis, Erik Nygren, George Michaelson, Jan Včelák, Klaus Darilion, Libor Peltan, Manu Bretelle, Peter van Dijk, Petr Špaček, Philip Homburg, Ralf Weber, Roy Arends, Shane Kerr, Shumon Huque, Vandan Adhvaryu, Vladimír Čunát, Andreas Schulze.

Other people joined the effort after the initial hackaton: Ben Schwartz, Bob Halley, Paul Hoffman, Miek Gieben, Ray Hunter, Håvard Eidnes, Ted Hardie, Michael Richardson, Florian Obser, Evan Hunt, Pieter Lexis, ...
