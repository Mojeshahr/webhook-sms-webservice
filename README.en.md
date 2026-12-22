<div align="center">

<a href="https://payam-resan.com">
  <img src=".github/assets/logo.svg" width="64" height="64" alt="Payam Resan">
</a>

<h1>Payam Resan webhook</h1>

Connection and integration guides for the <a href="https://payam-resan.com"><b>Payam Resan SMS panel</b></a> webhook

[![License](https://img.shields.io/badge/license-MIT-6e7781)](LICENSE)

<a href="README.md">فارسی</a> · <b>English</b>

</div>

<sub>Looking for examples in your language? Find the other repositories at
[github.com/Mojeshahr](https://github.com/Mojeshahr).</sub>

---

## Quick start

To configure an incoming-SMS webhook, start with the
[connection guide](docs/connection.en.md). The form offers GET/POST selection,
calling the default webhook alongside a line's dedicated webhook, a POST body
template and custom headers. The
[panel settings guide](docs/panel-settings.en.md) explains each option.

For template output, headers and an example cURL command, read the
[simulator guide](docs/simulator.en.md).
Three [GET and POST examples](docs/request-examples.en.md) show data placement
in query parameters, a JSON body and a custom header.

Use the [integration guide](docs/integration.en.md) and
[usage guide](docs/usage.en.md) to design and test a receiver. These guides do not
define authentication, the complete request format, acknowledgement or retry
timing. For an operational connection, obtain those specifications from
[support](https://payam-resan.com).

## Incoming-SMS placeholders

The panel lists `{inboxId}`, `{senderNumber}`, `{receiverNumber}`, `{body}` and
`{receivedAt}` as incoming-message placeholders, not mandatory request keys.
The [panel settings guide](docs/panel-settings.en.md) includes a body-template
example. To test your receiver, copy and run the cURL command displayed by the
simulator.

## Layout

| Path | What it holds |
|---|---|
| [docs/connection.en.md](docs/connection.en.md) | Connection prerequisites and preparation |
| [docs/integration.en.md](docs/integration.en.md) | Event reception and processing design |
| [docs/usage.en.md](docs/usage.en.md) | Testing, operations and troubleshooting |
| [docs/panel-settings.en.md](docs/panel-settings.en.md) | Webhook form fields and incoming-SMS placeholders |
| [docs/simulator.en.md](docs/simulator.en.md) | Simulator output, a template and a test request |
| [docs/request-examples.en.md](docs/request-examples.en.md) | GET and POST examples with and without custom headers |
| [examples/](examples/README.en.md) | Using the simulator-generated cURL command |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contributing to documentation and examples |

The guides also have Persian editions.

## Documentation and support

Visit the [Payam Resan documentation center](https://docs.payam-resan.com) for
more documentation. Contact [support](https://payam-resan.com) for account or
connection questions.

## License

Released under the MIT license. Full text in [LICENSE](LICENSE).

<br>
<div align="center">
  <sub>
    <img src=".github/assets/logo.svg" width="16" height="16" alt="" align="top">
    &nbsp;<b>Payam Resan SMS Panel - Moje Shahr</b>&nbsp;
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/mojeshahr-dark.svg">
      <img src=".github/assets/mojeshahr-light.svg" width="16" height="16" alt="" align="top">
    </picture>
  </sub>
  <br>
  <sub>
    <a href="https://payam-resan.com">payam-resan.com</a>
    &nbsp;·&nbsp;
    <a href="https://mojeshahr.ir">mojeshahr.ir</a>
  </sub>
</div>
