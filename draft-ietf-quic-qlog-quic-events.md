---
title: QUIC event definitions for qlog
docname: draft-ietf-quic-qlog-quic-events-latest
category: std

ipr: trust200902
area: Transport
workgroup: QUIC
keyword: Internet-Draft

stand_alone: yes
pi: [toc, docindent, sortrefs, symrefs, strict, compact, comments, inline]

author:
  -
    ins: R. Marx
    name: Robin Marx
    org: Akamai
    email: rmarx@akamai.com
  -
    ins: L. Niccolini
    name: Luca Niccolini
    org: Meta
    email: lniccolini@meta.com
  -
    ins: M. Seemann
    name: Marten Seemann
    email: martenseemann@gmail.com
  -
    ins: L. Pardue
    name: Lucas Pardue
    org: Apple
    email: lucas@lucaspardue.com
    role: editor

normative:

  QLOG-MAIN:
    I-D.ietf-quic-qlog-main-schema

informative:

--- abstract

This document defines a qlog event schema containing concrete events for the
core QUIC protocol and selected extensions.

--- note_Note_to_Readers

> Note to RFC editor: Please remove this section before publication.

Feedback and discussion are welcome at
[https://github.com/quicwg/qlog](https://github.com/quicwg/qlog). Readers are
advised to refer to the "editor's draft" at that URL for an up-to-date version
of this document.

--- middle

# Introduction

This document defines a qlog event schema ({{Section 9 of QLOG-MAIN}})
containing concrete events for the core QUIC protocol (see
{{!QUIC-TRANSPORT=RFC9000}}, {{!QUIC-RECOVERY=RFC9002}}, and
{{!QUIC-TLS=RFC9001}}) and selected extensions (see {{!QUIC-DATAGRAM=RFC9221}},
{{!GREASEBIT=RFC9287}}, {{!QUIC-VN=RFC9368}}, and
{{!RESET-STREAM-AT=I-D.ietf-quic-reliable-stream-reset}}).

This document defines the `quic` event namespace ({{quic-schema}}). In this
namespace multiple events derive from the qlog abstract Event class ({{Section 8
of QLOG-MAIN}}), each extending the `data` field and defining their `name` field
values and semantics. The data types that the events use are defined in
{{quic-data-types}}.

## Use of Group IDs

QUIC's Original Destination Connection ID (ODCID) can be used as the value of
the qlog `group_id` field. The ODCID is the connection ID that the client
chooses for its first Initial packet. It stays the same for the whole
connection, unlike the connection IDs that endpoints use, which can change. It
can also link packets such as Retry and Version Negotiation to the connection.
Because the client chooses the ODCID, two connections can share one. A server
that logs several connections in one trace can add a locally generated random
value to the `group_id`; see {{Section 8.2 of QLOG-MAIN}}.

The ODCID can also be used as part of the qlog file name or file identifier,
optionally suffixed by the vantage point type. For example,
5e1f0a8c3b2d4967_server_e5f30a7c91b2d648.qlog could contain the server-side
trace of the connection with ODCID 5e1f0a8c3b2d4967. A locally generated random
value in the file name, such as e5f30a7c91b2d648 in the example, avoids
collisions between connections that share an ODCID; see {{Section 14.3 of
QLOG-MAIN}}.

## Raw Packet and Frame Information

Protected QUIC packets (Initial, 0-RTT, Handshake, and 1-RTT) end with an AEAD
authentication tag. Every cipher suite that QUIC version 1 can use has a
16-byte tag; see {{Section 5.3 of QUIC-TLS}}. When calculating the lengths in
RawInfo fields ({{Section 9.5 of QLOG-MAIN}}) for these packets, the tag is
treated as a 16-byte trailer. Retry packets end with a 16-byte Retry Integrity
Tag ({{Section 5.8 of QUIC-TLS}}), which is also treated as a trailer.

Retry, Version Negotiation, and Stateless Reset packets have no packet
protection. A Retry packet has no payload, so its `raw.payload_length` is 0. Its
Retry Token is part of the header and is logged in the `token` field of
PacketHeader; see {{Section 17.2.5 of QUIC-TRANSPORT}}. The payload of a Version
Negotiation packet is its list of Supported Versions, and the packet has no
trailer; see {{Section 17.2.1 of QUIC-TRANSPORT}}. A Stateless Reset has no
header bytes: all bytes before the Stateless Reset Token, including the first
byte, are the payload, and the 16-byte token is a trailer; see {{Section 10.3 of
QUIC-TRANSPORT}}. The `raw.payload_length` of a Stateless Reset is therefore its
`raw.length` minus 16.

## Events without a Known Connection {#handling-unknown-connections}

A qlog trace is typically associated with a single QUIC connection. However,
some events cannot be tied to a specific connection, especially on the server.
For example, a `packet_dropped` event ({{quic-packetdropped}}) with the trigger
"connection_unknown" is for a packet that matches no known connection.

There are various ways to handle these events, each with tradeoffs between file
size overhead, flexibility, ease of use, and ease of implementation. Some
options include:

* Log them in a separate endpoint-wide trace, or use a special `group_id` value,
  not associated with a single connection.
* Log them in the most recently used trace.
* Use additional heuristics to identify the connection, for example the
  four-tuple in addition to the connection ID.
* Buffer events until they can be assigned to a connection, for example events
  about the Version Negotiation and Retry packets that a server sends before it
  creates connection state.

## Notational Conventions

{::boilerplate bcp14-tagged}

The event and data structure definitions in this document are expressed in the
Concise Data Definition Language {{!CDDL=RFC8610}} and the custom types defined
in {{Section 1.2 of QLOG-MAIN}}.

This document uses the following from {{QLOG-MAIN}}: the event namespace and
event type concepts; the `name`, `data`, `group_id`, and time-related fields;
and the TupleID and RawInfo types.

Unless otherwise stated, a protocol codepoint value ({{Section 9.4 of
QLOG-MAIN}}) is logged without variable-length integer encoding.

Time values, including durations such as RTTs, timer granularity, and ACK
delay, are in milliseconds; see {{Section 1.2 of QLOG-MAIN}}.

Events are defined with an importance level as described in {{Section 9.3 of
QLOG-MAIN}}.

This document uses the following terms for groups of events:

Packet-level events:
: The `packet_sent`, `packet_received`, `packet_dropped`, `packet_buffered`,
  `packets_acked`, and `packet_lost` events, each of which describes one or more
  QUIC packets.

UDP datagram events:
: The `udp_datagrams_sent`, `udp_datagrams_received`, and
  `udp_datagram_dropped` events.

Frame-related events:
: The `frames_created` and `frames_parsed` events; see {{frame-related-events}}.

As is the case for {{QLOG-MAIN}}, the qlog schema definitions in this document
are intentionally agnostic to serialization formats. The choice of format is an
implementation decision.

# QUIC Event Schema Definition {#quic-schema}

This document describes how the core QUIC protocol and selected extensions can
be expressed in qlog using a newly defined event schema. Per the requirements in
{{Section 9.1 of QLOG-MAIN}}, this document registers the `quic` namespace. The
event schema URI is `urn:ietf:params:qlog:events:quic`.

## Draft Event Schema Identification
{:removeinrfc="true"}

Only implementations of the final, published RFC can use the events belonging to
the event schema with the URI `urn:ietf:params:qlog:events:quic`. Until such an
RFC exists, implementations MUST NOT list this URI in `event_schemas`.

Implementations of draft versions of the event schema MUST append the string
"-" and the corresponding draft number to the URI. For example, draft 07 of this
document is identified using the URI `urn:ietf:params:qlog:events:quic-07`.

The namespace identifier itself is not affected by this requirement.

# QUIC Event Overview

{{quic-event-table}} summarizes the `name` value of each event type that is defined
in this document.

| Name value                            | Importance |  Definition |
|:--------------------------------------|:-----------| :------------|
| quic:server_listening         | Extra      | {{quic-serverlistening}} |
| quic:connection_started       | Base       | {{quic-connectionstarted}} |
| quic:connection_closed        | Base       | {{quic-connectionclosed}} |
| quic:spin_bit_updated         | Base       | {{quic-spinbitupdated}} |
| quic:connection_state_updated | Base       | {{quic-connectionstateupdated}} |
| quic:tuple_assigned            | Base      | {{quic-tupleassigned}} |
| quic:mtu_updated              | Extra      | {{quic-mtuupdated}} |
| quic:version_information      | Core       | {{quic-versioninformation}} |
| quic:parameters_set           | Core       | {{quic-parametersset}} |
| quic:parameters_restored         | Base       | {{quic-parametersrestored}} |
| quic:packet_sent                 | Core       | {{quic-packetsent}} |
| quic:packet_received             | Core       | {{quic-packetreceived}} |
| quic:packet_dropped              | Base       | {{quic-packetdropped}} |
| quic:packet_buffered             | Base       | {{quic-packetbuffered}} |
| quic:packets_acked               | Extra      | {{quic-packetsacked}} |
| quic:udp_datagrams_sent              | Extra      | {{quic-udpdatagramssent}} |
| quic:udp_datagrams_received          | Extra      | {{quic-udpdatagramsreceived}} |
| quic:udp_datagram_dropped            | Extra      | {{quic-udpdatagramdropped}} |
| quic:stream_state_updated        | Base       | {{quic-streamstateupdated}} |
| quic:frames_created            | Extra      | {{quic-framescreated}} |
| quic:frames_parsed            | Extra      | {{quic-framesparsed}} |
| quic:stream_data_moved                | Base       | {{quic-streamdatamoved}} |
| quic:datagram_data_moved              | Base       | {{quic-datagramdatamoved}} |
| quic:datagram_dropped            | Base       | {{quic-datagramdropped}} |
| quic:connection_data_blocked_updated              | Extra       | {{quic-connectiondatablockedupdated}} |
| quic:stream_data_blocked_updated              | Extra       | {{quic-streamdatablockedupdated}} |
| quic:datagram_data_blocked_updated              | Extra       | {{quic-datagramdatablockedupdated}} |
| quic:tuple_validation_updated         | Extra      | {{quic-tuplevalidationupdated}} |
| quic:migration_state_updated          | Extra      | {{quic-migrationstateupdated}} |
| quic:timer_updated                    | Extra      | {{quic-timerupdated}} |
| quic:key_updated                  | Base       | {{quic-keyupdated}} |
| quic:key_discarded                | Base       | {{quic-keydiscarded}} |
| quic:recovery_parameters_set               | Base       | {{quic-recoveryparametersset}} |
| quic:recovery_metrics_updated              | Core       | {{quic-recoverymetricsupdated}} |
| quic:congestion_state_updated     | Base       | {{quic-congestionstateupdated}} |
| quic:packet_lost                  | Core       | {{quic-packetlost}} |
| quic:marked_for_retransmit        | Extra      | {{quic-markedforretransmit}} |
| quic:ecn_state_updated            | Extra      | {{quic-ecnstateupdated}} |
{: #quic-event-table title="QUIC Events"}

QUIC events extend the `$ProtocolEventData` type socket defined in {{Section 9.2
of QLOG-MAIN}}. Each event definition also includes a `$$` group socket, so that
other event schemas can add fields to it; see {{Section 9.2 of QLOG-MAIN}}.

~~~ cddl
QuicEventData = QUICServerListening /
                QUICConnectionStarted /
                QUICConnectionClosed /
                QUICSpinBitUpdated /
                QUICConnectionStateUpdated /
                QUICTupleAssigned /
                QUICMTUUpdated /
                QUICVersionInformation /
                QUICParametersSet /
                QUICParametersRestored /
                QUICPacketSent /
                QUICPacketReceived /
                QUICPacketDropped /
                QUICPacketBuffered /
                QUICPacketsAcked /
                QUICUDPDatagramsSent /
                QUICUDPDatagramsReceived /
                QUICUDPDatagramDropped /
                QUICStreamStateUpdated /
                QUICFramesCreated /
                QUICFramesParsed /
                QUICStreamDataMoved /
                QUICDatagramDataMoved /
                QUICDatagramDropped /
                QUICConnectionDataBlockedUpdated /
                QUICStreamDataBlockedUpdated /
                QUICDatagramDataBlockedUpdated /
                QUICTupleValidationUpdated /
                QUICMigrationStateUpdated /
                QUICTimerUpdated /
                QUICKeyUpdated /
                QUICKeyDiscarded /
                QUICRecoveryParametersSet /
                QUICRecoveryMetricsUpdated /
                QUICCongestionStateUpdated /
                QUICPacketLost /
                QUICMarkedForRetransmit /
                QUICECNStateUpdated

$ProtocolEventData /= QuicEventData
~~~
{: title="QuicEventData definition and ProtocolEventData
extension"}

The concrete QUIC event types are defined below; each identifier is the heading
name. The subdivisions in sections on Connectivity, Transport, Security, and
Recovery are purely for readability.

# Connectivity Events

## server_listening {#quic-serverlistening}

The `server_listening` event is emitted when the server starts accepting
connections. It has Extra importance level.

~~~ cddl
QUICServerListening = {
    ? address_v4: IPAddressPort
    ? address_v6: IPAddressPort
    ? retry_required: bool

    * $$quic-serverlistening-extension
}
~~~
{: title="QUICServerListening definition"}

The `retry_required` field is true if the server validates every client address
with a Retry packet before it completes a handshake; see
{{Section 8.1.2 of QUIC-TRANSPORT}}. It defaults to false.

## connection_started {#quic-connectionstarted}

The `connection_started` event is emitted when a client attempts a new
connection, or when a server accepts one. It overlaps with the
`connection_state_updated` event, but it also logs the local and remote
endpoint information. It has Base importance level.

~~~ cddl
QUICConnectionStarted = {
    local: TupleEndpointInfo
    remote: TupleEndpointInfo

    * $$quic-connectionstarted-extension
}
~~~
{: title="QUICConnectionStarted definition"}

All fields of TupleEndpointInfo ({{tupleendpointinfo}}) are optional, so an
implementation that cannot log IP addresses or ports ({{ipaddressport}}) can log
`local` and `remote` with only the fields it knows, such as `connection_ids`.

## connection_closed {#quic-connectionclosed}

The `connection_closed` event is emitted when a connection closes, typically
because of an error or a timeout. It has Base importance level.

This event overlaps with the `connection_state_updated` event and the
CONNECTION_CLOSE frame. However, when analyzing large deployments, it can be
useful to have a single event for each closure, with a `reason` field for more
detail. This event can also log closures due to timeouts or explicit
application actions, such as racing several connections and aborting the
slowest, which the other events cannot easily capture.

The `connection_closed` event is logged when the local endpoint does one of the
following; see {{Section 10 of QUIC-TRANSPORT}}:

* silently discards the connection after an idle timeout;
* sends a CONNECTION_CLOSE frame, and enters the closing state;
* receives a CONNECTION_CLOSE frame, and enters the draining state; or
* receives a Stateless Reset, and enters the draining state.

Later changes, such as leaving the closing or draining state, are logged with
the `connection_state_updated` event.

QUIC has two kinds of connection error, transport errors and application
errors, each with defined codes and semantics; see {{Section 20 of
QUIC-TRANSPORT}}. An implementation can also have internal errors, which it
might or might not map to these codes. So this event can carry two levels of
error: `connection_error` or `application_error` for the QUIC error, and
`internal_code` for a more specific internal error.

If the logger does not recognize an error code, `connection_error` or
`application_error` can be "unknown", and `error_code` then holds the numerical
value; see {{Section 9.4 of QLOG-MAIN}}.

~~~ cddl
QUICConnectionClosed = {

    ; which side closed the connection
    ? initiator: Initiator
    ? connection_error: $TransportError /
                        CryptoError
    ? application_error: $ApplicationError

    ? error_code: uint64

    ? internal_code: uint64
    ? reason: text
    ? trigger:
        "idle_timeout" /
        "application" /
        "error" /
        "version_mismatch" /
        ; when received from peer
        "stateless_reset" /
        "aborted" /
        ; when it is unclear what triggered the CONNECTION_CLOSE
        "unspecified"

    * $$quic-connectionclosed-extension
}
~~~
{: title="QUICConnectionClosed definition"}

Implementations SHOULD use the most descriptive `trigger` value that they can
determine. This is often clear at the endpoint that closes the connection, but
can be less clear at the endpoint that receives the CONNECTION_CLOSE frame.


## spin_bit_updated {#quic-spinbitupdated}

The `spin_bit_updated` event is emitted when the endpoint's spin value changes;
see {{Section 17.4 of QUIC-TRANSPORT}}. It is not emitted when a received packet
sets the spin value to the value it already has. It has Base importance level.

~~~ cddl
QUICSpinBitUpdated = {
    state: bool

    * $$quic-spinbitupdated-extension
}
~~~
{: title="QUICSpinBitUpdated definition"}

## connection_state_updated {#quic-connectionstateupdated}

The `connection_state_updated` event is emitted when the connection changes
state, to track progress through the QUIC handshake and connection close. It
has Base importance level.

{{QUIC-TRANSPORT}} does not define a complete set of connection states or their
transitions, though it names some, such as the closing and draining states.
This document defines the states most likely to be useful for debugging QUIC
connections; the list is not exhaustive.

~~~ cddl
QUICConnectionStateUpdated = {
    ? old: $ConnectionState
    new: $ConnectionState

    * $$quic-connectionstateupdated-extension
}

BaseConnectionStates =
    "attempted" /
    "handshake_started" /
    "handshake_complete" /
    "closed"

GranularConnectionStates =
    "peer_validated" /
    "early_write" /
    "handshake_confirmed" /
    "closing" /
    "draining" /
    "closed"

$ConnectionState /= BaseConnectionStates / GranularConnectionStates
~~~
{: title="QUICConnectionStateUpdated definition"}

QUIC implementations SHOULD log the BaseConnectionStates, and can add the
GranularConnectionStates when more in-depth debugging is required. A tool can
show both kinds in the same way.

The BaseConnectionStates values are:

* "attempted": an Initial packet was sent or received.
* "handshake_started": a Handshake packet was sent or received.
* "handshake_complete": {{Section 4.1.1 of QUIC-TLS}}
* "closed": a CONNECTION_CLOSE frame was sent or received, a Stateless Reset was
  received, or the idle timeout expired.

The GranularConnectionStates values are:

* "peer_validated": {{Section 8.1 of QUIC-TRANSPORT}}
* "early_write": the server can send 1-RTT data because it has sent its TLS
  Finished message, but the handshake is not complete. This data is sometimes
  called 0.5-RTT data.
* "handshake_confirmed": {{Section 4.1.2 of QUIC-TLS}}
* "closing": {{Section 10.2.1 of QUIC-TRANSPORT}}
* "draining": {{Section 10.2.2 of QUIC-TRANSPORT}}
* "closed": the closing or draining state ended, and the endpoint discarded the
  connection state.

The `connection_state_updated` event overlaps with the `connection_closed` and
`connection_started` events, and with the frames logged in events such as
`packet_received`. Still, it can be useful to log state transitions separately,
especially if they map to an internal state machine. Implementations can
therefore use other ConnectionState values that match their internal logic.
A tool can show these custom states in the same way as the defined states; see
{{Section 13 of QLOG-MAIN}}.

## tuple_assigned {#quic-tupleassigned}

The `tuple_assigned` event associates a TupleID with the details of a network
tuple, such as its IP addresses, ports, and connection IDs. It has Base
importance level.

As described in {{Section 9.2.2 of QLOG-MAIN}}, an event can be linked to a
single network tuple by a `tuple` field in its data, whose value is a TupleID.
Encoding tuple details, such as IP addresses or connection IDs, into the TupleID
itself can be cumbersome. This event records them separately, so TupleIDs can
stay short, and their details can be updated as the connection evolves.

The `packet_sent`, `packet_received`, `packet_dropped`, `packet_buffered`, and
`packet_lost` events define an optional `tuple` field, which identifies the tuple
the packet was sent or received on. The `tuple_validation_updated` and
`migration_state_updated` events also define this field. An event that omits
the `tuple` field is associated with the TupleID "", as described below.

~~~ cddl
QUICTupleAssigned = {
    tuple_id: TupleID

    ; the information for traffic going towards the remote receiver
    ? tuple_remote: TupleEndpointInfo

    ; the information for traffic coming in at the local endpoint
    ? tuple_local: TupleEndpointInfo

    * $$quic-tupleassigned-extension
}
~~~
{: title="QUICTupleAssigned definition"}

Implementations choose their own `tuple_id` values. For example, a TupleID can
be an incrementing integer, the first Destination Connection ID associated with
the tuple (or its sequence number), or the two endpoint IP addresses or a hash
of them.

The empty string ("") is a valid TupleID, and it is the default for events that
do not set the `tuple` field. So the initial tuple of a QUIC connection, on
which the handshake occurs (see {{quic-connectionstarted}}), is initially
associated with the TupleID "". Details for this default tuple can be logged
with a `tuple_assigned` event whose `tuple_id` is "". When migrating to a new
tuple, an implementation can log a `tuple_assigned` event for the TupleID ""
with the details of the new tuple, so that only events on other tuples need to
set the `tuple` field. The previous tuple then needs a different TupleID, which
can be assigned with another `tuple_assigned` event.

Because a tuple's details can change during the connection, a TupleID can
appear in several `tuple_assigned` events, and the latest one holds its current
details. The first `tuple_assigned` event for a TupleID indicates that the
TupleID was created, and later ones indicate updates. An event with both
`tuple_local` and `tuple_remote` omitted indicates that the TupleID was
abandoned.

## mtu_updated {#quic-mtuupdated}

The `mtu_updated` event indicates that the estimated Path MTU was updated. This
happens as part of Path MTU discovery; see {{Section 14 of QUIC-TRANSPORT}}. It
has Extra importance level.

~~~ cddl
QUICMTUUpdated = {
    ? old: uint32
    new: uint32
    ? done: bool

    * $$quic-mtuupdated-extension
}
~~~
{: title="QUICMTUUpdated definition"}

The `done` field is true when Path MTU discovery has stopped, for example
because it found a suitable packet size. It defaults to false.

# Transport Events

## version_information {#quic-versioninformation}

The `version_information` event supports QUIC version negotiation; see {{Section
6 of QUIC-TRANSPORT}}. It has Core importance level.

Each QUIC endpoint supports one or more versions. The client sends its first
Initial packet using one of them. A server that does not support that version
can reply with a Version Negotiation packet, which lists the versions the
server supports. This event records the versions that each endpoint supports,
and the chosen version if there is one.

~~~ cddl
QUICVersionInformation = {
    ? server_versions: [+ QuicVersion]
    ? client_versions: [+ QuicVersion]
    ? chosen_version: QuicVersion

    * $$quic-versioninformation-extension
}
~~~
{: title="QUICVersionInformation definition"}

A client logs this event when it sends its first Initial packet. The event
includes `client_versions`, and `chosen_version` holds the version used in that
packet.

If the client then processes a Version Negotiation packet, it logs this event
again with `client_versions`. The event also includes `server_versions`, which
holds the versions from that packet. If the client selects one of them,
`chosen_version` holds it; otherwise, `chosen_version` is absent. A client that
learns that the server negotiated a different version logs this event again with
that version in `chosen_version`.

A Version Negotiation packet can also list reserved versions, which an endpoint
adds to check that its peer ignores unknown versions; see {{Section 6.3 of
QUIC-TRANSPORT}}. Because `server_versions` holds the versions from the packet,
it can include reserved versions.

A server logs this event when it accepts a connection. The event includes
`server_versions`, and `chosen_version` holds the version that the server uses
for the connection. With compatible version negotiation (see {{Section 2.3 of
QUIC-VN}}), this version can differ from the client's, and a server that
processes the client's Version Information can log its Available Versions in
`client_versions`.

A server that sends a Version Negotiation packet does not log this event.
The `packet_sent` event ({{quic-packetsent}}) for its Version Negotiation
packet can list the server's versions in `supported_versions`. A
`packet_received` ({{quic-packetreceived}}) or `packet_dropped`
({{quic-packetdropped}}) event for the packet that triggered it can record the
client's version in `header.version`. The server logs these events before it
creates connection state; see {{handling-unknown-connections}}.

## parameters_set {#quic-parametersset}

The `parameters_set` event logs connection settings, such as transport
parameters. It has Core importance level.

Most of these settings are set once and never change. However, they are often
set at different times during the connection, so a trace can contain several
`parameters_set` events with different fields set.

Some settings have two values: one set by the local endpoint, and one requested
by the peer. The `initiator` field says which side the settings in an event
come from, so it MUST be correct for every setting in that event. Local and
remote settings MUST be logged in separate events. If the local endpoint
changes its behavior based on the peer's settings, the outcome can be logged
with a new event type, or with fields added through
`$$quic-parametersset-extension`; see {{Section 9.2 of QLOG-MAIN}}.

The `initiator` field is required.

~~~ cddl
QUICParametersSet = {
    initiator: Initiator

    ; RFC 9000
    ? original_destination_connection_id: ConnectionID
    ? initial_source_connection_id: ConnectionID
    ? retry_source_connection_id: ConnectionID
    ? stateless_reset_token: StatelessResetToken
    ? disable_active_migration: bool
    ? max_idle_timeout: uint64
    ? max_udp_payload_size: uint64
    ? ack_delay_exponent: uint64
    ? max_ack_delay: uint64
    ? active_connection_id_limit: uint64
    ? initial_max_data: uint64
    ? initial_max_stream_data_bidi_local: uint64
    ? initial_max_stream_data_bidi_remote: uint64
    ? initial_max_stream_data_uni: uint64
    ? initial_max_streams_bidi: uint64
    ? initial_max_streams_uni: uint64
    ? preferred_address: PreferredAddress
    ? unknown_parameters: [* UnknownParameter]

    ; RFC 9221
    ? max_datagram_frame_size: uint64

    ; RFC 9287
    ? grease_quic_bit: bool

    ; RFC 9368
    ? version_information: VersionInformationParameter

    ; draft-ietf-quic-reliable-stream-reset
    ? reset_stream_at: bool

    * $$quic-parametersset-extension
}

VersionInformationParameter = {
    chosen_version: QuicVersion
    available_versions: [* QuicVersion]
}

PreferredAddress = {
    ? address_v4: IPAddressPort
    ? address_v6: IPAddressPort
    connection_id: ConnectionID
    stateless_reset_token: StatelessResetToken
}

UnknownParameter = {
    id: uint64
    ? value: hexstring
}
~~~
{: title="QUICParametersSet definition"}

Each setting starts the connection with its default value, or with no value if
it has no default. A `parameters_set` event that includes a setting replaces
its previous value; settings that the event omits keep their values.

The `grease_quic_bit` and `reset_stream_at` settings are true if the transport
parameter is present. They default to false.

The `version_information` setting holds the Chosen Version and Available
Versions from the version_information transport parameter; see {{Section 3 of
QUIC-VN}}.

Implementations are not required to recognize, process, or support every
parameter that they receive. For example, QUIC implementations ignore
transport parameters that they do not support; see {{Section 7.4.2 of
QUIC-TRANSPORT}}. The `unknown_parameters` field can log the raw values of such
parameters, for example reserved (GREASE) parameters, private extensions, or
experiments.

For 0-RTT, a client uses remembered server transport parameters until the
handshake completes, and then the values from the handshake; see
{{Section 7.4.1 of QUIC-TRANSPORT}}. The `parameters_restored` event
({{quic-parametersrestored}}) logs the remembered values, and `parameters_set`
logs the values from the handshake.

## parameters_restored {#quic-parametersrestored}

The `parameters_restored` event indicates which transport parameters an
endpoint restored from a previous connection for 0-RTT, and their values. The
restored values are always the server's, because only the client sends 0-RTT
data. It has Base importance level.

The event includes only transport parameters that can be restored for 0-RTT.
{{Section 7.4.1 of QUIC-TRANSPORT}} lists the QUIC version 1 parameters that
cannot be restored, and each document that defines a transport parameter says
whether it can.

~~~ cddl
QUICParametersRestored = {
    ; RFC 9000
    ? disable_active_migration: bool
    ? max_idle_timeout: uint64
    ? max_udp_payload_size: uint64
    ? active_connection_id_limit: uint64
    ? initial_max_data: uint64
    ? initial_max_stream_data_bidi_local: uint64
    ? initial_max_stream_data_bidi_remote: uint64
    ? initial_max_stream_data_uni: uint64
    ? initial_max_streams_bidi: uint64
    ? initial_max_streams_uni: uint64

    ; RFC 9221
    ? max_datagram_frame_size: uint64

    ; RFC 9287
    ? grease_quic_bit: bool

    ; draft-ietf-quic-reliable-stream-reset
    ? reset_stream_at: bool

    * $$quic-parametersrestored-extension
}
~~~
{: title="QUICParametersRestored definition"}

## packet_sent {#quic-packetsent}

The `packet_sent` event indicates that a QUIC packet was sent. It has Core
importance level.

~~~ cddl
QUICPacketSent = {
    header: PacketHeader
    ? frames: [* $QuicFrame]
    ? stateless_reset_token: StatelessResetToken
    ? supported_versions: [+ QuicVersion]
    ? raw: RawInfo
    ? datagram_payload_checksum: uint32
    ? is_mtu_probe_packet: bool
    ? tuple: TupleID

    ? trigger:
        "retransmit_reordered" /
        "retransmit_timeout" /
        "pto_probe" /
        "retransmit_crypto" /
        "cc_bandwidth_probe"

    * $$quic-packetsent-extension
}
~~~
{: title="QUICPacketSent definition"}

The `frames` field lists the frames that the packet carries, in the order
described in {{quic-frames}}.

The `stateless_reset_token` field holds the Stateless Reset Token from a
Stateless Reset ({{Section 10.3 of QUIC-TRANSPORT}}), and the
`supported_versions` field holds the Supported Version fields from a Version
Negotiation packet ({{Section 17.2.1 of QUIC-TRANSPORT}}).

The `datagram_payload_checksum` field is described in {{packet-coalescing}}.

The `is_mtu_probe_packet` field defaults to false.

If the packet is not part of normal transmission, the `trigger` field shows why
it was sent:

* "retransmit_reordered": {{Section 6.1.1 of QUIC-RECOVERY}}
* "retransmit_timeout": {{Section 6.1.2 of QUIC-RECOVERY}}
* "pto_probe": {{Section 6.2.4 of QUIC-RECOVERY}}
* "retransmit_crypto": {{Section 6.2.3 of QUIC-RECOVERY}}
* "cc_bandwidth_probe": a congestion controller probe for available bandwidth

## packet_received {#quic-packetreceived}

The `packet_received` event indicates that a QUIC packet was received. It has
Core importance level.

~~~ cddl
QUICPacketReceived = {
    header: PacketHeader
    ? frames: [* $QuicFrame]
    ? stateless_reset_token: StatelessResetToken
    ? supported_versions: [+ QuicVersion]
    ? raw: RawInfo
    ? datagram_payload_checksum: uint32
    ? tuple: TupleID

    ? trigger: "keys_available"

    * $$quic-packetreceived-extension
}
~~~
{: title="QUICPacketReceived definition"}

The `frames` field lists the frames that the packet carries, in the order
described in {{quic-frames}}.

The `stateless_reset_token` field holds the Stateless Reset Token from a
Stateless Reset ({{Section 10.3 of QUIC-TRANSPORT}}), and the
`supported_versions` field holds the Supported Version fields from a Version
Negotiation packet ({{Section 17.2.1 of QUIC-TRANSPORT}}).

The `trigger` field is "keys_available" when the packet was buffered because it
could not be decrypted, and the keys are now available; see
{{quic-packetbuffered}}.

The `datagram_payload_checksum` field is described in {{packet-coalescing}}.

## packet_dropped {#quic-packetdropped}

The `packet_dropped` event indicates that a QUIC packet was dropped. It has
Base importance level.

~~~ cddl
QUICPacketDropped = {
    ? header: PacketHeader
    ? raw: RawInfo
    ? datagram_payload_checksum: uint32
    ? details: {* identifier => any}
    ? tuple: TupleID
    ? trigger:
        "internal_error" /
        "rejected" /
        "unsupported" /
        "invalid" /
        "duplicate" /
        "connection_unknown" /
        "decryption_failure" /
        "keys_unavailable" /
        "general"

    * $$quic-packetdropped-extension
}
~~~
{: title="QUICPacketDropped definition"}

The `header` field can contain only `packet_type`, because the other header
fields might not be decryptable or parsable.

The `trigger` field gives a general reason for dropping the packet, and the
`details` field can hold additional implementation-specific information. Some
example situations for each trigger value include:

* "internal_error": not initialized, out of memory
* "rejected": limits reached, DDoS protection, unwilling to track more tuples
* "unsupported": unknown or unsupported version
* "invalid": packet parsing or validation error
* "duplicate": duplicate packet
* "connection_unknown": packet does not relate to a known connection or
  connection ID
* "decryption_failure": decryption failed
* "keys_unavailable": decryption keys were unavailable
* "general": situations not clearly covered in the other categories

Packets dropped as "unsupported" or "connection_unknown" often cannot be tied to
a connection; see {{handling-unknown-connections}}.

The `datagram_payload_checksum` field is described in {{packet-coalescing}}.

## packet_buffered {#quic-packetbuffered}

The `packet_buffered` event is emitted when a packet is buffered because it
cannot be processed yet, for example because the keys to decrypt it are not
yet available. Its full contents can be logged later, in a `packet_received`
event, once it is processed. It has Base importance level.

~~~ cddl
QUICPacketBuffered = {
    ? header: PacketHeader
    ? raw: RawInfo
    ? datagram_payload_checksum: uint32
    ? tuple: TupleID
    ? trigger:
        "backpressure" /
        "keys_unavailable"

    * $$quic-packetbuffered-extension
}
~~~
{: title="QUICPacketBuffered definition"}

The `header` field can contain only `packet_type`, because the other header
fields might not be available yet.

The `trigger` field is "keys_unavailable" when the packet cannot be decrypted
because the keys are not yet available, and "backpressure" when the parser
cannot keep up and buffers the packet for later processing.

The `datagram_payload_checksum` field is described in {{packet-coalescing}}.

## packets_acked {#quic-packetsacked}

The `packets_acked` event is emitted when one or more sent packets are
acknowledged by the peer for the first time. It has Extra importance level.

Successive ACK frames can acknowledge the same packet, but this event is
emitted only for the first acknowledgment of each packet. This information can
also be deduced from received ACK frames, though finding the first
acknowledgment needs extra processing. Implementations that do not log frame
contents can use this event instead.

~~~ cddl
QUICPacketsAcked = {
    ? packet_number_space: $PacketNumberSpace
    ? packet_numbers: [+ uint64]

    * $$quic-packetsacked-extension
}
~~~
{: title="QUICPacketsAcked definition"}

The `packet_number_space` field defaults to "application_data", the
packet number space that most packets in a typical QUIC connection use.

## udp_datagrams_sent {#quic-udpdatagramssent}

The `udp_datagrams_sent` event indicates that one or more UDP datagrams were
passed to the network socket. It can show how QUIC packet buffers are drained
to the operating system. It has Extra importance level.

~~~ cddl
QUICUDPDatagramsSent = {

    ; number of datagrams that this event covers
    ? count: uint16

    ? raw: [+ RawInfo]

    ; ECN bits in the IP header
    ? ecn: [+ ECN]

    ? datagram_payload_checksums: [+ uint32]

    * $$quic-udpdatagramssent-extension
}
~~~
{: title="QUICUDPDatagramsSent definition"}

The `raw`, `ecn`, and `datagram_payload_checksums` fields each hold one entry
per datagram, in the order in which the datagrams were passed to the network
socket. Each of these fields that is present MUST have the same number of
entries, which is the value of the `count` field if it is present.

The RawInfo fields exclude UDP headers, because QUIC implementations do not
always handle UDP directly.

If an event omits the `ecn` field, the Explicit Congestion Notification (ECN)
bits of each datagram are the same as the last entry of the `ecn` field in the
most recent `udp_datagrams_sent` event that includes it.

The `datagram_payload_checksums` field is described in {{packet-coalescing}}.

## udp_datagrams_received {#quic-udpdatagramsreceived}

The `udp_datagrams_received` event indicates that one or more UDP datagrams
were received from the network socket. It can show how the operating system
passes datagrams to the user-space stack. It has Extra importance level.

~~~ cddl
QUICUDPDatagramsReceived = {

    ; number of datagrams that this event covers
    ? count: uint16

    ? raw: [+ RawInfo]

    ; ECN bits in the IP header
    ? ecn: [+ ECN]

    ? datagram_payload_checksums: [+ uint32]

    * $$quic-udpdatagramsreceived-extension
}
~~~
{: title="QUICUDPDatagramsReceived definition"}

The `raw`, `ecn`, and `datagram_payload_checksums` fields hold one entry per
datagram, in the order in which the datagrams were received from the network
socket. The rule on the number of entries and the exclusion of UDP headers are
the same as in `udp_datagrams_sent` ({{quic-udpdatagramssent}}).

If an event omits the `ecn` field, the ECN bits of each datagram are the same as
the last entry of the `ecn` field in the most recent `udp_datagrams_received`
event that includes it.

The `datagram_payload_checksums` field is described in {{packet-coalescing}}.

## udp_datagram_dropped {#quic-udpdatagramdropped}

The `udp_datagram_dropped` event indicates that a UDP datagram was dropped,
typically because it does not contain a valid QUIC packet. If the datagram
contains a valid QUIC packet that is dropped for another reason, the
`packet_dropped` event ({{quic-packetdropped}}) is used instead. It has Extra
importance level.

~~~ cddl
QUICUDPDatagramDropped = {
    ? raw: RawInfo

    * $$quic-udpdatagramdropped-extension
}
~~~
{: title="QUICUDPDatagramDropped definition"}

The RawInfo fields exclude UDP headers, as in `udp_datagrams_sent`
({{quic-udpdatagramssent}}).

## stream_state_updated {#quic-streamstateupdated}

The `stream_state_updated` event is emitted when the state of a QUIC stream
changes; see {{Section 3 of QUIC-TRANSPORT}}. Most state changes can be
inferred from the frames that are sent and received, but an explicit event can
be easier to use. It has Base importance level.

QUIC stream IDs encode whether a stream is unidirectional or bidirectional
(see {{Section 2.1 of QUIC-TRANSPORT}}), but the optional `stream_type` field
states it directly.

{{Section 3 of QUIC-TRANSPORT}} describes the sending and receiving parts of a
stream, each with its own state machine. The `stream_side` field says which
part's state changed. If both parts change state at the same time, for example
when both become "closed", two events with different `stream_side` values
SHOULD be logged.

~~~ cddl
StreamType = "unidirectional" /
             "bidirectional"

QUICStreamStateUpdated = {
    stream_id: uint64
    ? stream_type: StreamType
    ? old: $StreamState
    new: $StreamState
    stream_side: "sending" /
                 "receiving"
    ? trigger:
        "local" /
        "remote"

    * $$quic-streamstateupdated-extension
}

BaseStreamStates = "idle" /
                   "open" /
                   "closed"

GranularStreamStates =
    "half_closed_local" /
    "half_closed_remote" /
    "ready" /
    "send" /
    "data_sent" /
    "reset_sent" /
    "receive" /
    "size_known" /
    "data_read" /
    "reset_read" /
    "data_received" /
    "reset_received" /
    "destroyed"

$StreamState /= BaseStreamStates / GranularStreamStates
~~~
{: title="QUICStreamStateUpdated definition"}

QUIC implementations SHOULD log the BaseStreamStates, and can add the
GranularStreamStates when more in-depth debugging is required. A tool can show
both kinds in the same way.

Most GranularStreamStates are stream states from {{QUIC-TRANSPORT}}:

* The bidirectional stream states ({{Section 3.4 of QUIC-TRANSPORT}}) are
  "half_closed_local" and "half_closed_remote".
* The sending-side states ({{Section 3.1 of QUIC-TRANSPORT}}) are "ready",
  "send", "data_sent", and "reset_sent".
* The receiving-side states ({{Section 3.2 of QUIC-TRANSPORT}}) are "receive",
  "size_known", "data_read", and "reset_read".
* The states "data_received" and "reset_received" occur on both sides
  ({{Sections 3.1 and 3.2 of QUIC-TRANSPORT}}).

The "destroyed" state is defined by qlog: the implementation has freed the
stream's state.

The `trigger` field can show which endpoint initiated a state change, for
example when a stream is closed because of a RESET_STREAM or STOP_SENDING frame.
It is "local" for a change initiated by a local action and "remote" for one
initiated by a remote action.

## Frame-Related Events {#frame-related-events}

While the `packet_sent` ({{quic-packetsent}}) and `packet_received`
({{quic-packetreceived}}) events can convey all frames contained in a single
QUIC packet, some implementations might not be able or willing to include frame
information at the moment either event is logged.

The `frames_created` and `frames_parsed` events log frames independently of
packets.

A qlog trace can contain both packet- and frame-related events. However, it is
RECOMMENDED that implementations avoid generating events with duplicate or
redundant frame information, since doing so inflates the size of logs.

Where an implementation logs both packet- and frame-related events, the
optional `packet_numbers` field in frame-related events can be used to link
frames to packets explicitly. The field is an array so that a single event can
log frames that belong to different packets. The `frames` and `packet_numbers`
arrays are mapped to each other by the position and order of their entries. If
the `packet_numbers` field is logged, every frame MUST have a corresponding
packet number at the same index.

For example, an instance of the `frames_parsed` event that represents four
STREAM frames received over two packets can be serialized as:

~~~
"frames":[
  {"frame_type":"stream","stream_id":0,"offset":0,
   "raw":{"payload_length":5}},
  {"frame_type":"stream","stream_id":0,"offset":5,
   "raw":{"payload_length":5}},
  {"frame_type":"stream","stream_id":1,"offset":0,
   "raw":{"payload_length":9}},
  {"frame_type":"stream","stream_id":1,"offset":9,
   "raw":{"payload_length":9}}
],
"packet_numbers":[
  1,
  1,
  2,
  2
]
~~~

Frame-related events omit information that is available in the
`packet_received` or `packet_sent` event, such as the packet's encryption
level. Use cases that need such information are better served by those events.

Extensions can use frame-related events to log information that is not
available when a packet-level event is logged, for example because frame
processing was deferred.

### frames_created {#quic-framescreated}

The `frames_created` event indicates that a set of QUIC frames was created. It
has Extra importance level.

~~~ cddl
QUICFramesCreated = {
    frames: [* $QuicFrame]
    ? packet_numbers: [* uint64]

    * $$quic-framescreated-extension
}
~~~
{: title="QUICFramesCreated definition"}

The `frames` field lists the frames that were created, in the order described
in {{quic-frames}}.

### frames_parsed {#quic-framesparsed}

The `frames_parsed` event indicates that a set of QUIC frames was parsed. It has
Extra importance level.

~~~ cddl
QUICFramesParsed = {
    frames: [* $QuicFrame]
    ? packet_numbers: [* uint64]

    * $$quic-framesparsed-extension
}
~~~
{: title="QUICFramesParsed definition"}

The `frames` field lists the frames that were parsed, in the order described
in {{quic-frames}}.

## stream_data_moved {#quic-streamdatamoved}

The `stream_data_moved` event indicates that QUIC stream data moved between
layers. It has Base importance level.

For example, data can move from an application protocol such as HTTP/3 to QUIC
stream buffers, or the other way. Logging these moves can show the flow of
data, how long data stays in each buffer, and the overhead introduced by each
layer.

This event can also show whether received stream data is passed to the
application protocol immediately or in batches. Data can be passed, for
example, once per received packet, or in a batch after all received packets
are processed. This can help identify bottlenecks, flow control issues, or
scheduling problems.

The `raw.length` field gives the number of bytes moved. Because this event
covers stream data only, there are no packet or frame headers, and
`raw.length` MUST reflect that.

The `additional_info` field can log information about the stream state. For
example, an application that moves data into the transport and ends the stream
at the same time can log "fin_set". A transport that has received an
instruction to reset a stream can tell the application with "stream_reset". In
both cases, `raw.length` can be omitted or be zero.

This event covers only data in QUIC streams. For data in QUIC datagrams, see
the `datagram_data_moved` event ({{quic-datagramdatamoved}}).

~~~ cddl
QUICStreamDataMoved = {
    ? stream_id: uint64
    ? offset: uint64

    ? from: $DataLocation
    ? to: $DataLocation

    ? additional_info: $DataMovedAdditionalInfo

    ? raw: RawInfo

    * $$quic-streamdatamoved-extension
}

$DataLocation /= "application" /
                 "transport" /
                 "network"

$DataMovedAdditionalInfo /= "fin_set" /
                            "stream_reset"
~~~
{: title="QUICStreamDataMoved definition"}

## datagram_data_moved {#quic-datagramdatamoved}

The `datagram_data_moved` event indicates that QUIC datagram data (see
{{QUIC-DATAGRAM}}) moved between layers. It has Base importance level.

For example, data can move from an application protocol such as WebTransport to
QUIC buffers, or the other way. Logging these moves can show the flow of data,
how long data stays in each buffer, and the overhead introduced by each layer.

This event can also show whether received datagram data is passed to the
application protocol immediately or in batches. Data can be passed, for
example, once per received packet, or in a batch after all received packets
are processed. This can help identify bottlenecks or scheduling problems.

The `raw.length` field gives the number of bytes moved. Because this event
covers datagram data only, there are no packet or frame headers, and
`raw.length` MUST reflect that.

This event covers only data in QUIC datagrams. For data in QUIC streams, see
the `stream_data_moved` event ({{quic-streamdatamoved}}).

~~~ cddl
QUICDatagramDataMoved = {
    ? from: $DataLocation
    ? to: $DataLocation
    ? raw: RawInfo

    * $$quic-datagramdatamoved-extension
}
~~~
{: title="QUICDatagramDataMoved definition"}

## datagram_dropped {#quic-datagramdropped}

The `datagram_dropped` event indicates that QUIC datagram data (see
{{QUIC-DATAGRAM}}) was discarded locally, before sending or after reception. It
has Base importance level.

The `direction` field identifies the sending or receiving side, and `trigger`
indicates the reason for discarding the data. The `raw.length` field gives the
number of bytes discarded. Because this event covers datagram data only, there
are no packet or frame headers, and `raw.length` MUST reflect that.

Received datagram data can be discarded while its packet is still acknowledged.
For drops of entire QUIC packets, use `packet_dropped` ({{quic-packetdropped}}).

~~~ cddl
QUICDatagramDropped = {
    ? direction: "sending" /
                 "receiving"
    ? raw: RawInfo
    ? trigger:
        "buffer_full" /
        "too_large" /
        text

    * $$quic-datagramdropped-extension
}
~~~
{: title="QUICDatagramDropped definition"}

The `trigger` field is "buffer_full" when a send or receive buffer has
insufficient space, and "too_large" when the datagram data exceeds the maximum
payload size. Other reasons can be logged as free text.

## connection_data_blocked_updated {#quic-connectiondatablockedupdated}

The `connection_data_blocked_updated` event indicates that the QUIC connection
became blocked or unblocked for sending data. It has Extra importance level.

Depending on the reason, a blocked connection cannot send stream data, datagram
data, or both, until that reason is resolved. The `stream_data_blocked_updated`
and `datagram_data_blocked_updated` events give more detail for each type of
data.

~~~ cddl
QUICConnectionDataBlockedUpdated = {
    ? old: $BlockedState
    new: $BlockedState

    ? reason: $BlockedReason

    * $$quic-connectiondatablockedupdated-extension
}

$BlockedState /= "blocked" /
                 "unblocked"

$BlockedReason /= "scheduling" /
                  "pacing" /
                  "amplification_protection" /
                  "congestion_control" /
                  "connection_flow_control" /
                  "stream_flow_control" /
                  "stream_id" /
                  "application"
~~~
{: title="QUICConnectionDataBlockedUpdated definition"}

## stream_data_blocked_updated {#quic-streamdatablockedupdated}

The `stream_data_blocked_updated` event indicates that a QUIC stream became
blocked or unblocked for sending. It has Extra importance level.

~~~ cddl
QUICStreamDataBlockedUpdated = {
    ? old: $BlockedState
    new: $BlockedState

    stream_id: uint64

    ? reason: $BlockedReason

    * $$quic-streamdatablockedupdated-extension
}
~~~
{: title="QUICStreamDataBlockedUpdated definition"}

## datagram_data_blocked_updated {#quic-datagramdatablockedupdated}

The `datagram_data_blocked_updated` event indicates that QUIC datagrams became
blocked or unblocked for sending. It has Extra importance level.

~~~ cddl
QUICDatagramDataBlockedUpdated = {
    ? old: $BlockedState
    new: $BlockedState

    ? reason: $BlockedReason

    * $$quic-datagramdatablockedupdated-extension
}
~~~
{: title="QUICDatagramDataBlockedUpdated definition"}

## tuple_validation_updated {#quic-tuplevalidationupdated}

The `tuple_validation_updated` event logs the progress of path validation on a
tuple; see {{Section 8.2 of QUIC-TRANSPORT}}. It has Extra importance level.

Either endpoint can validate a tuple at any time, including during a connection
migration ({{quic-migrationstateupdated}}). The endpoint that sends the
PATH_CHALLENGE frames logs this event. The `tuple` field identifies the tuple
being validated.

Packet-level events show the start and success of a validation, but not the
endpoint's decision to stop it, which "failed" and "abandoned" record.

~~~ cddl
QUICTupleValidationUpdated = {
    ? old: TupleValidationState
    new: TupleValidationState

    ? tuple: TupleID

    * $$quic-tuplevalidationupdated-extension
}

TupleValidationState =
    "started" /
    "succeeded" /
    "failed" /
    "abandoned"
~~~
{: title="QUICTupleValidationUpdated definition"}

The TupleValidationState values are:

* "started": the endpoint sent the first PATH_CHALLENGE frame of the validation
  ({{Section 8.2.1 of QUIC-TRANSPORT}}).
* "succeeded": the endpoint received, on any tuple, a PATH_RESPONSE frame that
  echoes the data of a PATH_CHALLENGE frame it sent on this tuple ({{Section
  8.2.3 of QUIC-TRANSPORT}}). An acknowledgment of a packet that contained a
  PATH_CHALLENGE frame does not validate the tuple.
* "failed": the endpoint gave up the validation and considers the tuple
  unusable, for example when its "path_validation" timer ({{quic-timerupdated}})
  expired ({{Section 8.2.4 of QUIC-TRANSPORT}}).
* "abandoned": the endpoint stopped the validation for another reason, for
  example because the connection migrated to a different tuple ({{Section 8.2.4
  of QUIC-TRANSPORT}}).

## migration_state_updated {#quic-migrationstateupdated}

The `migration_state_updated` event logs the progress of a connection
migration; see {{Section 9 of QUIC-TRANSPORT}}. It has Extra importance level.

Most details of a migration can be inferred from packet-level events, together
with `tuple_assigned` events. However, it can be useful to log the progress of
the migration, and any decisions made, in a single event. Both the endpoint that
migrates and its peer can log this event. Path validation of the new tuple is
logged with `tuple_validation_updated` events ({{quic-tuplevalidationupdated}}).
The `tuple` field identifies the tuple that the connection migrates to.

~~~ cddl
QUICMigrationStateUpdated = {
    ? old: MigrationState
    new: MigrationState

    ? tuple: TupleID

    * $$quic-migrationstateupdated-extension
}

MigrationState =
    "migration_started" /
    "migration_abandoned" /
    "migration_complete"
~~~
{: title="QUICMigrationStateUpdated definition"}

The MigrationState values are:

* "migration_started": the endpoint sent a non-probing packet on the new tuple
  ({{Section 9.2 of QUIC-TRANSPORT}}), or received one from a new peer address
  ({{Section 9.3 of QUIC-TRANSPORT}}). After a NAT rebinding, only the server
  logs this value.
* "migration_abandoned": the endpoint stopped the migration and returned to the
  previous tuple, for example because validation of the new tuple failed
  ({{Section 9.3.2 of QUIC-TRANSPORT}}).
* "migration_complete": validation of the new tuple succeeded, or the endpoint
  skipped it ({{Section 9.3 of QUIC-TRANSPORT}}), and the endpoint no longer
  sends non-probing packets on the previous tuple.

## timer_updated {#quic-timerupdated}

The `timer_updated` event is emitted when a timer changes state. It has Extra
importance level.

QUIC uses a variety of timers, and how they are used can depend on the
implementation. Implementers can add fields to this event through
`$$quic-timerupdated-extension`, or add timer types through `$TimerType`.

~~~ cddl
$TimerType /= "ack" /
              "pto" /
              "loss_timeout" /
              "path_validation" /
              "handshake_timeout" /
              "idle_timeout"

QUICTimerUpdated = {
    ? timer_type: $TimerType
    ? timer_id: uint64
    ? packet_number_space: $PacketNumberSpace
    event_type: "set" /
                "expired" /
                "cancelled"

    ? delta: float32

    * $$quic-timerupdated-extension
}
~~~
{: title="QUICTimerUpdated definition"}

The `event_type` field takes one of three values:

* "set": the timer is set
* "expired": the timer expired
* "cancelled": the timer was cancelled

An update to an active timer's timeout is logged as a new "set" event.

The recovery timer types correspond to timers in {{Section 6 of
QUIC-RECOVERY}} and {{Appendix A.8 of QUIC-RECOVERY}}:

* "ack": the time threshold loss detection timeout
* "pto": the probe timeout
* "loss_timeout": the single, multi-modal loss detection timer that covers
  both

The other timer types are:

* "path_validation": {{Section 8.2.4 of QUIC-TRANSPORT}}
* "idle_timeout": {{Section 10.1 of QUIC-TRANSPORT}}
* "handshake_timeout": an implementation-specific limit on the duration of the
  handshake

The `timer_id` field distinguishes timers of the same type. For a recovery
timer, the `packet_number_space` field gives the packet number space that the
timer applies to.

If `event_type` is "set", the `delta` field holds the time from this event's
timestamp until the timer expires.

# Security Events

## key_updated {#quic-keyupdated}

The `key_updated` event indicates that a key was installed or updated. It has
Base importance level.

This happens when TLS provides new keys during the handshake, and at each 1-RTT
key update; see {{Section 6 of QUIC-TLS}}.

~~~ cddl
QUICKeyUpdated = {
    key_type: $KeyType
    ? old: hexstring
    ? new: hexstring
    ? key_phase: uint64
    ? trigger:
        "tls" /
        "remote_update" /
        "local_update"

    * $$quic-keyupdated-extension
}
~~~
{: title="QUICKeyUpdated definition"}

The `trigger` field is "tls" for keys installed during the handshake, such as
Initial, Handshake, and 0-RTT keys. It is "remote_update" or "local_update" for
a 1-RTT key update that the peer or the local endpoint initiated.

The `key_phase` field holds the full key phase of 1-RTT keys, which identifies
the generation of keys; it corresponds to @M and @N in Figure 9 in {{Section 6
of QUIC-TLS}}. The Key Phase bit in the packet header is the least significant
bit of this value.

## key_discarded {#quic-keydiscarded}

The `key_discarded` event indicates that a key was discarded. It has Base
importance level.

Keys are discarded, for example, when the connection moves to a new encryption
level during the handshake, or after a key update; see {{Section 4.9 of
QUIC-TLS}}.

~~~ cddl
QUICKeyDiscarded = {
    key_type: $KeyType
    ? key: hexstring
    ? key_phase: uint64
    ? trigger:
        "tls" /
        "remote_update" /
        "local_update"

    * $$quic-keydiscarded-extension
}
~~~
{: title="QUICKeyDiscarded definition"}

The `trigger` field is "tls" for keys discarded as the handshake progresses. It
is "remote_update" or "local_update" for keys discarded after a 1-RTT key update
that the peer or the local endpoint initiated.

The `key_phase` field holds the full key phase of 1-RTT keys, as in
`key_updated` ({{quic-keyupdated}}).

# Recovery Events

Most of the events in this section are kept generic to support different
recovery approaches and congestion control algorithms. The `old`, `new`, and
`trigger` fields of `congestion_state_updated`, for instance, are free text, so
their values depend on the algorithm.

A tool can show such values even when it does not recognize them; see
{{Section 13 of QLOG-MAIN}}. For example, a tool that plots congestion states on
a timeline can label an unknown state with the value of the `new` field.

## recovery_parameters_set {#quic-recoveryparametersset}

The `recovery_parameters_set` event groups initial parameters from both loss
detection and congestion control into a single event. It has Base importance
level.

These parameters are typically set once and never change. Implementations that
change them during the connection MAY emit the `recovery_parameters_set` event
more than once. For example, `max_datagram_size` can change after Path MTU
discovery, and the initial and minimum congestion windows depend on it; see
{{Section 7.2 of QUIC-RECOVERY}}.

The `reordering_threshold` field contains the packet threshold for loss detection,
or "disabled" if packet-threshold loss detection is disabled. The
`time_threshold` field is a multiple of the RTT, and
`persistent_congestion_threshold` is a multiple of the PTO. The
`max_datagram_size` field and the congestion window fields are in bytes.

~~~ cddl
QUICRecoveryParametersSet = {
    ; Loss detection, see RFC 9002 Appendix A.2
    ? reordering_threshold: uint16 / "disabled"
    ? time_threshold: float32
    timer_granularity: uint16
    ? initial_rtt: float32

    ; Congestion control, see RFC 9002 Appendix B.2
    ? max_datagram_size: uint32
    ? initial_congestion_window: uint64
    ? minimum_congestion_window: uint64
    ? loss_reduction_factor: float32
    ? persistent_congestion_threshold: uint16

    ? congestion_controller: text
    ? congestion_controller_parameters: {* identifier => any}

    * $$quic-recoveryparametersset-extension
}
~~~
{: title="QUICRecoveryParametersSet definition"}

The `congestion_controller` field contains the name of the congestion control
algorithm, for example "newreno" for the algorithm in {{Section 7 of
QUIC-RECOVERY}}. This document does not define values for this field.
Implementations can realize the same algorithm differently, so the same name in
traces from two implementations does not mean that they behave the same.

The congestion control fields of this event apply to any congestion controller
that has a parameter with the same meaning. For example,
`loss_reduction_factor` can hold the multiplicative decrease factor of CUBIC
({{?CUBIC=RFC9438}}).

Parameters that this document does not define, such as those of other loss
detection and recovery algorithms, can be added through
`$$quic-recoveryparametersset-extension`. Parameters of the congestion
controller that have no field of their own can be logged in
`congestion_controller_parameters`. A parameter that has a field of its own is
not repeated there.

The meaning of each entry in `congestion_controller_parameters` depends on the
congestion controller and the implementation. Tools can display the entries
together with `congestion_controller` without knowing what they mean. However,
tools cannot assume that entries with the same name in traces from different
implementations mean the same thing.

If a later `recovery_parameters_set` event contains
`congestion_controller_parameters`, its value replaces the earlier one. The
field therefore lists every parameter of the congestion controller that is in
effect.

## recovery_metrics_updated {#quic-recoverymetricsupdated}

The `recovery_metrics_updated` event is emitted when one or more of the
observable recovery metrics change value. It has Core importance level.

Implementations SHOULD group all metric updates that happen at or around the
same time into a single `recovery_metrics_updated` event. For example, if
`min_rtt` and `smoothed_rtt` change at the same time, they are logged in one
event, not two. Each event is only guaranteed to contain at least one of the
listed metrics.

~~~ cddl
QUICRecoveryMetricsUpdated = {
    ; Loss detection, see RFC 9002 Appendix A.3
    ? min_rtt: float32
    ? smoothed_rtt: float32
    ? latest_rtt: float32
    ? rtt_variance: float32
    ? pto_count: uint16

    ; Congestion control, see RFC 9002 Appendix B.2
    ? congestion_window: uint64
    ? bytes_in_flight: uint64
    ? ssthresh: uint64
    ? packets_in_flight: uint64
    ? pacing_rate: uint64

    * $$quic-recoverymetricsupdated-extension
}
~~~
{: title="QUICRecoveryMetricsUpdated definition"}

The `congestion_window`, `bytes_in_flight`, and `ssthresh` fields are in bytes,
and `pacing_rate` is in bits per second. The `packets_in_flight` field counts
packets in flight across all packet number spaces.

Implementations SHOULD log only values that changed. To make logging easier,
they can repeat a previously reported value; for example, two consecutive
`recovery_metrics_updated` events can report the same `min_rtt`.

Metrics that this document does not define, such as those of other loss
detection and recovery algorithms, can be added through
`$$quic-recoverymetricsupdated-extension`.

## congestion_state_updated {#quic-congestionstateupdated}

The `congestion_state_updated` event indicates when the congestion controller
enters a new state that changes its behavior. It has Base importance level.

This document does not define values for the event's fields. Congestion control
algorithms have different states and different causes for moving between them,
and implementations can realize the same algorithm differently. For example, the
NewReno controller in {{Section 7.3 of QUIC-RECOVERY}} has three states: slow
start, recovery, and congestion avoidance.

~~~ cddl
QUICCongestionStateUpdated = {
    ? old: text
    new: text
    ? trigger: text

    * $$quic-congestionstateupdated-extension
}
~~~
{: title="QUICCongestionStateUpdated definition"}

The `trigger` field SHOULD be logged if a state change can have more than one
cause. For example, NewReno enters recovery when it detects packet loss or
when the ECN-CE count increases, so the `trigger` field shows which of the two
caused the change.

## packet_lost {#quic-packetlost}

The `packet_lost` event is emitted when loss detection declares a packet lost.
It has Core importance level.

~~~ cddl
QUICPacketLost = {
    ? header: PacketHeader

    ? frames: [* $QuicFrame]
    ? is_mtu_probe_packet: bool
    ? tuple: TupleID
    ? trigger:
        "reordering_threshold" /
        "time_threshold" /
        "pto_expired"

    * $$quic-packetlost-extension
}
~~~
{: title="QUICPacketLost definition"}

The `header` field identifies the lost packet. Packet numbers are unique only
within a packet number space ({{Section 12.3 of QUIC-TRANSPORT}}), so
`packet_type` and `packet_number` together link the loss to its `packet_sent`
event ({{quic-packetsent}}).

The `frames` field lists the frames that the lost packet carried, in the order
described in {{quic-frames}}. It is optional, because not all implementations
keep sent packets in full. The data that is then marked for retransmission can
be logged with the `marked_for_retransmit` event ({{quic-markedforretransmit}}).

The `is_mtu_probe_packet` field marks a packet that was sent as a Path MTU
probe. The loss of such a packet is not a reliable sign of congestion; see
{{Section 14.4 of QUIC-TRANSPORT}}. It defaults to false.

The `trigger` field SHOULD be logged. Its value shows how loss detection
declared the packet lost:

* "reordering_threshold": {{Section 6.1.1 of QUIC-RECOVERY}}
* "time_threshold": {{Section 6.1.2 of QUIC-RECOVERY}}
* "pto_expired": the probe timeout expired, and the sender declared the packet
  lost instead of sending a probe; see {{Section 6.2.4 of QUIC-RECOVERY}}

## marked_for_retransmit {#quic-markedforretransmit}

The `marked_for_retransmit` event indicates which data was marked for
retransmission after packet loss was detected. It has Extra importance level.

This single event covers all types of retransmittable data, which it logs using
the existing QUIC frame definitions.

A `packet_lost` event ({{quic-packetlost}}) records that a packet was declared
lost, and can list the frames it carried. A `marked_for_retransmit` event
records what the implementation then marks for retransmission. The two can
differ, because not every frame is retransmitted (ACK and PADDING frames never
are), and retransmitted data need not be sent in the same frames; see
{{Section 13.3 of QUIC-TRANSPORT}}.

An implementation that retransmits the frames of a lost packet unchanged can
log them here, or skip this event and use the frames in the `packet_lost` event
instead. An implementation with more complex logic, such as one that marks
ranges of a stream's send buffer as in flight, or one that does not keep sent
frames in full, can log frames that describe the data it marked for
retransmission. These frames need not match any frame that was sent or will be
sent.

If an implementation logs `packet_sent` events, tools can infer much of this
data from them. For example, overlapping stream offsets and lengths show when
data was retransmitted.

~~~ cddl
QUICMarkedForRetransmit = {
    frames: [+ $QuicFrame]

    * $$quic-markedforretransmit-extension
}
~~~
{: title="QUICMarkedForRetransmit definition"}

## ecn_state_updated {#quic-ecnstateupdated}

The `ecn_state_updated` event indicates a progression in the ECN state machine
as described in {{Appendix A.4 of QUIC-TRANSPORT}}. It has Extra importance
level.

~~~ cddl
QUICECNStateUpdated = {
    ? old: ECNState
    new: ECNState
    ? trigger: text

    * $$quic-ecnstateupdated-extension
}

ECNState =
    "testing" /
    "unknown" /
    "failed" /
    "capable"
~~~
{: title="QUICECNStateUpdated definition"}

The ECNState values are the ECN states defined in {{Appendix A.4 of
QUIC-TRANSPORT}}.

The `trigger` field can be used to log why the state changed, for example which
ECN validation check in {{Section 13.4.2 of QUIC-TRANSPORT}} failed.


# QUIC Data Type Definitions {#quic-data-types}

The following data type definitions can be used in QUIC events.

## QuicVersion

A QuicVersion holds the 32-bit version number from the wire in `value`, and a
label for that version in `name`.

~~~ cddl
QuicVersion = {
    ? value: hexstring
    ? name: QuicVersionName
}

QuicVersionName = $QuicVersionName / text

; 0x00000000, see RFC 8999
$QuicVersionName /= "version_negotiation" /
                    ; 0x00000001, see RFC 9000
                    "v1" /
                    ; 0x6b3343cf, see RFC 9369
                    "v2" /
                    ; 0x?a?a?a?a, see RFC 9000
                    "reserved"
~~~
{: title="QuicVersion definition"}

The value 0x00000000 is reserved for Version Negotiation; see {{Section 6 of
?QUIC-INVARIANTS=RFC8999}}. The value 0x6b3343cf is QUIC version 2; see
{{Section 3.1 of ?QUIC-V2=RFC9369}}. Versions that follow the pattern
0x?a?a?a?a are reserved to exercise version negotiation; see {{Section 15 of
QUIC-TRANSPORT}}.

For example, a QUIC version 2 packet header logs its version as follows:

~~~
"version": {
  "value": "6b3343cf",
  "name": "v2"
}
~~~
{: title="QuicVersion example"}

Event schemas can add version labels by extending the `$QuicVersionName`
socket; see {{Section 9.2 of QLOG-MAIN}}.

## ConnectionID

~~~ cddl
ConnectionID = hexstring
~~~
{: title="ConnectionID definition"}

## Initiator

~~~ cddl
Initiator = "local" /
            "remote"
~~~
{: title="Initiator definition"}

## IPAddressPort {#ipaddressport}

~~~ cddl
IPAddressPort = {
    ip: text / hexstring
    port: uint16
} / text
~~~
{: title="IPAddressPort definition"}

Some QUIC implementations do not handle sockets directly, so they cannot log IP
addresses or ports.

The `ip` field holds the IP address as text, such as "192.0.2.1" for IPv4 or
"2001:db8::1" for IPv6, or as raw bytes in a `hexstring`. Raw bytes avoid
ambiguity, because one address can have several text forms.

For privacy or security reasons, an IPAddressPort can instead be an
application-defined string that redacts the IP address and port.

## TupleEndpointInfo {#tupleendpointinfo}

TupleEndpointInfo describes one half, or direction, of a four-tuple. A full
tuple has two halves: the server sends to the client's IP address and port,
and the client sends to the server's IP address and port. Each direction uses
its own destination connection ID.

Event data definitions that log tuple information SHOULD therefore include two
TupleEndpointInfo instances, one for each half of the tuple.

~~~ cddl
TupleEndpointInfo = {
    ? address_v4: IPAddressPort
    ? address_v6: IPAddressPort

    ? connection_ids: [+ ConnectionID]

    * $$quic-tupleendpointinfo-extension
}
~~~
{: title="TupleEndpointInfo definition"}

Each half of a tuple usually uses one connection ID at a time. The
`connection_ids` field is an array because a half can have several, for example
when an endpoint still accepts an earlier connection ID that its peer has not
yet retired ({{Section 5.1.2 of QUIC-TRANSPORT}}). The array can also hold
earlier connection IDs, so that tools can link packets that used them to this
tuple.

## PacketType

~~~ cddl
$PacketType /= "initial" /
               "handshake" /
               "0RTT" /
               "1RTT" /
               "retry" /
               "version_negotiation" /
               "stateless_reset" /
               "unknown"
~~~
{: title="PacketType definition"}

## PacketNumberSpace

~~~ cddl
$PacketNumberSpace /= "initial" /
                      "handshake" /
                      "application_data"
~~~
{: title="PacketNumberSpace definition"}

## PacketHeader

If the logger does not recognize a packet type, `packet_type` can be
"unknown", and `packet_type_value` then holds the numerical value; see
{{Section 9.4 of QLOG-MAIN}}.

PacketHeader omits the fixed bit and the reserved bits because QUIC version 1
gives them fixed values; see {{Section 17 of QUIC-TRANSPORT}}. Their values can
be logged in the `raw.data` field of the event that logs the PacketHeader.

QUIC extensions that use these bits, such as the QUIC Bit greasing extension
({{GREASEBIT}}), can log that use with new events, similar to
`spin_bit_updated`, or with fields added to PacketHeader through
`$$quic-packetheader-extension`.

For Initial, 0-RTT, and Handshake packets, the Length field in the packet header
is not logged. Its value is the sum of the packet number length
(`packet_number_length`), the payload length (`raw.payload_length`), and the
16-byte AEAD tag; see {{Section 17.2 of QUIC-TRANSPORT}}.

~~~ cddl
PacketHeader = {
    packet_type: $PacketType
    ? packet_type_value: uint64
    ? spin_bit: bool
    ? key_phase: uint64
    ? key_phase_bit: bool
    ? packet_number_length: uint8
    ? packet_number: uint64
    ? token: Token
    ? version: QuicVersion
    ? scil: uint8
    ? dcil: uint8
    ? scid: ConnectionID
    ? dcid: ConnectionID

    * $$quic-packetheader-extension
}
~~~
{: title="PacketHeader definition"}

PacketHeader has no fields for the encryption level or the packet number space,
because `packet_type` implies them for the packet types that have them.

The `spin_bit` field holds the Spin Bit from the header of a 1-RTT packet
({{Section 17.3.1 of QUIC-TRANSPORT}}).

If the full key phase was determined from the Key Phase bit of a 1-RTT packet,
it is logged in `key_phase`. Otherwise, the bit itself can be logged in
`key_phase_bit`.

The `packet_number_length` and `packet_number` fields hold the length in bytes
and the full value of the packet number of an Initial, 0-RTT, Handshake, or
1-RTT packet.

The `token` field holds the Token field from an Initial packet ({{Section
17.2.2 of QUIC-TRANSPORT}}) or the Retry Token field from a Retry packet
({{Section 17.2.5 of QUIC-TRANSPORT}}).

The `version`, `dcil`, `dcid`, `scil`, and `scid` fields hold the Version,
Destination Connection ID Length, Destination Connection ID, Source Connection
ID Length, and Source Connection ID fields from the packet header, for the
packet types that have them; see {{Section 17 of QUIC-TRANSPORT}}.

## Token

~~~ cddl
Token = {
    ? type: $TokenType
    ? details: {
        * identifier => any
    }
    ? raw: RawInfo

    * $$quic-token-extension
}

$TokenType /= "retry" /
              "new_token"
~~~
{: title="Token definition"}

The token carried in an Initial packet is either a token from a Retry packet,
or one that the server provided earlier in a NEW_TOKEN frame, for address
validation in a later connection; see {{Section 8.1.3 of QUIC-TRANSPORT}}.
Both kinds typically encode metadata that the server uses to check the token,
but the metadata and its format are implementation-specific. The `details`
field can log that metadata after decoding it, such as the client's IP address
or the time the token was created.

The `type` field is "retry" for a token from a Retry packet, and "new_token" for
a token from a NEW_TOKEN frame. A Retry packet or a NEW_TOKEN frame implies the
type of the token it carries. A token in an Initial packet can be of either
type, which only the server can determine.

## StatelessResetToken

~~~ cddl
StatelessResetToken = hexstring
~~~
{: title="StatelessResetToken definition"}

A StatelessResetToken holds a 16-byte stateless reset token; see
{{Section 10.3 of QUIC-TRANSPORT}}.

## KeyType

~~~ cddl
$KeyType /= "server_initial_secret" /
            "client_initial_secret" /
            "server_handshake_secret" /
            "client_handshake_secret" /
            "server_0rtt_secret" /
            "client_0rtt_secret" /
            "server_1rtt_secret" /
            "client_1rtt_secret"
~~~
{: title="KeyType definition"}

## ECN

ECN holds the ECN codepoint carried in the IP header; see {{Section 13.4 of
QUIC-TRANSPORT}}.

~~~ cddl
ECN = "Not-ECT" / "ECT(1)" / "ECT(0)" / "CE"
~~~
{: title="ECN definition"}

## QUIC Frames {#quic-frames}

The generic `$QuicFrame` is defined as a CDDL "type socket" extension
point. Event schemas add QUIC frame types to it with the `/=` operator; see
{{Section 9.2 of QLOG-MAIN}}.

Implementations SHOULD log the frames of a packet in the order they appear in
the packet. This applies to every event with a `frames` field: `packet_sent`,
`packet_received`, `packet_lost`, `frames_created`, and `frames_parsed`. In
`frames_created` and `frames_parsed`, frames that have the same packet number in
`packet_numbers` therefore appear in the order they have in that packet.

The QUIC frame types defined in this document are as follows:

~~~ cddl
QuicBaseFrames = PaddingFrame /
                 PingFrame /
                 AckFrame /
                 ResetStreamFrame /
                 ResetStreamAtFrame /
                 StopSendingFrame /
                 CryptoFrame /
                 NewTokenFrame /
                 StreamFrame /
                 MaxDataFrame /
                 MaxStreamDataFrame /
                 MaxStreamsFrame /
                 DataBlockedFrame /
                 StreamDataBlockedFrame /
                 StreamsBlockedFrame /
                 NewConnectionIDFrame /
                 RetireConnectionIDFrame /
                 PathChallengeFrame /
                 PathResponseFrame /
                 ConnectionCloseFrame /
                 HandshakeDoneFrame /
                 UnknownFrame /
                 DatagramFrame

$QuicFrame /= QuicBaseFrames
~~~
{: title="QuicBaseFrames definition"}

### PaddingFrame

A PADDING frame is a single byte with the value 0, so each padding byte is its
own frame; see {{Section 19.1 of QUIC-TRANSPORT}}. Logging each one as a
separate PaddingFrame could add hundreds of entries to a single packet-level
event, for example when a client pads an Initial packet to 1200 bytes.
Implementations SHOULD instead log a single PaddingFrame for each run of
consecutive PADDING frames, and set its `raw.length` field to the number of
PADDING frames in that run.

~~~ cddl
PaddingFrame = {
    frame_type: "padding"
    ? raw: RawInfo
}
~~~
{: title="PaddingFrame definition"}

### PingFrame

~~~ cddl
PingFrame = {
    frame_type: "ping"
    ? raw: RawInfo
}
~~~
{: title="PingFrame definition"}

### AckFrame

~~~ cddl
AckRange = [1*2 uint64]

AckFrame = {
    frame_type: "ack"
    ? ack_delay: float32

    ? acked_ranges: [+ AckRange]
    ? ect1: uint64
    ? ect0: uint64
    ? ce: uint64
    ? raw: RawInfo
}
~~~
{: title="AckFrame definition"}

An AckRange is either a single packet number, such as `[7]`, or two packet
numbers, such as `[1,2]`. Two numbers give the lowest and the highest packet
number in the range, both included. For example, `acked_ranges` can be
`[[1,2],[4,5],[7],[10,22]]`.

The ranges in `acked_ranges` do not have to be in order; for example,
`[[5,9],[1,4]]` is valid.

The two numbers in a range can be equal; for example, `[120,120]` means that
packet 120 was acknowledged. In that case, implementations SHOULD log `[120]`
instead, and tools MUST handle both forms.

The `ect0`, `ect1`, and `ce` fields hold the ECN Counts of the frame. Only ACK
frames of type 0x03 carry them; see {{Section 19.3 of QUIC-TRANSPORT}}.

### ResetStreamFrame

If the logger does not recognize an application error code, `error` can be
"unknown", and `error_code` then holds the numerical value; see {{Section 9.4
of QLOG-MAIN}}.

~~~ cddl
ResetStreamFrame = {
    frame_type: "reset_stream"
    stream_id: uint64
    error: $ApplicationError

    ? error_code: uint64
    final_size: uint64
    ? raw: RawInfo
}
~~~
{: title="ResetStreamFrame definition"}

The `final_size` field holds the Final Size field of the frame; see
{{Section 19.4 of QUIC-TRANSPORT}}.

### ResetStreamAtFrame

The RESET_STREAM_AT frame is defined in {{Section 4 of RESET-STREAM-AT}}.

If the logger does not recognize an application error code, `error` can be
"unknown", and `error_code` then holds the numerical value; see {{Section 9.4
of QLOG-MAIN}}.

~~~ cddl
ResetStreamAtFrame = {
    frame_type: "reset_stream_at"
    stream_id: uint64
    error: $ApplicationError

    ? error_code: uint64
    final_size: uint64
    reliable_size: uint64
    ? raw: RawInfo
}
~~~
{: title="ResetStreamAtFrame definition"}

The `final_size` and `reliable_size` fields hold the Final Size and Reliable
Size fields of the frame; see {{Section 4 of RESET-STREAM-AT}}.


### StopSendingFrame

If the logger does not recognize an application error code, `error` can be
"unknown", and `error_code` then holds the numerical value; see {{Section 9.4
of QLOG-MAIN}}.

~~~ cddl
StopSendingFrame = {
    frame_type: "stop_sending"
    stream_id: uint64
    error: $ApplicationError

    ? error_code: uint64

    ? raw: RawInfo
}
~~~
{: title="StopSendingFrame definition"}

### CryptoFrame

The `raw.payload_length` field holds the length of the crypto data, and MUST be
logged. The other sub-fields of the `raw` field are optional.

~~~ cddl
CryptoFrame = {
    frame_type: "crypto"
    offset: uint64
    raw: RawInfo
}
~~~
{: title="CryptoFrame definition"}

### NewTokenFrame

~~~ cddl
NewTokenFrame = {
    frame_type: "new_token"
    token: Token
    ? raw: RawInfo
}
~~~
{: title="NewTokenFrame definition"}

### StreamFrame

The `raw.payload_length` field holds the length of the stream data. If the
STREAM frame has a Length field, `raw.payload_length` MUST be logged. If the
frame has no Length field, the stream data extends to the end of the packet
({{Section 19.8 of QUIC-TRANSPORT}}), and `raw.payload_length` MAY be logged.

The `offset` field defaults to 0, and the `fin` field defaults to false.

~~~ cddl
StreamFrame = {
    frame_type: "stream"
    stream_id: uint64
    ? offset: uint64
    ? fin: bool
    ? raw: RawInfo
}
~~~
{: title="StreamFrame definition"}

### MaxDataFrame

~~~ cddl
MaxDataFrame = {
    frame_type: "max_data"
    maximum: uint64
    ? raw: RawInfo
}
~~~
{: title="MaxDataFrame definition"}

### MaxStreamDataFrame

~~~ cddl
MaxStreamDataFrame = {
    frame_type: "max_stream_data"
    stream_id: uint64
    maximum: uint64
    ? raw: RawInfo
}
~~~
{: title="MaxStreamDataFrame definition"}

### MaxStreamsFrame

~~~ cddl
MaxStreamsFrame = {
    frame_type: "max_streams"
    stream_type: StreamType
    maximum: uint64
    ? raw: RawInfo
}
~~~
{: title="MaxStreamsFrame definition"}

### DataBlockedFrame

~~~ cddl
DataBlockedFrame = {
    frame_type: "data_blocked"
    limit: uint64
    ? raw: RawInfo
}
~~~
{: title="DataBlockedFrame definition"}

### StreamDataBlockedFrame

~~~ cddl
StreamDataBlockedFrame = {
    frame_type: "stream_data_blocked"
    stream_id: uint64
    limit: uint64
    ? raw: RawInfo
}
~~~
{: title="StreamDataBlockedFrame definition"}

### StreamsBlockedFrame

~~~ cddl
StreamsBlockedFrame = {
    frame_type: "streams_blocked"
    stream_type: StreamType
    limit: uint64
    ? raw: RawInfo
}
~~~
{: title="StreamsBlockedFrame definition"}

### NewConnectionIDFrame

~~~ cddl
NewConnectionIDFrame = {
    frame_type: "new_connection_id"
    sequence_number: uint64
    retire_prior_to: uint64
    ? connection_id_length: uint8
    connection_id: ConnectionID
    ? stateless_reset_token: StatelessResetToken
    ? raw: RawInfo
}
~~~
{: title="NewConnectionIDFrame definition"}

The `connection_id_length` field holds the Length field of the frame; see
{{Section 19.15 of QUIC-TRANSPORT}}. It keeps the original length when
`connection_id` is truncated, for example for privacy reasons; see
{{Section 9.5.1 of QLOG-MAIN}}.

### RetireConnectionIDFrame

~~~ cddl
RetireConnectionIDFrame = {
    frame_type: "retire_connection_id"
    sequence_number: uint64
    ? raw: RawInfo
}
~~~
{: title="RetireConnectionIDFrame definition"}

### PathChallengeFrame

~~~ cddl
PathChallengeFrame = {
    frame_type: "path_challenge"
    ? data: hexstring
    ? raw: RawInfo
}
~~~
{: title="PathChallengeFrame definition"}

The `data` field holds the 8-byte Data field of the frame; see
{{Section 19.17 of QUIC-TRANSPORT}}.

### PathResponseFrame

~~~ cddl
PathResponseFrame = {
    frame_type: "path_response"
    ? data: hexstring
    ? raw: RawInfo
}
~~~
{: title="PathResponseFrame definition"}

The `data` field holds the 8-byte Data field of the frame; see
{{Section 19.18 of QUIC-TRANSPORT}}.

### ConnectionCloseFrame

If the logger does not recognize an error code, `error` can be "unknown", and
`error_code` then holds the numerical value; see {{Section 9.4 of QLOG-MAIN}}.

The `trigger_frame_type` field logs the Frame Type field, which only the
transport variant of CONNECTION_CLOSE (type 0x1c) carries; see {{Section 19.19
of QUIC-TRANSPORT}}. If the logger recognizes the frame type,
`trigger_frame_type` holds the frame type string, such as "stream". If the
logger does not recognize the frame type, `trigger_frame_type` can be "unknown",
and `trigger_frame_type_value` then holds the numerical value; see {{Section 9.4
of QLOG-MAIN}}. A value of 0 means that the sender did not know the frame type,
so it is also logged as "unknown", not "padding".

The reason phrase in a CONNECTION_CLOSE frame is a byte sequence, which
{{Section 19.19 of QUIC-TRANSPORT}} recommends be UTF-8. The `reason` field
holds the reason phrase decoded as UTF-8. A reason phrase that is not valid
UTF-8 cannot be held in this field without loss. Implementations SHOULD log such
a reason phrase in the `reason_bytes` field, which holds the bytes as received.
Implementations SHOULD log at least one form and MAY log both.

~~~ cddl
ErrorSpace = "transport" /
             "application"

ConnectionCloseFrame = {
    frame_type: "connection_close"
    ? error_space: ErrorSpace
    ? error: $TransportError / CryptoError /
             $ApplicationError

    ? error_code: uint64

    ? reason: text
    ? reason_bytes: hexstring

    ? trigger_frame_type: text
    ? trigger_frame_type_value: uint64
    ? raw: RawInfo
}
~~~
{: title="ConnectionCloseFrame definition"}

### HandshakeDoneFrame

~~~ cddl
HandshakeDoneFrame = {
    frame_type: "handshake_done"
    ? raw: RawInfo
}
~~~
{: title="HandshakeDoneFrame definition"}

### UnknownFrame

The `frame_type_value` field holds the numerical value of the frame type; see
{{Section 9.4 of QLOG-MAIN}}.

~~~ cddl
UnknownFrame = {
    frame_type: "unknown"
    frame_type_value: uint64
    ? raw: RawInfo
}
~~~
{: title="UnknownFrame definition"}

### DatagramFrame

The DATAGRAM frame is defined in {{Section 4 of QUIC-DATAGRAM}}.

The `raw.payload_length` field holds the length of the datagram data. If the
DATAGRAM frame has a Length field, `raw.payload_length` MUST be logged. If the
frame has no Length field, the datagram data extends to the end of the packet,
and `raw.payload_length` MAY be logged.

~~~ cddl
DatagramFrame = {
    frame_type: "datagram"
    ? raw: RawInfo
}
~~~
{: title="DatagramFrame definition"}

## TransportError

The generic `$TransportError` is defined as a CDDL "type socket" extension
point. Event schemas add transport errors to it with the `/=` operator; see
{{Section 9.2 of QLOG-MAIN}}.

~~~ cddl
$TransportError /= "no_error" /
                   "internal_error" /
                   "connection_refused" /
                   "flow_control_error" /
                   "stream_limit_error" /
                   "stream_state_error" /
                   "final_size_error" /
                   "frame_encoding_error" /
                   "transport_parameter_error" /
                   "connection_id_limit_error" /
                   "protocol_violation" /
                   "invalid_token" /
                   "application_error" /
                   "crypto_buffer_exceeded" /
                   "key_update_error" /
                   "aead_limit_reached" /
                   "no_viable_path" /
                   "version_negotiation_error" /
                   "unknown"
~~~
{: title="TransportError definition"}

There is no value for CRYPTO_ERROR, because it is a range of error codes; see
{{Section 20.1 of QUIC-TRANSPORT}}. A crypto error is logged as a CryptoError
({{cryptoerror}}) instead.

## ApplicationError

Application errors are defined by the application protocol that runs on top of
QUIC, such as HTTP/3, so this document cannot list them. `$ApplicationError` is
instead defined as a CDDL "type socket" extension point, with a single
"unknown" value.

~~~ cddl
$ApplicationError /= "unknown"
~~~
{: title="ApplicationError definition"}

An event schema for an application protocol that defines error strings MUST add
them by extending the `$ApplicationError` socket; see
{{Section 9.2 of QLOG-MAIN}}.

## CryptoError {#cryptoerror}

A TLS alert is converted into a QUIC error code by adding the alert's
AlertDescription value to 0x0100; see {{Section 4.8 of QUIC-TLS}}.

A fixed list of strings does not fit this range well, so a CryptoError value is
"crypto_error_" followed by the resulting QUIC error code in lowercase
hexadecimal, from "crypto_error_0x100" to "crypto_error_0x1ff". For example, a
handshake_failure alert, which is 0x0128 in QUIC, is logged as
"crypto_error_0x128".

~~~ cddl
; all strings from "crypto_error_0x100" to "crypto_error_0x1ff"
CryptoError = text .regexp "crypto_error_0x1[0-9a-f][0-9a-f]"
~~~
{: title="CryptoError definition"}

# Handling Packet Coalescing {#packet-coalescing}

Multiple QUIC packets can be coalesced into a single UDP datagram, especially
during the handshake; see {{Section 12.2 of QUIC-TRANSPORT}}. Neither QUIC nor
UDP provides a way to tell which packets shared a datagram.

To let tools match packet-level events to UDP datagram events, the optional
`datagram_payload_checksum` field of the `packet_sent`, `packet_received`,
`packet_dropped`, and `packet_buffered` events carries a 32-bit CRC32c of the
UDP payload, calculated as described in {{Section 11.3 of !RFC9868}}. The
`udp_datagrams_sent` and `udp_datagrams_received` events carry one checksum per
datagram, in their `datagram_payload_checksums` field.

# Security and Privacy Considerations

The security and privacy considerations discussed in {{Section 14 of
QLOG-MAIN}} apply to this document as well.

# IANA Considerations

This document registers a new entry in the "qlog event schema URIs" registry,
which was created in {{Section 15 of QLOG-MAIN}}:

Event schema URI:
: urn:ietf:params:qlog:events:quic

Namespace:
: quic

Event Types:
: server_listening,
  connection_started,
  connection_closed,
  spin_bit_updated,
  connection_state_updated,
  tuple_assigned,
  mtu_updated,
  version_information,
  parameters_set,
  parameters_restored,
  packet_sent,
  packet_received,
  packet_dropped,
  packet_buffered,
  packets_acked,
  udp_datagrams_sent,
  udp_datagrams_received,
  udp_datagram_dropped,
  stream_state_updated,
  frames_created,
  frames_parsed,
  stream_data_moved,
  datagram_data_moved,
  datagram_dropped,
  connection_data_blocked_updated,
  stream_data_blocked_updated,
  datagram_data_blocked_updated,
  tuple_validation_updated,
  migration_state_updated,
  timer_updated,
  key_updated,
  key_discarded,
  recovery_parameters_set,
  recovery_metrics_updated,
  congestion_state_updated,
  packet_lost,
  marked_for_retransmit,
  ecn_state_updated

Description:
: Event definitions related to the QUIC transport protocol.

Reference:
: {{quic-schema}}

--- back

# Acknowledgements
{:numbered="false"}

Much of the initial work by Robin Marx was done at the Hasselt and KU Leuven
Universities.

Thanks to Jana Iyengar, Brian Trammell, Dmitri Tikhonov, Stephen Petrides, Jari
Arkko, Marcus Ihlar, Victor Vasiliev, Mirja Kühlewind, Jeremy Lainé, Kazu
Yamamoto, Christian Huitema, Hugo Landau, Will Hawkins, Mathis Engelbart, Kazuho
Oku, Nick Banks, and Jonathan Lennox for their feedback and suggestions.

# Change Log
{:numbered="false" removeinrfc="true"}

## Since draft-ietf-quic-qlog-quic-events-15:
{:numbered="false"}

* Updated the reference to draft-ietf-quic-qlog-main-schema-16, whose section
  numbers the citations use

## Since draft-ietf-quic-qlog-quic-events-14:
{:numbered="false"}

* Moved `tuple` into the QUIC packet event data; events without it use the
  default TupleID (#617)
* Added `reset_stream_at` to parameters_restored (#639)
* Removed alpn_information and the TLS fields of parameters_set (#658)
* Removed connection_id_updated (#660)
* Changed QuicVersion to a wire value with an optional name (#666)
* Added tuple_validation_updated, split out of migration_state_updated (#672)
* Added the RFC 9368 version_information transport parameter and
  version_negotiation_error (#678)
* Said that a server that sends Version Negotiation does not log
  version_information (#674)
* Added the congestion controller name and parameters to
  recovery_parameters_set (#676)
* Logged payload-only Length fields in `raw.payload_length`, including for
  Retry, Version Negotiation, and Stateless Reset packets (#669, #679)
* Renamed `packet_type_bytes` and `frame_type_bytes` to `packet_type_value` and
  `frame_type_value` (#684)
* Split `trigger_frame_type` into a string and `trigger_frame_type_value` (#686)
* Renamed the "resumption" token type to "new_token" (#710)
* Logged frames in the order they appear in the packet (#689)
* Applied the HTTP field UTF-8 rule to the CONNECTION_CLOSE reason phrase (#713)
* Defined one identifier syntax for field names, namespaces, and event types
  (#645)
* Wide range of editorial and consistency changes

## Since draft-ietf-quic-qlog-quic-events-13:
{:numbered="false"}

* Added datagram_dropped (#550)
* Wide range of editorial and consistency changes

## Since draft-ietf-quic-qlog-quic-events-12:
{:numbered="false"}

* Split frames_processed into 3 events (#513)
* Wide range of editorial changes

## Since draft-ietf-quic-qlog-quic-events-11:
{:numbered="false"}

* Updated several fields to be uint64 per QUIC spec
* Renamed error and error_code fields and logic (#473)
* Clarified parameters_set usage (#493)
* Replaced all length fields with raw.length (#495)
* Change loss_timer_updated to timer_updated (#496)
* Renamed path_assigned to tuple_assigned (#491)
* Reworked stream_state_updated (#497)
* Renamed owner to initiator (#498)
* Split up flags in PacketHeader (#478)

## Since draft-ietf-quic-qlog-quic-events-09:
{:numbered="false"}

* Several editorial changes
* Reworked QUICConnectionStarted to use PathEndpointInfo (#453)
* Consistent use of RawInfo and _bytes fields to log raw data (#450)

## Since draft-ietf-quic-qlog-quic-events-08:
{:numbered="false"}

* Removed individual categories and put every event in the single `quic` event
  schema namespace. Major change (#439)
* Renamed `recovery:metrics_updated` to `quic:recovery_metrics_updated` and
  `recovery:parameters_set` to `quic:recovery_parameters_set` (#439)
* Added `unknown_parameters` field to `parameters_set` (#438)
* Added extra parameters to `parameters_restored` (#441)

## Since draft-ietf-quic-qlog-quic-events-07:
{:numbered="false"}

* TODO (we forgot...)

## Since draft-ietf-quic-qlog-quic-events-06:
{:numbered="false"}

* Added PathAssigned and MigrationStateUpdated events (#336)
* Added extension points to parameters_set and parameters_restored (#400)
* Removed error_code_value from connection_closed (#386, #392)
* Renamed generation to key_phase for key_updated and key_discarded (#390)
* Removed retry_token from packet_sent and packet_received (#389)
* Updated ALPN handling (#385)
* Added key_unavailable trigger to packet_dropped (#381)
* Updated several uint32 to uint64
* ProtocolEventBody is now called ProtocolEventData (#352)
* Editorial changes (#402, #404, #394, #393)

## Since draft-ietf-quic-qlog-quic-events-05:
{:numbered="false"}

* SecurityKeyUpdated: the new key is no longer mandatory to log (#294)
* Added ECN related events and metadata (#263)

## Since draft-ietf-quic-qlog-quic-events-04:
{:numbered="false"}

* Updated guidance on logging events across connections (#279)
* Renamed 'transport' category to 'quic' (#302)
* Added support for multiple packet numbers in 'quic:frames_processed' (#307)
* Added definitions for RFC9287 (QUIC GREASE Bit extension) (#311)
* Added definitions for RFC9221 (QUIC Datagram Frame extension) (#310)
* (Temporarily) removed definitions for connection migration events (#317)
* Editorial and formatting changes (#298, #299, #304, #306, #327)

## Since draft-ietf-quic-qlog-quic-events-03:
{:numbered="false"}

* Ensured consistent use of RawInfo to indicate raw wire bytes (#243)
* Renamed UnknownFrame:raw_frame_type to :frame_type_value (#54)
* Renamed ConnectionCloseFrame:raw_error_code to :error_code_value (#54)
* Changed triggers for packet_dropped (#278)
* Added entries to TransportError enum (#285)
* Changed minimum_congestion_window to uint64 (#288)

## Since draft-ietf-quic-qlog-quic-events-02:
{:numbered="false"}

* Renamed key_retired to key_discarded (#185)
* Added fields and events for DPLPMTUD (#135)
* Made packet_number optional in PacketHeader (#244)
* Removed connection_retried event placeholder (#255)
* Changed QuicFrame to a CDDL plug type (#257)
* Moved data definitions out of the appendix into separate sections
* Added overview Table of Contents

## Since draft-ietf-quic-qlog-quic-events-01:
{:numbered="false"}

* Added Stateless Reset Token type (#122)

## Since draft-ietf-quic-qlog-quic-events-00:
{:numbered="false"}

* Change the data definition language from TypeScript to CDDL (#143)

## Since draft-marx-qlog-event-definitions-quic-h3-02:
{:numbered="false"}

* These changes were done in preparation of the adoption of the drafts by the QUIC
  working group (#137)
* Split QUIC and HTTP/3 events into two separate documents
* Moved RawInfo, Importance, Generic events and Simulation events to the main
  schema document.
* Changed to/from value options of the `data_moved` event

## Since draft-marx-qlog-event-definitions-quic-h3-01:
{:numbered="false"}

Major changes:

* Moved data_moved from http to transport. Also made the "from" and "to" fields
  flexible strings instead of an enum (#111,#65)
* Moved packet_type fields to PacketHeader. Moved packet_size field out of
  PacketHeader to RawInfo:length (#40)
* Made events that need to log packet_type and packet_number use a header field
  instead of logging these fields individually
* Added support for logging retry, stateless reset and initial tokens (#94,#86,#117)
* Moved separate general event categories into a single category "generic" (#47)
* Added "transport:connection_closed" event (#43,#85,#78,#49)
* Added version_information and alpn_information events (#85,#75,#28)
* Added parameters_restored events to help clarify 0-RTT behaviour (#88)

Smaller changes:

* Merged loss_timer events into one loss_timer_updated event
* Field data types are now strongly defined (#10,#39,#36,#115)
* Renamed qpack instruction_received and instruction_sent to instruction_created
  and instruction_parsed (#114)
* Updated qpack:dynamic_table_updated.update_type. It now has the value "inserted"
  instead of "added" (#113)
* Updated qpack:dynamic_table_updated. It now has an "owner" field to
  differentiate encoder vs decoder state (#112)
* Removed push_allowed from http:parameters_set (#110)
* Removed explicit trigger field indications from events, since this was moved to
  be a generic property of the "data" field (#80)
* Updated transport:connection_id_updated to be more in line with other similar
  events. Also dropped importance from Core to Base (#45)
* Added length property to PaddingFrame (#34)
* Added packet_number field to transport:frames_processed (#74)
* Added a way to generically log packet header flags (first 8 bits) to
  PacketHeader
* Added additional guidance on which events to log in which situations (#53)
* Added "simulation:scenario" event to help indicate simulation details
* Added "packets_acked" event (#107)
* Added "datagram_ids" to the datagram_X and packet_X events to allow tracking of
  coalesced QUIC packets (#91)
* Extended connection_state_updated with more fine-grained states (#49)

## Since draft-marx-qlog-event-definitions-quic-h3-00:
{:numbered="false"}

* Event and category names are now all lowercase
* Added many new events and their definitions
* "type" fields have been made more specific (especially important for PacketType
  fields, which are now called packet_type instead of type)
* Events are given an importance indicator (issue \#22)
* Event names are more consistent and use past tense (issue \#21)
* Triggers have been redefined as properties of the "data" field and updated for most events (issue \#23)
