# Result messages

For interactions with GARAIO REM that follow a request/response pattern, the following result message types are commonly sent.

## Message kinds

GARAIO REM sends three kinds of messages. The description of each message type says which kind it is.

| | Broadcast event | Targeted event | Reply |
|---|---|---|---|
| Received by | every subscriber whose bindings match | only the system that sent the record to GARAIO REM | only the sender of one request |
| When | any time, after a change in GARAIO REM | any time after the record was stored, possibly several times | immediately, once per request |
| Delivery | routed by tags (eg Verwaltungseinheit, Objekt) | directly to the `app_id` that sent the record; never broadcast | directly to the `app_id` of the request; never broadcast |
| Name | `Context.Entity.<Fact>`, eg `Masterdata.Person.Created` | `Context.Entity.<Fact>`, eg `TenancyApplication.Dossier.Discarded` | `<request>Accepted` / `<request>Rejected`, eg `TenancyApplication.Dossier.SelectedAccepted` |
| `correlation_id`, `echo-*` headers | none | none | `correlation_id` = `message_id` of the request; `echo-*` headers copied back |
| Identifies the record by | business reference (eg `unitReference`) or `apiId` | the ids you sent (eg `dossierId`) and business references (eg `unitReference`) | `correlation_id` |

Replies are only `Accepted` / `Rejected`. The only exception is [`Errors.Message.Invalid`](errors.md#errorsmessageinvalid) for a message that breaks the basic rules.

Whatever happens later in GARAIO REM is an event. If it is about data only you sent (eg your tenancy application was discarded), it is a targeted event: only you receive it, and other partners never see your records. Use the ids it carries (eg `dossierId`, `unitReference`) to find your record; there is no `correlation_id`.

## Response mapping using correlation_id

These messages set the AMQP property `correlation_id` to contain the `message_id` of the request message.
This means you can tell to what request message an `Accepted` or `Rejected` belongs by remembering the `message_id` of sent requests and comparing them to the `correlation_id` of received responses.

## Accepted message

Named `*.Accepted`, this is sent by GARAIO REM to signal that a message was successfully processed.

Common fields are listed below. The various accepted messages might add additional fields to `data`.

Field | Type | Content / Remarks
---|---|---
`eventType` | `string` | Name of the message, e.g. "Letting.Tenancy.Accepted"
`data` | `hash` |

## Rejected message

Named `*.Rejected`, this is sent by GARAIO REM to signal that a message was rejected and not processed.
GARAIO REM validation errors are mapped into the reasons array

Common fields are listed below. The various accepted messages might add additional fields to `data`.

Shared fields:

Field | Type | Content / Remarks
---|---|---
`eventType` | `string` | Name of the message, e.g. "Letting.Tenancy.Rejected"
`data` | `hash` |
&nbsp;&nbsp;`reasons` | `array` |
&nbsp;&nbsp;&nbsp;&nbsp;`attribute` | `string` | name of the message attribute, eg. "masterdataReference"; might be null if the reason does not map to a specific attribute
&nbsp;&nbsp;&nbsp;&nbsp;`reason` | `string` | reason, eg. "ist nicht bekannt"
