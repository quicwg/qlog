---
title: HTTP/3 qlog event definitions
docname: draft-ietf-quic-qlog-h3-events-latest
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
  RFC9110:
    display: HTTP

  RFC9114:
    display: HTTP/3

  QLOG-MAIN:
    I-D.ietf-quic-qlog-main-schema

  QLOG-QUIC:
    I-D.ietf-quic-qlog-quic-events

informative:

--- abstract

This document defines qlog event schemas containing concrete events for the core
HTTP/3 protocol and selected extensions. It also defines an http namespace for
the Capsule Protocol.

--- note_Note_to_Readers

> Note to RFC editor: Please remove this section before publication.

Feedback and discussion are welcome at
[https://github.com/quicwg/qlog](https://github.com/quicwg/qlog). Readers are
advised to refer to the "editor's draft" at that URL for an up-to-date version
of this document.

--- middle

# Introduction

This document defines a qlog event schema ({{Section 9 of QLOG-MAIN}})
containing concrete events for the core HTTP/3 protocol {{RFC9114}} and selected
extensions: Extended CONNECT ({{!EXTENDED-CONNECT=RFC9220}}), PRIORITY_UPDATE
({{Section 7 of !PRIORITIZATION=RFC9218}}), ORIGIN ({{!ORIGIN=RFC9412}}), and
HTTP/3 Datagrams ({{Section 2.1 of !DGRAM-AND-CAPSULE=RFC9297}}). It also
defines an event schema for the HTTP Capsule Protocol ({{Section 3 of
DGRAM-AND-CAPSULE}}).

This document defines two event namespaces: `http3` ({{http3-schema}}) and
`http` ({{http-schema}}). In each namespace, multiple events derive from
the qlog abstract Event class ({{Section 8 of QLOG-MAIN}}), each extending the
`data` field and defining their `name` field values and semantics.

{{http3-event-table}} summarizes the `name` value of each event type in the `http3`
namespace. The data types that the events use are defined in {{http3-data-types}}
and {{http-data-types}}.

| Name value                   | Importance |  Definition |
|:-----------------------------|:-----------|:------------|
| http3:parameters_set         | Base       | {{http3-parametersset}} |
| http3:parameters_restored    | Base       | {{http3-parametersrestored}} |
| http3:stream_type_set        | Base       | {{http3-streamtypeset}} |
| http3:priority_updated       | Base       | {{http3-priorityupdated}} |
| http3:frame_created          | Core       | {{http3-framecreated}} |
| http3:frame_parsed           | Core       | {{http3-frameparsed}} |
| http3:datagram_created       | Base       | {{http3-datagramcreated}} |
| http3:datagram_parsed        | Base       | {{http3-datagramparsed}} |
| http3:push_resolved          | Extra      | {{http3-pushresolved}} |
{: #http3-event-table title="HTTP/3 Events"}

{{http-event-table}} summarizes the `name` value of each event type in the `http`
namespace.

| Name value                   | Importance |  Definition |
|:-----------------------------|:-----------|:------------|
| http:capsule_created         | Core       | {{http-capsulecreated}} |
| http:capsule_parsed          | Core       | {{http-capsuleparsed}} |
{: #http-event-table title="HTTP Events"}

## Usage with QUIC

The events described in this document can be used with or without logging the
related QUIC events defined in {{QLOG-QUIC}}. When they are logged together, the
guidance on group IDs and file names ({{Section 1.1 of QLOG-QUIC}}) and on
events without a known connection ({{Section 1.3 of QLOG-QUIC}}) applies.

When they are logged without QUIC events, an implementation can assign a unique
identifier to each HTTP/3 connection and use it as the value of the qlog
`group_id` field; see {{Section 8.2 of QLOG-MAIN}}. The identifier can also be
used as part of the qlog file name or file identifier, optionally suffixed by
the vantage point type. For example,
5e1f0a8c3b2d4967_server_e5f30a7c91b2d648.qlog could contain the server-side
trace of the connection with identifier 5e1f0a8c3b2d4967. A locally generated
random value in the file name, such as e5f30a7c91b2d648 in the example, avoids
collisions between connections that share an identifier; see {{Section 14.3 of
QLOG-MAIN}}.

## Notational Conventions

{::boilerplate bcp14-tagged}

The event and data structure definitions in this document are expressed in the
Concise Data Definition Language {{!CDDL=RFC8610}} and the custom types defined
in {{Section 1.2 of QLOG-MAIN}}.

This document uses the following from {{QLOG-MAIN}}: the event namespace and
event type concepts; the `name`, `data`, `group_id`, and time-related fields;
and the RawInfo type.

Unless otherwise stated, a protocol codepoint value ({{Section 9.4 of
QLOG-MAIN}}) is logged without variable-length integer encoding.

Events are defined with an importance level as described in {{Section 9.3 of
QLOG-MAIN}}.

As is the case for {{QLOG-MAIN}}, the qlog schema definitions in this document
are intentionally agnostic to serialization formats. The choice of format is an
implementation decision.

# HTTP/3 Event Schema Definition {#http3-schema}

This document describes how the core HTTP/3 protocol and selected extensions can
be expressed in qlog using a newly defined event schema. Per the requirements in
{{Section 9.1 of QLOG-MAIN}}, this document registers the `http3` namespace. The
event schema URI is `urn:ietf:params:qlog:events:http3`.

## Draft Event Schema Identification
{:removeinrfc="true"}

Only implementations of the final, published RFC can use the events belonging to
the event schema with the URI `urn:ietf:params:qlog:events:http3`. Until such an
RFC exists, implementations MUST NOT list this URI in `event_schemas`.

Implementations of draft versions of the event schema MUST append the string
"-" and the corresponding draft number to the URI. For example, draft 07 of this
document is identified using the URI `urn:ietf:params:qlog:events:http3-07`.

The namespace identifier itself is not affected by this requirement.

# HTTP/3 Events

HTTP/3 events extend the `$ProtocolEventData` type socket defined in {{Section
9.2 of QLOG-MAIN}}. Each event definition also includes a `$$` group socket, so
that other event schemas can add fields to it; see {{Section 9.2 of QLOG-MAIN}}.

~~~ cddl
HTTP3EventData = HTTP3ParametersSet /
                 HTTP3ParametersRestored /
                 HTTP3StreamTypeSet /
                 HTTP3PriorityUpdated /
                 HTTP3FrameCreated /
                 HTTP3FrameParsed /
                 HTTP3DatagramCreated /
                 HTTP3DatagramParsed /
                 HTTP3PushResolved

$ProtocolEventData /= HTTP3EventData
~~~
{: title="HTTP3EventData definition and ProtocolEventData
extension"}

HTTP/3 events describe what happens at the HTTP/3 layer, and they don't always
map one-to-one to QUIC events. Data exchanged between the HTTP/3 and QUIC layers
is logged with the `stream_data_moved` ({{Section 5.14 of QLOG-QUIC}}) and
`datagram_data_moved` ({{Section 5.15 of QLOG-QUIC}}) events.

HTTP/3 frames are transmitted on QUIC streams, which allows them to span
multiple QUIC packets. Some implementations might send a single large frame,
rather than a sequence of smaller frames, in order to amortize frame header
overhead. HTTP/3 frame headers are represented by the `frame_created`
({{http3-framecreated}}) and `frame_parsed` ({{http3-frameparsed}}) events.
Subsequent frame payload data transfer is indicated by `stream_data_moved`
events. Furthermore, `stream_data_moved` events can appear before
`frame_parsed` events because implementations need to read data from a stream
in order to parse the frame header.

The concrete HTTP/3 event types are defined below; each identifier is the
heading name.

## parameters_set {#http3-parametersset}

The `parameters_set` event logs HTTP/3 and QPACK ({{!QPACK=RFC9204}}) settings,
mostly those carried in SETTINGS frames. It has Base importance level.

Each endpoint sends one SETTINGS frame, so each setting is set once and never
changes; see {{Section 7.2.4 of RFC9114}}. A trace therefore typically contains
two `parameters_set` events: one with `initiator` "local" for the settings that
this endpoint sent, and one with `initiator` "remote" for the settings that it
received. The `initiator` field is required.

~~~ cddl
HTTP3ParametersSet = {
    initiator: Initiator

    ; RFC 9114
    ? max_field_section_size: uint64

    ; RFC 9204
    ? max_table_capacity: uint64
    ? blocked_streams_count: uint64

    ; RFC 9220 (SETTINGS_ENABLE_CONNECT_PROTOCOL)
    ? extended_connect: uint64

    ; RFC 9297 (SETTINGS_H3_DATAGRAM)
    ? h3_datagram: uint64

    ? waits_for_settings: bool
    ? unknown_settings: [* HTTP3Setting]

    * $$http3-parametersset-extension
}
~~~
{: title="HTTP3ParametersSet definition"}

The `waits_for_settings` field is defined by qlog and has no corresponding
HTTP/3 setting. It is true if the implementation waits for the peer's SETTINGS
frame before processing requests. It defaults to false.

The `unknown_settings` field can log settings that the implementation does not
recognize, including reserved settings ({{Section 7.2.4.1 of RFC9114}}). Each
entry's `name` is "unknown" or "reserved", and `identifier` holds the setting
identifier; see {{Section 9.4 of QLOG-MAIN}}. Settings defined by extensions can
instead be added through `$$http3-parametersset-extension`.

## parameters_restored {#http3-parametersrestored}

The `parameters_restored` event indicates which settings an endpoint restored
from a previous connection for 0-RTT, and their values; see
{{Section 7.2.4.2 of RFC9114}}. The restored values are always the server's,
because only the client sends 0-RTT data. It has Base importance level.

When the server's SETTINGS frame arrives, the settings it carries can be logged
with the `parameters_set` event ({{http3-parametersset}}).

~~~ cddl
HTTP3ParametersRestored = {
    ; RFC 9114
    ? max_field_section_size: uint64

    ; RFC 9204
    ? max_table_capacity: uint64
    ? blocked_streams_count: uint64

    ; RFC 9220 (SETTINGS_ENABLE_CONNECT_PROTOCOL)
    ? extended_connect: uint64

    ; RFC 9297 (SETTINGS_H3_DATAGRAM)
    ? h3_datagram: uint64

    * $$http3-parametersrestored-extension
}
~~~
{: title="HTTP3ParametersRestored definition"}

## stream_type_set {#http3-streamtypeset}

The `stream_type_set` event is emitted when the type of an HTTP/3 stream becomes
known; see {{Sections 6.1 and 6.2 of RFC9114}}. It has Base importance level.

Client-initiated bidirectional streams are always request streams.
Server-initiated bidirectional streams have no defined use, although extensions
could change that.

Unidirectional streams in either direction begin with a variable-length
integer type. If the logger does not recognize the type, `stream_type` can be
"unknown"; for a reserved type ({{Section 6.2.3 of RFC9114}}), it can be
"reserved". In both cases, `stream_type_value` then holds the numerical value;
see {{Section 9.4 of QLOG-MAIN}}.

The generic `$HTTP3StreamType` is defined as a CDDL "type socket" extension
point. Event schemas add HTTP/3 stream types to it with the `/=` operator; see
{{Section 9.2 of QLOG-MAIN}}.

~~~ cddl
HTTP3StreamTypeSet = {
    ? initiator: Initiator
    stream_id: uint64
    stream_type: $HTTP3StreamType
    ? stream_type_value: uint64
    ? associated_push_id: uint64

    * $$http3-streamtypeset-extension
}

$HTTP3StreamType /= "request" /
                    "control" /
                    "push" /
                    "reserved" /
                    "unknown" /
                    "qpack_encode" /
                    "qpack_decode"
~~~
{: title="HTTP3StreamTypeSet definition"}

For a push stream, the `associated_push_id` field holds the push ID that follows
the stream type; see {{Section 6.2.2 of RFC9114}}.

## priority_updated {#http3-priorityupdated}

The `priority_updated` event is emitted when the priority of a request stream or
push stream is initialized or updated through mechanisms defined in
{{PRIORITIZATION}}. It has Base importance level.

There can be several reasons why a `priority_updated` event occurs, and why a
particular value was chosen. For example, the priority can follow signals from
the client or server (see {{PRIORITIZATION}}), or local policy can change or
override it. The `trigger` and `reason` fields can capture these details.

~~~ cddl
HTTP3PriorityUpdated = {
    ? stream_id: uint64
    ? push_id: uint64

    ? old: HTTP3Priority
    new: HTTP3Priority

    ? trigger: "client_signal_received" /
               "local" /
               "other"

    ? reason: "client_signal_only" /
              "client_server_merged" /
              "local_policy" /
              "other"

    * $$http3-priorityupdated-extension
}
~~~
{: title="HTTP3PriorityUpdated definition"}

For a request stream, the `stream_id` field holds the stream ID; for a push
stream, the `push_id` field holds the push ID.

## frame_created {#http3-framecreated}

The `frame_created` event is emitted when an HTTP/3 frame is created. It has
Core importance level.

This event does not necessarily coincide with HTTP/3 data being passed to the
QUIC layer. For that, see the `stream_data_moved` event ({{Section 5.14 of
QLOG-QUIC}}).

~~~ cddl
HTTP3FrameCreated = {
    stream_id: uint64
    frame: $HTTP3Frame

    * $$http3-framecreated-extension
}
~~~
{: title="HTTP3FrameCreated definition"}

## frame_parsed {#http3-frameparsed}

The `frame_parsed` event is emitted when an HTTP/3 frame is parsed. It has Core
importance level.

This event does not necessarily coincide with HTTP/3 data being passed from the
QUIC layer. For that, see the `stream_data_moved` event ({{Section 5.14 of
QLOG-QUIC}}).

~~~ cddl
HTTP3FrameParsed = {
    stream_id: uint64
    frame: $HTTP3Frame

    * $$http3-frameparsed-extension
}
~~~
{: title="HTTP3FrameParsed definition"}


## datagram_created {#http3-datagramcreated}

The `datagram_created` event is emitted when an HTTP/3 Datagram ({{Section 2.1
of DGRAM-AND-CAPSULE}}) is created. It has Base importance level.

Beyond the Quarter Stream ID field, the remaining contents of HTTP Datagrams are
defined by the protocol that uses them. The `datagram_created` event can be
extended through the `$$http3-datagramcreated-extension` socket to log that
information.

This event does not necessarily coincide with the HTTP/3 Datagram being passed
to the QUIC layer. For that, see the `datagram_data_moved` event ({{Section 5.15
of QLOG-QUIC}}).

~~~ cddl
HTTP3DatagramCreated = {
    quarter_stream_id: uint64
    ? raw: RawInfo

    * $$http3-datagramcreated-extension
}
~~~
{: title="HTTP3DatagramCreated definition"}

## datagram_parsed {#http3-datagramparsed}

The `datagram_parsed` event is emitted when an HTTP/3 Datagram ({{Section 2.1 of
DGRAM-AND-CAPSULE}}) is parsed. It has Base importance level.

Beyond the Quarter Stream ID field, the remaining contents of HTTP Datagrams are
defined by the protocol that uses them. The `datagram_parsed` event can be
extended through the `$$http3-datagramparsed-extension` socket to log that
information.

This event does not necessarily coincide with the HTTP/3 Datagram being passed
from the QUIC layer. For that, see the `datagram_data_moved` event ({{Section
5.15 of QLOG-QUIC}}).

~~~ cddl
HTTP3DatagramParsed = {
    quarter_stream_id: uint64
    ? raw: RawInfo

    * $$http3-datagramparsed-extension
}
~~~
{: title="HTTP3DatagramParsed definition"}

## push_resolved {#http3-pushresolved}

The `push_resolved` event is emitted when a resource sent with server push
({{Section 4.6 of RFC9114}}) is claimed (used) or abandoned (rejected) by the
application on top of HTTP/3, such as a web browser. It has Extra importance
level.

~~~ cddl
HTTP3PushResolved = {
    ? push_id: uint64
    ? stream_id: uint64
    decision: HTTP3PushDecision

    * $$http3-pushresolved-extension
}

HTTP3PushDecision = "claimed" /
                    "abandoned"
~~~
{: title="HTTP3PushResolved definition"}

The `push_id` field identifies the push. A logger that does not know the push ID
can log the `stream_id` of the push stream instead.

# HTTP/3 Data Type Definitions {#http3-data-types}

The following data type definitions can be used in HTTP/3 events.

## Initiator

~~~ cddl
Initiator = "local" /
            "remote"
~~~
{: title="Initiator definition"}

## HTTP3Frame

The generic `$HTTP3Frame` is defined as a CDDL "type socket" extension point.
Event schemas add HTTP/3 frame types to it with the `/=` operator; see
{{Section 9.2 of QLOG-MAIN}}.

On the wire, the Length field of an HTTP/3 frame counts only the Frame Payload
({{Section 7.1 of RFC9114}}). This value is logged in the `raw.payload_length`
field, and `raw.length` holds the size of the whole frame.

The HTTP/3 frame types defined in this document are as follows:

~~~ cddl
HTTP3BaseFrames = HTTP3DataFrame /
                  HTTP3HeadersFrame /
                  HTTP3CancelPushFrame /
                  HTTP3SettingsFrame /
                  HTTP3PushPromiseFrame /
                  HTTP3GoawayFrame /
                  HTTP3MaxPushIDFrame /
                  HTTP3ReservedFrame /
                  HTTP3UnknownFrame

HTTP3ExtensionFrames = HTTP3PriorityUpdateFrame /
                       HTTP3OriginFrame

$HTTP3Frame /= HTTP3BaseFrames / HTTP3ExtensionFrames
~~~
{: title="HTTP3BaseFrames and HTTP3ExtensionFrames definition"}

### HTTP3DataFrame

~~~ cddl
HTTP3DataFrame = {
    frame_type: "data"
    ? raw: RawInfo
}
~~~
{: title="HTTP3DataFrame definition"}

### HTTP3HeadersFrame

The payload of an HTTP/3 HEADERS frame is the QPACK-encoding of an HTTP field
section; see {{Section 7.2.2 of RFC9114}}. HTTP3HeadersFrame, in contrast,
contains the HTTP field section without QPACK encoding.

~~~ cddl
HTTP3HTTPField = {
    ? name: text
    ? name_bytes: hexstring
    ? value: text
    ? value_bytes: hexstring
}
~~~
{: title="HTTP3HTTPField definition"}

~~~ cddl
HTTP3HeadersFrame = {
    frame_type: "headers"
    headers: [* HTTP3HTTPField]
    ? raw: RawInfo
}
~~~
{: title="HTTP3HeadersFrame definition"}

For example, the HTTP field section

~~~
:path: /index.html
:method: GET
:authority: example.org
:scheme: https
~~~

would be represented in a JSON serialization as:

~~~
"headers": [
  {
    "name": ":path",
    "value": "/index.html"
  },
  {
    "name": ":method",
    "value": "GET"
  },
  {
    "name": ":authority",
    "value": "example.org"
  },
  {
    "name": ":scheme",
    "value": "https"
  }
]
~~~
{: title="HTTP3HeadersFrame example"}

{{Section 5 of RFC9110}} defines the characters allowed in HTTP field names and
values, and a message that uses other characters is malformed; see {{Section
4.1.2 of RFC9114}}. It can however be useful to also log these invalid HTTP
fields. The `name` and `value` fields of HTTP3HTTPField hold the field name or
value decoded as UTF-8. A name or value that is not valid UTF-8, such as a field
value containing obs-text ({{Section 5.5 of RFC9110}}), cannot be held in these
fields without loss. Implementations SHOULD log such a name or value in the
`name_bytes` or `value_bytes` field, which holds the bytes as received. An
instance of HTTP3HTTPField MUST include either the `name` or `name_bytes` field
and MAY include both. An HTTP3HTTPField MAY include a `value` or `value_bytes`
field or neither.

### HTTP3CancelPushFrame

~~~ cddl
HTTP3CancelPushFrame = {
    frame_type: "cancel_push"
    push_id: uint64
    ? raw: RawInfo
}
~~~
{: title="HTTP3CancelPushFrame definition"}

### HTTP3SettingsFrame

The `settings` field can contain zero or more entries. Each setting has a `name`
field, which corresponds to Setting Name as defined (or as would be defined if
registered) in the "HTTP/3 Settings" registry maintained at
<https://www.iana.org/assignments/http3-parameters>.

If the logger does not recognize a setting, `name` can be "unknown"; for a
reserved setting, it can be "reserved". In both cases, `identifier` then holds
the setting identifier; see {{Section 9.4 of QLOG-MAIN}}.

~~~ cddl
HTTP3SettingsFrame = {
    frame_type: "settings"
    settings: [* HTTP3Setting]
    ? raw: RawInfo
}

HTTP3Setting = {
    ? name: $HTTP3SettingsName
    ? identifier: uint64

    value: uint64
}

$HTTP3SettingsName /= "settings_qpack_max_table_capacity" /
                      "settings_max_field_section_size" /
                      "settings_qpack_blocked_streams" /
                      "settings_enable_connect_protocol" /
                      "settings_h3_datagram" /
                      "reserved" /
                      "unknown"
~~~
{: title="HTTP3SettingsFrame definition"}

### HTTP3PushPromiseFrame

~~~ cddl
HTTP3PushPromiseFrame = {
    frame_type: "push_promise"
    push_id: uint64
    headers: [* HTTP3HTTPField]
    ? raw: RawInfo
}
~~~
{: title="HTTP3PushPromiseFrame definition"}

### HTTP3GoawayFrame

~~~ cddl
HTTP3GoawayFrame = {
    frame_type: "goaway"
    id: uint64
    ? raw: RawInfo
}
~~~
{: title="HTTP3GoawayFrame definition"}

The `id` field holds the Stream ID/Push ID field of the frame: a stream ID if
the server sent the frame, or a push ID if the client sent it; see
{{Section 7.2.6 of RFC9114}}.

### HTTP3MaxPushIDFrame

~~~ cddl
HTTP3MaxPushIDFrame = {
    frame_type: "max_push_id"
    push_id: uint64
    ? raw: RawInfo
}
~~~
{: title="HTTP3MaxPushIDFrame definition"}

### HTTP3ReservedFrame

The `frame_type_value` field holds the numerical value of the frame type; see
{{Section 9.4 of QLOG-MAIN}}.

~~~ cddl
HTTP3ReservedFrame = {
    frame_type: "reserved"
    frame_type_value: uint64
    ? raw: RawInfo
}
~~~
{: title="HTTP3ReservedFrame definition"}

### HTTP3UnknownFrame

The `frame_type_value` field holds the numerical value of the frame type; see
{{Section 9.4 of QLOG-MAIN}}.

~~~ cddl
HTTP3UnknownFrame = {
    frame_type: "unknown"
    frame_type_value: uint64
    ? raw: RawInfo
}
~~~
{: title="HTTP3UnknownFrame definition"}

### HTTP3PriorityUpdateFrame

The PRIORITY_UPDATE frame is defined in {{Section 7 of PRIORITIZATION}}.

~~~ cddl
HTTP3PriorityUpdateFrame = {
    frame_type: "priority_update"

    ? stream_id: uint64
    ? push_id: uint64

    priority_field_value: HTTP3Priority
    ? raw: RawInfo
}

HTTP3Priority = text
~~~
{: title="HTTP3PriorityUpdateFrame definition"}

For a request stream, the `stream_id` field holds the Prioritized Element ID;
for a push stream, the `push_id` field holds the Prioritized Element ID. An
HTTP3Priority holds the Priority Field Value, which has the same representation
as the Priority header field value, for example "u=5, i"; see {{Section 7 of
PRIORITIZATION}}.

### HTTP3OriginFrame

The ORIGIN frame is defined in {{Section 2 of ORIGIN}}.

~~~ cddl
HTTP3OriginEntry = {
    origin_len: uint16
    ? ascii_origin: text
}

HTTP3OriginFrame = {
    frame_type: "origin"

    origin_entries: [* HTTP3OriginEntry]
    ? raw: RawInfo
}
~~~
{: title="HTTP3OriginFrame definition"}

## HTTP3ApplicationError

~~~ cddl
HTTP3ApplicationError = "http_no_error" /
                        "http_general_protocol_error" /
                        "http_internal_error" /
                        "http_stream_creation_error" /
                        "http_closed_critical_stream" /
                        "http_frame_unexpected" /
                        "http_frame_error" /
                        "http_excessive_load" /
                        "http_id_error" /
                        "http_settings_error" /
                        "http_missing_settings" /
                        "http_request_rejected" /
                        "http_request_cancelled" /
                        "http_request_incomplete" /
                        "http_message_error" /
                        "http_connect_error" /
                        "http_version_fallback" /
                        ; RFC 9204
                        "qpack_decompression_failed" /
                        "qpack_encoder_stream_error" /
                        "qpack_decoder_stream_error" /
                        ; RFC 9297
                        "http_datagram_error"
~~~
{: title="HTTP3ApplicationError definition"}

HTTP3ApplicationError extends the `$ApplicationError` type socket defined in
{{Section 8.15 of QLOG-QUIC}}.

~~~ cddl
$ApplicationError /= HTTP3ApplicationError
~~~
{: title="ApplicationError extension"}

HTTP/3 error strings are therefore valid wherever QUIC events use
`$ApplicationError`. These include the `connection_closed` event and the
CONNECTION_CLOSE, RESET_STREAM, RESET_STREAM_AT, and STOP_SENDING frames.

# HTTP Event Schema Definition {#http-schema}

This document describes how the Capsule Protocol can be expressed in qlog using
a newly defined event schema. Per the requirements in {{Section 9.1 of
QLOG-MAIN}}, this document registers the `http` namespace. The event schema URI
is `urn:ietf:params:qlog:events:http`.

## Draft Event Schema Identification
{:removeinrfc="true"}

Only implementations of the final, published RFC can use the events belonging to
the event schema with the URI `urn:ietf:params:qlog:events:http`. Until such an
RFC exists, implementations MUST NOT list this URI in `event_schemas`.

Implementations of draft versions of the event schema MUST append the string "-"
and the corresponding draft number to the URI. For example, draft 07 of this
document is identified using the URI `urn:ietf:params:qlog:events:http-07`.

The namespace identifier itself is not affected by this requirement.

# HTTP Events

HTTP events extend the `$ProtocolEventData` type socket defined in {{Section 9.2
of QLOG-MAIN}}. Each event definition also includes a `$$` group socket, so that
other event schemas can add fields to it; see {{Section 9.2 of QLOG-MAIN}}.

~~~ cddl
HTTPEventData = HTTPCapsuleCreated /
                HTTPCapsuleParsed

$ProtocolEventData /= HTTPEventData
~~~
{: title="HTTPEventData definition and ProtocolEventData extension"}

The concrete HTTP event types are defined below; each identifier is the heading
name.

## capsule_created {#http-capsulecreated}

The `capsule_created` event is emitted when a Capsule ({{Section 3 of
DGRAM-AND-CAPSULE}}) is created. It has Core importance level.

This event does not necessarily coincide with data being passed to the transport
layer. In HTTP/3, Capsules are sent inside DATA frames, so the `frame_created`
event can be logged separately.

~~~ cddl
HTTPCapsuleCreated = {
    stream_id: uint64

    capsule: $HTTPCapsule

    * $$http-capsulecreated-extension
}
~~~
{: title="HTTPCapsuleCreated definition"}

## capsule_parsed {#http-capsuleparsed}

The `capsule_parsed` event is emitted when a Capsule ({{Section 3 of
DGRAM-AND-CAPSULE}}) is parsed. It has Core importance level.

This event does not necessarily coincide with data being passed from the
transport layer. In HTTP/3, Capsules are received inside DATA frames, so the
`frame_parsed` event can be logged separately.

~~~ cddl
HTTPCapsuleParsed = {
    stream_id: uint64

    capsule: $HTTPCapsule

    * $$http-capsuleparsed-extension
}
~~~
{: title="HTTPCapsuleParsed definition"}

# HTTP Data Type Definitions {#http-data-types}

The following data type definitions can be used in HTTP events.

## HTTPCapsule

The generic `$HTTPCapsule` is defined as a CDDL "type socket" extension point.
Event schemas add Capsule Types to it with the `/=` operator; see {{Section 9.2
of QLOG-MAIN}}.

On the wire, the Capsule Length field of a Capsule counts only the Capsule Value
({{Section 3.2 of DGRAM-AND-CAPSULE}}). This value is logged in the
`raw.payload_length` field, and `raw.length` holds the size of the whole
Capsule.

The Capsule Types defined in this document are as follows:

~~~ cddl
HTTPBaseCapsules = HTTPCapsuleDatagram /
                   HTTPCapsuleUnknown

$HTTPCapsule /= HTTPBaseCapsules
~~~
{: title="HTTPBaseCapsules definition"}

### HTTPCapsuleDatagram

~~~ cddl
HTTPCapsuleDatagram = {
    capsule_type: "datagram"
    ? raw: RawInfo
}
~~~
{: title="HTTPCapsuleDatagram definition"}

### HTTPCapsuleUnknown

The `capsule_type_value` field holds the numerical value of the capsule type;
see {{Section 9.4 of QLOG-MAIN}}.

~~~ cddl
HTTPCapsuleUnknown = {
    capsule_type: "unknown"

    ? capsule_type_value: uint64
    ? raw: RawInfo
}
~~~
{: title="HTTPCapsuleUnknown definition"}

# Security and Privacy Considerations

The security and privacy considerations discussed in {{Section 14 of QLOG-MAIN}} apply to this
document as well.

# IANA Considerations

This document registers two new entries in the "qlog event schema URIs"
registry, which was created in {{Section 15 of QLOG-MAIN}}:

Event schema URI:
: urn:ietf:params:qlog:events:http3

Namespace:
: http3

Event Types:
: parameters_set,
  parameters_restored,
  stream_type_set,
  priority_updated,
  frame_created,
  frame_parsed,
  datagram_created,
  datagram_parsed,
  push_resolved

Description:
: Event definitions related to the HTTP/3 application protocol.

Reference:
: {{http3-schema}}

Event schema URI:
: urn:ietf:params:qlog:events:http

Namespace:
: http

Event Types:
: capsule_created,
  capsule_parsed

Description:
: Event definitions for the Capsule Protocol.

Reference:
: {{http-schema}}

--- back

# Acknowledgements
{:numbered="false"}

Much of the initial work by Robin Marx was done at the Hasselt and KU Leuven
Universities.

Thanks to Jana Iyengar, Brian Trammell, Dmitri Tikhonov, Stephen Petrides, Jari
Arkko, Marcus Ihlar, Victor Vasiliev, Mirja Kühlewind, Jeremy Lainé, Kazu
Yamamoto, Christian Huitema, Hugo Landau, Kazuho Oku, and Jonathan Lennox for
their feedback and suggestions.

# Change Log
{:numbered="false" removeinrfc="true"}

## Since draft-ietf-quic-qlog-h3-events-15:
{:numbered="false"}

* Updated the references to draft-ietf-quic-qlog-main-schema-16 and
  draft-ietf-quic-qlog-quic-events-16, whose section numbers the citations use

## Since draft-ietf-quic-qlog-h3-events-14:
{:numbered="false"}

* Logged HTTP field names and values that are not valid UTF-8 in `name_bytes`
  and `value_bytes` (#668)
* Logged payload-only Length fields in `raw.payload_length` (#669)
* Renamed `stream_type_bytes` and `frame_type_bytes` to `stream_type_value` and
  `frame_type_value`, and the settings `name_bytes` to `identifier` (#684)
* Defined one identifier syntax for field names, namespaces, and event types
  (#645)
* Wide range of editorial and consistency changes

## Since draft-ietf-quic-qlog-h3-events-13:
{:numbered="false"}

* Wide range of editorial and consistency changes

## Since draft-ietf-quic-qlog-h3-events-12:
{:numbered="false"}

* Added HTTP3OriginFrame (#504)
* Added support for Capsule Protocol (#504)
* Wide range of editorial changes

## Since draft-ietf-quic-qlog-h3-events-11:
{:numbered="false"}

* Replaced all length fields with raw.length (#495)
* Renamed owner to initiator (#498)

## Since draft-ietf-quic-qlog-h3-events-09:
{:numbered="false"}

* Several editorial changes
* Consistent use of RawInfo and _bytes fields to log raw data (#450)

## Since draft-ietf-quic-qlog-h3-events-08:
{:numbered="false"}

* Removed individual categories and put every event in the single `http3` event
  schema namespace. Major change (#439)
* Changed protocol id from `HTTP3` to `HTTP/3` (#428)

## Since draft-ietf-quic-qlog-h3-events-07:
{:numbered="false"}

* TODO (we forgot...)

## Since draft-ietf-quic-qlog-h3-events-06:
{:numbered="false"}

* ProtocolEventBody is now called ProtocolEventData (#352)
* Editorial changes (#402)

## Since draft-ietf-quic-qlog-h3-events-05:
{:numbered="false"}

* Removed all qpack event definitions (#335)
* Various editorial changes

## Since draft-ietf-quic-qlog-h3-events-04:
{:numbered="false"}

* Renamed 'http' category to 'h3' (#300)
* H3HTTPField.value is now optional (#296)
* Added definitions for RFC9297 (HTTP/3 Datagram extension) (#310)
* Added definitions for RFC9218 (HTTP Extensible Prioritizations extension) (#312)
* Added definitions for RFC9220 (Extended Connect extension) (#325)
* Editorial and formatting changes (#298, #258, #299, #304, #327)

## Since draft-ietf-quic-qlog-h3-events-03:
{:numbered="false"}

* Ensured consistent use of RawInfo to indicate raw wire bytes (#243)
* Changed HTTPStreamTypeSet:raw_stream_type to stream_type_value (#54)
* Changed HTTPUnknownFrame:raw_frame_type to frame_type_value (#54)
* Renamed max_header_list_size to max_field_section_size (#282)

## Since draft-ietf-quic-qlog-h3-events-02:
{:numbered="false"}

* Renamed HTTPStreamType data to request (#222)
* Added HTTPStreamType value unknown (#227)
* Added HTTPUnknownFrame (#224)
* Replaced old and new fields with stream_type in HTTPStreamTypeSet (#240)
* Changed HTTPFrame to a CDDL plug type (#257)
* Moved data definitions out of the appendix into separate sections
* Added overview Table of Contents

## Since draft-ietf-quic-qlog-h3-events-01:
{:numbered="false"}

* No changes - new draft to prevent expiration

## Since draft-ietf-quic-qlog-h3-events-00:
{:numbered="false"}

* Change the data definition language from TypeScript to CDDL (#143)

## Since draft-marx-qlog-event-definitions-quic-h3-02:
{:numbered="false"}

* These changes were done in preparation of the adoption of the drafts by the QUIC
  working group (#137)
* Split QUIC and HTTP/3 events into two separate documents
* Moved RawInfo, Importance, Generic events and Simulation events to the main
  schema document.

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
