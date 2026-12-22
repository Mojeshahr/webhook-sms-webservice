# Connecting the webhook

[فارسی](connection.md) · [Repository overview](../README.en.md)

This guide covers the webhook creation form. Before enabling live traffic,
obtain the request format, authentication method, required acknowledgement and
response deadline from [support](https://payam-resan.com). These protocol details
are not defined by the form settings.

## Prepare a receiver

Choose the destination URL for your receiver and a separate environment for
testing. A public HTTPS URL with a valid certificate and durable event storage
is a recommended receiver design, not a statement of the service's network
requirements.

Implement request verification and response handling using the webhook
specification before exposing a receiver to live traffic. See the
[integration guide](integration.en.md) for design recommendations.

## Configure the panel

1. Open `/portal/api/webhook/new` in the SMS panel.
2. Enter a title and your receiver's destination URL. The form's
   `https://example.com/webhook` address is an example, not your callback URL.
3. Select `GET` or `POST`.
4. Enable **ارسال چندتایی فعال باشد** only when **وبهوک جداگانه برای هر خط**
   (a separate webhook for each line) is enabled and you also want the account's
   default webhook to be called alongside the line's dedicated webhook.
5. For POST, configure the body template. Use the
   [incoming-SMS placeholders](panel-settings.en.md) where needed.
6. Add custom headers with **افزودن هدر جدید**. Header names must be unique;
   values can contain placeholders.
7. Submit the form with **ثبت وبهوک**.

A configurable header does not by itself define an authentication method.
The body-template example does not establish a default request schema.

To inspect template output and headers, read the
[simulator and request example guide](simulator.en.md). Before production use,
follow the [receiver testing guide](usage.en.md).
