# Webhook simulator and request example

[فارسی](simulator.md) · [Connection guide](connection.en.md)

The panel simulator displays the final URL, query parameters, body, headers and
a cURL command. Use this output to check how the template you configured maps
to the request your receiver needs to read.

This guide covers a POST example with a custom template, not a mandatory schema
for all webhooks. To test a request, use the cURL command generated for your own
configuration.

For GET without custom headers, POST without custom headers and POST with the
receiving line in a header, see the [three request examples](request-examples.en.md).

## Define a body template

Select POST and, for this example, enter the following template:

```json
{
  "mobile": "{senderNumber}",
  "text": "{body}",
  "line": "{receiverNumber}",
  "date": "{receivedAt}",
  "id": "{inboxId}"
}
```

You choose the output key names; the panel substitutes the placeholders in
braces. Your receiver reads the keys you configured:

| Key in this example | Panel placeholder | Meaning for the receiver |
|---|---|---|
| `mobile` | `{senderNumber}` | SMS sender number |
| `text` | `{body}` | SMS text |
| `line` | `{receiverNumber}` | Line receiving the SMS |
| `date` | `{receivedAt}` | Time the SMS was received |
| `id` | `{inboxId}` | Received-message identifier |

The quotes in this template display all five values as strings in the JSON
example. This template choice does not establish mandatory data types for every
webhook. Do not convert an identifier received as a string to a number without
a need to do so.

The [POST examples](request-examples.en.md) also include the identifier as a
quoted string to preserve its exact value without rounding during JSON processing.

## Read the simulator output

| Console section | What to check |
|---|---|
| `Final URL` | The resolved destination matches your intended receiver. |
| `Query String` | Review URL parameters; the displayed POST example shows `-`. |
| `Post Body` | Substituted values match the template keys and what the receiver expects. |
| `Headers` | Custom header names and values are correct; do not copy secret values into public reports. |
| `Curl Command` | Inspect the method, destination, headers and body in one command. |

The displayed cURL command for the JSON example includes
`Content-Type: application/json`. This observation applies to that example; do
not generalize it to every template or request method.

The example's `X-Webhook-Token` is a custom header, not a mandatory service
header name. If you configure a receiver token, its header name and value must
match that receiver's settings. This header does not imply a body signature.

A displayed `200 OK` alone does not establish the acknowledgement your receiver
must return. Check receiver logs and its actual response to verify receipt and
processing; rendered output or a success status alone does not prove that the
application processed the SMS.

## Test with the simulator's cURL command

You need cURL and a receiver ready in your test environment.

1. Review the intended webhook configuration in the panel simulator.
2. Copy the complete command from `Curl Command`. Its method, destination,
   headers and data should match the displayed console output.
3. Before running it, check that the destination belongs to your test environment
   and that the data is appropriate for testing. The command may include a token;
   do not publish it.
4. Run the copied command in your terminal.
5. Inspect the request received by your application and its response, comparing
   them with the console output.

After changing the configuration, copy the newly displayed command again rather
than substituting a hand-written request with different keys or headers.

Running cURL tests receipt of that request from your environment, not automatic
delivery from the service after an SMS arrives. A test response alone also does
not establish the webhook's acknowledgement rules.

For receipt and storage design, see the [integration guide](integration.en.md).
For failure tests and duplicate handling, see the [testing guide](usage.en.md).
