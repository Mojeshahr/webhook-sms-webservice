# GET and POST request examples

[فارسی](request-examples.md) · [Simulator guide](simulator.en.md)

These three scenarios show where SMS data appears in a request. To test your
own configuration, copy and run the simulator's `Curl Command`; the commands
below illustrate the request shapes for comparison.

The URL `https://example.com/webhook` stands in for the receiver address. The
numbers, message, identifier and date below are synthetic test data, not customer
information. For local testing, copy the command from the simulator's
**Curl Command** section and change only the destination to your local address;
preserve the query parameters, headers and request body. These examples do not define
acknowledgement, response deadlines or retry rules.

## Scenario 1: GET without custom headers

Select GET and do not configure custom headers. The body-template field applies
to POST. In this example's output, all five values appear in the query string:

```sh
curl -X GET 'https://example.com/webhook?inboxId=100000000000000001&senderNumber=09120000000&receiverNumber=5000123456&body=%D9%86%D9%85%D9%88%D9%86%D9%87%20%D9%BE%DB%8C%D8%A7%D9%85&receivedAt=1404%2F01%2F01%2012%3A00%3A00'
```

The receiver reads URL query parameters, not a JSON body. The encoded `body`
value is `نمونه پیام`, and `receivedAt` is the string `1404/01/01 12:00:00`.
Check `Query String` and the final URL in the simulator rather than manually
substituting Persian text, spaces or URL-reserved characters.

## Scenario 2: POST without custom headers

Select POST, leave custom headers unconfigured and include all five values in
the body template. For the arrangement shown here, the template is:

```text
{
  "inboxId": "{inboxId}",
  "senderNumber": "{senderNumber}",
  "receiverNumber": "{receiverNumber}",
  "body": "{body}",
  "receivedAt": "{receivedAt}"
}
```

This is the template before placeholder substitution. The resulting command
with test data is:

```sh
curl -X POST -H 'Content-Type: application/json' -d '{
"inboxId":"100000000000000001",
"senderNumber":"09120000000",
"receiverNumber":"5000123456",
"body":"نمونه پیام",
"receivedAt":"1404/01/01 12:00:00"
}' 'https://example.com/webhook'
```

The receiver reads all five values from the JSON body. `Content-Type` declares
the content type and is not a custom header; “without custom headers” does not
mean that the request has no HTTP headers.

## Scenario 3: POST with the receiving line in a custom header

Select POST and add a custom header named `receiverNumber` with the value
`{receiverNumber}`. Then define the body template using the other four values:

```text
{
  "inboxId": "{inboxId}",
  "senderNumber": "{senderNumber}",
  "body": "{body}",
  "receivedAt": "{receivedAt}"
}
```

The example output:

```sh
curl -X POST -H 'receiverNumber: 5000123456' -H 'Content-Type: application/json' -d '{
"inboxId":"100000000000000001",
"senderNumber":"09120000000",
"body":"نمونه پیام",
"receivedAt":"1404/01/01 12:00:00"
}' 'https://example.com/webhook'
```

The receiver reads the receiving line from the `receiverNumber` header and the
other four values from the JSON body. This header carries receiving-line data;
it is not an authentication token or a mandatory service header name.

## Shared notes

- These examples choose output keys with the same names as the panel placeholders.
  That choice is not mandatory. Choose the template and key names to match your
  receiver, but placeholder names must exactly match those defined in the panel.
- In both POST examples, `inboxId` is a quoted string. Sending this large identifier
  as a number can cause rounding or loss of precision during JSON processing.
  Send it as a number only after verifying that its exact value is preserved
  through JSON parsing and subsequent conversions.
- The sender number is a JSON string so its leading zero is preserved. The date
  is also a string in this example; do not infer a universal calendar or timezone.
- The absence of custom headers in an example does not define receiver authentication.

  > Follow the webhook specification for sender verification and acknowledgement.

For execution, see [testing with the simulator's cURL command](simulator.en.md).
To inspect receipt and results, see the [testing and operations guide](usage.en.md).
