# Tenancy Application Context

## Events

Events sent to GARAIO REM in this context are always fired for a single grem instance. The [recipient](/header_properties.md/#AdditionalHeaderProperties) header property must be set to the grem instance name in order to route the event to the customer, e.g. recipient: grem_demo1

Type | GARAIO REM | REM | Description
---|---|---|---
[`TenancyApplication.Dossier.Selected`](#tenancyapplicationdossierselected) | :white_check_mark: | :x: | A tenancy application has been selected on a tenancy application platform
[`TenancyApplication.Dossier.SelectedAccepted`](#tenancyapplicationdossierselectedaccepted) | :white_check_mark: | :x: | Response to `TenancyApplication.Dossier.Selected`: the tenancy application has been received and stored by GARAIO REM
[`TenancyApplication.Dossier.SelectedRejected`](#tenancyapplicationdossierselectedrejected) | :white_check_mark: | :x: | Response to `TenancyApplication.Dossier.Selected`: the tenancy application has been rejected by GARAIO REM and not stored
[`TenancyApplication.Dossier.Discarded`](#tenancyapplicationdossierdiscarded) | :white_check_mark: | :x: | Targeted event to the sender of `TenancyApplication.Dossier.Selected`: the tenancy application has been discarded in GARAIO REM
[`TenancyApplication.Dossier.Received`](#tenancyapplicationdossierreceived) | :white_check_mark: | :x: | A tenancy application has been received on a tenancy application platform
[`TenancyApplication.AllDossiersProcessed`](#tenancyapplicationalldossiersprocessed) | :white_check_mark: | :x: | All tenancy applications have been processed for the specified unit, on a tenancy application platform

### TenancyApplication.Dossier.Selected

Field | Type | Content / Remarks
---|---|---
`eventType` | `string` | `TenancyApplication.Dossier.Selected`
`data` | `hash` |
&nbsp;&nbsp;`dossierId` | `string` | Unique identifier within the tenancy application platform |
&nbsp;&nbsp;`unitReference` | `string` | `String` referencing an existing unit in the target GARAIO REM |
&nbsp;&nbsp;`requestedMovingDate` | `string` | ISO 8601 encoded date, eg `'2027-04-01'`; might be null |
&nbsp;&nbsp;`dossierUrl` | `string` | Absolute url pointing to this dossier in the tenancy application platform, eg `'https://mieterplatform.ch/bewerbung/1111'`; might be null. Only `http` and `https` urls are used; any other value is ignored and does not reject the message. GARAIO REM shows the url as the link "Zum Dossier" during the takeover |
&nbsp;&nbsp;`securityDepositTypeCode` | `string` | Code of an entry of the code table `securityDepositTypes` of the receiving instance (readable via GraphQL), eg `'07'`; might be null. Matched exactly (the leading zero counts, a Bezeichnung like `'Homie'` is not matched); an unknown value is ignored and does not reject the message. GARAIO REM shows the Depot-Art during the takeover and prefills it on the tenancy agreement unless the tenancy agreement template defines a default |
&nbsp;&nbsp;`applicants` | `array` | list of applicants; must contain at least one applicant |
&nbsp;&nbsp;&nbsp;&nbsp;`personType` | `string` | `natural_person` or `legal_person`; `natural_person` when missing; not case sensitive |
&nbsp;&nbsp;&nbsp;&nbsp;`surname` | `string` | surname, or company name of a `legal_person`; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;`nameSuffix1` | `string` | might be null |
&nbsp;&nbsp;&nbsp;&nbsp;`language` | `string` | language code eg `'DE'`, `'FR'`, `'IT'` or `'EN'`; `'DE'` when missing |
&nbsp;&nbsp;&nbsp;&nbsp;`address` | `hash` | address data for this applicant; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`street` | `string` | name of street, including the number, where appropriate |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`supplement` | `string` | might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`postbox` | `string` | might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`mailboxNumber` | `string` | might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`zipCode` | `string` |  |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`city` | `string` |  |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`countryCode` | `string` | ISO country code, eg `'CH'`; might be null. When missing, the country must be chosen in GARAIO REM before the takeover |
&nbsp;&nbsp;&nbsp;&nbsp;`contactData` | `hash` | email addresses and phone numbers; might be null. An entry without `address` is ignored |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`privatePhoneNumbers` | `array` | private phone numbers; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`address` | `string` | phone number |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`comment` | `string` | might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`mobilePhoneNumbers` | `array` | mobile phone numbers; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`address` | `string` | phone number |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`comment` | `string` | might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`businessPhoneNumbers` | `array` | business phone numbers; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`address` | `string` | phone number |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`comment` | `string` | might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`otherPhoneNumbers` | `array` | other phone numbers; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`address` | `string` | phone number |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`comment` | `string` | might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`privateEmails` | `array` | private email addresses; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`address` | `string` | email address |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`comment` | `string` | might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`document_receipt` | `boolean` | `true` if documents are sent to this address; `false` when missing |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`businessEmails` | `array` | business email addresses; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`address` | `string` | email address |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`comment` | `string` | might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`document_receipt` | `boolean` | `true` if documents are sent to this address; `false` when missing |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`otherEmails` | `array` | other email addresses; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`address` | `string` | email address |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`comment` | `string` | might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`document_receipt` | `boolean` | `true` if documents are sent to this address; `false` when missing |
&nbsp;&nbsp;&nbsp;&nbsp;`paymentDetails` | `array` | bank accounts; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`iban` | `string` | IBAN; an entry without `iban` is ignored |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bic` | `string` | must be omitted for a Swiss IBAN, required for a non-Swiss IBAN |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`defaultPaymentDetail` | `boolean` | `true` for the default bank account; `false` when missing |
&nbsp;&nbsp;&nbsp;&nbsp;`*natural_person only*` | `` |  |
&nbsp;&nbsp;&nbsp;&nbsp;`salutation` | `string` | Accepted salutations: none, Sir, Madam; not case sensitive |
&nbsp;&nbsp;&nbsp;&nbsp;`additionalSalutation` | `string` | eg `'Dr. med.'`; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;`firstName` | `string` | might be null |
&nbsp;&nbsp;&nbsp;&nbsp;`dateOfBirth` | `string` | ISO 8601 encoded date, eg `'1980-02-17'`; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;`hometown` | `string` | might be null |
&nbsp;&nbsp;&nbsp;&nbsp;`jobTitle` | `string` | might be null |
&nbsp;&nbsp;&nbsp;&nbsp;`nationalityCode` | `string` | ISO country code, eg `'CH'`; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;`marriageStatus` | `string` | Accepted statuses: `unmarried`, `married`, `civil_union`, `divorced`, `widowed`, `separated`; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;`*legal_person only*` | `` |  |
&nbsp;&nbsp;&nbsp;&nbsp;`nameSuffix2` | `string` | might be null |
&nbsp;&nbsp;&nbsp;&nbsp;`uidNumber` | `string` | UID of the company, eg `'461.079.435'`; prefix `CHE-` and suffix `MWST`/`TVA`/`IVA` are removed; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;`vatNumber` | `string` | VAT number; used as UID when `uidNumber` is missing; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;`contacts` | `array` | contact persons of the company; might be null |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`name` | `string` | name of the contact |
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`contactAddress` | `string` | address / email / phone number of the contact |

Remarks:
- Fields of the other person type are ignored, eg `firstName` for a `legal_person`.
- Values that are not recognized (eg an unknown `salutation` or country code) do not reject the message; GARAIO REM leaves the field empty and shows the value as a warning when the applicant is reviewed.
- A contact with only a name or only a `contactAddress` is kept and must be completed in the review.
- GARAIO REM replies with [`TenancyApplication.Dossier.SelectedAccepted`](#tenancyapplicationdossierselectedaccepted) or [`TenancyApplication.Dossier.SelectedRejected`](#tenancyapplicationdossierselectedrejected).
- The same dossier (same `dossierId`) may be sent more than once, for different units and again for the same unit. Each `Selected` creates a new tenancy application in GARAIO REM; GARAIO REM does not check for duplicates.

#### Example

```json
{
  "eventType":"TenancyApplication.Dossier.Selected",
  "data":{
    "applicants":[
      {
        "personType":"legal_person",
        "surname":"Muster Architektur AG",
        "nameSuffix1":"c/o Treuhand Beispiel GmbH",
        "nameSuffix2":"Niederlassung Bern",
        "uidNumber":"461.079.435",
        "vatNumber":"CHE-461.079.435 MWST",
        "language":"DE",
        "address":{
          "street":"Bahnhofstrasse 123",
          "supplement":"Gebäude C, 4. Obergeschoss",
          "zipCode":"3007",
          "city":"Bern",
          "countryCode":"CH"
        },
        "contactData":{
          "businessPhoneNumbers":[{ "address":"+41 31 987 65 43", "comment":"Zentrale" }],
          "businessEmails":[{ "address":"info@muster-architektur.example.ch", "document_receipt":true }]
        },
        "paymentDetails":[{ "iban":"CH9300762011623852957", "defaultPaymentDetail":true }],
        "contacts":[{ "name":"Alexander Hafen", "contactAddress":"a.hafen@muster-architektur.example.ch" }]
      },
      {
        "personType":"natural_person",
        "salutation":"Sir",
        "firstName":"Max",
        "surname":"Muster",
        "dateOfBirth":"1980-02-17",
        "hometown":"Bern",
        "jobTitle":"Software Engineer",
        "language":"DE",
        "marriageStatus":"married",
        "nationalityCode":"CH",
        "address":{
          "street":"Gartenstr. 3",
          "zipCode":"3007",
          "city":"Bern",
          "countryCode":"CH"
        },
        "contactData":{
          "mobilePhoneNumbers":[{ "address":"+41 79 123 45 67" }],
          "privateEmails":[{ "address":"max.muster@example.ch", "document_receipt":true }]
        }
      }
    ],
    "dossierId":"1111",
    "dossierUrl":"https://mieterplatform.ch/bewerbung/1111",
    "requestedMovingDate":"2027-04-01",
    "securityDepositTypeCode":"07",
    "unitReference":"1234.01.0001"
  }
}
```

### TenancyApplication.Dossier.SelectedAccepted

Reply to [`TenancyApplication.Dossier.Selected`](#tenancyapplicationdossierselected) (see [Result messages](result_messages.md)): GARAIO REM received, validated and stored the tenancy application. It is not a business decision; whether a dossier is chosen or discarded is reported later.

Field | Type | Content / Remarks
---|---|---
`eventType` | `string` | `TenancyApplication.Dossier.SelectedAccepted`
`data` | `hash` |
&nbsp;&nbsp;`dossierId` | `string` | `dossierId` as received in `TenancyApplication.Dossier.Selected` |
&nbsp;&nbsp;`unitReference` | `string` | `unitReference` as received in `TenancyApplication.Dossier.Selected` |

#### Example

```json
{
  "eventType":"TenancyApplication.Dossier.SelectedAccepted",
  "data":{
    "dossierId":"1111",
    "unitReference":"1234.01.0001"
  }
}
```

### TenancyApplication.Dossier.SelectedRejected

Reply to [`TenancyApplication.Dossier.Selected`](#tenancyapplicationdossierselected): the tenancy application was not stored, see [Rejected message](result_messages.md#rejected-message). All reasons are sent together in one message. Applicant content (e.g. a missing `address` or an invalid email) never rejects the message.

`attribute` | `reason` (example) | When
---|---|---
`unitReference` | `muss genau eine Objektreferenz enthalten` | `unitReference` is missing or not a single string (e.g. an array, also with one entry); send one dossier per unit
`unitReference` | `ist nicht bekannt: 1234.01.0001` | no unit with this reference in GARAIO REM
`applicants` | `muss mindestens einen verarbeitbaren Bewerber enthalten` | `applicants` is missing or empty, or all applicants are skipped (e.g. only `personType` `condominium`)

#### Example

```json
{
  "eventType":"TenancyApplication.Dossier.SelectedRejected",
  "data":{
    "reasons":[
      { "attribute":"unitReference", "reason":"ist nicht bekannt: 1234.01.0001" },
      { "attribute":"applicants", "reason":"muss mindestens einen verarbeitbaren Bewerber enthalten" }
    ]
  }
}
```

### TenancyApplication.Dossier.Discarded

Targeted event (see [Message kinds](result_messages.md#message-kinds)): sent only to the system that sent the [`TenancyApplication.Dossier.Selected`](#tenancyapplicationdossierselected), when a user discards the tenancy application in GARAIO REM.

Field | Type | Content / Remarks
---|---|---
`eventType` | `string` | `TenancyApplication.Dossier.Discarded`
`data` | `hash` |
&nbsp;&nbsp;`dossierId` | `string` | `dossierId` as received in `TenancyApplication.Dossier.Selected`; omitted if the `Selected` had none |
&nbsp;&nbsp;`unitReference` | `string` | unit of this tenancy application, eg `'1234.01.0001'` |
&nbsp;&nbsp;`occurredAt` | `string` | ISO 8601 encoded date-time with offset, eg `'2026-12-08T14:32:00+01:00'` |

Remarks:
- Delivered to the `app_id` of the `Selected` message; not broadcast, other partners don't receive it. It is not a reply: no `correlation_id`, no `echo-*` headers.
- One message per tenancy application. A dossier sent for several units, or sent twice for the same unit, is several tenancy applications in GARAIO REM, each with its own `Discarded`; they differ only by `unitReference`.
- Only for tenancy applications received with `Selected` after this change; older ones get no message.

#### Example

```json
{
  "eventType":"TenancyApplication.Dossier.Discarded",
  "data":{
    "dossierId":"1111",
    "unitReference":"1234.01.0001",
    "occurredAt":"2026-12-08T14:32:00+01:00"
  }
}
```

### TenancyApplication.Dossier.Received

Field | Type | Content / Remarks
---|---|---
`eventType` | `string` | `TenancyApplication.Dossier.Received`
`data` | `hash` |
&nbsp;&nbsp;`unitReference` | `string` | String referencing an existing unit in the target GARAIO REM |
&nbsp;&nbsp;`dossierId` | `string` | Unique identifier within the tenancy application platform |
&nbsp;&nbsp;`title` | `hash` | containing the title of the application in 4 languages
&nbsp;&nbsp;&nbsp;&nbsp;`de` | `string` | String containing the title of the application in german
&nbsp;&nbsp;&nbsp;&nbsp;`fr` | `string` | String containing the title of the application in french
&nbsp;&nbsp;&nbsp;&nbsp;`it` | `string` | String containing the title of the application in italian
&nbsp;&nbsp;&nbsp;&nbsp;`en` | `string` | String containing the title of the application in english
&nbsp;&nbsp;`text` | `hash` | containing the text of the application in 4 languages
&nbsp;&nbsp;&nbsp;&nbsp;`de` | `string` | Html string containing the text of the application in german
&nbsp;&nbsp;&nbsp;&nbsp;`fr` | `string` | Html string containing the text of the application in french
&nbsp;&nbsp;&nbsp;&nbsp;`it` | `string` | Html string containing the text of the application in italian
&nbsp;&nbsp;&nbsp;&nbsp;`en` | `string` | Html string containing the text of the application in english
&nbsp;&nbsp;`url` | `hash` | containing the url of the application for 4 languages
&nbsp;&nbsp;&nbsp;&nbsp;`de` | `string` | String containing the url of the application in german
&nbsp;&nbsp;&nbsp;&nbsp;`fr` | `string` | String containing the url of the application in french
&nbsp;&nbsp;&nbsp;&nbsp;`en` | `string` | String containing the url of the application in english
&nbsp;&nbsp;&nbsp;&nbsp;`it` | `string` | String containing the url of the application in italian

#### Example

```json
{
  "eventType":"TenancyApplication.Dossier.Received",
  "data":{
    "title":
      {
        "de":"Neue Bewerbung für Gartenstrasse 1",
        "fr":"Nouveau dossier pour la Gartenstrasse 1",
        "it":"Neue Bewerbung für Gartenstrasse 1",
        "en":"New dossier for Gartenstrasse 1"
      },
      "text":
      {
        "de":"Bewerbung A<br>22.02.2020",
        "fr":"Dossier A<br>22.02.2020",
        "it":"Bewerbung A<br>22.02.2020",
        "en":"Dossier A<br>22.02.2020"
      },
      "url":
      {
        "de":"http://mieterplatform.ch/de/bewerbung/201",
        "fr":"http://mieterplatform.ch/fr/bewerbung/201",
        "it":"http://mieterplatform.ch/it/bewerbung/201",
        "en":"http://mieterplatform.ch/en/bewerbung/201"
      },
    "unitReference":"1234.01.0001",
    "dossierId":"1111"
  }
}
```

### TenancyApplication.AllDossiersProcessed

Field | Type | Content / Remarks
---|---|---
`eventType` | `string` | `TenancyApplication.AllDossiersProcessed`
`data` | `hash` |
&nbsp;&nbsp;`unitReference` | `string` | String referencing an existing unit in the target GARAIO REM |

#### Example

```json
{
  "eventType":"TenancyApplication.AllDossiersProcessed",
  "data":{
    "unitReference":"1234.01.0001"
  }
}
```
