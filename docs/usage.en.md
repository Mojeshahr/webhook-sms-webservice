# Testing and operating the webhook

[فارسی](usage.md) · [Integration guide](integration.en.md)

Test your receiver separately from production. Use authorized test traffic,
keep test credentials separate and check charges before generating live SMS
events. For template output and a test request, read the
[simulator guide](simulator.en.md).
For data placement in the URL, body and headers, see the
[GET and POST examples](request-examples.en.md).

## Prepare test requests

Use sanitized requests matching the webhook format, including the HTTP method,
headers, the body exactly as sent and the expected acknowledgement. For signature-based
authentication tests, use reproducible signatures and test-only credentials.
Label locally constructed fixtures as synthetic; they do not prove compatibility
with actual service requests.

Cover the [panel options](panel-settings.en.md) you use: GET or POST, the selected
body template and custom headers. If **وبهوک جداگانه برای هر خط** is enabled,
check that enabling **ارسال چندتایی فعال باشد** calls both the line's dedicated
webhook and the account's default webhook. Test substitution
with synthetic text containing Persian characters, quotes, backslashes,
newlines and URL-reserved characters.

Replay requests locally to check verification, validation, durable storage,
processing and responses. A local replay does not test webhook registration or
network delivery. Compare service and receiver logs using correlation identifiers
only where those identifiers and logs are available.

## Receiver checks

- A valid request is stored and processed with the required response.
- Invalid authentication and malformed requests follow the specified rejection rules.
- Duplicate or concurrent requests do not repeat the intended business action.
- Older events do not overwrite newer state when ordering information is available.
- Storage failures, slow processing and oversized requests follow the applicable response rules.
- A processing failure does not lose an accepted event.
- Logs and fixtures contain no live secrets or unredacted customer data.

Test service retries, manual replay and credential rotation only where those
capabilities are supported and their behavior is specified.

## Troubleshooting

| Symptom | Check |
|---|---|
| No request arrives | Destination URL, configured webhook, DNS, TLS, firewall and any available delivery logs |
| Verification fails | Authentication method, test versus production credentials, unchanged body before JSON parsing where required, clock rules and proxy transformations |
| Delivery repeats after receipt | Response status/body, response latency and the required deadline |
| Request acknowledged but processing missing | Durable record, worker progress, queue backlog and recovery log |
| Business action repeats | Deduplication scope, atomic persistence and retry-safe downstream actions |

Monitor acceptance latency, verification failures, duplicates, processing failures,
queue length and the age of the oldest unprocessed event. Set alerts appropriate
to your receiver. If a service connection problem persists, contact
[support](https://payam-resan.com) with sanitized diagnostics, not live credentials
or customer message contents.
