# Integrating a receiver

[فارسی](integration.md) · [Connection guide](connection.en.md)

This guide contains recommendations for the receiver you operate. It does not
define Payam Resan's authentication, response rules or delivery guarantees.
Use it alongside the webhook request and response specification, not as a
replacement for that specification.

## Receive and verify requests

Handle the HTTP method and content type specified for your webhook. Do not
assume JSON or a particular header name from the configurable
[body-template example](panel-settings.en.md). Set request-size limits appropriate
to the supported payloads.

Verify the sender before accepting a request. Only if authentication uses a
signature over the body, retain the body exactly as received before converting
JSON into your application's data structures. Do not change whitespace, line
breaks or character encoding before verifying that signature. The original body
means this unchanged input, not JSON regenerated after parsing.
For example, these texts represent the same data but are not identical contents:

```json
{"text":"سلام"}
```

```json
{ "text": "سلام" }
```

This explanation does not establish signature support; it applies if such a
method is used. Test verification with reproducible test credentials matching
the specified method.
Source-IP filtering can supplement verification when source ranges are
available; forwarded headers alone do not identify the sender.

## Store and process events

Validate the request structure, then store an accepted event durably before
acknowledging it when the response deadline permits this design. Move slow
processing to a background worker.

Every request must receive a response with the status, body and content type
required by the webhook specification. Do not acknowledge data that has not
been retained.

## Prevent duplicate effects

Make business actions safe to retry. Use a deduplication key only after checking
the identifier's uniqueness scope. The panel describes `inboxId` as a unique
received-message identifier, but that description alone does not establish its
scope as a deduplication key.

Use atomic persistence for deduplication. Keep service redelivery separate from
worker retries and retain worker progress so a processing failure does not lose
an accepted event.

If the payload includes timestamps or ordering information, apply their defined
semantics before allowing an older event to replace newer state. Do not infer
ordering guarantees from the order in which requests arrive.

## Handle invalid data and protect message contents

Apply the specified validation and response rules to malformed requests and
unexpected fields.

Keep secrets in server-side configuration. Log processing outcomes and timings
without exposing phone numbers, message contents or authentication data. Set
retention and access controls before storing requests containing customer data.

Use the [testing guide](usage.en.md) to check verification, persistence and
duplicate handling before production use.

For the relationship between panel placeholders and the body your receiver reads,
see the [simulator request example](simulator.en.md).
