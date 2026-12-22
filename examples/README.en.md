# Testing a webhook request

[فارسی](README.md) · [Repository overview](../README.en.md)

To test a request, use the same cURL command the panel simulator displays for
your webhook configuration. Copy it, check the destination and test data, and
run it in your test environment.

This directory does not include a receiver implementation or example HTTP
response. Using the cURL command does not require a particular application
language or framework; your receiver must be ready at the destination URL.

## Example scenarios

- GET without custom headers, with all five values in the query string.
- POST without custom headers, with all five values in the JSON body.
- POST with the receiving line in the `receiverNumber` header and four other values in the JSON body.

See [GET and POST request examples](../docs/request-examples.en.md) for the
configuration and command for each scenario. Published commands use an example
destination and synthetic test data; copy a fresh simulator command when testing
your own connection.

For templates and panel console output, see the
[simulator guide](../docs/simulator.en.md). For receiver design, see the
[integration guide](../docs/integration.en.md).
